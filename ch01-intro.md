# 第一章：Godot 引擎简介

## 什么是 Godot？

Godot 是一个**免费、开源**的 2D 和 3D 游戏引擎，由 Juan Linietsky 和 Ariel Manzur 于 2007 年开发，目前由 Godot 社区维护。

**官网：** https://godotengine.org/

## Godot 的特点

### ✅ 优点
- **完全免费** - 无任何商业授权费用
- **开源** - 源码可见，可自由修改
- **轻量级** - 安装包仅约 100MB
- **跨平台** - 支持 Windows、Mac、Linux、Android、iOS、Web
- **节点系统** - 独特的场景树结构，易于理解和组织
- **GDScript** - 类似 Python 的脚本语言，上手简单

### ⚠️ 缺点
- 3D 渲染效果不如 Unity/UE
- 社区规模较小，资源相对较少
- 商业游戏市场份额低

## Godot 版本

| 版本 | 特点 |
|------|------|
| Godot 3.x | 稳定版，功能完善 |
| Godot 4.x | 最新版，性能更好，支持 Vulkan，新增功能 |

**推荐：新手使用 Godot 4.x**

## 安装 Godot

### Windows
1. 打开 https://godotengine.org/download/windows
2. 下载 `.exe` 安装包（选择 .NET 或 Standard 版本）
3. 运行安装即可

### macOS
```bash
# 使用 Homebrew
brew install --cask godot
```

### Linux
```bash
# Ubuntu/Debian
sudo apt install godot

# 或下载 AppImage
chmod +x Godot_v4.x-stable_linux.x86_64.zip
./Godot_v4.x-stable_linux.x86_64.zip
```

## 创建第一个项目

1. 打开 Godot
2. 点击「New Project」
3. 输入项目名称，选择保存路径
4. 点击「Create & Edit」

## 项目结构

```
MyGame/
├── project.godot        # 项目配置文件
├── icon.svg            # 项目图标
├── scenes/             # 场景文件
├── scripts/            # 脚本文件
├── resources/          # 资源文件
└── export/             # 导出版本
```

## 下一章

第二章我们将介绍 Godot 编辑器的界面布局。
