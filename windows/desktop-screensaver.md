# Windows 屏保关闭与纯黑桌面背景

## 基本信息

- **用途：** 排查屏幕保护程序设置灰色、壁纸自动恢复，以及将桌面改为纯黑色。
- **适用系统：** Windows 10 / 11。
- **状态：** 2026-12-21 已实际验证纯黑桌面设置成功；屏保关闭及长期保持效果尚未单独确认。
- **工具：** Windows 自带注册表编辑器、控制面板、CMD。

> 修改前右键导出对应注册表项作为备份。受组织管理的电脑应先确认授权；不要修改锁屏密码等安全设置。

## 一、屏保设置与排查

按 `Win + R`，输入：

```cmd
control desk.cpl,,@screensaver
```

若可正常操作，选择“无”即可关闭屏保。若选项灰色，检查是否存在策略限制。

按 `Win + R`，输入 `regedit`，定位：

```text
HKEY_CURRENT_USER\Software\Policies\Microsoft\Windows\Control Panel\Desktop
```

| 值名 | 作用 |
|---|---|
| `ScreenSaveActive` | `1` 启用屏保，`0` 禁用屏保 |
| `SCRNSAVE.EXE` | 指定屏保程序路径 |
| `ScreenSaveTimeOut` | 等待时间（秒） |
| `ScreenSaverIsSecure` | 恢复时是否要求身份验证，保留原设置 |

在获得授权的前提下，可将 `ScreenSaveActive` 的字符串值设为 `0`。如果由域策略或 MDM 管理，应由管理员调整策略；手动更改可能在策略刷新后恢复。

普通用户配置位于：

```text
HKEY_CURRENT_USER\Control Panel\Desktop
```

策略配置优先于普通用户配置。

## 二、设置纯黑桌面（已验证）

1. 打开 `regedit`，进入：

   ```text
   HKEY_CURRENT_USER\Control Panel\Colors
   ```

2. 找到 `Background`，如果不存在，右键空白处 → 新建 → 字符串值（`REG_SZ`），名称为 `Background`。
3. 将其数值数据设置为 `0 0 0`（RGB 纯黑，三个数字之间用空格隔开）。
4. 在以下路径找到 `Wallpaper` 并将其数值数据清空：

   ```text
   HKEY_CURRENT_USER\Control Panel\Desktop
   ```

5. 注销 Windows 账户并重新登录，使设置生效。

也可以优先尝试 Windows 设置：`Win + R` → `ms-settings:personalization-background` → 纯色 → 黑色。

## 三、壁纸自动恢复时的排查

检查策略路径：

```text
HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Policies\System
```

- `Wallpaper`：策略指定的壁纸文件路径。
- `WallpaperStyle`：壁纸显示方式。

可在 CMD 中进行只读查询：

```cmd
reg query "HKCU\Software\Policies\Microsoft\Windows\Control Panel\Desktop"
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\System"
gpresult /r
```

其他排查入口（`Win + R`）：

- `taskschd.msc`：任务计划程序。
- `services.msc`：后台服务。
- `taskmgr`：任务管理器中的启动应用。

如果壁纸再次恢复，可能是域组策略、MDM 或其他后台程序定期设置；不代表黑色背景的注册表值无效。若是强制管理策略，联系管理员调整。

## 参考资料

- [Microsoft Learn：ADMX_ControlPanelDisplay Policy CSP](https://learn.microsoft.com/windows/client-management/mdm/policy-csp-admx-controlpaneldisplay)
- [Microsoft Learn：SCRNSAVE.EXE](https://learn.microsoft.com/en-us/windows/win32/devnotes/scrnsave-exe)

## 更新记录

- 2026-12-21：新增屏保和纯黑背景配置记录；实际确认纯黑设置成功。
