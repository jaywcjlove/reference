Axios 备忘清单
===

这是一份 [Axios](https://axios-http.com/zh/) 的快速参考备忘单，Axios 是一个基于 Promise 的 HTTP 客户端，可用于浏览器和 Node.js。

入门
---

### 安装

```bash
$ npm install axios
# or
$ yarn add axios
# or
$ pnpm add axios
```

或使用 CDN：

```html
<script src="https://cdn.jsdelivr.net/npm/axios/dist/axios.min.js"></script>
```

### GET 请求
<!--rehype:wrap-class=row-span-2-->

```js
import axios from 'axios'

// 查询参数写在 params 中，会自动编码
const { data } = await axios.get('/user', {
  params: { id: 12345 }
})

// 使用 Promise
axios.get('/user?id=12345')
  .then((response) => {
    console.log(response.data)
  })
  .catch((error) => {
    console.error(error)
  })
  .finally(() => {
    // 总是会执行
  })
```

### POST 请求

```js
// 对象默认以 JSON 发送
await axios.post('/user', {
  firstName: 'Fred',
  lastName: 'Flintstone'
})
```

### 并发请求

```js
const [user, posts] = await Promise.all([
  axios.get('/user/1'),
  axios.get('/user/1/posts')
])

console.log(user.data, posts.data)
```

### 通用写法

```js
const response = await axios({
  method: 'post',
  url: '/user/12345',
  data: { firstName: 'Fred' }
})
```

### 请求方法
<!--rehype:wrap-class=col-span-2-->

| 方法 | 说明 |
| :- | :- |
| `axios.get(url, config)` | 获取资源 |
| `axios.delete(url, config)` | 删除资源，请求体写在 `config.data` |
| `axios.head(url, config)` | 只获取响应头 |
| `axios.options(url, config)` | 查询支持的方法 |
| `axios.post(url, data, config)` | 新建资源 |
| `axios.put(url, data, config)` | 整体更新 |
| `axios.patch(url, data, config)` | 部分更新 |
| `axios.postForm(url, data, config)` | 以 `multipart/form-data` 提交 |
<!--rehype:className=style-list-->

配置与响应
---

### 常用请求配置
<!--rehype:wrap-class=col-span-2 row-span-2-->

| 选项 | 说明 |
| :- | :- |
| `url` | 请求地址 |
| `method` | 请求方法，默认 `get` |
| `baseURL` | 拼接在相对 `url` 之前的地址 |
| `headers` | 自定义请求头 |
| `params` | URL 查询参数 |
| `data` | 请求体 |
| `timeout` | 超时毫秒数，默认 `0`（不超时） |
| `responseType` | `json`、`text`、`blob`、`arraybuffer`、`document`、`stream` |
| `withCredentials` | 跨域请求是否携带凭证（如 Cookie） |
| `auth` | HTTP Basic 认证 `{ username, password }` |
| `validateStatus` | 哪些状态码算成功，默认 `200` 至 `299` |
| `maxRedirects` | 最大重定向次数（仅 Node.js） |
| `proxy` | 代理服务器（仅 Node.js） |
| `signal` | 用于取消请求的 `AbortSignal` |
| `onUploadProgress` | 上传进度回调 |
| `onDownloadProgress` | 下载进度回调 |
<!--rehype:className=style-list-->

### 响应结构

| 属性 | 说明 |
| :- | :- |
| `data` | 服务器返回的数据 |
| `status` | HTTP 状态码 |
| `statusText` | HTTP 状态信息 |
| `headers` | 响应头，名称均为小写 |
| `config` | 本次请求的配置 |
| `request` | 生成此响应的请求对象 |
<!--rehype:className=left-align-->

### 配置优先级

从低到高：

- 库的默认值
- 实例的 `defaults` 属性
- 请求的 `config` 参数
<!--rehype:className=style-round-->

### 全局默认值

```js
axios.defaults.baseURL = 'https://api.example.com'
axios.defaults.timeout = 5000
axios.defaults.headers.common['X-App'] = 'web'
```

### 创建实例
<!--rehype:wrap-class=col-span-2-->

```js
const http = axios.create({
  baseURL: 'https://api.example.com',
  timeout: 5000,
  headers: { 'X-App': 'web' }
})

await http.get('/users')
// 单次请求的配置会覆盖实例默认值
await http.get('/report', { timeout: 30000 })
```

拦截器
---

### 请求拦截器

```js
http.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})
```

### 响应拦截器

```js
http.interceptors.response.use(
  // 2xx 范围内的状态码
  (response) => response.data,
  // 超出 2xx 范围的状态码
  (error) => {
    if (error.response?.status === 401) {
      location.href = '/login'
    }
    return Promise.reject(error)
  }
)
```

### 移除拦截器

```js
const id = http.interceptors.request.use(
  (config) => config
)
// 移除一个
http.interceptors.request.eject(id)
// 移除全部
http.interceptors.request.clear()
```

请求拦截器后添加的先执行，响应拦截器先添加的先执行

错误与取消
---

### 错误处理
<!--rehype:wrap-class=row-span-2-->

```js
try {
  await axios.get('/user/12345')
} catch (error) {
  if (!axios.isAxiosError(error)) throw error

  if (error.response) {
    // 服务器返回了 2xx 以外的状态码
    console.log(error.response.status)
    console.log(error.response.data)
  } else if (error.request) {
    // 请求已发出，但没有收到响应
    console.log(error.code)
  } else {
    // 设置请求时出错
    console.log(error.message)
  }
}
```

### 取消请求

```js
const controller = new AbortController()

axios.get('/search', {
  signal: controller.signal
}).catch((error) => {
  if (axios.isCancel(error)) {
    console.log('请求已取消')
  }
})

controller.abort()
```

`CancelToken` 从 v0.22.0 起已弃用

### 常见错误码

| 错误码 | 说明 |
| :- | :- |
| `ECONNABORTED` | 请求超时（默认） |
| `ERR_NETWORK` | 网络错误或被跨域策略拦截 |
| `ERR_CANCELED` | 请求已取消 |
| `ERR_BAD_REQUEST` | 状态码为 4xx |
| `ERR_BAD_RESPONSE` | 状态码为 5xx |
<!--rehype:className=left-align-->

### 自定义成功状态码

```js
axios.get('/user/12345', {
  // 小于 500 都视为成功
  validateStatus: (status) => status < 500
})
```

常见场景
---

### 提交表单

```js
// application/x-www-form-urlencoded
await axios.post('/login', new URLSearchParams({
  username: 'fred',
  password: 'secret'
}))
```

### 上传文件

```js
const form = new FormData()
form.append('file', input.files[0])

await axios.post('/upload', form, {
  onUploadProgress: ({ loaded, total }) => {
    if (total) {
      console.log(Math.round(loaded / total * 100))
    }
  }
})
```

不要手动设置 `Content-Type`，浏览器会自动添加 `boundary`

### 下载文件

```js
const { data } = await axios.get('/report.pdf', {
  responseType: 'blob'
})

const link = document.createElement('a')
link.href = URL.createObjectURL(data)
link.download = 'report.pdf'
link.click()
URL.revokeObjectURL(link.href)
```

### TypeScript
<!--rehype:wrap-class=col-span-2-->

```ts
import axios, { type AxiosResponse } from 'axios'

interface User {
  id: number
  name: string
}

const { data } = await axios.get<User>('/user/1') // data 的类型为 User
const response: AxiosResponse<User[]> = await axios.get('/users')
```

另见
---

- [Axios 中文文档](https://axios-http.com/zh/) _(axios-http.com)_
- [Axios 仓库](https://github.com/axios/axios) _(github.com)_
