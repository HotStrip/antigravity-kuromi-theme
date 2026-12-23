# Kuromi Theme for Antigravity

库洛米（Kuromi）UI 主题插件，包含**深色（纯黑背景）**与**浅色（奶油淡紫）**双模式配色、紫粉系语法高亮，以及首页库洛米角色插画壁纸。

## 预览内容
- `themes/kuromi-dark.json`：纯黑背景 `#000000` + 粉色骷髅主色 `#f472b6`
- `themes/kuromi-light.json`：奶油淡紫背景 `#f8f3fc` + 皇家紫主色 `#9333ea`
- `assets/kuromi-home-dark.jpg` / `assets/kuromi-home-light.jpg`：首页库洛米角色壁纸

## 安装方法

### Windows (PowerShell)
```powershell
git clone https://github.com/HotStrip/antigravity-kuromi-theme.git "$env:USERPROFILE\.gemini\config\plugins\kuromi-theme"
```

### macOS / Linux
```bash
git clone https://github.com/HotStrip/antigravity-kuromi-theme.git ~/.gemini/config/plugins/kuromi-theme
```

> 克隆完成后，主题会自动加载；也可以在 Antigravity 插件管理中确认已启用 **Kuromi**。

## 使用方法
1. 打开 **Kuromi** 主题卡片，在 **Themes** 下点击 **Apply**。
2. 打开 **New chat**（首页）即可看到库洛米角色壁纸。
3. 随时可在 **Settings > Appearance > Preset** 中切换深色 / 浅色模式或恢复为 `Default`。

## 更新
```bash
# macOS / Linux
git -C ~/.gemini/config/plugins/kuromi-theme pull
```
```powershell
# Windows (PowerShell)
git -C "$env:USERPROFILE\.gemini\config\plugins\kuromi-theme" pull
```
