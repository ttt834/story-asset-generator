# Story Asset Generator - 故事资产生成器

一个基于AI的网站，能够根据剧情内容自动生成高质量的人物资产和场景资产提示词（Prompt）。

## 功能特点

### 人物资产生成
- **自动分析剧情**：理解角色性格、背景、职业等信息
- **生成真实面孔提示词**：非大众化、独特的面部特征描述
- **生成16:9构图提示词**：
  - 左侧：大头脸、正常表情、正面、面对镜头
  - 右侧：人物三视图（正面、侧面、背面）
- **详细的服装和气质描述**

### 场景资产生成
- **真实场景提示词**：基于故事背景生成逼真的环境描述
- **避免人物干扰**：场景提示词中不包含人物信息
- **多样化场景类型**：室内、室外、特殊环境等
- **时间和光线设定**：营造正确的氛围

## 技术栈

### 前端
- **框架**：React 18 + TypeScript
- **样式**：Tailwind CSS
- **UI组件**：Shadcn/ui
- **状态管理**：Zustand
- **HTTP客户端**：Axios

### 后端
- **框架**：Node.js + Express
- **数据库**：MongoDB
- **AI API**：OpenAI GPT-4 / Claude API
- **验证**：JWT
- **日志**：Winston

## 项目结构

```
story-asset-generator/
├── frontend/                 # React前端应用
│   ├── src/
│   │   ├── components/      # React组件
│   │   ├── pages/           # 页面
│   │   ├── services/        # API服务
│   │   ├── stores/          # Zustand状态管理
│   │   └── App.tsx
│   ├── package.json
│   └── tsconfig.json
├── backend/                  # Node.js后端
│   ├── src/
│   │   ├── routes/          # API路由
│   │   ├── controllers/      # 业务逻辑
│   │   ├── services/        # 服务层
│   │   ├── models/          # 数据模型
│   │   ├── utils/           # 工具函数
│   │   ├── middleware/       # 中间件
│   │   └── server.ts
│   ├── package.json
│   └── tsconfig.json
├── .env.example             # 环境变量示例
└── docker-compose.yml       # Docker配置
```

## 快速开始

### 前置条件
- Node.js >= 18
- MongoDB
- OpenAI API Key 或 Claude API Key

### 安装和运行

1. **克隆仓库**
```bash
git clone https://github.com/ttt834/story-asset-generator.git
cd story-asset-generator
```

2. **配置环境变量**
```bash
cp .env.example .env
# 填写必要的API密钥和配置
```

3. **安装后端依赖**
```bash
cd backend
npm install
```

4. **启动后端**
```bash
npm run dev
```

5. **安装前端依赖**
```bash
cd ../frontend
npm install
```

6. **启动前端**
```bash
npm start
```

访问 `http://localhost:3000` 即可使用应用。

## API文档

### 生成人物资产提示词

**POST** `/api/assets/character`

**请求体**:
```json
{
  "storyContent": "故事内容描述...",
  "characterName": "角色名称",
  "characterRole": "角色职位/身份",
  "style": "艺术风格（realistic, anime, etc.）"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "characterPrompt": "详细的人物提示词...",
    "portraitPrompt": "16:9构图提示词...",
    "tripleViewPrompt": "三视图提示词..."
  }
}
```

### 生成场景资产提示词

**POST** `/api/assets/scene`

**请求体**:
```json
{
  "storyContent": "故事内容描述...",
  "sceneDescription": "场景描述",
  "timeOfDay": "时间",
  "mood": "氛围"
}
```

**响应**:
```json
{
  "success": true,
  "data": {
    "scenePrompt": "详细的场景提示词...",
    "lightingPrompt": "光线和氛围提示词...",
    "environmentPrompt": "环境细节提示词..."
  }
}
```

## 使用示例

### 人物资产生成
1. 输入故事内容和角色信息
2. 系统自动分析并生成：
   - 人物特征描述
   - 16:9头像构图提示词
   - 三视图提示词
3. 可直接复制提示词用于AI绘画工具（Midjourney、Stable Diffusion等）

### 场景资产生成
1. 输入故事背景和场景描述
2. 系统自动生成：
   - 场景环境提示词
   - 光线和气氛提示词
   - 细节装饰提示词
3. 可用于生成游戏场景、电影背景等

## 贡献

欢迎提交Issue和Pull Request！

## 许可证

MIT License

## 联系方式

如有问题或建议，请在Issues中提出。
