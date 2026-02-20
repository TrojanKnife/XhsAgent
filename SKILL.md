---
name: xiaohongshu
description: "小红书 (Xiaohongshu/与发帖 - 通过RED) 登录浏览器自动化"
metadata: { "openclaw": { "emoji": "📕", "requires": { "tools": ["browser"] } } }
allowed-tools: ["browser", "bash", "read"]
---

# 小红书 (XiaohongShu) 浏览器自动化

使用浏览器工具自动化登录和发帖。登录方式为扫描二维码（由你发送给用户扫描）。

## 必须遵守

- 使用默认浏览器 profile（无需配置，自动使用 "openclaw"）
- 必须保存登录 cookies/state 供后续会话使用
- 必须通过截图验证每一步操作是否成功
- 登录二维码必须截图发送给用户，等待用户确认登录成功

## 工作流程

### 1. 登录流程（二维码方式）

1. 导航到 https://www.xiaohongshu.com
2. 执行 snapshot 获取页面截图
3. 点击"登录"按钮
4. 选择"二维码登录"选项（如果默认不是二维码）
5. **关键步骤**：对二维码区域进行截图，通过消息发送给用户
6. 等待用户扫描二维码并确认登录
7. 定期执行 snapshot 检查是否登录成功（可以等待几秒后检查）
8. 登录成功后，执行 `browser save-cookies` 持久化会话

### 2. 检查登录状态

每次开始新会话时：
1. 导航到 https://www.xiaohongshu.com
2. 执行 snapshot 查看页面状态
3. 如果看到用户头像/用户名，说明已登录
4. 如果看到登录按钮，说明未登录，需要重新走登录流程

### 3. 创建帖子

1. 导航到创作者中心或点击"发布"按钮
2. 等待编辑器加载
3. 添加标题
4. 添加正文内容
5. 如需要上传图片（使用文件上传）
6. 如需要添加话题标签
7. 点击发布按钮
8. 验证帖子发布成功

## 常用操作示例

### 打开小红书（使用默认 profile）

```json
{
  "action": "navigate",
  "url": "https://www.xiaohongshu.com"
}
```

### 截图查看页面状态（使用默认 profile）

```json
{
  "action": "snapshot"
}
```

### 启动浏览器

```json
{
  "action": "start"
}
```

### 点击登录按钮

```json
{
  "action": "act",
  "command": "click",
  "target": "text:登录"
}
```

### 点击二维码登录

```json
{
  "action": "act",
  "command": "click",
  "target": "text:二维码登录"
}
```

### 等待元素出现

```json
{
  "action": "wait",
  "selector": ".publish-btn"
}
```

### 点击发布按钮

```json
{
  "action": "act",
  "command": "click",
  "target": "text:发布"
}
```

### 输入文本（标题或正文）

```json
{
  "action": "act",
  "command": "type",
  "target": "div[contenteditable]",
  "text": "这里是帖子内容"
}
```

### 上传图片

```json
{
  "action": "act",
  "command": "click",
  "target": "text:添加图片"
}
```

### 保存 cookies 持久化登录状态

```json
{
  "action": "save-cookies"
}
```

## 登录二维码处理流程（关键）

1. 导航到小红书首页
2. 点击登录 -> 选择二维码登录
3. **截图二维码**：使用 snapshot 获取当前页面，二维码会显示在页面上
4. 将截图作为消息发送给用户，告知："请扫描此二维码登录小红书"
5. 等待用户确认已扫描（用户会说"已扫描"或"好了"）
6. 等待几秒后执行 snapshot 检查是否登录成功
7. 如果看到用户头像，说明登录成功，执行 save-cookies
8. 如果仍然显示二维码，重复步骤6-7（可能用户还没确认）

## 注意事项

- 无需配置 openclaw.json，默认使用 "openclaw" profile
- 小红书网页版功能有限，部分功能可能需要手机 App
- 二维码登录是最可靠的方式
- 每次操作后都应验证结果
- 使用有描述性的选择器
- 发布帖子前检查是否还有未完成的草稿
