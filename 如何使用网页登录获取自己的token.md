# 浏览器获取网页Token的详细教程(以Chrome为例)

本教程将指导您如何在Chrome浏览器中通过开发者工具(F12)获取网页中的token信息。以下是详细步骤：

## 简单方法：使用Console直接获取

1. 确保您已登录网站
2. 打开开发者工具(F12)
3. 切换到"Console"(控制台)标签
4. 输入以下命令之一并回车：

   ```javascript
    JSON.parse(localStorage.getItem('account_token')).account_token
   ```
# 如果控制台不能输入
## 第一步：登录目标网页

1. 打开Chrome浏览器
2. 在地址栏输入目标网站地址并访问
3. 完成正常的登录流程（输入用户名、密码等）

## 第二步：打开开发者工具

有几种方式可以打开Chrome开发者工具：
- **快捷键方式**：按下 `F12` 键 或 `Ctrl+Shift+I` (Windows) / `Cmd+Option+I` (Mac)
- **菜单方式**：
  1. 点击浏览器右上角的三个点菜单图标(⋮)
  2. 选择"更多工具" > "开发者工具"

## 第三步：切换到Application(应用程序)面板

1. 在开发者工具窗口中，找到顶部标签栏
2. 点击"Application"(中文可能是"应用程序")标签
   - 如果没看到这个标签，可能需要点击">>"图标展开更多标签

## 第四步：查找Local Storage

1. 在左侧导航栏中，找到"Storage"(存储)部分
2. 展开"Local Storage"(本地存储)
3. 点击当前网站的域名(它会显示在Local Storage下方)

## 第五步：查找token信息

1. 在右侧面板中，您会看到键值对(key-value)列表
2. 如果找到`account_token`：
   - 双击它的值(value)字段可以查看完整内容
   - 完整值是一段json，我们只需要account_token后的字段
```JSON
{"account_token":"我是account_token",
"expiry_time":"2077-01-25 20:56:20",
"nn_token":"可能是nn的token"}
```

## 第六步：填入config.ini

```markdown
# token，优先度大于密码，
# 不填会选择用户密码验证，
# 如果怕泄露密码可以自己去官网获取token
# 注意：token会过期，需要时常手动获取
account_token = <--放这里
```

## 注意事项

1. **安全性**：token相当于您的电子钥匙，不要分享给他人
2. **有效期**：token会过期，过期后需要重新获取
3. 如果找不到token，可以尝试：
   - 检查网站是否使用其他存储方式
   - 在Network(网络)标签中查看XHR请求的响应内容

-- deepseek生成