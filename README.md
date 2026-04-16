<div align="center">

# Nebula Admin

一个基于 Vue 3 + TypeScript + Element Plus 构建的现代化后台管理系统模板

[![Vue](https://img.shields.io/badge/Vue-3.5.21-brightgreen.svg)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.6.3-blue.svg)](https://www.typescriptlang.org/)
[![Element Plus](https://img.shields.io/badge/Element%20Plus-2.11.2-409EFF.svg)](https://element-plus.org/)
[![Vite](https://img.shields.io/badge/Vite-7.1.5-646CFF.svg)](https://vitejs.dev/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

</div>

## ✨ 特性

- 🚀 **最新技术栈** - 基于 Vue 3、TypeScript、Vite 7、Pinia、Element Plus 等最新技术
- 💎 **TypeScript** - 完整的类型定义，提供更好的开发体验
- 🎨 **主题定制** - 支持亮色/暗色主题切换，可自定义主题配置
- 📦 **组件自动导入** - 使用 unplugin-auto-import 和 unplugin-vue-components 实现按需自动导入
- 🌐 **国际化** - 内置 i18n 国际化方案，支持多语言切换
- 🔐 **权限管理** - 完善的权限管理系统，支持动态路由
- 📱 **响应式设计** - 支持多种设备和屏幕尺寸
- 🎯 **代码规范** - 集成 ESLint、Prettier、Stylelint、Commitlint 等代码规范工具
- 🔧 **开发工具** - 集成 Vue DevTools、代码定位等开发辅助工具
- 📊 **数据可视化** - 集成 ECharts 图表库
- 🎭 **丰富组件** - 内置大量业务组件和基础组件
- 🔨 **工程化** - 使用 Husky + Lint-staged 实现 Git Hooks

## 📦 技术栈

### 核心框架
- [Vue 3](https://vuejs.org/) - 渐进式 JavaScript 框架
- [TypeScript](https://www.typescriptlang.org/) - JavaScript 的超集
- [Vite](https://vitejs.dev/) - 下一代前端构建工具
- [Pinia](https://pinia.vuejs.org/) - Vue 3 状态管理库
- [Vue Router](https://router.vuejs.org/) - Vue.js 官方路由

### UI 框架
- [Element Plus](https://element-plus.org/) - 基于 Vue 3 的组件库
- [Tailwind CSS](https://tailwindcss.com/) - 实用优先的 CSS 框架
- [@iconify/vue](https://iconify.design/) - 图标解决方案

### 工具库
- [VueUse](https://vueuse.org/) - Vue 组合式 API 工具集
- [Axios](https://axios-http.com/) - HTTP 客户端
- [ECharts](https://echarts.apache.org/) - 数据可视化图表库
- [wangEditor](https://www.wangeditor.com/) - 富文本编辑器
- [XLSX](https://sheetjs.com/) - Excel 文件处理
- [xgplayer](https://v3.h5player.bytedance.com/) - 视频播放器

### 开发工具
- [ESLint](https://eslint.org/) - 代码检查工具
- [Prettier](https://prettier.io/) - 代码格式化工具
- [Stylelint](https://stylelint.io/) - CSS 代码检查工具
- [Husky](https://typicode.github.io/husky/) - Git Hooks 工具
- [Commitizen](https://commitizen.github.io/cz-cli/) - 规范化提交工具

## 📁 项目结构

```
nebula-admin/
├── .husky/                 # Git Hooks 配置
├── public/                 # 静态资源
├── scripts/                # 脚本文件
├── src/
│   ├── api/               # API 接口
│   ├── assets/            # 静态资源（图片、样式等）
│   ├── components/        # 公共组件
│   │   ├── business/     # 业务组件
│   │   └── core/         # 核心组件
│   ├── config/            # 配置文件
│   ├── directives/        # 自定义指令
│   ├── enums/             # 枚举定义
│   ├── hooks/             # 组合式 API
│   ├── locales/           # 国际化语言包
│   ├── mock/              # Mock 数据
│   ├── plugins/           # 插件配置
│   ├── router/            # 路由配置
│   │   ├── guards/       # 路由守卫
│   │   ├── modules/      # 路由模块
│   │   └── routes/       # 路由定义
│   ├── store/             # 状态管理
│   ├── types/             # TypeScript 类型定义
│   ├── utils/             # 工具函数
│   ├── views/             # 页面视图
│   ├── App.vue            # 根组件
│   └── main.ts            # 入口文件
├── .env                    # 环境变量
├── .env.development        # 开发环境变量
├── .env.production         # 生产环境变量
├── index.html              # HTML 模板
├── package.json            # 项目依赖
├── tsconfig.json           # TypeScript 配置
└── vite.config.ts          # Vite 配置
```

## 🚀 快速开始

### 环境要求

- Node.js >= 20.19.0
- pnpm >= 8.8.0

### 安装依赖

```bash
# 使用 pnpm（推荐）
pnpm install

# 或使用 npm
npm install

# 或使用 yarn
yarn install
```

### 开发

```bash
# 启动开发服务器
pnpm dev

# 启动开发服务器并自动打开浏览器
pnpm dev --open
```

访问 http://localhost:5173（端口号以实际配置为准）

### 构建

```bash
# 构建生产环境
pnpm build

# 预览构建产物
pnpm serve
```

### 代码规范

```bash
# 运行 ESLint 检查
pnpm lint

# 自动修复 ESLint 问题
pnpm fix

# 格式化代码（Prettier）
pnpm lint:prettier

# 格式化样式（Stylelint）
pnpm lint:stylelint

# 运行 lint-staged（提交前检查）
pnpm lint:lint-staged
```

### Git 提交

项目使用 Commitizen 规范化提交信息：

```bash
# 使用交互式提交
pnpm commit
```

提交信息格式遵循 [Conventional Commits](https://www.conventionalcommits.org/) 规范。

### 其他命令

```bash
# 清理开发环境
pnpm clean:dev

# 初始化 Husky
pnpm prepare
```

## 🔧 配置说明

### 环境变量

项目支持多环境配置，通过 `.env` 文件管理：

- `.env` - 所有环境的默认配置
- `.env.development` - 开发环境配置
- `.env.production` - 生产环境配置

主要配置项：

```env
# 应用版本
VITE_VERSION=0.0.0

# 应用端口
VITE_PORT=5173

# 应用基础路径
VITE_BASE_URL=/

# API 地址
VITE_API_URL=https://api.example.com

# API 代理地址
VITE_API_PROXY_URL=https://api.example.com
```

### 路径别名

项目配置了以下路径别名：

- `@` → `src/`
- `@views` → `src/views/`
- `@imgs` → `src/assets/images/`
- `@icons` → `src/assets/icons/`
- `@utils` → `src/utils/`
- `@stores` → `src/store/`
- `@styles` → `src/assets/styles/`

## 📝 开发指南

### 组件开发

项目支持组件自动导入，无需手动 import：

```vue
<template>
  <!-- Element Plus 组件自动导入 -->
  <el-button type="primary">按钮</el-button>
  
  <!-- 自定义组件自动导入 -->
  <ArtBasicBanner />
</template>

<script setup lang="ts">
// Vue API 自动导入
const count = ref(0)
const router = useRouter()
const route = useRoute()
</script>
```

### 状态管理

使用 Pinia 进行状态管理，支持持久化：

```typescript
import { defineStore } from 'pinia'

export const useUserStore = defineStore('user', {
  state: () => ({
    token: '',
    userInfo: null
  }),
  actions: {
    setToken(token: string) {
      this.token = token
    }
  },
  persist: true // 启用持久化
})
```

### 路由配置

路由采用模块化配置，支持动态路由和权限控制：

```typescript
import type { RouteRecordRaw } from 'vue-router'

const routes: RouteRecordRaw[] = [
  {
    path: '/dashboard',
    name: 'Dashboard',
    component: () => import('@views/dashboard/index.vue'),
    meta: {
      title: '仪表板',
      icon: 'dashboard',
      requiresAuth: true
    }
  }
]

export default routes
```

### API 请求

使用封装的 Axios 实例进行 API 请求：

```typescript
import { http } from '@/utils/http'

// GET 请求
export const getUserInfo = () => {
  return http.get('/user/info')
}

// POST 请求
export const login = (data: LoginParams) => {
  return http.post('/auth/login', data)
}
```

## 🎨 主题定制

项目支持亮色/暗色主题切换，可通过以下方式自定义主题：

1. 修改 `src/assets/styles/core/el-light.scss` 和 `el-dark.scss` 文件
2. 使用 Element Plus 的主题配置功能
3. 通过 CSS 变量自定义颜色

## 📄 浏览器支持

现代浏览器和 IE11+（需要 polyfills）

| [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/edge/edge_48x48.png" alt="Edge" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Edge | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/firefox/firefox_48x48.png" alt="Firefox" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Firefox | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/chrome/chrome_48x48.png" alt="Chrome" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Chrome | [<img src="https://raw.githubusercontent.com/alrra/browser-logos/master/src/safari/safari_48x48.png" alt="Safari" width="24px" height="24px" />](http://godban.github.io/browsers-support-badges/)<br/>Safari |
| --------- | --------- | --------- | --------- |
| last 2 versions | last 2 versions | last 2 versions | last 2 versions |

## 🤝 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'feat: add some amazing feature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 提交 Pull Request

请确保：
- 代码通过所有 lint 检查
- 提交信息遵循 Conventional Commits 规范
- 添加必要的测试和文档

## 📜 许可证

[MIT License](LICENSE)

## 💬 联系方式

如有问题或建议，欢迎提交 [Issue](../../issues)

---

<div align="center">
  Made with ❤️ by Nebula Admin Team
</div>
