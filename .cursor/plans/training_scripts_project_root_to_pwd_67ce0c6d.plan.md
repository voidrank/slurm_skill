---
name: Training scripts PROJECT_ROOT to PWD
overview: 将所有训练脚本（以及可选地包含评测脚本）中的 PROJECT_ROOT 从硬编码绝对路径或脚本相对路径改为使用 `$PWD`，要求从项目根目录执行脚本。
todos: []
isProject: false
---

# 将所有训练脚本的 PROJECT_ROOT 改为 $PWD

## 现状

- **训练脚本**（`chengyue_script/dvlm/training/` 下）：多数使用硬编码路径  
  `PROJECT_ROOT="/lustre/fs11/portfolios/nvr/projects/nvr_elm_llm/users/chengyuew/workspace/shiyi/LMFlow"`，随后 `cd "${PROJECT_ROOT}"`。
- **评测相关脚本**：部分使用同上硬编码，部分使用脚本相对路径  
  `PROJECT_ROOT="$(cd "${SCRIPT_DIR}/../../.." && pwd)"` 或类似。

改为 `PROJECT_ROOT="${PWD}"` 后，脚本**必须从 LMFlow 项目根目录**执行（例如 `cd /path/to/LMFlow && bash script.sh` 或在该目录下 `sbatch script.sh`），此时 `$PWD` 即为项目根，后续所有 `${PROJECT_ROOT}` 的引用（PYTHONPATH、OUTPUT_DIR、MODEL_PATH 默认值、srun 内 `cd` 等）都会正确。

## 修改范围

### 1. 仅训练脚本（按你说的“训练脚本”）

只改 **`chengyue_script/dvlm/training/`** 下所有设置 `PROJECT_ROOT` 的 `.sh` 文件。

**统一替换规则：**

- 将  
  `PROJECT_ROOT="/lustre/fs11/portfolios/nvr/projects/nvr_elm_llm/users/chengyuew/workspace/shiyi/LMFlow"`  
  改为  
  `PROJECT_ROOT="${PWD}"`
- 若该行前有注释（如 `# Resolve project root and change to it immediately`），可改为  
  `# Project root = current working directory (run from repo root)`  
  以明确使用方式。

**涉及文件（约 56 个训练脚本）：**

- [chengyue_script/dvlm/training/single_node/](chengyue_script/dvlm/training/single_node/)：  
  train_j63_mdm_interactive.sh, train_sharegpt4v_sft_vila_vlm_autoresume_use_block_causal.sh, train_mmfinereason_mdm_interactive.sh, train_sharegpt4v_text_vlm_autoresume_use_block_causal.sh, train_sharegpt4v_vlm_ar_baseline.sh, train_sharegpt4v_vlm_ar_baseline_bsz256_lr_1e-6.sh, train_vila_webds_interactive.sh, train_sharegpt4v_vlm.sh, train_sharegpt4v_vlm_autoresume_halfsize.sh, train_sharegpt4v_vlm_autoresume.sh, train_sharegpt4v_vlm_autoresume_flexible_bd_size.sh, train_sharegpt4v_vlm_autoresume_use_block_causal.sh, train_vila_webds.sh, train_vila_webds_ar.sh, train_sharegpt4v_vlm_interactive.sh, train_j63_ar.sh, train_j63_mdm.sh 等
- [chengyue_script/dvlm/training/multinode/](chengyue_script/dvlm/training/multinode/)：  
  mdm/train_j63_mdm_*.sh, mdm/j63/*.sh, mdm/sharegpt4v/*.sh, mdm/sharegpt4v/sweep_flexible_constant_and_block_causal/*.sh, mdm/llm/*.sh, ar/*.sh 等

每个文件仅改 **一行**（PROJECT_ROOT 赋值），其余对 `${PROJECT_ROOT}` 的引用保持不变。

### 2. 可选：一并改评测脚本（也使用 PROJECT_ROOT 的脚本）

若你希望“所有带 project root 的脚本”都统一为 `$PWD`，可同时改以下 6 个文件：

| 文件 | 当前写法 |
|------|----------|
| [chengyue_script/dvlm/evaluation/submit_batch_eval.sh](chengyue_script/dvlm/evaluation/submit_batch_eval.sh) | `PROJECT_ROOT="$(cd "${SCRIPT_DIR_REAL}/../../.." && pwd)"` |
| [chengyue_script/dvlm/evaluation/vlmeval/run_all_benchmarks.sh](chengyue_script/dvlm/evaluation/vlmeval/run_all_benchmarks.sh) | `PROJECT_ROOT="$(cd "${SCRIPT_DIR}/../../../.." && pwd)"` |
| [chengyue_script/dvlm/evaluation/vlmeval/eval_qwen_baseline.sh](chengyue_script/dvlm/evaluation/vlmeval/eval_qwen_baseline.sh) | 硬编码 lustre 路径 |
| [chengyue_script/dvlm/evaluation/eval_qwen25vl_7b_baseline.sh](chengyue_script/dvlm/evaluation/eval_qwen25vl_7b_baseline.sh) | 硬编码 lustre 路径 |
| [chengyue_script/dvlm/evaluation/eval_mdm_bd4_best.sh](chengyue_script/dvlm/evaluation/eval_mdm_bd4_best.sh) | 硬编码 lustre 路径 |
| [chengyue_script/dvlm/evaluation/lmms_eval/eval_fast_dllm.sh](chengyue_script/dvlm/evaluation/lmms_eval/eval_fast_dllm.sh) | `PROJECT_ROOT="$(cd "${SCRIPT_DIR}/../../../.." && pwd)"` |

统一改为：`PROJECT_ROOT="${PWD}"`，并在需要时保留或增加 `cd "${PROJECT_ROOT}"`。

### 3. 不修改的内容

- **Python**：  
  [chengyue_script/dvlm/evaluation/error_case_compare.py](chengyue_script/dvlm/evaluation/error_case_compare.py) 中的 `PROJECT_ROOT = Path(__file__).resolve().parents[3]` 为基于文件路径的解析，与“从何处运行”无关，可不改；若希望与 shell 一致也可改为基于环境变量或 `os.getcwd()`，但需单独约定。
- **其他绝对路径**：  
  仅改 PROJECT_ROOT 的赋值；脚本中其它 lustre 路径（如 `dataset_path=`、部分 `MODEL_PATH` 默认值）本次不改，它们中很多已通过 `${PROJECT_ROOT}/...` 间接依赖 PROJECT_ROOT，改 PROJECT_ROOT 后会自动指向当前项目根。

## 实施方式

- 用 **grep + sed** 或逐文件 **search_replace**：
  - 在 `chengyue_script/dvlm/training/**/*.sh` 中，将  
    `PROJECT_ROOT="/lustre/fs11/portfolios/nvr/projects/nvr_elm_llm/users/chengyuew/workspace/shiyi/LMFlow"`  
    替换为  
    `PROJECT_ROOT="${PWD}"`。
- 若包含评测脚本：对上述 6 个文件分别把当前 PROJECT_ROOT 赋值改为 `PROJECT_ROOT="${PWD}"`（脚本相对路径或硬编码 lustre 均改为该行）。
- 注释可统一为：  
  `# Project root = current working directory (run from repo root)`  
  或保持原注释仅改赋值行。

## 使用约定

- **直接运行**：在项目根执行，例如  
  `cd /path/to/LMFlow && bash chengyue_script/dvlm/training/.../train_xxx.sh`
- **sbatch**：在项目根提交，例如  
  `cd /path/to/LMFlow && sbatch chengyue_script/dvlm/training/.../train_xxx.sh`  
  这样作业启动时 `$PWD` 即为项目根（SLURM 默认使用提交时的工作目录）。

## 小结

- **必做**：所有 `chengyue_script/dvlm/training/**/*.sh` 中 PROJECT_ROOT 改为 `PROJECT_ROOT="${PWD}"`（约 56 个文件，每文件改 1 行）。
- **可选**：6 个评测相关脚本同样改为 `PROJECT_ROOT="${PWD}"`。
- **不改**：error_case_compare.py 及其它非 PROJECT_ROOT 的绝对路径（除非你希望一并统一）。

若你确认“只改训练脚本”或“训练 + 评测都改”，我可以按选定范围给出逐文件替换片段或 sed 命令示例。