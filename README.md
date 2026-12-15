# Cross-border E-commerce Localization & Support — Model 10 跨境电商多语种本地化与客服

商品标题/详情多语本地化、买家客服回复草稿、评论聚合改进建议。铁律：规格数字原样保留，
只用给定参数，绝不编造规格、功效、销量、认证或物流承诺；客服回复使用买家所用语言。

> **基座说明（重要）**：设计基座为 **Qwen3.5-27B**；2026-12-12 试跑实际使用的是
> OVHcloud 匿名通道的 **Qwen3.8-27B 近似基座**。本仓是提示词 + 工具原型，
> **不是训练好的模型权重**，不冒充设计基座已跑通；精确基座仍待自跑权重复核。

## 实测

2026-12-12 试跑 5/5 成功，机械检查 4/4 通过（第 5 题无机械检查项），人工判定 5/5 小改可用，
达设计稿「回复小改可用 ≥80%」口径（小样本）。延迟 3.2–5.3 秒/题。
已知瑕疵：德文标题 "Große Kapazität" 略生硬，已在系统提示词中加容量词表约束
（德语容量用 "großes Fassungsvermögen"）；客服补发默认整件、配件为备选。
成本注意：试跑时 reasoning tokens 占 completion 大头，正式部署应关/限深度思考，
否则 token 成本约为纯输出的 3–5 倍。
明细见 [docs/grading.md](docs/grading.md) 与 [docs/results10.json](docs/results10.json)（合成题目）。

## 用法

```bash
MODEL_API_BASE=https://<openai-compatible-endpoint>/v1 MODEL_NAME=<model> MODEL_API_KEY=<key> \
  python3 run.py "你的输入"
```

Key 只走环境变量，不进仓库。系统提示词见 [system_prompt.txt](system_prompt.txt)，可直接用于任何大模型对话。

## 目标客户 / 交付形态 / 变现路径

- 目标客户：跨境电商卖家（亚马逊/独立站等）、跨境客服与运营团队
- 交付形态：提示词包 + 单文件工具 → API 服务 / 私有部署
- 变现路径：按量 API、本地化+客服代运营包、私有部署（模型通道成本自理）

## 作者与版权 / Authors & Copyright

**戴元泉 (Dai Yuanquan) / 如尘团队 (Ruchen Team)** — 设计、试跑、实测与维护。

Copyright (c) 2026 戴元泉 / 如尘团队。本项目按 [MIT License](LICENSE) 授权；
再分发须保留版权与许可声明并署名原作者。基座模型权重归其权利人，本仓不含权重，见 [NOTICE](NOTICE)。
