# Outlook PDF 批量导出器（个人 Outlook.com）

## 文件说明
- `index.html`：手机浏览器运行的导出网页。
- 本工具通过 Microsoft Graph 读取邮件 PDF 附件，在当前浏览器内生成 ZIP。

## 重要说明
- 只支持个人 Microsoft 账号（如 @outlook.com）。
- 只请求 delegated `Mail.Read`；不要添加 `Mail.Send`、`Mail.ReadWrite` 或 Application permissions。
- 只导出文件名以 `.pdf` 结尾的普通附件，不会智能判断它是否为发票。
- 遍历 Graph 可访问的邮箱文件夹及其子文件夹；不包括 PST 本地文件、永久删除邮件、Graph 未暴露的独立在线存档。
- iPhone Safari 长时间运行可能被系统暂停。请保持网页前台，建议先小批量测试。
- 每 30 个 PDF 生成一个 ZIP。ZIP 需逐个下载到 iPhone「文件」App，再从分享菜单发到微信。
- 邮件与附件不会提交到 GitHub。GitHub 仓库中的网页源代码是公开的；绝不要提交密码、Client Secret、访问令牌、邮件或 PDF。

## A. 上传到 GitHub Pages（手机可操作）
1. 登录 GitHub，创建一个新仓库，例如 `outlook-invoice-exporter`。
2. 建议选择 Public（免费 GitHub Pages 对公开仓库可用）。
3. 在仓库主页选择 Add file → Upload files。
4. 上传 `index.html`（README 可一起上传），点击 Commit changes。
5. 进入仓库 Settings → Pages。
6. Build and deployment 选择 Deploy from a branch；Branch 选 `main`，文件夹选 `/(root)`，Save。
7. 等待发布，打开页面给出的地址，通常类似 `https://你的用户名.github.io/outlook-invoice-exporter/`。

## B. 在 Microsoft 注册应用
1. 打开 https://entra.microsoft.com/ ，登录个人 Microsoft 账号。
2. 进入 Identity → Applications → App registrations → New registration。
3. 名称填写 `Outlook Invoice Exporter`。
4. Supported account types 选择 `Personal Microsoft accounts only`。
5. 先完成注册。
6. 进入 Authentication → Add a platform → Single-page application (SPA)。
7. Redirect URI 填写 GitHub Pages 完整网址，必须包含仓库路径和末尾 `/`，例如 `https://你的用户名.github.io/outlook-invoice-exporter/`。
8. 进入 API permissions → Add a permission → Microsoft Graph → Delegated permissions，只添加 `Mail.Read`。
9. 回到 Overview 复制 Application (client) ID。

## C. 首次使用
1. 打开 GitHub Pages 网页。
2. 粘贴 Client ID，点击「保存 ID」。
3. 点击「连接 Outlook」，登录自己的 `@outlook.com` 邮箱并同意只读邮件权限。
4. 点击「开始扫描」，保持 Safari 在前台。
5. 扫描完成后逐个点击 ZIP 下载链接；在 iPhone 下载提示中选择保存到「文件」。
6. 在「文件」App 中找到 ZIP，通过分享菜单发送到微信。

## 撤销授权
可在 Microsoft 账号的应用权限管理页面撤销授权：https://account.live.com/consent/Manage
