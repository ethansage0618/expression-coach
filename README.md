# 语言表达组织训练技能 (Expression Coach Skill)

一个用于生成高度定制化的即兴语言表达训练场景的 AI 技能。旨在帮助用户系统性地提升在学术、工作及生活中的口语沟通能力。

## 功能特点

- **个性化场景**: 所有训练场景都基于用户画像生成，确保高度相关性和实用性。
- **全覆盖场景池**: 涵盖学术交锋、跨界沟通、教学管理、科普转化、亲友社交、公共服务、人际冲突、自我沟通等八大类场景。
- **多元语言风格**: 提供专业严谨、亲和通俗、坚定有边界等多种风格指南。
- **结构化训练**: 提供 PREP、STAR、SCQA、金字塔原理等经典表达框架。
- **系统化复盘**: 遵循严格的复盘协议，提供建设性反馈和示范。

## 安装

```bash
git clone https://github.com/YOUR_USERNAME/expression-coach.git
cp -r expression-coach /home/ubuntu/skills/
```

## 目录结构

```
expression-coach/
├── SKILL.md                              # 主技能文件
├── README.md                             # 仓库说明
└── references/
    ├── user-profile.md                   # 用户画像
    ├── structure-frameworks.md           # 结构化表达框架
    ├── feedback-protocol.md              # 复盘反馈协议
    ├── output-template.md                # 输出格式模板
    ├── scene-pool/                       # 场景库
    │   ├── work.md                       # 工作场景 (A-D)
    │   └── life.md                       # 生活场景 (E-H)
    └── style-guides/                     # 语言风格指南
        ├── professional-rigorous.md      # 专业严谨
        ├── accessible-engaging.md        # 亲和通俗
        └── firm-with-boundaries.md       # 坚定有边界
```

## 使用方法

1. 向 AI 代理请求生成一个训练场景
2. AI 会随机选择一个场景类型，并根据用户画像构建详细情境
3. 完成表达训练后，将你的回答发送给 AI
4. AI 会根据复盘协议提供详细的反馈和改进建议

## 许可证

MIT License
