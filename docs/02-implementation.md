# 技术实现文档

## 1. 组件封装模式

### 1.1 模式一：基于 Reka UI 封装

适用于需要复杂交互和无障碍访问的组件。

#### 实现示例：Dialog 组件

```vue
<script setup lang="ts">
import {
  DialogRoot,
  DialogTrigger,
  DialogPortal,
  DialogOverlay,
  DialogContent,
  DialogTitle,
  DialogDescription,
  DialogClose,
} from 'reka-ui'
import { computed } from 'vue'

interface Props {
  open?: boolean
  title?: string
  description?: string
  size?: 'sm' | 'md' | 'lg' | 'xl'
}

interface Emits {
  (e: 'update:open', value: boolean): void
}

const props = withDefaults(defineProps<Props>(), {
  size: 'md',
})

const emit = defineEmits<Emits>()

const isOpen = computed({
  get: () => props.open ?? false,
  set: (value: boolean) => emit('update:open', value),
})
</script>

<template>
  <DialogRoot :open="isOpen" @update:open="isOpen = $event">
    <DialogTrigger as-child>
      <slot name="trigger" />
    </DialogTrigger>

    <DialogPortal>
      <DialogOverlay class="dialog__overlay" />
      <DialogContent :class="`dialog__content--${size}`">
        <DialogTitle v-if="title">{{ title }}</DialogTitle>
        <DialogDescription v-if="description">
          {{ description }}
        </DialogDescription>
        <slot />
        <slot name="footer" />
      </DialogContent>
    </DialogPortal>
  </DialogRoot>
</template>
```

**关键点：**
- 导入 Reka UI 原子组件
- 封装简化的 Props 接口
- 使用 `as-child` 实现组合模式
- 通过 Slots 提供灵活性
- 添加自定义样式类

#### 其他基于 Reka UI 的组件
- Popover - 气泡提示
- Dropdown - 下拉菜单
- Calendar - 日历
- Command - 命令栏
- Sheet - 抽屉
- Combobox - 组合框
- Select - 下拉选择

### 1.2 模式二：完全自定义实现

适用于简单组件，样式和交互可完全控制。

#### 实现示例：Input 组件

```vue
<script setup lang="ts">
import { computed, ref } from 'vue'

interface Props {
  modelValue?: string | number
  type?: 'text' | 'email' | 'password' | 'number'
  placeholder?: string
  disabled?: boolean
  required?: boolean
  readonly?: boolean
  size?: 'sm' | 'md' | 'lg'
  error?: boolean
  errorMessage?: string
}

interface Emits {
  (e: 'update:modelValue', value: string): void
  (e: 'blur'): void
  (e: 'focus'): void
  (e: 'change'): void
}

const props = withDefaults(defineProps<Props>(), {
  type: 'text',
  size: 'md',
  disabled: false,
  error: false,
})

const emit = defineEmits<Emits>()

const isFocused = ref(false)

const inputClass = computed(() => {
  return [
    'input',
    `input--${props.size}`,
    {
      'input--error': props.error,
      'input--focused': isFocused.value,
      'input--disabled': props.disabled,
    },
  ]
})

const handleInput = (e: Event) => {
  const target = e.target as HTMLInputElement
  emit('update:modelValue', target.value)
}

const handleFocus = () => {
  isFocused.value = true
  emit('focus')
}

const handleBlur = () => {
  isFocused.value = false
  emit('blur')
}
</script>

<template>
  <div class="input-wrapper">
    <input
      :type="type"
      :value="modelValue"
      :placeholder="placeholder"
      :disabled="disabled"
      :required="required"
      :readonly="readonly"
      :class="inputClass"
      @input="handleInput"
      @focus="handleFocus"
      @blur="handleBlur"
      @change="emit('change')"
    />
    <span v-if="error && errorMessage" class="input__error">
      {{ errorMessage }}
    </span>
  </div>
</template>

<style scoped lang="scss">
.input {
  width: 100%;
  padding: 0.5rem 0.75rem;
  color: var(--input-foreground);
  background-color: var(--input-background);
  border: 1px solid var(--input-border);
  border-radius: var(--radius-md);
  transition: all 0.2s ease;

  &:focus {
    border-color: var(--input-border-focus);
    outline: none;
  }

  &--sm {
    padding: 0.375rem 0.5rem;
    font-size: 0.75rem;
  }

  &--lg {
    padding: 0.75rem 1rem;
    font-size: 1rem;
  }

  &--error {
    border-color: var(--destructive);
  }

  &--disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }
}
</style>
```

**关键点：**
- 完整的 Props 类型定义
- v-model 双向绑定实现
- 状态管理（focus、error）
- 计算属性动态类名
- CSS 变量驱动样式

#### 其他自定义实现的组件
- Button - 按钮
- Badge - 徽章
- Card - 卡片
- Alert - 警告框
- Progress - 进度条
- Label - 标签
- Separator - 分隔符

---

## 2. TypeScript 最佳实践

### 2.1 Props 接口定义

```typescript
// ✅ 推荐：使用 interface 定义 Props
interface Props {
  // 必需属性
  id: string
  
  // 可选属性
  title?: string
  
  // 联合类型
  variant?: 'default' | 'primary' | 'secondary'
  
  // 数组类型
  items?: string[]
  
  // 对象类型
  config?: {
    enabled: boolean
    timeout: number
  }
  
  // 函数类型
  onValidate?: (value: string) => boolean
}

// ✅ 使用 withDefaults 设置默认值
const props = withDefaults(defineProps<Props>(), {
  variant: 'default',
  items: () => [],
  config: () => ({ enabled: true, timeout: 3000 })
})
```

### 2.2 Emits 类型定义

```typescript
// ✅ 推荐：使用 interface 定义 Emits
interface Emits {
  // 无参数事件
  (e: 'close'): void
  
  // 单参数事件
  (e: 'update:modelValue', value: string): void
  
  // 多参数事件
  (e: 'change', value: string, index: number): void
  
  // 对象参数事件
  (e: 'submit', data: { name: string; email: string }): void
}

const emit = defineEmits<Emits>()

// 使用
emit('update:modelValue', 'new value')
emit('change', 'value', 0)
```

### 2.3 Ref 类型标注

```typescript
import { ref, computed } from 'vue'
import type { Ref, ComputedRef } from 'vue'

// 基础类型
const count = ref<number>(0)
const name = ref<string>('')
const isActive = ref<boolean>(false)

// 对象类型
interface User {
  id: number
  name: string
}
const user = ref<User | null>(null)

// 数组类型
const items = ref<string[]>([])

// DOM 元素引用
const inputRef = ref<HTMLInputElement>()

// 计算属性类型推断
const double: ComputedRef<number> = computed(() => count.value * 2)
```

### 2.4 组件实例类型

```typescript
import type { ComponentPublicInstance } from 'vue'
import MyComponent from './MyComponent.vue'

const componentRef = ref<ComponentPublicInstance<typeof MyComponent>>()
```

### 2.5 避免使用 any

```typescript
// ❌ 不推荐
const data: any = {}

// ✅ 推荐：使用 unknown
const data: unknown = {}
if (typeof data === 'object' && data !== null) {
  // 类型守卫后使用
}

// ✅ 推荐：定义具体类型
interface Data {
  [key: string]: string | number
}
const data: Data = {}
```

---

## 3. 样式系统实现

### 3.1 CSS 变量命名规范

```scss
// 颜色变量
--primary                 // 主色
--primary-foreground      // 主色前景
--secondary               // 次要色
--background              // 背景色
--foreground              // 前景色
--muted                   // 柔和色
--border                  // 边框色

// 状态色
--destructive             // 危险/删除
--success                 // 成功
--warning                 // 警告
--info                    // 信息

// 组件特定变量
--input-background        // 输入框背景
--input-border            // 输入框边框
--button-primary-bg       // 按钮主色背景

// 尺寸变量
--radius-sm               // 小圆角
--radius-md               // 中圆角
--radius-lg               // 大圆角

// 间距变量
--spacing-xs              // 超小间距
--spacing-sm              // 小间距
--spacing-md              // 中间距
--spacing-lg              // 大间距
```

### 3.2 BEM 命名规范

```scss
// Block（块）
.button { }

// Element（元素）
.button__icon { }
.button__text { }

// Modifier（修饰符）
.button--primary { }
.button--large { }
.button--disabled { }

// 组合使用
.button {
  &__icon {
    margin-right: 0.5rem;
  }
  
  &--primary {
    background: var(--primary);
  }
  
  &--large {
    padding: 1rem 2rem;
  }
}
```

### 3.3 组件样式结构

```scss
.component {
  // 1. 布局属性
  display: flex;
  position: relative;
  
  // 2. 盒模型
  width: 100%;
  padding: 1rem;
  margin: 0;
  
  // 3. 视觉属性
  color: var(--foreground);
  background: var(--background);
  border: 1px solid var(--border);
  border-radius: var(--radius-md);
  
  // 4. 文字属性
  font-size: 0.875rem;
  line-height: 1.5;
  
  // 5. 其他
  transition: all 0.2s ease;
  cursor: pointer;
  
  // 6. 伪类
  &:hover {
    background: var(--background-hover);
  }
  
  &:focus {
    outline: none;
    box-shadow: 0 0 0 2px var(--ring);
  }
  
  // 7. 子元素
  &__element { }
  
  // 8. 修饰符
  &--modifier { }
}
```

### 3.4 响应式设计

```scss
.component {
  padding: 2rem;
  font-size: 1rem;
  
  // 平板
  @media (max-width: 1024px) {
    padding: 1.5rem;
  }
  
  // 手机
  @media (max-width: 768px) {
    padding: 1rem;
    font-size: 0.875rem;
  }
  
  // 小手机
  @media (max-width: 640px) {
    padding: 0.75rem;
    font-size: 0.75rem;
  }
}
```

---

## 4. 主题切换实现

### 4.1 useTheme Composable

```typescript
// composables/useTheme.ts
import { ref } from 'vue'

export function useTheme() {
  // 从全局对象读取当前主题
  const currentTheme = ref(
    (window as any).__theme?.current?.value || 'dark'
  )
  
  // 切换主题
  const toggleTheme = () => {
    const newTheme = currentTheme.value === 'dark' ? 'light' : 'dark'
    currentTheme.value = newTheme
    
    // 调用全局主题设置方法
    ;(window as any).__theme?.set?.(newTheme)
  }
  
  return {
    currentTheme,
    toggleTheme,
  }
}
```

### 4.2 主题文件结构

```scss
// style/themes/_neutral.scss
:root {
  // 默认深色主题
  --background: #0a0a0a;
  --foreground: #fafafa;
  --primary: #ffffff;
  --border: #27272a;
}

[data-theme="light"] {
  --background: #ffffff;
  --foreground: #0a0a0a;
  --primary: #18181b;
  --border: #e4e4e7;
}

[data-theme="dark"] {
  --background: #0a0a0a;
  --foreground: #fafafa;
  --primary: #ffffff;
  --border: #27272a;
}
```

### 4.3 在组件中使用

```vue
<script setup lang="ts">
import { useTheme } from '@/composables/useTheme'

const { currentTheme, toggleTheme } = useTheme()
</script>

<template>
  <button @click="toggleTheme">
    {{ currentTheme === 'dark' ? '🌙' : '☀️' }}
  </button>
</template>
```

---

## 5. 国际化实现

### 5.1 i18n 配置

```typescript
// i18n/index.ts
import { createI18n } from 'vue-i18n'
import type { I18n } from 'vue-i18n'
import zh from './locales/zh.json'
import en from './locales/en.json'

const i18n: I18n = createI18n({
  legacy: false,           // 使用 Composition API 模式
  locale: 'zh',            // 默认语言
  fallbackLocale: 'en',    // 回退语言
  messages: {
    zh,
    en,
  },
})

export default i18n
```

### 5.2 语言文件组织

```json
// i18n/locales/zh.json
{
  "common": {
    "save": "保存",
    "cancel": "取消",
    "confirm": "确认"
  }
}
```

### 5.3 在组件中使用

```vue
<script setup lang="ts">
import { useI18n } from 'vue-i18n'

const { t, locale } = useI18n()

// 切换语言
const switchLanguage = (lang: 'zh' | 'en') => {
  locale.value = lang
}
</script>

<template>
  <div>
    <h1>{{ t('common.title') }}</h1>
    <p>{{ t('common.description') }}</p>
    
    <button @click="switchLanguage('zh')">中文</button>
    <button @click="switchLanguage('en')">English</button>
  </div>
</template>
```

### 5.4 在 Composable 中使用

```typescript
import { useI18n } from 'vue-i18n'

  const { t } = useI18n()
  
  const componentCategories = [
    {
      id: 'form',
      label: t('common.description'),
      components: [
        { id: 'button', label: t('common.save') },
        { id: 'input', label: t('common.cancel') },
      ],
    },
  ]
  
  return { componentCategories }
}
```

---

## 6. 组合式 API 最佳实践

### 6.1 Composable 设计模式

```typescript
// composables/useCounter.ts
import { ref, computed } from 'vue'

export function useCounter(initialValue = 0) {
  // 状态
  const count = ref(initialValue)
  
  // 计算属性
  const double = computed(() => count.value * 2)
  
  // 方法
  const increment = () => {
    count.value++
  }
  
  const decrement = () => {
    count.value--
  }
  
  const reset = () => {
    count.value = initialValue
  }
  
  // 返回公共 API
  return {
    count,
    double,
    increment,
    decrement,
    reset,
  }
}
```

### 6.2 生命周期钩子

```typescript
import { onMounted, onUnmounted, onBeforeMount } from 'vue'

export function useEventListener(
  target: EventTarget,
  event: string,
  handler: EventListener
) {
  onMounted(() => {
    target.addEventListener(event, handler)
  })
  
  onUnmounted(() => {
    target.removeEventListener(event, handler)
  })
}
```

### 6.3 响应式工具

```typescript
import { ref, watch, watchEffect } from 'vue'

const count = ref(0)

// watch - 监听特定数据源
watch(count, (newValue, oldValue) => {
  console.log(`count changed from ${oldValue} to ${newValue}`)
})

// watchEffect - 自动追踪依赖
watchEffect(() => {
  console.log(`count is ${count.value}`)
})
```

---

## 7. 性能优化策略

### 7.1 路由懒加载

```typescript
// router/index.ts
const routes = [
  {
    path: '/home',
    component: () => import('@/pages/Home.vue')  // 懒加载
  }
]
```

### 7.2 组件按需导入

```vue
<script setup lang="ts">
// ✅ 按需导入
import Button from '@/components/Button.vue'
import Input from '@/components/Input.vue'

// ❌ 避免全量导入
// import * as Components from '@/components'
</script>
```

### 7.3 计算属性缓存

```typescript
import { computed } from 'vue'

// ✅ 使用计算属性（有缓存）
const filteredItems = computed(() => {
  return items.value.filter(item => item.active)
})

// ❌ 避免在模板中使用方法（无缓存）
// const getFilteredItems = () => items.value.filter(item => item.active)
```

### 7.4 v-show vs v-if

```vue
<template>
  <!-- 频繁切换使用 v-show -->
  <div v-show="isVisible">Content</div>
  
  <!-- 条件很少改变使用 v-if -->
  <div v-if="hasPermission">Admin Panel</div>
</template>
```

### 7.5 列表渲染优化

```vue
<template>
  <!-- 使用 key 优化列表渲染 -->
  <div v-for="item in items" :key="item.id">
    {{ item.name }}
  </div>
</template>
```

---

## 8. 构建配置

### 8.1 Vite 配置

```typescript
// vite.config.ts
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import path from 'path'

export default defineConfig({
  plugins: [vue()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, 'src'),
    },
  },
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          'vendor': ['vue', 'vue-router', 'pinia'],
          'reka-ui': ['reka-ui'],
        }
      }
    }
  }
})
```

### 8.2 TypeScript 配置

```json
// tsconfig.json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "preserve",
    "resolveJsonModule": true,
    "esModuleInterop": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "skipLibCheck": true,
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

---

## 9. 开发工具与调试

### 9.1 Vue DevTools

在开发环境中使用 Vue DevTools 调试：
- 组件树查看
- 状态检查
- 事件追踪
- 性能分析

### 9.2 TypeScript 类型检查

```bash
# 运行类型检查
npm run build  # 包含 vue-tsc -b
```

### 9.3 浏览器调试

```typescript
// 使用 console 调试
console.log('Debug:', value)
console.table(array)
console.time('operation')
// ... code
console.timeEnd('operation')
```

---

## 10. 最佳实践总结

### 10.1 组件开发
- ✅ 使用 TypeScript 定义清晰的接口
- ✅ Props 使用 `withDefaults` 设置默认值
- ✅ 复杂组件基于 Reka UI 封装
- ✅ 简单组件自定义实现
- ✅ 使用 `<script setup>` 语法糖

### 10.2 样式开发
- ✅ 使用 CSS 变量实现主题
- ✅ 遵循 BEM 命名规范
- ✅ 使用 `scoped` 避免样式污染
- ✅ 响应式设计优先

### 10.3 状态管理
- ✅ 组件内状态使用 `ref`/`reactive`
- ✅ 跨组件状态使用 Composables
- ✅ 全局状态预留 Pinia

### 10.4 性能优化
- ✅ 路由和组件懒加载
- ✅ 使用计算属性缓存
- ✅ 合理使用 v-show/v-if
- ✅ 列表渲染添加 key

### 10.5 代码质量
- ✅ 严格的 TypeScript 配置
- ✅ 清晰的代码注释
- ✅ 一致的命名规范
- ✅ 模块化组织代码

