# 个人网站项目

基于 Vue3 + Vite + TailwindCSS 构建的大王网站，具有二次元风格设计和响应式布局。

## 🚀 功能特性

- 🎨 二次元动漫风格设计
- 📱 响应式布局（支持PC和移动端）
- 🎯 三个主要页面：首页、APP聚合页、简历页
- 🌈 渐变背景和动画效果
- 🔗 外部平台链接（小红书、抖音、GitHub）

## 🛠️ 技术栈

- **Vue 3** - 渐进式JavaScript框架
- **Vite** - 下一代前端构建工具
- **Tailwind CSS** - 实用优先的CSS框架
- **Vue Router** - 官方路由管理器
- **GitHub Pages** - 静态网站部署

## 📦 项目结构

```
personal-website/
├── src/
│   ├── views/           # 页面组件
│   │   ├── Home.vue     # 首页
│   │   ├── AppPage.vue  # APP聚合页
│   │   └── Resume.vue   # 简历页
│   ├── router/          # 路由配置
│   │   └── index.js
│   ├── App.vue         # 根组件
│   ├── main.js         # 入口文件
│   └── style.css       # 全局样式
├── public/             # 静态资源
├── tailwind.config.js # Tailwind配置
├── vite.config.js      # Vite配置
└── package.json        # 项目依赖
```

## 🚀 快速开始

### 安装依赖

```bash
npm install
```

### 启动开发服务器

```bash
npm run dev
```

### 构建生产版本

```bash
npm run build
```

### 部署到GitHub Pages

```bash
npm run deploy
```

## 📱 页面说明

### 首页 (/)
- 欢迎页面，展示大王品牌
- 二次元风格设计，包含动画效果
- 快速导航到其他页面

### APP聚合页 (/app)
- 展示大王在各个平台的创作内容
- 包含小红书、抖音、GitHub的跳转链接
- 卡片式布局，支持悬停效果

### 简历页 (/resume)
- 大王简历展示
- 包含教育背景、工作经历、技能专长
- 支持简历下载功能

## 🎨 设计特色

- **配色方案**: 使用粉色、紫色渐变背景，营造二次元氛围
- **字体选择**: Inter字体家族，现代且易读
- **动画效果**: 包含悬停动画、渐变过渡、轻微缩放
- **响应式**: 使用Tailwind CSS的响应式工具类
- **玻璃拟态**: 半透明背景和模糊效果

## 🌐 部署说明

### GitHub Pages部署

1. 在GitHub上创建名为 `personal-website` 的仓库
2. 将本地代码推送到仓库
3. 运行部署命令：

```bash
npm run build
npm run deploy
```

### 自定义域名（可选）

1. 在仓库设置中启用GitHub Pages
2. 配置自定义域名
3. 更新vite.config.js中的base路径

## 📝 后续规划

- [ ] 后端API集成
- [ ] 用户认证系统
- [ ] 博客文章管理
- [ ] RAG智能搜索
- [ ] 数据库集成（MySQL）
- [ ] 独立服务器部署

## 🤝 贡献指南

欢迎提交Issue和Pull Request来改进这个项目！

## 📄 许可证

本项目采用MIT许可证。详见LICENSE文件。

---

💖 感谢使用这个大王网站模板！如有任何问题，请随时联系。
