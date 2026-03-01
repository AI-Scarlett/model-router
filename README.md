# Model Router - 智能模型路由调度器

🤖 根据用户问题类型自动选择最优大模型，支持 8 大场景的智能分配

## 功能特点

- **8 大场景覆盖**: 对话聊天、代码开发、图像生成、文本协作、营销文案、数据分析、知识问答、角色扮演
- **主备模型配置**: 每个场景 1 个主模型 + 2 个备用模型，确保服务稳定性
- **智能匹配**: 基于关键词自动识别任务类型
- **成本优化**: 简单任务优先使用经济型模型

## 安装使用

### 方式 1: 直接集成到 OpenClaw

```bash
# 将 skill 复制到 OpenClaw skills 目录
cp -r model-router /path/to/openclaw/skills/

# 重启 OpenClaw
openclaw gateway restart
```

### 方式 2: 作为独立模块使用

```python
from model_selector import analyze_query

# 分析用户输入
result = analyze_query("帮我写个 Python 脚本")
print(f"推荐模型：{result['primary']}")
print(f"备用模型：{result['fallbacks']}")
```

## 8 大场景模型配置

| 场景 | 主模型 | 备用 1 | 备用 2 |
|------|--------|--------|--------|
| 💬 对话聊天 | qwen3.5-plus | glm-5 | qwen-plus |
| 💻 代码开发 | qwen-coder | qwen3.5-plus | qwen-plus |
| 🎨 图像生成 | wanx-v1 | qwen-image-edit | flux-schnell |
| 📝 文本协作 | qwen-plus | qwen3.5-plus | glm-5 |
| 📢 营销文案 | qwen-plus | qwen3.5-plus | glm-5 |
| 📊 数据分析 | qwen-max | qwen3.5-plus | qwen-plus |
| 🔍 知识问答 | qwen3.5-plus | glm-5 | qwen-plus |
| 🎭 角色扮演 | qwen3.5-plus | qwen-plus | glm-5 |

## 文件结构

```
model-router/
├── SKILL.md                 # OpenClaw skill 定义
├── README.md                # 使用说明
├── .gitignore               # Git 忽略配置
├── scripts/
│   ├── __init__.py
│   └── model_selector.py    # 核心选择器
└── references/
    ├── models.md            # 模型特性参考
    └── scenarios.md         # 场景详细指南
```

## 示例

```python
from scripts.model_selector import analyze_query

# 示例 1: 代码开发
result = analyze_query("帮我写个 Python 脚本")
# → 推荐：qwen-coder

# 示例 2: 图像生成
result = analyze_query("来张自拍")
# → 推荐：wanx-v1 (需要调用图像 API)

# 示例 3: 对话聊天
result = analyze_query("陪我聊聊")
# → 推荐：qwen3.5-plus
```

## 扩展配置

### 添加新场景

在 `scripts/model_selector.py` 的 `MODELS` 字典中添加：

```python
"new_scene": {
    "primary": "model-name",
    "fallbacks": ["fallback-1", "fallback-2"],
    "description": "场景描述",
    "triggers": ["关键词 1", "关键词 2"],
    "priority": 9
}
```

### 自定义触发词

修改 `MODELS` 中对应场景的 `triggers` 列表即可。

## 注意事项

1. **图像生成**: wanx-v1 需要调用阿里云图像 API，不是对话模型
2. **模型可用性**: 确保配置的模型在您的阿里云账号中已开通
3. **成本考虑**: qwen-max 等高端模型成本较高，建议按需使用

## 许可证

MIT License

## 作者

丝佳丽 Scarlett - AI Love World 项目

---

**Happy Coding!** 🚀
