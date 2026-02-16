# 第十章：游戏导出与发布

## 导出预设

### 创建导出预设

1. 项目 → 导出
2. 点击「添加...」
3. 选择目标平台
4. 配置导出参数

## 导出平台

### 支持的平台

| 平台 | 说明 |
|------|------|
| Windows | .exe 安装包 |
| macOS | .app / .dmg |
| Linux | AppImage / .deb |
| Android | .apk / .aab |
| iOS | .ipa |
| Web | HTML5 |

## Windows 导出

### 配置

1. 添加 Windows 导出预设
2. 设置：
   - 导出路径
   - 游戏名称
   - 图标

### 导出

```bash
# 命令行导出
godot --headless --export-release "Windows" game.exe
```

### 导出选项

| 选项 | 说明 |
|------|------|
| Export Path | 导出路径 |
| Game Name | 游戏名称 |
| Icon | 应用图标 |
| Version | 版本号 |

## macOS 导出

### 配置

1. 添加 macOS 导出预设
2. 需要 macOS 证书（发布时）
3. 设置应用图标

### 导出产物

- `.app` - 应用包
- `.dmg` - 安装镜像

## Linux 导出

### 导出格式

| 格式 | 说明 |
|------|------|
| AppImage | 便携格式 |
| .deb | Debian/Ubuntu |
| .rpm | Fedora |

## Android 导出

### 准备

1. 下载 Android SDK
2. 配置项目 → 安装 SDK
3. 设置权限

### 配置

```gdscript
# Android 配置
# 项目 → 项目设置 → Android
```

### 导出 APK

1. 添加 Android 预设
2. 配置：
   - 包名
   - 版本
   - 签名

### 权限

```xml
<!-- project.godot -->
[android]

permissions=["INTERNET", "ACCESS_NETWORK_STATE"]
```

## iOS 导出

### 要求

- macOS
- Xcode
- Apple 开发者账号

### 配置

1. 添加 iOS 预设
2. 设置：
   - Bundle Identifier
   - 应用图标
   - 启动画面

## Web 导出

### 配置

1. 添加 Web 导出预设
2. 设置导出路径

### 导出选项

| 选项 | 说明 |
|------|------|
| Extensions Support | 扩展支持 |
| V-Sync | 垂直同步 |
| Thread Support | 线程支持 |

### 发布

导出的 HTML5 文件需要 Web 服务器托管。

```bash
# 本地测试
python -m http.server 8000
```

## 资源压缩

### 纹理压缩

| 平台 | 格式 |
|------|------|
| Desktop | S3TC/BPTC |
| Mobile | ETC2/ASTC |
| Web | ETC2 |

### 音频压缩

```gdscript
# 项目设置 → 资源 → 音频
# VRAM压缩: 是
```

## 版本管理

### 版本号

```gdscript
# config/project.godot
config/version="1.0.0"

# 代码获取
var version = ProjectSettings.get_setting("config/version")
```

## 优化

### 性能优化

1. **减少 Draw Calls** - 合批渲染
2. **压缩资源** - 合理使用压缩格式
3. **优化纹理** - 使用小纹理
4. **减少节点** - 合理场景管理

### 包体大小

1. 移除不需要的资源
2. 压缩纹理
3. 使用 WebP 格式
4. 清理未使用的脚本

## 发布平台

### 游戏平台

| 平台 | 说明 |
|------|------|
| itch.io | 独立游戏 |
| Steam | PC 游戏 |
| App Store | iOS/macOS |
| Google Play | Android |
| Game Jolt | 独立游戏 |

### 注意事项

1. **测试** - 充分测试所有平台
2. **合规** - 遵守平台规则
3. **图标** - 准备各尺寸图标
4. **截图** - 准备宣传素材

## 常见问题

### 导出失败

- 检查 SDK 安装
- 查看导出日志
- 确认模板已安装

### 运行报错

- 检查依赖
- 确认资源路径
- 查看日志

## 教程总结

本教程涵盖了 Godot 游戏开发的核心内容：

1. **Godot 简介** - 引擎特点与安装
2. **编辑器界面** - 各面板功能
3. **GDScript** - 编程基础
4. **2D 开发** - 角色、地图、物理
5. **3D 开发** - 模型、光照、动画
6. **UI 设计** - 控件与布局
7. **物理系统** - 碰撞与运动
8. **动画系统** - 关键帧与混合
9. **音频系统** - 音效与音乐
10. **导出发布** - 各平台打包

---

**继续学习资源：**

- 官方文档：https://docs.godotengine.org/
- 示例项目：https://github.com/godotengine/godot-demo-projects
- Godot 中文网：https://godotengine.cn/
