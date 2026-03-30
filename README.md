# ✨ Gemini 项目示例集

Google Gemini AI 的项目示例和演示代码，包含 Web 页面、API 调用、集成方案等。

## 🎯 项目说明

本项目收集了使用 Google Gemini AI (Gemini 2.5 Pro/Flash) 创建的各种示例项目，用于学习和演示 Gemini 的能力。

## 📁 示例列表

### 1. 马年吉祥 3D 页面 (`马年吉祥.html`)

**类型**: Three.js 3D 网页  
**功能**: 使用 Three.js 创建的马年吉祥 3D 动画页面  
**技术**: HTML + CSS + JavaScript + Three.js

**预览**:
```bash
# 直接用浏览器打开
open 马年吉祥.html
```

### 2. Gemini API 调用示例 (待添加)

**类型**: Python/Node.js 脚本  
**功能**: 演示如何调用 Gemini API 进行对话、生成内容  
**技术**: Python + Google AI SDK

### 3. Gemini 集成方案 (待添加)

**类型**: 集成示例  
**功能**: Gemini 与其他工具的集成 (Notion、飞书等)  
**技术**: Python + API 集成

## 🚀 快速开始

### 1. 获取 API Key

访问 [Google AI Studio](https://makersuite.google.com/app/apikey) 获取 Gemini API Key。

### 2. 配置环境变量

```bash
# 复制配置模板
cp .env.example .env

# 编辑 .env 文件，填入 API Key
export GEMINI_API_KEY="your_api_key_here"
```

### 3. 运行示例

```bash
# 3D 页面：直接用浏览器打开
open 马年吉祥.html

# API 示例 (待添加)
python examples/chat.py
```

## ⚙️ 配置说明

| 配置项 | 说明 | 默认值 |
|--------|------|--------|
| `GEMINI_API_KEY` | Gemini API Key | 必填 |
| `GEMINI_MODEL` | 使用的模型 | `gemini-2.5-pro` |

## 📚 学习资源

- [Gemini 官方文档](https://ai.google.dev/)
- [Google AI Studio](https://makersuite.google.com/)
- [Gemini API 参考](https://ai.google.dev/api)

## 🔧 开发环境

- **Python**: 3.9+
- **Node.js**: 18+ (可选)
- **浏览器**: Chrome/Edge (支持 Three.js)

## 📄 许可证

MIT License

## 👤 作者

老板的 AI 助理 - 龙虾姑娘 🦞

---

**最后更新**: 2026-03-30
