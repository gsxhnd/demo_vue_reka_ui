# 系统架构设计文档

## 1. 项目概述

### 1.1 项目定位

本项目是一个基于 **Reka UI** 的 Vue 3 组件库，旨在提供一套现代化、类型安全、高度可定制的 UI 组件解决方案。

**核心特点：**
- 🎨 **无头组件架构**：基于 Reka UI 提供的无障碍访问基础，自由定制样式
- 🔒 **类型安全**：完整的 TypeScript 支持，提供优秀的开发体验
- 🎭 **主题系统**：基于 CSS 变量的灵活主题切换机制
- 🌍 **国际化**：内置多语言支持
- ⚡ **现代化工具链**：Vite + Vue 3 Composition API
- 📚 **Storybook 集成**：组件文档和交互式开发环境

### 1.2 设计理念

#### 无头组件优先
复杂交互组件（如 Dialog、Popover、Calendar）基于 Reka UI 的无头组件实现，确保：
- ✅ 完整的无障碍访问支持（ARIA）
- ✅ 键盘导航
- ✅ 焦点管理
- ✅ 屏幕阅读器兼容

#### 灵活性与易用性平衡
- 简单组件（如 Button、Input）采用自定义实现，提供更直观的 API
- 复杂组件封装 Reka UI，简化使用复杂度
- 所有组件支持样式定制

#### 开发体验优先
- 完整的 TypeScript 类型定义
- 清晰的 Props 和 Events 接口
- 一致的命名规范
- 详细的代码注释

### 1.3 核心价值

**对开发者：**
- 快速构建现代化 Web 应用
- 减少重复造轮子的时间
- 类型安全保障代码质量
- 灵活定制满足业务需求

**对用户：**
- 完整的无障碍访问支持
- 流畅的交互体验
- 一致的视觉语言
- 响应式设计适配多端

---

## 2. 技术栈选型

### 2.1 核心框架

#### Vue 3 (v3.5.31)
**选型理由：**
- Composition API 提供更好的逻辑复用和代码组织
- 更优秀的 TypeScript 支持
- 性能优化（Proxy 响应式系统）
- 更小的打包体积

**使用模式：**
```vue
<script setup lang="ts">
// 使用 script setup 语法糖
import { ref, computed } from 'vue'

const count = ref(0)
const double = computed(() => count.value * 2)
</script>
```

#### Reka UI (v2.9.2)
**选型理由：**
- 无头组件架构，完全控制样式
- 完整的无障碍访问支持
- 基于 Radix UI 的 Vue 实现
- 活跃的社区维护

**适用场景：**
- 复杂交互组件（Dialog、Popover、Dropdown）
- 需要键盘导航的组件（Command、Menu）
- 日期时间选择（Calendar、DatePicker）

#### TypeScript (v6.0.2)
**选型理由：**
- 类型安全，减少运行时错误
- 优秀的 IDE 支持和代码提示
- 更好的代码可维护性
- 强制接口规范

**配置策略：**
```json
{
  "strict": true,
  "noImplicitAny": true,
  "strictNullChecks": true
}
```

### 2.2 构建工具

#### Vite (v8.0.3)
**选型理由：**
- 极速的冷启动和热更新
- 原生 ESM 支持
- 优化的生产构建
- 丰富的插件生态

**配置特点：**
- 路径别名：`@` 指向 `src/`
- 自动导入优化
- CSS 预处理器集成

### 2.3 状态管理与路由

#### Pinia (v3.0.4)
**选型理由：**
- Vue 3 官方推荐
- 更简洁的 API
- 完整的 TypeScript 支持
- DevTools 集成

**当前状态：** 已安装但未使用，预留扩展

#### Vue Router (v5.0.4)
**选型理由：**
- Vue 官方路由解决方案
- 支持动态路由和懒加载
- 导航守卫功能
- TypeScript 支持

**当前路由：**
- `/` → 重定向到 `/home`
- `/home` → 主页

### 2.4 国际化

#### Vue I18n (v11.2.8)
**选型理由：**
- Vue 生态标准方案
- Composition API 支持
- 类型安全的翻译键
- 动态语言切换

**支持语言：**
- 中文（zh）- 默认
- 英文（en）- 回退语言

### 2.5 工具库

#### VueUse (v14.2.1)
**选型理由：**
- 丰富的 Composition API 工具集
- 响应式浏览器 API 封装
- 减少重复代码
- TypeScript 支持

**当前状态：** 已安装但未充分使用，预留扩展

#### Sass (v1.98.0)
**选型理由：**
- 强大的 CSS 预处理能力
- 变量、嵌套、混合等特性
- 模块化样式组织
- 与 Vite 无缝集成

**使用模式：**
```scss
.component {
  &__element { }
  &--modifier { }
}
```

### 2.6 开发工具

#### Storybook (v8.x)
**选型理由：**
- 组件隔离开发环境
- 交互式文档生成
- 多种视图状态展示
- 自动化测试集成
- 设计系统构建标准

**功能特性：**
- 组件 Stories 编写
- Controls 交互式调试
- Docs 自动文档生成
- Accessibility 无障碍检查
- Visual Testing 视觉回归测试

**使用场景：**
- 组件开发和调试
- 组件文档展示
- 设计评审
- 组件测试

---

## 3. 目录结构设计

### 3.1 整体结构

```
demo_vue_reka_ui/
├── .storybook/              # 📖 Storybook 配置
│   ├── main.ts             # Storybook 主配置
│   ├── preview.ts          # 全局预览配置
│   └── manager.ts          # UI 管理器配置
├── docs/                    # 📚 项目文档
│   ├── 01-architecture.md      # 系统架构设计
│   ├── 02-implementation.md    # 技术实现文档
│   ├── 03-roadmap.md          # 产品路线图
│   ├── 04-components-checklist.md  # 组件清单
│   └── 05-usage-guide.md      # 使用指南
├── public/                  # 静态资源
├── src/                     # 源代码目录
│   ├── assets/             # 资源文件
│   ├── components/         # UI 组件库
│   ├── composables/        # 组合式函数
│   ├── i18n/               # 国际化配置
│   ├── pages/              # 页面组件
│   ├── router/             # 路由配置
│   ├── stories/            # Storybook Stories
│   ├── style/              # 全局样式
│   ├── App.vue             # 根组件
│   └── main.ts             # 应用入口
├── index.html              # HTML 模板
├── package.json            # 项目配置
├── tsconfig.json           # TypeScript 配置
├── vite.config.ts          # Vite 配置
└── README.md               # 项目说明
```

### 3.2 核心目录详解

#### `/src/components/` - UI 组件库

**组织原则：**
- 每个组件一个独立的 `.vue` 文件
- 组件名使用 PascalCase

**当前组件分类：**
```
components/
├── Alert.vue              # 警告框
├── Badge.vue              # 徽章
├── Button.vue             # 按钮
├── Calendar.vue           # 日历
├── Card.vue               # 卡片
├── Checkbox.vue           # 复选框
├── Combobox.vue           # 组合框
├── Command.vue            # 命令栏
├── DataTable.vue          # 数据表格
├── Dialog.vue             # 对话框
├── Dropdown.vue           # 下拉菜单
├── Input.vue              # 输入框
├── Label.vue              # 标签
├── Popover.vue            # 气泡提示
├── Progress.vue           # 进度条
├── Radio.vue              # 单选按钮
├── RadioGroup.vue         # 单选组
├── Select.vue             # 下拉选择
├── Separator.vue          # 分隔符
├── Sheet.vue              # 抽屉
└── Tabs.vue               # 标签页
```

#### `/src/composables/` - 组合式函数

**职责：**
- 封装可复用的业务逻辑
- 提供响应式状态管理
- 抽象通用功能

**当前 Composables：**
```
composables/
└── useTheme.ts            # 主题管理
    ├── currentTheme       # 当前主题
    └── toggleTheme()      # 切换主题
```

#### `/src/pages/` - 页面组件

**组织原则：**
- 页面级组件，对应路由
- 复杂页面可创建子目录

**当前页面：**
```
pages/
└── (待添加)
```

#### `/src/i18n/` - 国际化

**结构：**
```
i18n/
├── locales/               # 语言文件
│   ├── zh.json           # 中文
│   └── en.json           # 英文
└── index.ts              # i18n 配置
```

**翻译键组织：**
```json
{
  "common": {
    "save": "保存",
    "cancel": "取消"
  }
}
```

#### `/src/style/` - 全局样式

**结构：**
```
style/
├── themes/               # 主题文件
│   └── _neutral.scss    # Neutral 主题
├── _button.scss         # 按钮样式
├── _responsive.scss     # 响应式工具
└── index.scss           # 样式入口
```

**样式组织原则：**
- 使用 CSS 变量定义主题
- BEM 命名规范
- 模块化导入

---

## 4. 组件设计原则

### 4.1 组件分类策略

#### 类型一：基于 Reka UI 封装
**适用场景：** 复杂交互、需要无障碍访问支持

**示例：Dialog 组件**
```vue
<script setup lang="ts">
import {
  DialogRoot,
  DialogTrigger,
  DialogPortal,
  DialogOverlay,
  DialogContent,
  DialogTitle,
  DialogClose,
} from 'reka-ui'

// 封装简化的 Props
interface Props {
  open?: boolean
  title?: string
  size?: 'sm' | 'md' | 'lg' | 'xl'
}
</script>
```

**优势：**
- ✅ 完整的键盘导航
- ✅ 焦点管理
- ✅ ARIA 属性
- ✅ 屏幕阅读器支持

#### 类型二：完全自定义实现
**适用场景：** 简单组件、样式为主

**示例：Input 组件**
```vue
<script setup lang="ts">
interface Props {
  modelValue?: string | number
  type?: 'text' | 'email' | 'password'
  size?: 'sm' | 'md' | 'lg'
  error?: boolean
}

interface Emits {
  (e: 'update:modelValue', value: string): void
  (e: 'blur'): void
  (e: 'focus'): void
}
</script>
```

**优势：**
- ✅ 更直观的 API
- ✅ 更小的打包体积
- ✅ 完全控制实现细节

### 4.2 Props 设计规范

#### 命名规范
- 使用 camelCase
- 布尔值以 `is`、`has`、`should` 开头（可选）
- 避免缩写，保持语义清晰

#### 类型定义
```typescript
interface Props {
  // 基础属性
  modelValue?: string | number
  
  // 变体属性（使用联合类型）
  variant?: 'default' | 'primary' | 'secondary'
  size?: 'sm' | 'md' | 'lg'
  
  // 状态属性
  disabled?: boolean
  loading?: boolean
  error?: boolean
  
  // 内容属性
  placeholder?: string
  label?: string
}
```

#### 默认值策略
```typescript
const props = withDefaults(defineProps<Props>(), {
  variant: 'default',
  size: 'md',
  disabled: false,
})
```

### 4.3 Events 设计规范

#### 命名规范
- 使用动词或动词短语
- 遵循 Vue 约定：`update:xxx` 用于 v-model

#### 类型定义
```typescript
interface Emits {
  (e: 'update:modelValue', value: string): void
  (e: 'change', value: string): void
  (e: 'blur'): void
  (e: 'focus'): void
}

const emit = defineEmits<Emits>()
```

### 4.4 Slots 设计规范

#### 常用 Slots
- `default` - 默认内容
- `trigger` - 触发器（Dialog、Popover）
- `header` - 头部
- `footer` - 底部
- `icon` - 图标位置

#### 使用示例
```vue
<template>
  <div class="component">
    <slot name="header" />
    <slot />
    <slot name="footer" />
  </div>
</template>
```

### 4.5 样式设计规范

#### BEM 命名
```scss
.component {              // Block
  &__element { }         // Element
  &--modifier { }        // Modifier
  &--size-sm { }         // 变体
}
```

#### CSS 变量使用
```scss
.button {
  color: var(--button-foreground);
  background: var(--button-background);
  border-radius: var(--radius-md);
}
```

#### 响应式设计
```scss
.component {
  padding: 1rem;
  
  @media (max-width: 768px) {
    padding: 0.5rem;
  }
}
```

### 4.6 无障碍访问规范

#### ARIA 属性
```vue
<button
  :aria-label="label"
  :aria-disabled="disabled"
  :aria-pressed="pressed"
>
  {{ text }}
</button>
```

#### 键盘导航
- Tab: 焦点移动
- Enter/Space: 激活
- Escape: 关闭弹层
- Arrow Keys: 列表导航

#### 焦点管理
```typescript
const inputRef = ref<HTMLInputElement>()

const focus = () => {
  inputRef.value?.focus()
}
```

---

## 5. 数据流架构

### 5.1 组件通信模式

#### Props Down, Events Up
```vue
<!-- 父组件 -->
<template>
  <ChildComponent 
    :value="parentValue"
    @update="handleUpdate"
  />
</template>

<!-- 子组件 -->
<script setup lang="ts">
interface Props {
  value: string
}

interface Emits {
  (e: 'update', value: string): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()
</script>
```

#### v-model 双向绑定
```vue
<!-- 使用方 -->
<Input v-model="text" />

<!-- 组件内部 -->
<script setup lang="ts">
interface Props {
  modelValue?: string
}

interface Emits {
  (e: 'update:modelValue', value: string): void
}

const props = defineProps<Props>()
const emit = defineEmits<Emits>()

const handleInput = (e: Event) => {
  emit('update:modelValue', (e.target as HTMLInputElement).value)
}
</script>
```

### 5.2 状态管理策略

#### 组件内部状态
使用 `ref` 和 `reactive` 管理组件私有状态：
```typescript
const isOpen = ref(false)
const isFocused = ref(false)
const selectedIndex = ref(0)
```

#### 跨组件状态（Composables）
```typescript
// composables/useTheme.ts
export function useTheme() {
  const currentTheme = ref('dark')
  
  const toggleTheme = () => {
    currentTheme.value = currentTheme.value === 'dark' ? 'light' : 'dark'
  }
  
  return { currentTheme, toggleTheme }
}
```

#### 全局状态（Pinia - 预留）
```typescript
// stores/user.ts
export const useUserStore = defineStore('user', {
  state: () => ({
    name: '',
    preferences: {}
  }),
  actions: {
    updatePreferences(prefs: any) {
      this.preferences = prefs
    }
  }
})
```

### 5.3 Provide/Inject 模式

用于深层组件通信（如 Form 表单验证）：
```typescript
// 父组件
provide('formContext', {
  validate,
  errors
})

// 子组件
const formContext = inject('formContext')
```

---

## 6. 主题系统设计

### 6.1 CSS 变量体系

#### 颜色系统
```scss
:root {
  // 主色
  --primary: #...;
  --primary-foreground: #...;
  
  // 背景色
  --background: #...;
  --foreground: #...;
  
  // 边框
  --border: #...;
  
  // 状态色
  --destructive: #...;
  --success: #...;
  --warning: #...;
}
```

#### 间距系统
```scss
:root {
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;
}
```

#### 圆角系统
```scss
:root {
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
  --radius-xl: 0.75rem;
}
```

#### 阴影系统
```scss
:root {
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
  --shadow-lg: 0 10px 15px rgba(0, 0, 0, 0.1);
  --shadow-xl: 0 20px 25px rgba(0, 0, 0, 0.15);
}
```

### 6.2 主题切换机制

#### 实现方式
通过全局对象 `window.__theme` 管理主题状态：

```typescript
// composables/useTheme.ts
export function useTheme() {
  const currentTheme = ref(
    (window as any).__theme?.current?.value || 'dark'
  )
  
  const toggleTheme = () => {
    const newTheme = currentTheme.value === 'dark' ? 'light' : 'dark'
    currentTheme.value = newTheme
    ;(window as any).__theme?.set?.(newTheme)
  }
  
  return { currentTheme, toggleTheme }
}
```

#### 主题文件结构
```scss
// themes/_neutral.scss
[data-theme="light"] {
  --background: #ffffff;
  --foreground: #000000;
}

[data-theme="dark"] {
  --background: #000000;
  --foreground: #ffffff;
}
```

### 6.3 响应式设计

#### 断点系统
```scss
// _responsive.scss
$breakpoints: (
  'sm': 640px,
  'md': 768px,
  'lg': 1024px,
  'xl': 1280px,
  '2xl': 1536px
);
```

#### 移动端适配
```scss
.component {
  padding: 2rem;
  
  @media (max-width: 768px) {
    padding: 1rem;
  }
}
```

---

## 7. 国际化架构

### 7.1 Vue I18n 配置

```typescript
// i18n/index.ts
import { createI18n } from 'vue-i18n'
import zh from './locales/zh.json'
import en from './locales/en.json'

const i18n = createI18n({
  legacy: false,           // 使用 Composition API
  locale: 'zh',            // 默认语言
  fallbackLocale: 'en',    // 回退语言
  messages: { zh, en }
})

export default i18n
```

### 7.2 翻译文件组织

#### 按功能模块划分
```json
{
    "components": {
      "button": "按钮",
      "input": "输入框"
    }
  },
  "common": {
    "save": "保存",
    "cancel": "取消"
  }
}
```

### 7.3 组件中使用

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()

const changeLanguage = (lang: string) => {
  locale.value = lang
}
</script>

<template>
  <h1>{{ t('common.title') }}</h1>
  <Button @click="changeLanguage('en')">English</Button>
</template>
```

---

## 8. 路由设计

### 8.1 当前路由结构

```typescript
// router/index.ts
const routes = [
  {
    path: '/',
    redirect: '/home'
  }
]
```

### 8.2 未来扩展规划

```typescript
const routes = [
  {
    path: '/',
    redirect: '/home'
  },
  {
    path: '/home',
    component: () => import('@/pages/Home.vue')
  },
  {
    path: '/docs',
    component: () => import('@/pages/Docs.vue'),
    children: [
      {
        path: 'components/:name',
        component: () => import('@/pages/ComponentDoc.vue')
      }
    ]
  }
]
```

---

## 9. Storybook 集成

### 9.1 Storybook 架构

**目录结构：**
```
.storybook/
├── main.ts              # 主配置文件
├── preview.ts           # 全局装饰器和参数
└── manager.ts           # UI 定制

src/stories/
├── Button.stories.ts    # 按钮组件 Stories
├── Input.stories.ts     # 输入框组件 Stories
└── ...                  # 其他组件 Stories
```

### 9.2 Stories 编写规范

```typescript
// src/stories/Button.stories.ts
import type { Meta, StoryObj } from '@storybook/vue3'
import Button from '@/components/Button.vue'

const meta: Meta<typeof Button> = {
  title: 'Components/Button',
  component: Button,
  tags: ['autodocs'],
  argTypes: {
    variant: {
      control: 'select',
      options: ['primary', 'secondary', 'outline', 'ghost']
    },
    size: {
      control: 'select',
      options: ['sm', 'md', 'lg', 'xl']
    }
  }
}

export default meta
type Story = StoryObj<typeof Button>

export const Primary: Story = {
  args: {
    variant: 'primary',
    size: 'md'
  }
}
```

### 9.3 主题集成

在 Storybook 中集成项目主题系统：

```typescript
// .storybook/preview.ts
import { setup } from '@storybook/vue3'
import '../src/style/index.scss'

setup((app) => {
  // 全局配置
})

export const parameters = {
  backgrounds: {
    default: 'light',
    values: [
      { name: 'light', value: '#ffffff' },
      { name: 'dark', value: '#0a0a0a' }
    ]
  }
}
```

### 9.4 使用场景

- **组件开发**：隔离环境下开发和调试组件
- **文档生成**：自动生成组件 API 文档
- **视觉测试**：多种状态和变体展示
- **设计评审**：与设计师协作评审
- **无障碍测试**：集成 a11y 插件检查

---

## 10. 构建与部署

### 10.1 开发环境

```bash
npm run dev          # 启动开发服务器
npm run storybook    # 启动 Storybook
```

### 10.2 生产构建

```bash
npm run build        # TypeScript 检查 + 构建
npm run preview      # 预览生产构建
npm run build-storybook  # 构建 Storybook 静态站点
```

### 10.3 构建优化

- 路由懒加载
- 组件按需导入
- CSS 代码分割
- Tree Shaking

---

## 11. 总结

本项目采用现代化的技术栈和架构设计，具备以下特点：

**技术优势：**
- ✅ Vue 3 + TypeScript 类型安全
- ✅ Reka UI 无障碍访问支持
- ✅ Vite 极速开发体验
- ✅ 灵活的主题系统
- ✅ 完整的国际化支持

**架构优势：**
- ✅ 清晰的目录结构
- ✅ 统一的组件设计规范
- ✅ 可扩展的状态管理
- ✅ 模块化的样式系统

**未来方向：**
- 🎯 完善组件库
- 🎯 增强开发工具
- 🎯 优化性能
- 🎯 构建生态系统

