# Tabsule Privacy Policy / 隐私政策

**Effective Date / 生效日期**: 2026-12-29

---

## English

Tabsule ("the Extension") is a 100% local-first browser extension designed to help you organize, search, and back up your browser tabs and sessions.

### 1. Data Collection & Transmission
- **We collect NO personal data.**
- **We operate NO backend servers.**
- All saved tabs, tab groups, personal notes, settings, and compressed Time Machine snapshots are stored **exclusively on your local device** inside your browser's `IndexedDB`.
- Tabsule does **not** transmit, sell, share, or upload your browsing data, URLs, titles, or usage analytics to any third party.

### 2. Local Folder Backup (Optional)
- If you explicitly choose to link a local directory via the browser's `File System Access API`, backup files (`tabsule-latest.json` and daily archives) are written directly from your browser to the folder you selected on your own computer. Tabsule has no access to any other files or folders.

### 3. Permissions Used
- `tabs`: To read tab URLs and titles when you explicitly capture a window and to restore tabs when requested.
- `tabGroups`: To preserve and restore native tab group names, colors, collapsed state, and order.
- `contextMenus`: To display right-click shortcuts on the extension toolbar icon.
- `sidePanel`: To open Tabsule inside the browser's native Side Panel.
- `favicon`: To render website icons natively using the browser's local `_favicon` API without saving icon images into the database.

### 4. Contact
If you have any questions about this Privacy Policy, please contact the developer via the support email or repository URL listed on the Microsoft Edge Add-ons store page.

---

## 简体中文

Tabsule（以下简称“本扩展”）是一款 100% 纯本地运行的浏览器扩展，用于整理、检索和备份你的浏览器标签页与会话。

### 1. 数据收集与传输
- **本扩展不收集任何个人数据。**
- **本扩展不运营任何后端服务器。**
- 所有保存的标签页、标签组、个人备注、偏好设置及 LZ4 时光机压缩快照均**仅存储在你本地设备的浏览器 `IndexedDB` 中**。
- 本扩展**不会**向任何第三方传输、出售、共享或上传你的浏览记录、URL、页面标题或任何使用统计数据。

### 2. 本地目录自动备份（可选）
- 若你主动通过浏览器的 `File System Access API` 绑定本地文件夹，备份文件（`tabsule-latest.json` 与每日归档文件）仅由浏览器直接写入你授权的目录；本扩展无法访问其他任何文件或文件夹。

### 3. 权限说明
- `tabs`：在你主动执行收纳或恢复时读取/打开标签页。
- `tabGroups`：保留并原样恢复原生标签组的名称、颜色、折叠状态与顺序。
- `contextMenus`：在扩展图标右键菜单中提供快捷操作入口。
- `sidePanel`：支持在浏览器原生侧边栏中打开 Tabsule。
- `favicon`：直接通过浏览器本地 `_favicon` 接口显示网站图标，不向数据库存储图标图片。

### 4. 联系方式
如对本隐私政策有任何疑问，请通过 Microsoft Edge Add-ons 商店详情页公布的支持邮箱或项目主页联系开发者。
