+++
date = '2026-12-11T13:39:08+08:00'
draft = false
title = '窗口管理神器：aerospace'
categories = ['效率工具', 'MacOS']
tags = ['aerospace', 'MacOS', '开源软件', '桌面管理', '窗口管理器']
+++

# 1. AeroSpace 是什么

AeroSpace 是一款运行在 macOS 上的 **类 i3 平铺（tiling）窗口管理器**，开源免费（MIT 协议），项目目前处于 Public Beta 阶段。

项目地址：[GitHub - nikitabobko/AeroSpace](https://github.com/nikitabobko/AeroSpace)

所谓「平铺」，就是让窗口自动铺满屏幕、按左右或上下分栏排列，你不用再手动拖拽边框、反复调整窗口大小。打开几个窗口，它们会自动整齐地排好。

- 窗口以一棵树形结构组织，方便拆分、合并和切换
- 键盘优先：移动焦点、调整窗口、切换工作区都靠快捷键
- 自带一套工作区（workspace）模拟，不依赖 macOS 原生的 Spaces
- 不需要关闭 SIP（系统完整性保护）
- 配置是纯文本 TOML 文件，命令行优先，方便纳入 dotfiles 统一管理

# 2. 核心特点

- **窗口自动排版**：多窗口并排时自动分栏，省去手动摆窗口的时间
- **工作区切换快**：切换没有动画，响应直接
- **可高度定制**：布局、间隙、快捷键、开机行为都能在配置文件里改
- **轻量、干净**：尽量使用 macOS 公开的辅助功能接口，不依赖私有 API 或代码注入
- **多显示器支持**：按 i3 的方式管理多个屏幕

# 3. 安装

## 3.1 Homebrew 安装（推荐）

```bash
brew install --cask nikitabobko/tap/aerospace
```

## 3.2 手动安装

1. 到 [Releases 页面](https://github.com/nikitabobko/AeroSpace/releases) 下载最新 zip
2. 解压后把 `AeroSpace.app` 放进 `/Applications`
3. （可选）把 `bin/aerospace` 加入 `$PATH`，以便在命令行中操作

# 4. 配置

## 4.1 配置文件位置

AeroSpace 会依次查找以下两个位置（两处都存在时会报错提示歧义）：

- `~/.aerospace.toml`
- `${XDG_CONFIG_HOME}/aerospace/aerospace.toml`（未设置 `XDG_CONFIG_HOME` 时默认是 `~/.config`）

## 4.2 复制默认配置

```bash
cp /Applications/AeroSpace.app/Contents/Resources/default-config.toml ~/.aerospace.toml
```

之后直接编辑 `~/.aerospace.toml` 即可。

## 4.3 常用配置项

```toml
# 键盘布局：qwerty 或 dvorak
key-mapping.preset = 'qwerty'

# 默认根容器布局：tiles（平铺）或 accordion（手风琴）
default-root-container-layout = 'tiles'

# 默认容器方向：horizontal / vertical / auto
default-root-container-orientation = 'auto'

# 窗口间隙
[gaps]
inner.horizontal = 2
inner.vertical = 2
outer.left = 2
outer.bottom = 2
outer.top = 2
outer.right = 2

# 开机自动启动
start-at-login = true
```

把工作区固定到指定显示器：

```toml
[workspace-to-monitor-force-assignment]
# 将工作区分配到特定显示器
[workspace-to-monitor-force-assignment]
1 = 'secondary'  # 次要显示器
2 = 'secondary'  # 次要显示器
3 = 'secondary'  # 次要显示器
4 = 'secondary'  # 次要显示器
5 = 'secondary'  # 次要显示器

q = 'main'  # 主显示器
w = 'main'  # 主显示器
e = 'main'  # 主显示器
r = 'main'  # 主显示器
a = 'main'  # 主显示器
s = 'main'  # 主显示器
d = 'main'  # 主显示器
f = 'main'  # 主显示器
z = 'main'  # 主显示器
x = 'main'  # 主显示器
c = 'main'  # 主显示器
```

# 5. 常用快捷键

## 5.1 焦点移动

| 快捷键 | 功能 |
|---|---|
| `alt + h` | 焦点向左 |
| `alt + j` | 焦点向下 |
| `alt + k` | 焦点向上 |
| `alt + l` | 焦点向右 |

## 5.2 移动窗口

| 快捷键 | 功能 |
|---|---|
| `alt + shift + h` | 窗口向左移 |
| `alt + shift + j` | 窗口向下移 |
| `alt + shift + k` | 窗口向上移 |
| `alt + shift + l` | 窗口向右移 |
| `alt + shift + -` | 窗口缩小 50 |
| `alt + shift + =` | 窗口放大 50 |

## 5.3 工作区管理

| 快捷键 | 功能 |
|---|---|
| `alt + 1` ~ `alt + 9` | 切换到对应数字工作区 |
| `alt + a` ~ `alt + z` | 切换到对应字母工作区 |
| `alt + shift + 1` ~ `alt + shift + 9` | 把当前窗口移到对应工作区 |
| `alt + tab` | 在最近两个工作区之间切换 |
| `alt + shift + tab` | 把工作区循环移动到下一个显示器 |

## 5.4 布局切换

| 快捷键 | 功能 |
|---|---|
| `alt + /` | 切换为 tiles 平铺布局 |
| `alt + ,` | 切换为 accordion 手风琴布局 |
| `alt + shift + ;` | 进入 service 服务模式 |

# 6. 几个实用的个性化玩法

## 6.1 让应用自动归到指定工作区

在配置文件中加入回调规则，新窗口一打开就自动移动到目标工作区：

```toml
[[on-window-detected]]
if.app-id = 'com.mitchellh.ghostty'
run = 'move-node-to-workspace T'   # T 代表 Terminal 工作区

[[on-window-detected]]
if.app-id = 'com.google.Chrome'
run = 'move-node-to-workspace W'   # W 代表浏览器工作区

[[on-window-detected]]
if.app-id = 'com.jetbrains.intellij'
run = 'move-node-to-workspace I'   # I 代表 IDE 工作区
```

macOS 上查看某个应用的 app-id：

```bash
osascript -e 'id of app "应用名称"'
```

## 6.2 为特定应用设置浮动窗口

```toml
# 所有窗口默认为浮动布局
[[on-window-detected]]
check-further-callbacks = true
run = 'layout floating'

# 只让 Chrome 浮动
[[on-window-detected]]
if.app-id = 'com.google.Chrome'
run = 'layout floating'
```

## 6.3 多显示器注意事项

AeroSpace 需要为每个显示器留出足够空间来隐藏非活动窗口，显示器排列不正确时，被隐藏的窗口可能跑到别的屏幕上。建议在系统设置中重新排列显示器，并关闭「Displays have separate Spaces」：

```bash
defaults write com.apple.spaces spans-displays -bool true && killall SystemUIServer
```

修改后重启生效。

## 6.4 用回调做自动化

```toml
# 工作区切换时执行外部命令（例如刷新状态栏）
exec-on-workspace-change = ['/bin/bash', '-c', 'sketchybar --trigger aerospace_workspace_change FOCUSED=$AEROSPACE_FOCUSED_WORKSPACE']

# 鼠标跟随焦点，自动移到当前显示器居中位置
on-focused-monitor-changed = ['move-mouse monitor-lazy-center']
```

## 6.5 服务模式（Service Mode）

服务模式是一组临时快捷键，适合做布局整理等一次性操作，执行完自动回到主模式：

```toml
[mode.service.binding]
esc = ['reload-config', 'mode main']
r = ['flatten-workspace-tree', 'mode main']  # 摊平工作区布局
f = ['layout floating tiling', 'mode main']  # 在浮动与平铺间切换
backspace = ['close-all-windows-but-current', 'mode main']  # 只保留当前窗口
```

# 7. 常见问题

**窗口无法正确显示 / 跑到别的显示器上**
多半是显示器排列不对，没有给隐藏窗口留出空间。到系统设置中重新排列显示器即可。

**切换工作区后窗口消失了**
通常是工作区与显示器的映射没配好，在配置文件中添加 `workspace-to-monitor-force-assignment`。

**快捷键按了没反应**
检查键盘布局是否和实际一致。如果用的是 Dvorak 布局，把配置里改成：

```toml
key-mapping.preset = 'dvorak'
```


**参考链接**

- 项目主页：https://github.com/nikitabobko/AeroSpace
- 官方指南：https://nikitabobko.github.io/AeroSpace/guide
- 命令参考：https://nikitabobko.github.io/AeroSpace/commands
- 周边工具：https://nikitabobko.github.io/AeroSpace/goodies

