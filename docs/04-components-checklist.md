# 组件补全清单

## 已实现组件（29个）

### 表单组件（8个）

| 组件 | 状态 | 说明 |
|------|------|------|
| Button | ✅ | 按钮组件，支持多种变体和尺寸 |
| Input | ✅ | 输入框，支持多种类型和状态 |
| Label | ✅ | 表单标签 |
| Checkbox | ✅ | 复选框 |
| Radio | ✅ | 单选按钮 |
| RadioGroup | ✅ | 单选按钮组 |
| Select | ✅ | 下拉选择，基于 Reka UI |
| Combobox | ✅ | 组合框，支持搜索 |

### 反馈组件（4个）

| 组件 | 状态 | 说明 |
|------|------|------|
| Badge | ✅ | 徽章标记 |
| Alert | ✅ | 警告提示 |
| Progress | ✅ | 进度条 |
| Tabs | ✅ | 标签页切换 |

### 布局组件（2个）

| 组件 | 状态 | 说明 |
|------|------|------|
| Card | ✅ | 卡片容器 |
| Separator | ✅ | 分隔线 |

### 浮层组件（4个）

| 组件 | 状态 | 说明 |
|------|------|------|
| Dialog | ✅ | 对话框，基于 Reka UI |
| Popover | ✅ | 气泡提示，基于 Reka UI |
| Dropdown | ✅ | 下拉菜单，基于 Reka UI |
| Sheet | ✅ | 抽屉面板，基于 Reka UI |

### 高级组件（3个）

| 组件 | 状态 | 说明 |
|------|------|------|
| Command | ✅ | 命令面板，基于 Reka UI |
| Calendar | ✅ | 日历选择，基于 Reka UI |
| DataTable | ✅ | 数据表格 |

### 展示组件（8个）

| 组件 | 状态 | 说明 |
|------|------|------|

---

## 缺失组件清单

### P0 - 核心缺失（必须实现）

#### 1. Toast / Notification - 消息通知

**优先级：** 🔴 最高

**用途：** 全局消息提示，用于操作反馈

**功能需求：**
- 支持多种类型（success、error、warning、info）
- 自动关闭（可配置时长）
- 手动关闭
- 队列管理（多个通知）
- 位置配置（top、bottom、left、right）
- 动画效果

**技术要点：**
- 使用 Teleport 渲染到 body
- 队列管理（数组 + 定时器）
- 提供全局方法：`toast.success()`, `toast.error()`
- 基于 Reka UI Toast 组件

**API 设计：**
```typescript
interface ToastProps {
  title?: string
  description?: string
  type?: 'success' | 'error' | 'warning' | 'info'
  duration?: number
  closable?: boolean
  position?: 'top' | 'bottom' | 'top-right' | 'bottom-right'
}

// 使用方式
toast.success('操作成功')
toast.error('操作失败', { duration: 5000 })
```

**预计工作量：** 2天

---

#### 2. Tooltip - 工具提示

**优先级：** 🔴 高

**用途：** 鼠标悬停显示提示信息

**功能需求：**
- 支持四个方向（top、bottom、left、right）
- 延迟显示/隐藏
- 支持自定义内容
- 箭头指示器
- 跟随鼠标（可选）

**技术要点：**
- 基于 Reka UI Tooltip
- 使用 Popper.js 定位
- Portal 渲染

**API 设计：**
```typescript
interface TooltipProps {
  content: string
  placement?: 'top' | 'bottom' | 'left' | 'right'
  delay?: number
  disabled?: boolean
}
```

**使用示例：**
```vue
<Tooltip content="这是提示信息">
  <Button>悬停查看</Button>
</Tooltip>
```

**预计工作量：** 1天

---

#### 3. Switch - 开关

**优先级：** 🔴 高

**用途：** 布尔值切换控件

**功能需求：**
- 开/关状态
- 禁用状态
- 加载状态
- 尺寸变体
- 自定义颜色

**技术要点：**
- 基于 Reka UI Switch
- v-model 双向绑定
- 动画过渡

**API 设计：**
```typescript
interface SwitchProps {
  modelValue?: boolean
  disabled?: boolean
  loading?: boolean
  size?: 'sm' | 'md' | 'lg'
}

interface SwitchEmits {
  (e: 'update:modelValue', value: boolean): void
  (e: 'change', value: boolean): void
}
```

**预计工作量：** 0.5天

---

#### 4. Textarea - 多行文本框

**优先级：** 🔴 高

**用途：** 多行文本输入

**功能需求：**
- 自动高度调整
- 最大/最小行数
- 字符计数
- 错误状态
- 禁用/只读

**技术要点：**
- 扩展 Input 组件逻辑
- 自动高度：监听 input 事件调整 scrollHeight
- 字符计数：computed 计算

**API 设计：**
```typescript
interface TextareaProps {
  modelValue?: string
  placeholder?: string
  rows?: number
  maxRows?: number
  maxLength?: number
  showCount?: boolean
  disabled?: boolean
  readonly?: boolean
  error?: boolean
  errorMessage?: string
}
```

**预计工作量：** 0.5天

---

#### 5. Form - 表单容器

**优先级：** 🔴 高

**用途：** 表单验证和管理

**功能需求：**
- 表单验证规则
- 异步验证
- 错误提示
- 表单重置
- 表单提交
- 字段联动

**技术要点：**
- provide/inject 传递表单上下文
- 验证规则引擎
- 收集所有字段值
- 统一错误管理

**API 设计：**
```typescript
interface FormProps {
  model: Record<string, any>
  rules?: Record<string, ValidationRule[]>
  labelWidth?: string
  labelPosition?: 'left' | 'right' | 'top'
}

interface FormMethods {
  validate(): Promise<boolean>
  validateField(field: string): Promise<boolean>
  resetFields(): void
  clearValidate(): void
}
```

**使用示例：**
```vue
<Form :model="formData" :rules="rules">
  <FormItem label="用户名" prop="username">
    <Input v-model="formData.username" />
  </FormItem>
</Form>
```

**预计工作量：** 3天

---

### P1 - 常用组件（重要）

#### 6. Slider - 滑块

**优先级：** 🟡 中高

**用途：** 数值范围选择

**功能需求：**
- 单值/范围选择
- 步长设置
- 标记点
- 禁用状态
- 垂直/水平方向

**技术要点：**
- 基于 Reka UI Slider
- 拖拽交互
- 键盘控制

**API 设计：**
```typescript
interface SliderProps {
  modelValue?: number | [number, number]
  min?: number
  max?: number
  step?: number
  disabled?: boolean
  vertical?: boolean
  marks?: Record<number, string>
}
```

**预计工作量：** 1天

---

#### 7. Avatar - 头像

**优先级：** 🟡 中高

**用途：** 用户头像显示

**功能需求：**
- 图片头像
- 文字头像（首字母）
- 图标头像
- 尺寸变体
- 形状（圆形/方形）
- 加载失败 fallback

**技术要点：**
- 图片加载状态管理
- 文字自动提取首字母
- 背景色自动生成

**API 设计：**
```typescript
interface AvatarProps {
  src?: string
  alt?: string
  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl'
  shape?: 'circle' | 'square'
  fallback?: string
}
```

**预计工作量：** 0.5天

---

#### 8. Breadcrumb - 面包屑

**优先级：** 🟡 中

**用途：** 导航路径显示

**功能需求：**
- 路径项列表
- 自定义分隔符
- 路由集成
- 最大显示数量

**技术要点：**
- 与 Vue Router 集成
- 动态路由匹配

**API 设计：**
```typescript
interface BreadcrumbProps {
  separator?: string
  items?: BreadcrumbItem[]
}

interface BreadcrumbItem {
  label: string
  to?: string | RouteLocationRaw
}
```

**预计工作量：** 0.5天

---

#### 9. Pagination - 分页

**优先级：** 🟡 中高

**用途：** 数据分页控件

**功能需求：**
- 页码显示
- 上一页/下一页
- 跳转到指定页
- 每页数量选择
- 总数显示
- 简洁模式

**技术要点：**
- 页码计算逻辑
- 省略号显示（...）
- 边界处理

**API 设计：**
```typescript
interface PaginationProps {
  total: number
  pageSize?: number
  currentPage?: number
  pageSizes?: number[]
  simple?: boolean
  disabled?: boolean
}

interface PaginationEmits {
  (e: 'update:currentPage', page: number): void
  (e: 'update:pageSize', size: number): void
  (e: 'change', page: number): void
}
```

**预计工作量：** 1天

---

#### 10. Menu / NavigationMenu - 导航菜单

**优先级：** 🟡 中高

**用途：** 网站导航菜单

**功能需求：**
- 多级菜单
- 水平/垂直布局
- 折叠/展开
- 路由集成
- 图标支持
- 激活状态

**技术要点：**
- 基于 Reka UI NavigationMenu
- 递归组件实现多级
- 路由匹配激活状态

**API 设计：**
```typescript
interface MenuProps {
  items: MenuItem[]
  mode?: 'horizontal' | 'vertical'
  collapsed?: boolean
  defaultActive?: string
}

interface MenuItem {
  id: string
  label: string
  icon?: string
  to?: string
  children?: MenuItem[]
}
```

**预计工作量：** 2天

---

#### 11. ContextMenu - 右键菜单

**优先级：** 🟡 中

**用途：** 上下文操作菜单

**功能需求：**
- 右键触发
- 菜单项列表
- 分组/分隔符
- 子菜单
- 禁用项

**技术要点：**
- 基于 Reka UI ContextMenu
- 位置计算（避免超出视口）
- 点击外部关闭

**API 设计：**
```typescript
interface ContextMenuProps {
  items: ContextMenuItem[]
}

interface ContextMenuItem {
  label: string
  icon?: string
  disabled?: boolean
  divider?: boolean
  children?: ContextMenuItem[]
  onClick?: () => void
}
```

**预计工作量：** 1天

---

#### 12. Accordion - 手风琴

**优先级：** 🟡 中

**用途：** 可折叠内容面板

**功能需求：**
- 单个/多个展开
- 默认展开项
- 禁用项
- 动画过渡

**技术要点：**
- 基于 Reka UI Accordion
- 高度动画

**API 设计：**
```typescript
interface AccordionProps {
  items: AccordionItem[]
  multiple?: boolean
  defaultValue?: string | string[]
}

interface AccordionItem {
  id: string
  title: string
  content: string
  disabled?: boolean
}
```

**预计工作量：** 1天

---

#### 13. Skeleton - 骨架屏

**优先级：** 🟡 中

**用途：** 加载占位符

**功能需求：**
- 多种形状（文本、圆形、矩形）
- 动画效果
- 自定义尺寸
- 组合使用

**技术要点：**
- CSS 动画（shimmer 效果）
- 灵活的布局组合

**API 设计：**
```typescript
}
```

**预计工作量：** 0.5天

---

### P2 - 增强组件（可选）

#### 14. DatePicker - 日期选择器

**优先级：** 🟢 中

**用途：** 日期输入选择

**功能需求：**
- 单日期/日期范围
- 快捷选择
- 禁用日期
- 日期格式化
- 时间选择（可选）

**技术要点：**
- 基于 Calendar 组件扩展
- 日期计算库（date-fns）
- Input + Popover 组合

**预计工作量：** 2天

---

#### 15. TimePicker - 时间选择器

**优先级：** 🟢 中

**用途：** 时间输入选择

**功能需求：**
- 小时/分钟/秒选择
- 12/24小时制
- 时间范围
- 步长设置

**技术要点：**
- 滚动选择器
- 时间格式化

**预计工作量：** 1.5天

---

#### 16. ColorPicker - 颜色选择器

**优先级：** 🟢 低

**用途：** 颜色选择

**功能需求：**
- 色板选择
- HSL/RGB/HEX 输入
- 透明度调节
- 预设颜色
- 最近使用

**技术要点：**
- 颜色空间转换
- Canvas 绘制色板

**预计工作量：** 2天

---

#### 17. Upload - 文件上传

**优先级：** 🟢 中

**用途：** 文件上传

**功能需求：**
- 拖拽上传
- 多文件上传
- 文件预览
- 上传进度
- 文件类型限制
- 大小限制

**技术要点：**
- File API
- FormData
- 拖拽事件
- 进度监听

**预计工作量：** 2天

---

#### 18. Tree - 树形控件

**优先级：** 🟢 中

**用途：** 层级数据展示

**功能需求：**
- 展开/折叠
- 复选框
- 搜索过滤
- 拖拽排序
- 虚拟滚动（大数据）

**技术要点：**
- 递归组件
- 虚拟滚动优化
- 拖拽 API

**预计工作量：** 3天

---

#### 19. Transfer - 穿梭框

**优先级：** 🟢 低

**用途：** 数据转移选择

**功能需求：**
- 左右列表
- 搜索过滤
- 全选/反选
- 自定义渲染

**技术要点：**
- 双列表状态管理
- 搜索过滤逻辑

**预计工作量：** 2天

---

#### 20. Steps - 步骤条

**优先级：** 🟢 中

**用途：** 流程步骤指示

**功能需求：**
- 水平/垂直布局
- 当前步骤
- 完成/错误状态
- 可点击跳转

**技术要点：**
- 状态管理
- 连接线绘制

**预计工作量：** 1天

---

#### 21. Timeline - 时间轴

**优先级：** 🟢 低

**用途：** 时间线展示

**功能需求：**
- 时间节点
- 自定义图标
- 颜色状态
- 左右交替布局

**技术要点：**
- Flexbox 布局
- 自定义插槽

**预计工作量：** 1天

---

#### 22. Carousel - 轮播图

**优先级：** 🟢 中

**用途：** 图片/内容轮播

**功能需求：**
- 自动播放
- 指示器
- 左右切换
- 无限循环
- 触摸滑动

**技术要点：**
- Transform 动画
- 触摸事件
- 定时器管理

**预计工作量：** 2天

---

#### 23-25. 其他增强组件

- **Drawer（增强版）** - 多方向抽屉（1天）
- **Modal（增强版）** - 可拖拽模态框（2天）
- **Spin/Loading** - 加载指示器（0.5天）

---

## 实现优先级建议

### 第一批（v0.1.0 - 2026年4月）
**P0 全部（5个组件）**
- Toast / Notification
- Tooltip
- Switch
- Textarea
- Form

**预计总工作量：** 7天

---

### 第二批（v0.2.0 - 2026年5月）
**P1 前7个（7个组件）**
- Slider
- Avatar
- Breadcrumb
- Pagination
- Menu / NavigationMenu
- ContextMenu
- Accordion

**预计总工作量：** 7.5天

---

### 第三批（v0.3.0 - 2026年6月）
**P1 剩余 + P2 前5个（9个组件）**
- Skeleton
- DatePicker
- TimePicker
- ColorPicker
- Upload
- Steps
- Timeline
- Carousel
- Spin/Loading

**预计总工作量：** 12天

---

### 第四批（v0.4.0+ - 2026年7月起）
**P2 剩余组件（4个组件）**
- Tree
- Transfer
- Drawer（增强版）
- Modal（增强版）

**预计总工作量：** 8天

---

## 组件开发检查清单

每个新组件开发时需要完成：

### 代码实现
- [ ] 组件 Vue 文件
- [ ] TypeScript 类型定义
- [ ] Props 接口
- [ ] Emits 接口
- [ ] 样式实现（Sass）
- [ ] 响应式适配

### 测试
- [ ] 单元测试
- [ ] 快照测试
- [ ] 无障碍访问测试

### 文档
- [ ] API 文档
- [ ] 使用示例
- [ ] 代码演示
- [ ] 最佳实践

### 国际化
- [ ] 中文翻译
- [ ] 英文翻译

### 展示
- [ ] 分类归档

