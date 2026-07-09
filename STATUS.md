# 任务：文件夹 Shift+右键菜单添加管理员 PowerShell

## 目标
在 Windows 文件夹的 Shift+右键（扩展）菜单中添加"以管理员身份打开 PowerShell"选项。

## 实现方式
通过注册表向以下位置添加 Extended 上下文菜单项：
- `HKCR\Directory\shell` — 右键点击文件夹
- `HKCR\Directory\Background\shell` — 右键点击文件夹空白处
- `HKCR\Drive\shell` — 右键点击驱动器

## 当前状态
✅ 已完成并验证

## 测试结果
- ✅ 注册表项导入成功（3个位置均已确认）
- ✅ 命令语法验证通过
- ✅ 路径参数传递正确

## 文件
- `add-powershell-admin.reg` — 添加菜单项（双击导入）
- `remove-powershell-admin.reg` — 移除菜单项

## 使用方法
直接生效，无需重启。在任意文件夹上按住 Shift + 右键，即可看到"Open PowerShell here as Administrator"选项。

## 技术细节
- 使用 `Start-Process -Verb RunAs` 触发 UAC 提权
- `Extended` 字符串值使菜单项仅在 Shift+右键时显示
- `HasLUAShield` 显示 UAC 盾牌图标
- `%V` / `%1` 传递当前文件夹路径

## 下一步
无
