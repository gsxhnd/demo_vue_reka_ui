# UI 使用指南

## 1. 快速开始

### 1.1 环境要求

- Node.js >= 18.0.0
- npm >= 9.0.0

### 1.2 安装依赖

```bash
npm install
```

### 1.3 启动开发服务器

```bash
npm run dev          # 启动应用开发服务器
npm run storybook    # 启动 Storybook
```

访问 `http://localhost:5173` 查看应用。
访问 `http://localhost:6006` 查看 Storybook 组件文档。

### 1.4 构建生产版本

```bash
npm run build                # 构建应用
npm run build-storybook      # 构建 Storybook 静态站点
```

### 1.5 预览生产构建

```bash
npm run preview
```

---

## 2. 组件使用概览

### 2.1 导入组件

```typescript
import Button from '@/components/Button.vue'
import Input from '@/components/Input.vue'
import Dialog from '@/components/Dialog.vue'
```

### 2.2 基础用法

```vue
<script setup lang="ts">
import { ref } from 'vue'
import Button from '@/components/Button.vue'

const count = ref(0)
</script>

<template>
  <Button @click="count++">
    点击次数：{{ count }}
  </Button>
</template>
```

---

## 3. 使用 Storybook

### 3.1 启动 Storybook

```bash
npm run storybook
```

访问 `http://localhost:6006` 查看组件文档。

### 3.2 浏览组件

Storybook 提供了所有组件的交互式文档：
- 组件 API 文档
- 实时预览和调试
- 多种状态和变体展示
- 无障碍访问检查

### 3.3 使用 Controls

在 Storybook 中可以实时调整组件 Props：
- 修改属性值查看效果
- 测试不同状态组合
- 复制代码示例

---

## 4. 组件分类索引

### 表单组件
- [Button](#button-按钮) - 按钮
- [Input](#input-输入框) - 输入框
- [Label](#label-标签) - 标签
- [Checkbox](#checkbox-复选框) - 复选框
- [Radio](#radio-单选按钮) - 单选按钮
- [RadioGroup](#radiogroup-单选组) - 单选组
- [Select](#select-下拉选择) - 下拉选择
- [Combobox](#combobox-组合框) - 组合框

### 反馈组件
- [Badge](#badge-徽章) - 徽章
- [Alert](#alert-警告框) - 警告框
- [Progress](#progress-进度条) - 进度条
- [Tabs](#tabs-标签页) - 标签页

### 布局组件
- [Card](#card-卡片) - 卡片
- [Separator](#separator-分隔符) - 分隔符

### 浮层组件
- [Dialog](#dialog-对话框) - 对话框
- [Popover](#popover-气泡提示) - 气泡提示
- [Dropdown](#dropdown-下拉菜单) - 下拉菜单
- [Sheet](#sheet-抽屉) - 抽屉

### 高级组件
- [Command](#command-命令栏) - 命令栏
- [Calendar](#calendar-日历) - 日历
- [DataTable](#datatable-数据表格) - 数据表格

---

## 5. 核心组件详细文档

### Button 按钮

用于触发操作的按钮组件。

#### Props

```typescript
interface Props {
  size?: 'sm' | 'md' | 'lg' | 'xl'
  variant?: 'default' | 'primary' | 'secondary' | 'outline' | 'ghost' | 'destructive'
  disabled?: boolean
  loading?: boolean
  fullWidth?: boolean
  iconOnly?: boolean
  type?: 'button' | 'submit' | 'reset'
}
```

#### 基础用法

```vue
<template>
  <Button variant="primary">主要按钮</Button>
  <Button variant="secondary">次要按钮</Button>
  <Button variant="outline">轮廓按钮</Button>
  <Button variant="ghost">幽灵按钮</Button>
  <Button variant="destructive">危险按钮</Button>
</template>
```

#### 尺寸变体

```vue
<template>
  <Button size="sm">小按钮</Button>
  <Button size="md">中按钮</Button>
  <Button size="lg">大按钮</Button>
  <Button size="xl">超大按钮</Button>
</template>
```

#### 禁用和加载状态

```vue
<template>
  <Button disabled>禁用按钮</Button>
  <Button loading>加载中...</Button>
</template>
```

#### 全宽按钮

```vue
<template>
  <Button fullWidth>全宽按钮</Button>
</template>
```

---

### Input 输入框

用于文本输入的表单控件。

#### Props

```typescript
interface Props {
  modelValue?: string | number
  type?: 'text' | 'email' | 'password' | 'number' | 'search' | 'tel' | 'url' | 'date' | 'time'
  placeholder?: string
  disabled?: boolean
  required?: boolean
  readonly?: boolean
  size?: 'sm' | 'md' | 'lg'
  error?: boolean
  errorMessage?: string
  autocomplete?: string
  maxlength?: number
  minlength?: number
  min?: number | string
  max?: number | string
  step?: number | string
  name?: string
  id?: string
}
```

#### Events

```typescript
interface Emits {
  (e: 'update:modelValue', value: string): void
  (e: 'blur'): void
  (e: 'focus'): void
  (e: 'change'): void
}
```

#### 基础用法

```vue
<script setup lang="ts">
import { ref } from 'vue'

const value = ref('')
</script>

<template>
  <Input v-model="value" placeholder="请输入内容" />
</template>
```

#### 不同类型

```vue
<template>
  <Input type="text" placeholder="文本输入" />
  <Input type="email" placeholder="邮箱输入" />
  <Input type="password" placeholder="密码输入" />
  <Input type="number" placeholder="数字输入" />
</template>
```

#### 尺寸变体

```vue
<template>
  <Input size="sm" placeholder="小尺寸" />
  <Input size="md" placeholder="中尺寸" />
  <Input size="lg" placeholder="大尺寸" />
</template>
```

#### 错误状态

```vue
<script setup lang="ts">
import { ref } from 'vue'

const email = ref('')
const hasError = ref(false)
</script>

<template>
  <Input 
    v-model="email"
    type="email"
    :error="hasError"
    errorMessage="邮箱格式不正确"
  />
</template>
```

#### 禁用和只读

```vue
<template>
  <Input disabled placeholder="禁用状态" />
  <Input readonly value="只读内容" />
</template>
```

---

### Dialog 对话框

模态对话框组件，基于 Reka UI 封装。

#### Props

```typescript
interface Props {
  open?: boolean
  title?: string
  description?: string
  size?: 'sm' | 'md' | 'lg' | 'xl'
}
```

#### Events

```typescript
interface Emits {
  (e: 'update:open', value: boolean): void
}
```

#### 基础用法

```vue
<script setup lang="ts">
import { ref } from 'vue'
import Dialog from '@/components/Dialog.vue'
import Button from '@/components/Button.vue'

const isOpen = ref(false)
</script>

<template>
  <Dialog 
    v-model:open="isOpen"
    title="对话框标题"
    description="这是对话框的描述信息"
  >
    <template #trigger>
      <Button>打开对话框</Button>
    </template>
    
    <p>对话框内容区域</p>
    
    <template #footer>
      <Button variant="outline" @click="isOpen = false">
        取消
      </Button>
      <Button variant="primary" @click="isOpen = false">
        确认
      </Button>
    </template>
  </Dialog>
</template>
```

#### 不同尺寸

```vue
<template>
  <Dialog size="sm" title="小对话框">...</Dialog>
  <Dialog size="md" title="中对话框">...</Dialog>
  <Dialog size="lg" title="大对话框">...</Dialog>
  <Dialog size="xl" title="超大对话框">...</Dialog>
</template>
```

---

### Select 下拉选择

下拉选择组件，基于 Reka UI 封装。

#### 基础用法

```vue
<script setup lang="ts">
import { ref } from 'vue'
import Select from '@/components/Select.vue'

const selected = ref('')
const options = [
  { value: '1', label: '选项一' },
  { value: '2', label: '选项二' },
  { value: '3', label: '选项三' },
]
</script>

<template>
  <Select v-model="selected" :options="options" placeholder="请选择" />
</template>
```

---

### Checkbox 复选框

复选框组件。

#### 基础用法

```vue
<script setup lang="ts">
import { ref } from 'vue'
import Checkbox from '@/components/Checkbox.vue'

const checked = ref(false)
</script>

<template>
  <Checkbox v-model="checked">
    同意用户协议
  </Checkbox>
</template>
```

---

### Badge 徽章

用于显示标记和数字的徽章组件。

#### 基础用法

```vue
<template>
  <Badge>默认</Badge>
  <Badge variant="primary">主要</Badge>
  <Badge variant="success">成功</Badge>
  <Badge variant="warning">警告</Badge>
  <Badge variant="danger">危险</Badge>
</template>
```

---

### Card 卡片

卡片容器组件。

#### 基础用法

```vue
<template>
  <Card>
    <template #header>
      <h3>卡片标题</h3>
    </template>
    
    <p>卡片内容区域</p>
    
    <template #footer>
      <Button>操作</Button>
    </template>
  </Card>
</template>
```

---

### Alert 警告框

警告提示组件。

#### 基础用法

```vue
<template>
  <Alert type="info">这是一条信息提示</Alert>
  <Alert type="success">操作成功</Alert>
  <Alert type="warning">警告信息</Alert>
  <Alert type="error">错误信息</Alert>
</template>
```

---

### Progress 进度条

进度条组件。

#### 基础用法

```vue
<script setup lang="ts">
import { ref } from 'vue'
import Progress from '@/components/Progress.vue'

const progress = ref(50)
</script>

<template>
  <Progress :value="progress" />
</template>
```

---

### Tabs 标签页

标签页切换组件。

#### 基础用法

```vue
<script setup lang="ts">
import { ref } from 'vue'
import Tabs from '@/components/Tabs.vue'

const activeTab = ref('tab1')
</script>

<template>
  <Tabs v-model="activeTab">
    <TabsList>
      <TabsTrigger value="tab1">标签一</TabsTrigger>
      <TabsTrigger value="tab2">标签二</TabsTrigger>
      <TabsTrigger value="tab3">标签三</TabsTrigger>
    </TabsList>
    
    <TabsContent value="tab1">标签一的内容</TabsContent>
    <TabsContent value="tab2">标签二的内容</TabsContent>
    <TabsContent value="tab3">标签三的内容</TabsContent>
  </Tabs>
</template>
```

---

## 6. 主题定制指南

### 5.1 使用内置主题

```vue
<script setup lang="ts">
import { useTheme } from '@/composables/useTheme'

const { currentTheme, toggleTheme } = useTheme()
</script>

<template>
  <button @click="toggleTheme">
    当前主题：{{ currentTheme }}
  </button>
</template>
```

### 5.2 自定义 CSS 变量

在你的样式文件中覆盖 CSS 变量：

```scss
:root {
  // 主色
  --primary: #3b82f6;
  --primary-foreground: #ffffff;
  
  // 背景色
  --background: #ffffff;
  --foreground: #0a0a0a;
  
  // 边框
  --border: #e4e4e7;
  
  // 圆角
  --radius-sm: 0.25rem;
  --radius-md: 0.375rem;
  --radius-lg: 0.5rem;
  
  // 阴影
  --shadow-sm: 0 1px 2px rgba(0, 0, 0, 0.05);
  --shadow-md: 0 4px 6px rgba(0, 0, 0, 0.1);
}
```

### 5.3 创建新主题

创建新的主题文件：

```scss
// src/style/themes/_custom.scss
[data-theme="custom"] {
  --primary: #8b5cf6;
  --primary-foreground: #ffffff;
  --background: #fafafa;
  --foreground: #171717;
  --border: #d4d4d8;
  // ... 更多变量
}
```

在 `src/style/index.scss` 中导入：

```scss
@use "themes/custom";
```

### 5.4 动态切换主题

```typescript
// 设置主题
document.documentElement.setAttribute('data-theme', 'custom')

// 或使用 useTheme
const { currentTheme } = useTheme()
currentTheme.value = 'custom'
```

---

## 7. 国际化使用

### 6.1 切换语言

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'

const { locale } = useI18n()

const changeLanguage = (lang: 'zh' | 'en') => {
  locale.value = lang
}
</script>

<template>
  <button @click="changeLanguage('zh')">中文</button>
  <button @click="changeLanguage('en')">English</button>
</template>
```

### 6.2 添加翻译

在语言文件中添加翻译：

```json
// src/i18n/locales/zh.json
{
  "myFeature": {
    "title": "我的功能",
    "description": "功能描述"
  }
}
```

```json
// src/i18n/locales/en.json
{
  "myFeature": {
    "title": "My Feature",
    "description": "Feature description"
  }
}
```

### 6.3 在组件中使用

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'

const { t } = useI18n()
</script>

<template>
  <h1>{{ t('myFeature.title') }}</h1>
  <p>{{ t('myFeature.description') }}</p>
</template>
```

### 6.4 带参数的翻译

```json
{
  "welcome": "欢迎，{name}！"
}
```

```vue
<template>
  <p>{{ t('welcome', { name: '张三' }) }}</p>
</template>
```

---

## 8. 样式定制

### 7.1 覆盖组件样式

```vue
<template>
  <Button class="custom-button">自定义按钮</Button>
</template>

<style scoped>
.custom-button {
  background: linear-gradient(to right, #667eea, #764ba2);
  border: none;
}
</style>
```

### 7.2 使用 CSS 变量

```vue
<template>
  <div class="my-component">
    <Button>按钮</Button>
  </div>
</template>

<style scoped>
.my-component {
  --primary: #10b981;
  --radius-md: 0.5rem;
}
</style>
```

### 7.3 全局样式定制

在 `src/style/index.scss` 中添加：

```scss
// 自定义按钮样式
.btn-primary {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  
  &:hover {
    background: linear-gradient(135deg, #5568d3 0%, #6a3f8f 100%);
  }
}
```

---

## 9. 常见问题

### 8.1 如何全局注册组件？

```typescript
// main.ts
import { createApp } from 'vue'
import App from './App.vue'
import Button from '@/components/Button.vue'
import Input from '@/components/Input.vue'

const app = createApp(App)

app.component('Button', Button)
app.component('Input', Input)

app.mount('#app')
```

### 8.2 如何处理表单验证？

目前需要手动实现，v0.1.0 将提供 Form 组件：

```vue
<script setup lang="ts">
import { ref, computed } from 'vue'

const email = ref('')
const emailError = computed(() => {
  if (!email.value) return '邮箱不能为空'
  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email.value)) {
    return '邮箱格式不正确'
  }
  return ''
})
</script>

<template>
  <Input 
    v-model="email"
    type="email"
    :error="!!emailError"
    :errorMessage="emailError"
  />
</template>
```

### 8.3 组件支持哪些浏览器？

支持所有现代浏览器：
- Chrome（最新版）
- Firefox（最新版）
- Safari（最新版）
- Edge（最新版）

不支持 IE11。

### 8.4 如何贡献代码？

1. Fork 项目仓库
2. 创建功能分支：`git checkout -b feature/my-feature`
3. 提交代码：`git commit -m 'Add some feature'`
4. 推送分支：`git push origin feature/my-feature`
5. 提交 Pull Request

### 8.5 如何报告 Bug？

在 GitHub Issues 中提交，包含：
- Bug 描述
- 复现步骤
- 预期行为
- 实际行为
- 环境信息（浏览器、Node 版本等）

### 8.6 组件是否支持 TypeScript？

是的，所有组件都提供完整的 TypeScript 类型定义。

### 8.7 如何自定义组件主题？

参考 [主题定制指南](#5-主题定制指南)。

### 8.8 是否支持服务端渲染（SSR）？

目前未测试 SSR 支持，计划在 v0.8.0 提供 Nuxt 3 和 Vite SSR 集成指南。

---

## 10. 最佳实践

### 9.1 组件导入

```typescript
// ✅ 推荐：按需导入
import Button from '@/components/Button.vue'
import Input from '@/components/Input.vue'

// ❌ 避免：全量导入
// import * as Components from '@/components'
```

### 9.2 类型安全

```vue
<script setup lang="ts">
import { ref } from 'vue'
import type { Ref } from 'vue'

// ✅ 明确类型
const count: Ref<number> = ref(0)
const name: Ref<string> = ref('')

// ❌ 避免 any
// const data: any = 
</script>
```

### 9.3 响应式数据

```typescript
// ✅ 使用 ref 或 reactive
const count = ref(0)
const state = reactive({ name: '', age: 0 })

// ❌ 避免普通变量
// let count = 0
```

### 9.4 事件处理

```vue
<script setup lang="ts">
const handleClick = () => {
  console.log('clicked')
}
</script>

<template>
  <!-- ✅ 推荐：使用方法 -->
  <Button @click="handleClick">点击</Button>
  
  <!-- ✅ 简单逻辑可以内联 -->
  <Button @click="count++">增加</Button>
  
  <!-- ❌ 避免复杂内联逻辑 -->
  <!-- <Button @click="if (count > 10) { ... }">...</Button> -->
</template>
```

### 9.5 条件渲染

```vue
<template>
  <!-- ✅ 频繁切换使用 v-show -->
  <div v-show="isVisible">内容</div>
  
  <!-- ✅ 条件很少改变使用 v-if -->
  <div v-if="hasPermission">管理面板</div>
</template>
```

### 9.6 列表渲染

```vue
<template>
  <!-- ✅ 始终使用 key -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
  
  <!-- ❌ 避免使用 index 作为 key -->
  <!-- <div v-for="(item, index) in items" :key="index">...</div> -->
</template>
```

---

## 11. 资源链接

### 官方文档
- Vue 3: https://vuejs.org/
- Reka UI: https://reka-ui.com/
- Vite: https://vitejs.dev/
- TypeScript: https://www.typescriptlang.org/

### 相关工具
- Vue DevTools: https://devtools.vuejs.org/
- Volar (VS Code): https://marketplace.visualstudio.com/items?itemName=Vue.volar

### 社区
- GitHub: [项目仓库地址]
- Discord: [社区链接]
- Twitter: [官方账号]

---

## 12. 更新日志

### v0.0.0（当前版本）
- ✅ 初始版本
- ✅ 29个基础组件
- ✅ 主题系统
- ✅ 国际化支持

### 即将发布
- 🎯 v0.1.0（2026年4月）- 基础完善
- 🎯 v0.2.0（2026年5月）- 功能增强
- 🎯 v0.3.0（2026年6月）- 开发体验

详见 [产品路线图](./roadmap.md)。

