---
name: VLM Implementation Map
overview: src/lmflow/models/ 下 VLM 相关实现的完整梳理，涵盖模型定义、视觉编码器、数据集适配、训练管线四个层面。
todos: []
isProject: false
---

# VLM Implementation in src/lmflow/

## 文件结构总览

```
src/lmflow/
├── models/
│   ├── qwen2_5_vl_mdm/          # 核心 VLM 模型 (Qwen2.5-VL + MDM)
│   │   ├── __init__.py
│   │   ├── configuration.py      # 配置类
│   │   └── modeling.py           # 完整模型实现 (~2400 行)
│   ├── vision_encoder/
│   │   ├── __init__.py
│   │   └── clip_encoder.py       # CLIP 视觉编码器
│   ├── vision2seq_model.py       # 通用 VLM (BLIP2/LLaVA 风格)
│   ├── hf_model_mixin.py         # VLM 检测 & 加载逻辑
│   ├── hf_encoder_decoder_model.py # 视觉编码器-解码器集成
│   ├── auto_model.py             # 模型工厂路由
│   └── ...
├── datasets/
│   ├── webdataset_multi_modal_dataset.py  # WebDataset 多模态数据集
│   └── vila_dataset_adapter.py            # VILA 数据集适配器
├── utils/
│   └── multimodal.py             # LLaVA 权重加载 & 配置更新
└── pipeline/
    └── finetuner.py              # 多模态后端检测 & 训练分支
```

---

## 1. 核心 VLM 模型: Qwen2.5-VL MDM

**路径:** [src/lmflow/models/qwen2_5_vl_mdm/](src/lmflow/models/qwen2_5_vl_mdm/)

### 配置 ([configuration.py](src/lmflow/models/qwen2_5_vl_mdm/configuration.py))

- `Fast_dLLM_Qwen2_5_VLVisionConfig` (line 7) — Vision encoder 配置 (patch size, embed dim, depth, heads, etc.)
- `Fast_dLLM_Qwen2_5_VLTextConfig` (line 47) — Text decoder 配置
- `Fast_dLLM_Qwen2_5_VLConfig` (line 153) — 顶层配置，组合 Vision + Text

### 模型 ([modeling.py](src/lmflow/models/qwen2_5_vl_mdm/modeling.py))

**主要类层级:**

```
PreTrainedModel
└── Fast_dLLM_Qwen2_5_VLPreTrainedModel
    ├── Fast_dLLM_Qwen2_5_VisionTransformerPretrainedModel  (line 453)
    │   ├── patch_embed: Fast_dLLM_Qwen2_5_VisionPatchEmbed (line 197)
    │   ├── blocks: Fast_dLLM_Qwen2_5_VLVisionBlock[] (line 395)
    │   └── merger: Fast_dLLM_Qwen2_5_VLPatchMerger (line 237)
    ├── Fast_dLLM_Qwen2_5_VLTextModel (line 946)
    │   ├── embed_tokens, layers[], rotary_emb
    ├── Fast_dLLM_Qwen2_5_VLModel (line 1107)
    │   ├── visual: VisionTransformer
    │   └── language_model: TextModel
    └── Fast_dLLM_Qwen2_5_VLForConditionalGeneration (line 1584)  ★ 顶层入口
        ├── model: Fast_dLLM_Qwen2_5_VLModel
        ├── lm_head: nn.Linear
        └── vision_to_text_proj: Optional (视觉 → 文本投影)
```

**关键方法 (ForConditionalGeneration):**

- `forward()` — 处理 block diffusion 训练, 视觉嵌入, 多模态输入
- `get_image_features()` / `get_video_features()` — 提取图像/视频特征
- `gen_mask()` — 生成 block diffusion 注意力 mask
- `gen_block_causal_mask()` — 生成 block causal mask
- `compute_response_block_idx()` — 多轮对话的 block 索引
- `compute_entropy_loss()` — 熵损失

**核心特性:**

- 3D RoPE (temporal, height, width) 用于视觉 token
- Block Diffusion (MDM) 训练: 序列分 block, 按 block 噪声/遮蔽
- Windowed Attention: 视觉 Transformer 使用窗口注意力
- 多轮对话支持: 每个 response 段独立计算 block 索引

---

## 2. 通用 VLM: Vision2Seq

**路径:** [src/lmflow/models/vision2seq_model.py](src/lmflow/models/vision2seq_model.py)

- `CustomAutoVision2SeqModel` (line 36) — 继承 `Blip2ForConditionalGeneration` + `BaseModel`
- 支持 BLIP2 风格 (vision encoder + Q-Former + LLM) 和 LLaVA 风格
- 组件: `vision_model` / `qformer` / `language_model` / `language_projection`

---

## 3. 视觉编码器

**路径:** [src/lmflow/models/vision_encoder/clip_encoder.py](src/lmflow/models/vision_encoder/clip_encoder.py)

- `CLIPVisionTower` (line 21) — CLIP 视觉编码器封装
- `build_vision_tower()` (line 13) — 工厂函数, 从 config 创建视觉编码器
- 方法: `encode_images()`, `feature_select()`, `prepare_inputs_labels_for_multimodal()`

---

## 4. 模型加载 & 路由

**[hf_model_mixin.py](src/lmflow/models/hf_model_mixin.py):**

- `__prepare_model_for_training()` (line 333) — 检测模型名含 `qwen` + `vl` + (`mdm` 或 `bd`) 时, 直接加载 `Fast_dLLM_Qwen2_5_VLForConditionalGeneration`
- 处理 MDM token (`|<MASK>|`) 添加到 tokenizer (line 156-159)

**[auto_model.py](src/lmflow/models/auto_model.py):**

- `arch_type == "vision_encoder_decoder"` 路由到 `HFEncoderDecoderModel`

**[hf_encoder_decoder_model.py](src/lmflow/models/hf_encoder_decoder_model.py):**

- `HFEncoderDecoderModel` (line 63) — 当 `arch_type == "vision_encoder_decoder"` 时使用 `CustomAutoVision2SeqModel`

---

## 5. 数据集 & 管线

**[webdataset_multi_modal_dataset.py](src/lmflow/datasets/webdataset_multi_modal_dataset.py):**

- `CustomWebDatasetMultiModalDataset` — 读取 WebDataset 格式 (.wdsmeta.json), 输出 LMFlow messages 格式

**[vila_dataset_adapter.py](src/lmflow/datasets/vila_dataset_adapter.py):**

- `VILADatasetAdapter` — 将 VILA 数据集转换为 LMFlow messages 格式

**[multimodal.py](src/lmflow/utils/multimodal.py):**

- `load_llava_pretrain_model()` — 加载 LLaVA 预训练权重
- `adapt_llava_model_to_lmflow_type()` — 键名映射

**[finetuner.py](src/lmflow/pipeline/finetuner.py) (line 484-492):**

- 检测 `custom_multi_modal` / `webdataset_multi_modal` 后端
- 自动加载 `AutoProcessor` (从 Qwen2.5-VL-3B-Instruct)
- 跳过标准 tokenization, 交给自定义 data collator

---

## 6. 数据流总览

```mermaid
flowchart TD
    A["Image/Video + Text"] --> B["Dataset Layer"]
    B --> B1["WebDataset Multi-Modal"]
    B --> B2["VILA Dataset Adapter"]
    B1 --> C["LMFlow Messages Format"]
    B2 --> C
    C --> D["Finetuner (multimodal branch)"]
    D --> E["Data Collator (tokenization)"]
    E --> F["Model Forward"]
    F --> F1["Vision Encoder (3D Conv + ViT)"]
    F --> F2["Vision-to-Text Projection"]
    F --> F3["Text Decoder (block diffusion)"]
    F1 --> F2 --> F3
    F3 --> G["Loss (CE + Entropy)"]
```



