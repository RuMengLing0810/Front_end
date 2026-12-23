# HTML 基本标签速查手册

> 整理时间：2026-12-21  
> 适合快速回顾与面试前温习。

---

## 一、文档骨架

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>页面标题</title>
</head>
<body>
  页面内容...
</body>
</html>
```

| 标签 | 说明 |
|------|------|
| `<!DOCTYPE html>` | HTML5 文档声明（必须写在第一行） |
| `<html>` | 根元素 |
| `<head>` | 元数据区（标题、编码、样式、脚本链接） |
| `<title>` | 浏览器标签页标题 |
| `<meta>` | 元信息（`charset` 编码、`viewport` 视口等） |
| `<body>` | 页面可见主体 |

---

## 二、文本标签

| 标签 | 用途 | 默认表现 |
|------|------|----------|
| `<h1>` ~ `<h6>` | 标题 | 粗体、独占一行、1 级最大 |
| `<p>` | 段落 | 段前段后间距 |
| `<span>` | 行内容器（无语义） | 无 |
| `<br>` | 换行（自闭合） | — |
| `<hr>` | 水平分割线 | 横线 |
| `<strong>` | 加粗 + 强调语义 | 粗体 |
| `<em>` | 斜体 + 强调语义 | 斜体 |
| `<b>` | 纯视觉效果加粗 | 粗体 |
| `<i>` | 纯视觉效果斜体 | 斜体 |
| `<u>` | 下划线 | 下划线 |
| `<del>` | 删除线 | 删除线 |
| `<sup>` | 上标 | 缩小上移 |
| `<sub>` | 下标 | 缩小下移 |
| `<blockquote>` | 长引用 | 左右缩进 |
| `<code>` | 行内代码 | 等宽字体 |
| `<pre>` | 预格式化文本 | 保留空格和换行 |

---

## 三、链接与图片

| 标签 | 用途 | 关键属性 |
|------|------|----------|
| `<a>` | 超链接 | `href="url"` 目标地址<br>`target="_blank"` 新标签页打开 |
| `<img>` | 图片（自闭合） | `src="url"` 图片路径<br>`alt="描述"` 替代文字 |

```html
<a href="https://example.com" target="_blank">点我跳转</a>
<img src="photo.jpg" alt="一张照片" />
```

---

## 四、列表

| 标签 | 用途 |
|------|------|
| `<ul>` | 无序列表（圆点标记） |
| `<ol>` | 有序列表（数字编号） |
| `<li>` | 列表项 |

```html
<ul>
  <li>红色</li>
  <li>蓝色</li>
</ul>

<ol>
  <li>第一步</li>
  <li>第二步</li>
</ol>
```

---

## 五、表格

| 标签 | 用途 |
|------|------|
| `<table>` | 表格容器 |
| `<tr>` | 表格行 |
| `<th>` | 表头单元格（默认加粗居中） |
| `<td>` | 数据单元格 |

```html
<table>
  <tr>
    <th>姓名</th>
    <th>年龄</th>
  </tr>
  <tr>
    <td>阿米娅</td>
    <td>14</td>
  </tr>
  <tr>
    <td>凯尔希</td>
    <td>不详</td>
  </tr>
</table>
```

---

## 六、表单

| 标签 | 用途 |
|------|------|
| `<form>` | 表单容器 |
| `<input>` | 输入框（自闭合） |
| `<textarea>` | 多行文本域 |
| `<select>` + `<option>` | 下拉选择框 |
| `<button>` | 按钮 |
| `<label>` | 标签（点击可聚焦对应控件） |

```html
<form>
  <label>用户名：<input type="text" placeholder="请输入" /></label>

  <label>性别：
    <select>
      <option>男</option>
      <option>女</option>
    </select>
  </label>

  <button type="submit">提交</button>
</form>
```

### `<input>` 的 type 常见值

| type | 说明 |
|------|------|
| `text` | 单行文本 |
| `password` | 密码框 |
| `email` | 邮箱 |
| `number` | 数字 |
| `checkbox` | 多选框 |
| `radio` | 单选框 |
| `file` | 文件上传 |
| `submit` | 提交按钮 |
| `reset` | 重置按钮 |

---

## 七、容器 / 语义化布局标签

| 标签 | 用途 |
|------|------|
| `<div>` | 通用块级容器（独占一行） |
| `<span>` | 通用行内容器 |
| `<header>` | 页头 / 章节头 |
| `<footer>` | 页脚 |
| `<nav>` | 导航区域 |
| `<main>` | 页面主体内容（每页唯一） |
| `<section>` | 章节 |
| `<article>` | 独立文章 |
| `<aside>` | 侧边栏 |

---

## 八、媒体与嵌入

| 标签 | 用途 |
|------|------|
| `<video>` | 视频 |
| `<audio>` | 音频 |
| `<iframe>` | 内嵌另一个页面 |

```html
<video src="movie.mp4" controls width="600"></video>
<iframe src="https://example.com" width="800" height="400"></iframe>
```

---

## 九、通用属性速查

| 属性 | 可用于 | 说明 |
|------|--------|------|
| `id="xxx"` | 任意标签 | 唯一标识（CSS `#xxx`，JS `getElementById`） |
| `class="xxx"` | 任意标签 | 分类名（CSS `.xxx`，可多个空格分隔） |
| `style="..."` | 任意标签 | 行内 CSS |
| `src="url"` | `<img>` `<video>` `<audio>` `<script>` `<iframe>` | 资源路径 |
| `href="url"` | `<a>` `<link>` | 链接目标 |
| `alt="描述"` | `<img>` | 图片替代文字 |
| `title="提示"` | 任意 | 鼠标悬停 tooltip |
| `hidden` | 任意 | 隐藏元素 |
| `lang="zh-CN"` | `<html>` | 声明语言 |

---

## 十、VS Code 快捷键提醒

| 操作 | 快捷键 |
|------|--------|
| 注释 / 取消注释 | `Ctrl + /` |
| 块注释 `<!-- -->` | `Shift + Alt + A`（Mac: `Shift + Option + A`） |
| 格式化文档 | `Shift + Alt + F` |
| 复制一行 | `Shift + Alt + ↓` |
| 移动一行 | `Alt + ↓ / ↑` |
| 多光标 | `Alt + 点击` |

---

> 以上为 HTML 最常用标签的速查总结，适合日常翻阅和快速回顾。