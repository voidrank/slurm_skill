---
name: scp-transfer
description: Transfer data between machines using rsync or tar|ssh. Use when the user wants to copy, move, sync, scp, or rsync files between local, oci-nrt, draco, or cw-dfw clusters, or mentions data transfer or remote file operations.
---

# Data Transfer

## Tool Selection

| Scenario | Tool | Why |
|---|---|---|
| Few large files, or resume needed | `rsync -avzP` | Per-file progress, resume via `-P` |
| Many small files (images, git objects) | `tar cf - \| ssh tar xf -` | Single stream, no per-file overhead, 5-50x faster |
| Symlinked source dirs on draco | Add `--dereference` (tar) or `-L` (rsync) | `-L` syncs the contents of linked files/dirs, not the symlink itself; draco vila-sft dirs are symlinks |

**Rule of thumb**: if a directory has >10k small files, use tar|ssh.

## Machines

| Alias | Host | User |
|---|---|---|
| local | shiyi-internal-desktop | shiyil |
| oci-nrt | oci-nrt-cs-001-login-01 | shiyil |
| draco | draco-oci-login-01.draco-oci-iad.nvidia.com | chengyuew |
| draco-02 | draco-oci-login-02.draco-oci-iad.nvidia.com | chengyuew |
| draco-03 | draco-oci-login-03.draco-oci-iad.nvidia.com | chengyuew |
| cw-dfw | cw-dfw-cs-001-login-01.cw-dfw-cs-001.hpc.nvidia.com | chengyuew |

## Common Paths

| Machine | Path | Description |
|---|---|---|
| local | ~/rsync_tmp | staging dir (rarely used) |
| oci-nrt | /lustre/fsw/portfolios/nvr/users/shiyil/data | shiyil data root |
| oci-nrt | /lustre/fsw/portfolios/nvr/users/shiyil/data/playground/data | shiyil playground datasets |
| oci-nrt | /lustre/fsw/portfolios/nvr/projects/nvr_elm_llm | shared project data |
| draco | /lustre/fsw/portfolios/nvr/users/chengyuew | chengyuew workspace |
| draco | /lustre/fsw/portfolios/nvr/projects/nvr_elm_llm/dataset | shared datasets on draco |
| draco | /lustre/fs11/portfolios/nvr/users/chengyuew | chengyuew workspace (fs11) |
| cw-dfw | /lustre/fsw/portfolios/nvr/users/chengyuew/data | chengyuew data on cw-dfw |
| cw-dfw | /home/chengyuew/chengyuew/workspace/LMFlow | chengyuew LMFlow workspace on cw-dfw |
| oci-nrt | /home/chengyuew/chengyuew/workspace/LMFlow | chengyuew LMFlow workspace on oci-nrt |

## Workflow — ALWAYS Direct Transfer

**NEVER rsync to local first.** Always SSH to one end and rsync directly to/from the other.

### Step 1: Ensure SSH key from dst to src

The machine that runs rsync (dst) needs SSH access to src. **NEVER copy your local private key to a remote machine.** Always generate a fresh key on the remote machine.

1. **Check if dst already has a key**:
   ```bash
   ssh <dst_user>@<dst_host> 'ls ~/.ssh/id_ed25519 2>/dev/null && echo KEY_EXISTS || echo NO_KEY'
   ```

2. **If NO_KEY — generate a new key on dst**:
   ```bash
   ssh <dst_user>@<dst_host> 'ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519'
   ```

3. **Get dst's public key**:
   ```bash
   ssh <dst_user>@<dst_host> 'cat ~/.ssh/id_ed25519.pub'
   ```

4. **Add dst's pubkey to src's authorized_keys**:
   ```bash
   ssh <src_user>@<src_host> 'echo "<dst_pubkey_content>" >> ~/.ssh/authorized_keys'
   ```

5. **Verify**: dst can reach src:
   ```bash
   ssh <dst_user>@<dst_host> 'ssh -o StrictHostKeyChecking=no <src_user>@<src_host> echo ok'
   ```

> **SECURITY: NEVER `scp` your local `~/.ssh/id_ed25519` to any remote machine. Always generate per-machine keys.**

### Step 2: Transfer (SSH to dst, pull from src)

**Option A — rsync** (large files, need resume):
```bash
ssh <dst_user>@<dst_host> 'nohup rsync -avzP <src_user>@<src_host>:<src_path> <dst_path> > /tmp/rsync_<name>.log 2>&1 & echo $!'
```

**Option B — tar|ssh** (many small files, 5-50x faster):
```bash
# Push from src to dst:
ssh <src_user>@<src_host> 'nohup bash -c "tar cf - -C <parent_dir> --dereference <dirname> | ssh <dst_user>@<dst_host> \"tar xf - -C <dst_parent>\"" > /tmp/tar_<name>.log 2>&1 & echo $!'

# Pull from dst:
ssh <dst_user>@<dst_host> 'nohup bash -c "ssh <src_user>@<src_host> \"tar cf - -C <parent_dir> --dereference <dirname>\" | tar xf - -C <dst_parent>" > /tmp/tar_<name>.log 2>&1 & echo $!'
```

Record the PID.

### Step 3: Monitor

```bash
ssh <dst_user>@<dst_host> 'ps -p <PID> -o pid= 2>/dev/null && echo RUNNING || echo DONE; tail -5 /tmp/rsync_<name>.log'
```

### Step 4: Verify

When DONE, check log for completion:
```bash
ssh <dst_user>@<dst_host> 'tail -20 /tmp/rsync_<name>.log; ls -lh <dst_path>'
```

**Lustre tip**: On Lustre filesystems, prefer `lfs find` over `ls` for listing/verifying files — it queries the metadata server directly and is much faster, especially for large directories.

## SSH Key Status

| From | To | Status |
|---|---|---|
| local (shiyil) | oci-nrt (shiyil) | OK |
| local (shiyil) | oci-nrt (chengyuew) | OK |
| local (shiyil) | draco (chengyuew) | OK |
| local (shiyil) | cw-dfw (chengyuew) | OK |
| draco (chengyuew) | oci-nrt (shiyil) | OK (key copied 2026-02-11) |
| draco (chengyuew) | cw-dfw (chengyuew) | OK (2026-02-25) |
| cw-dfw (chengyuew) | draco (chengyuew) | OK (key added 2026-02-27) |
| cw-dfw (chengyuew) | oci-nrt (shiyil) | OK (2026-02-25) |
| cw-dfw (chengyuew) | oci-nrt (chengyuew) | OK (key added 2026-02-26) |
| oci-nrt | draco | untested |
| oci-nrt | cw-dfw | untested |

## Examples

```bash
# Direct: dst pulls from src (ALWAYS use this pattern)
# cw-dfw pull from oci-nrt
ssh chengyuew@cw-dfw-cs-001-login-01.cw-dfw-cs-001.hpc.nvidia.com \
  'nohup rsync -avzP shiyil@oci-nrt-cs-001-login-01:<src_path> <dst_path> > /tmp/rsync_<name>.log 2>&1 & echo $!'

# draco pull from oci-nrt
ssh chengyuew@draco-oci-login-02.draco-oci-iad.nvidia.com \
  'nohup rsync -avzP shiyil@oci-nrt-cs-001-login-01:<src_path> <dst_path> > /tmp/rsync_<name>.log 2>&1 & echo $!'

# oci-nrt pull from draco
ssh shiyil@oci-nrt-cs-001-login-01 \
  'nohup rsync -avzP chengyuew@draco-oci-login-01.draco-oci-iad.nvidia.com:<src_path> <dst_path> > /tmp/rsync_<name>.log 2>&1 & echo $!'
```

## Rsync Symlink Flags

By default (`-a`), rsync copies symlinks as symlinks — it does **not** follow them. On cross-machine transfers, this produces dangling symlinks since the targets don't exist on the destination.

| Flag | Behavior | Use when |
|---|---|---|
| (default / `-l`) | Copies symlinks as symlinks, no dereferencing | Same filesystem, targets exist on dst |
| `-L` (`--copy-links`) | Dereferences **all** symlinks (files and dirs), copies actual content | Cross-machine transfers (our default) |
| `-k` (`--copy-dirlinks`) | Dereferences symlinks **to directories** only, file symlinks stay as symlinks | Same machine or shared mount where file symlink targets exist on dst |

**For all cross-machine transfers, always use `-L`.** `-k` would leave file-level symlinks intact, which would be dangling/broken on the destination. `tar --dereference` is equivalent to `-L` (follows all symlinks).

## Gotchas
- **Symlinks on draco**: Almost ALL dirs under `vila-sft/` on draco are symlinks to `/lustre/fs11/` or `/lustre/fs12/`. Use `rsync -avzPL` or `tar --dereference` to follow them.
- **oci-nrt chengyuew home**: chengyuew's LMFlow is at `~/chengyuew/workspace/LMFlow/` (note the extra `chengyuew/` subdir), same structure on cw-dfw.
- **draco login node overload**: Spawning too many rsync/tar processes can exhaust fork resources on a single login node. Spread across login-01/02/03, or limit concurrency.
- **Home dir datasets on draco**: Some datasets live under `/home/yunhaof/`, `/home/zhijianl/`, `/home/ligengz/` (not under vila-sft symlinks). These are accessible by chengyuew but need correct source paths.
- **tar|ssh has no resume**: If interrupted, must re-transfer entire directory. For very large single dirs (>50GB), consider rsync or split into subdirs.
- **tar logs are silent**: tar only outputs errors. Empty log = success. Check with `ps` to see if still running.
- **Use `lfs find` on Lustre**: `ls` is slow on Lustre (hits every OST). Use `lfs find <path>` instead — it queries the MDS directly and handles large directories much better.

## Notes
- **NEVER stage through local.** Always direct machine-to-machine.
- For 10GB+ transfers, warn user it will take a while.
- If rsync fails mid-way, re-run same command — `-P` enables resume.
- Multiple datasets: launch each transfer as a separate background job on dst.
- **NEVER copy local private key to remote machines.** Generate per-machine keys instead.
- **rsync vs tar|ssh benchmark (2026-02-27)**: Transferring pixmo (small images) draco→cw-dfw: rsync ~0.1-3 MB/s, tar|ssh ~28 MB/s. Cambrian (large dir): rsync ~few MB/s, tar|ssh ~54 MB/s.

## CPU Node 直连传输 (Bypass Login Node)

Login node 带宽有限且共享，大规模传输应在 CPU node 之间直连。

### 开 CPU Node

在源集群和目标集群各开一个 CPU node（通过 Slurm 等调度器，具体命令取决于集群配置）。

### 获取 CPU Node IP

在 login node 上用 `nslookup` 查 CPU node hostname 的 IP：
```bash
nslookup <cpu-node-hostname>
# 例如 draco CPU: 10.49.132.x, NRT CPU: 10.49.196.x, CW CPU: 10.65.35.x
```

### 连通性测试

CPU node 之间不一定双向可达。如果从 A 连不到 B，就尝试从 B 连到 A：
```bash
# 在 A 的 CPU node 上测试连 B
ssh user@<B_CPU_IP> echo ok
# 如果失败，则在 B 的 CPU node 上测试连 A
ssh user@<A_CPU_IP> echo ok
```
哪边能连通，就在那边发起 rsync（pull 或 push 均可）。

### 发起传输

在能连通对方的 CPU node 上用 `nohup` 后台运行，每个数据集独立 log：
```bash
# Pull 模式（在 dst CPU node 上执行）
nohup rsync -avzLP user@<src_CPU_IP>:/source/path/ /dest/path/ > ~/rsync_datasetA.log 2>&1 &

# Push 模式（在 src CPU node 上执行）
nohup rsync -avzLP /source/path/ user@<dst_CPU_IP>:/dest/path/ > ~/rsync_datasetA.log 2>&1 &
```

并行传输多个数据集时，每个用独立的 `nohup ... &` 和独立的 log 文件。

## 传输前生成文件列表 (用于校验)

传输前在源和目标各生成完整文件列表，传输后对比确认无遗漏。

### lfs find (Lustre 专用，远快于 find)

```bash
# 列出所有普通文件
lfs find /path/to/dataset --type f > ~/file_list_dataset.txt

# 列出所有非目录条目（同时包含文件和 symlink）
lfs find /path/to/dataset ! --type d > ~/file_list_dataset.txt
```

**注意：**
- `lfs find --type f --type l` 不能同时列文件和 symlink（后者覆盖前者），用 `! --type d` 代替。
- `lfs find` 不自动跟踪 directory symlink。如果数据通过 directory symlink 组织，需先 `lfs find --type l` 找到所有 symlink，对指向目录的 symlink 递归扫描其 target。
- 在 CPU node 上运行 `lfs find` 更快。

### 三集群对比流程

1. 分别在源/目标集群 CPU node 上 `lfs find` 生成文件列表
2. `scp` 列表文件到本地
3. Python 脚本对比（以源集群为 ground truth），输出各目标集群缺失文件清单

## 速度估算

rsync 日志的 `xfr#` 记录已传输文件数，`ir-chk` 或 `to-chk` 记录剩余待检查文件数。

### 提取进度

```bash
grep "xfr#" ~/rsync_dataset.log | tail -1
# 输出示例: (xfr#305480, ir-chk=221437/557554)
#                 ^^^^^^ 已传输文件数
```

### 计算速率

```
速率 = (当前 xfr - 上次 xfr) / 间隔分钟数    # 文件/分钟
剩余时间 = (总需传文件数 - 当前 xfr) / 速率
```

### rsync -L 的陷阱

使用 `-L` 时 rsync 会在扫描过程中不断发现 symlink 背后的新目录和文件，导致 `ir-chk` 总数持续增长。此时 `ir-chk=A/B` 中的 B 比预先统计的"总文件数"更准确。

### 完成标志

日志出现 `sent ... bytes  received ... bytes` 汇总行 → rsync 已结束。

## 定时监控

### 远程 grep log

```bash
# 从本地 SSH 到 CPU node 检查进度
ssh user@<CPU_IP> '
echo "=== dataset_A ==="; grep "xfr#" ~/rsync_A.log | tail -1
echo "=== dataset_B ==="; grep "xfr#" ~/rsync_B.log | tail -1
echo "=== 完成检查 ==="; grep "sent.*received" ~/rsync_A.log | tail -1
echo "=== 进程 ==="; ps aux | grep rsync | grep -v grep
date
'
```

### 监控要点

- `grep "xfr#" log | tail -1` → 最新传输计数
- `grep "sent.*received" log | tail -1` → 是否已结束
- `ps aux | grep rsync` → 进程是否存活
- 记录每次 xfr 值和时间戳，计算区间速率和预估剩余时间
- 输出为表格：数据集 / 需传 / 已传 / 进度 / 速率 / 预计剩余 / 状态
