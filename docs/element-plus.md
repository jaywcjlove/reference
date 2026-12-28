Element Plus 备忘清单
===

这是一份 [Element Plus](https://element-plus.org/zh-CN/) 的快速参考备忘单，Element Plus 是基于 [Vue 3](./vue.md) 的组件库，这里列出了安装引入、常用组件与主题定制的写法。

入门
---

### 安装

```bash
$ npm install element-plus
# or
$ yarn add element-plus
# or
$ pnpm install element-plus
```

### 完整引入

```js
import { createApp } from 'vue'
import ElementPlus from 'element-plus'
import 'element-plus/dist/index.css'
import App from './App.vue'

createApp(App).use(ElementPlus).mount('#app')
```

### 按需自动引入
<!--rehype:wrap-class=row-span-2-->

```bash
$ npm install -D unplugin-vue-components \
  unplugin-auto-import
```

```js
// vite.config.js
import { defineConfig } from 'vite'
import vue from '@vitejs/plugin-vue'
import AutoImport from 'unplugin-auto-import/vite'
import Components from 'unplugin-vue-components/vite'
import { ElementPlusResolver }
  from 'unplugin-vue-components/resolvers'

const resolvers = [ElementPlusResolver()]

export default defineConfig({
  plugins: [
    vue(),
    AutoImport({ resolvers }),
    Components({ resolvers })
  ]
})
```

### 中文语言

```js
import ElementPlus from 'element-plus'
import zhCn from 'element-plus/es/locale/lang/zh-cn'

app.use(ElementPlus, { locale: zhCn })
```

### 全局配置

```html
<el-config-provider
  :locale="zhCn"
  size="small"
  :z-index="3000"
>
  <app />
</el-config-provider>
```

### 图标

```bash
$ npm install @element-plus/icons-vue
```

```html
<script setup>
import { Edit, Search } from '@element-plus/icons-vue'
</script>

<template>
  <el-icon :size="20"><Edit /></el-icon>
  <el-button :icon="Search" circle />
</template>
```

基础组件
---

### 按钮

```html
<el-button>默认</el-button>
<el-button type="primary">主要</el-button>
<el-button type="danger" plain>朴素</el-button>
<el-button type="success" round>圆角</el-button>
<el-button type="primary" link>链接</el-button>
<el-button :loading="true">加载中</el-button>
<el-button disabled>禁用</el-button>
```

`type`：`primary`、`success`、`warning`、`danger`、`info`

### 栅格布局

```html
<!-- 每行 24 栏 -->
<el-row :gutter="20">
  <el-col :span="16">主体</el-col>
  <el-col :span="8">侧栏</el-col>
</el-row>

<el-row>
  <el-col :xs="24" :md="12">响应式</el-col>
</el-row>
```

### 页面容器

```html
<el-container>
  <el-header>头部</el-header>
  <el-container>
    <el-aside width="200px">侧栏</el-aside>
    <el-main>内容</el-main>
  </el-container>
  <el-footer>底部</el-footer>
</el-container>
```

### 响应式断点

| 属性 | 屏幕宽度 |
| :- | :- |
| `xs` | `< 768px` |
| `sm` | `≥ 768px` |
| `md` | `≥ 992px` |
| `lg` | `≥ 1200px` |
| `xl` | `≥ 1920px` |
<!--rehype:className=left-align-->

表单
---

### 输入组件
<!--rehype:wrap-class=row-span-2-->

```html
<el-input v-model="text" clearable />
<el-input v-model="pwd" type="password" show-password />
<el-input v-model="note" type="textarea" :rows="3" />
<el-input-number v-model="num" :min="1" :max="10" />

<el-select v-model="city" placeholder="请选择" filterable>
  <el-option label="上海" value="shanghai" />
  <el-option label="北京" value="beijing" />
</el-select>

<el-radio-group v-model="sex">
  <el-radio value="f">女</el-radio>
  <el-radio value="m">男</el-radio>
</el-radio-group>

<el-checkbox v-model="agree">同意</el-checkbox>
<el-switch v-model="enabled" />

<el-date-picker
  v-model="date"
  type="date"
  value-format="YYYY-MM-DD"
/>
```

### 表单校验
<!--rehype:wrap-class=col-span-2 row-span-2-->

```html
<script setup>
import { reactive, ref } from 'vue'

const formRef = ref()
const form = reactive({ name: '', email: '' })
const rules = {
  name: [
    { required: true, message: '请输入名称', trigger: 'blur' },
    { min: 3, max: 10, message: '长度为 3 到 10 个字符', trigger: 'blur' }
  ],
  email: [{ type: 'email', message: '邮箱格式不正确', trigger: 'blur' }]
}

const submit = async () => {
  // 不传回调时返回 Promise，校验失败会 reject
  const valid = await formRef.value.validate().catch(() => false)
  if (valid) console.log('提交', form)
}
</script>

<template>
  <el-form ref="formRef" :model="form" :rules="rules" label-width="80px">
    <!-- prop 必须与 form 中的字段名一致 -->
    <el-form-item label="名称" prop="name">
      <el-input v-model="form.name" />
    </el-form-item>
    <el-form-item label="邮箱" prop="email">
      <el-input v-model="form.email" />
    </el-form-item>
    <el-button type="primary" @click="submit">提交</el-button>
    <el-button @click="formRef.resetFields()">重置</el-button>
  </el-form>
</template>
```

### 自定义校验

```js
const checkAge = (rule, value, callback) => {
  if (value < 18) {
    callback(new Error('年龄必须大于等于 18'))
  } else {
    callback()
  }
}

const rules = {
  age: [{ validator: checkAge, trigger: 'blur' }]
}
```

数据展示
---

### 表格
<!--rehype:wrap-class=col-span-2 row-span-2-->

```html
<el-table
  v-loading="loading"
  :data="rows"
  row-key="id"
  stripe
  border
  height="400"
  @selection-change="(selected) => (selection = selected)"
>
  <el-table-column type="selection" width="55" />
  <el-table-column type="index" label="#" width="50" />
  <el-table-column prop="name" label="名称" sortable />
  <el-table-column prop="date" label="日期" width="180" />
  <el-table-column label="操作" fixed="right" width="160">
    <template #default="{ row, $index }">
      <el-button size="small" @click="edit(row)">编辑</el-button>
      <el-button size="small" type="danger" @click="remove($index)">删除</el-button>
    </template>
  </el-table-column>
</el-table>
```

### 分页

```html
<el-pagination
  v-model:current-page="page"
  v-model:page-size="size"
  :total="total"
  :page-sizes="[10, 20, 50]"
  layout="total, sizes, prev, pager, next"
  @change="load"
/>
```

### 标签与描述列表

```html
<el-tag type="success" closable>标签</el-tag>

<el-descriptions title="用户" :column="2" border>
  <el-descriptions-item label="姓名">
    Fred
  </el-descriptions-item>
  <el-descriptions-item label="城市">
    上海
  </el-descriptions-item>
</el-descriptions>
```

反馈
---

### 消息提示

```js
import { ElMessage, ElNotification } from 'element-plus'

ElMessage('普通消息')
ElMessage.success('保存成功')
ElMessage.error('保存失败')

ElNotification({
  title: '提示',
  message: '任务已完成',
  type: 'success',
  duration: 3000
})
```

### 确认框

```js
import { ElMessageBox } from 'element-plus'

try {
  await ElMessageBox.confirm(
    '确定删除该文件吗？', '提示', {
      confirmButtonText: '确定',
      cancelButtonText: '取消',
      type: 'warning'
    })
  // 点击了确定
} catch {
  // 点击了取消或关闭
}
```

### 加载中

```js
import { ElLoading } from 'element-plus'

const loading = ElLoading.service({
  fullscreen: true,
  text: '加载中'
})
loading.close()
```

模板中可使用指令 `v-loading="loading"`

### 对话框

```html
<el-button @click="visible = true">打开</el-button>

<el-dialog v-model="visible" title="提示" width="500">
  <span>内容</span>
  <template #footer>
    <el-button @click="visible = false">取消</el-button>
    <el-button type="primary" @click="save">
      确定
    </el-button>
  </template>
</el-dialog>
```

### 抽屉

```html
<el-drawer
  v-model="open"
  title="详情"
  direction="rtl"
  size="30%"
>
  内容
</el-drawer>
```

`direction`：`rtl`、`ltr`、`ttb`、`btt`

主题
---

### 覆盖 CSS 变量

```css
:root {
  --el-color-primary: #7c3aed;
  --el-border-radius-base: 6px;
}
```

只影响某个区域时，把变量写在对应的类名下

### 覆盖 SCSS 变量

```scss
// styles/element/index.scss
@forward 'element-plus/theme-chalk/src/common/var.scss'
with (
  $colors: (
    'primary': ('base': #7c3aed)
  )
);
```

SCSS 方式会同时生成主色的各级浅色与深色

### 暗黑模式

```js
import 'element-plus/theme-chalk/dark/css-vars.css'

// 在 html 标签上添加 dark 类名
document.documentElement.classList.toggle('dark')
```

另见
---

- [Element Plus 中文文档](https://element-plus.org/zh-CN/) _(element-plus.org)_
- [Element Plus 仓库](https://github.com/element-plus/element-plus) _(github.com)_
- [Vue 3 备忘清单](./vue.md) _(jaywcjlove.github.io)_
