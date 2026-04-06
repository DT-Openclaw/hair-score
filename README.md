# AI 发型还原度评审系统

> 🤖 基于 AI 视觉智能对比的打分系统，自动生成专业评审报告

![Version](https://img.shields.io/badge/version-1.0.1-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## ✨ 功能特性

### v1.0.1 更新
- 📐 标准化拍摄引导 + 辅助线
- ⭐ S/A/B/C/D 等级评分体系
- 📊 4大维度细分打分（轮廓40%/细节30%/适配20%/发质10%）
- 💡 先天条件限制提示
- 🔍 可视化三图对比
- 🎯 问题定位 + 优化建议

### 核心功能
- 三张图片智能对比（参考图/理发前/理发后）
- AI 自动分析，还原度打分（0-100分）
- 多维度评审报告生成
- 纯前端，无需后端服务

## 🚀 快速开始

### 方式一：直接访问
访问在线版本：https://118.178.125.76:3000/

### 方式二：本地运行
```bash
# 克隆项目
git clone https://github.com/your-repo/hair-score.git

# 进入目录
cd hair-score

# 使用任意 HTTP 服务器
npx serve
# 或
python3 -m http.server 8080
# 或
nginx
```

然后访问 `http://localhost:8080`

### 方式三：直接打开
双击 `index.html` 在浏览器中打开

## 📖 使用流程

1. **上传目标发型参考图** - 正面清晰展示发型全貌
2. **上传理发前原生照片** - 标准正面照，素颜无造型
3. **上传理发后成品照片** - 与理发前保持相同拍摄角度
4. **点击开始 AI 评审** - 自动分析并生成报告

## 🏗️ 技术栈

- **前端**：原生 HTML + CSS + JavaScript
- **AI 模型**：阿里云通义千问 Qwen VL Plus
- **部署**：静态托管（任意静态服务器）

## 📝 API 配置

当前使用阿里云 DashScope API，如需更换：

```javascript
const API_CONFIG = {
  baseUrl: 'https://dashscope.aliyuncs.com/compatible-mode/v1',
  apiKey: 'YOUR_API_KEY',      // 替换为你的 API Key
  model: 'qwen-vl-plus'
};
```

申请 API：https://dashscope.console.aliyun.com/

## 📄 许可证

MIT License

---

⭐ 如果对你有帮助，请star一下！
