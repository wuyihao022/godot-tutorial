# 第六章：UI 用户界面设计

## UI 基础

### Control 节点

所有 UI 元素都继承自 **Control** 节点。

### 布局分类

**内容控件：**
- Button - 按钮
- Label - 文本
- LineEdit - 单行输入
- TextEdit - 多行输入
- CheckBox - 复选框
- Slider - 滑动条
- ProgressBar - 进度条

**布局控件：**
- Panel - 面板
- HBoxContainer - 水平盒
- VBoxContainer - 垂直盒
- GridContainer - 网格
- CenterContainer - 居中

## 基础 UI 创建

### 创建 UI 场景

1. 新建场景 → Control（根节点）
2. 设置为「全屏」模式
3. 添加子控件

### 布局示例

```gdscript
# 代码创建 UI
var panel = Panel.new()
panel.set_anchors_preset(Control.PRESET_FULL_RECT)
add_child(panel)

# 垂直盒容器
var vbox = VBoxContainer.new()
vbox.set_anchors_preset(Control.PRESET_CENTER)
vbox.position = Vector2(400, 300)
panel.add_child(vbox)

# 标签
var label = Label.new()
label.text = "Hello Godot!"
vbox.add_child(label)

# 按钮
var button = Button.new()
button.text = "点击我"
button.pressed.connect(_on_button_pressed)
vbox.add_child(button)

func _on_button_pressed() -> void:
    print("按钮被点击!")
```

## 容器 (Containers)

### HBoxContainer

水平排列子节点。

```gdscript
var hbox = HBoxContainer.new()
add_child(hbox)

# 添加按钮
var btn1 = Button.new()
btn1.text = "按钮1"
hbox.add_child(btn1)

var btn2 = Button.new()
btn2.text = "按钮2"
hbox.add_child(btn2)
```

### VBoxContainer

垂直排列子节点。

```gdscript
var vbox = VBoxContainer.new()
vbox.add_theme_constant_override("separation", 10)  # 间距
add_child(vbox)

var label = Label.new()
label.text = "标题"
vbox.add_child(label)

var button = Button.new()
button.text = "确定"
vbox.add_child(button)
```

### GridContainer

网格布局。

```gdscript
var grid = GridContainer.new()
grid.columns = 2
add_child(grid)

grid.add_child(Label.new().with_text("用户名:"))
grid.add_child(LineEdit.new())

grid.add_child(Label.new().with_text("密码:"))
var pass_edit = LineEdit.new()
pass_edit.secret = true
grid.add_child(pass_edit)
```

### PanelContainer

带背景的面板。

```gdscript
var panel = PanelContainer.new()
add_child(panel)

var label = Label.new()
label.text = "面板内容"
panel.add_child(label)
```

## 输入控件

### 按钮 (Button)

```gdscript
var btn = Button.new()
btn.text = "点击"
btn.pressed.connect(_on_click)

# 图标按钮
var icon_btn = Button.new()
icon_btn.icon = preload("res://icon.png")

# 带快捷键
btn.text = "保存 (Ctrl+S)"
btn.shortcut = Shortcut.new()
```

### 文本输入

```gdscript
# 单行输入
var line = LineEdit.new()
line.placeholder_text = "输入内容..."
line.max_length = 100
line.secret = true  # 密码模式

# 多行输入
var text = TextEdit.new()
text.text = "多行文本..."
text.line_wrapping = true
```

### 滑动条

```gdscript
# 水平滑动条
var hslider = HSlider.new()
hslider.min_value = 0
hslider.max_value = 100
hslider.value = 50
hslider.value_changed.connect(_on_value_changed)

# 垂直滑动条
var vslider = VSlider.new()
```

### 复选框

```gdscript
var checkbox = CheckBox.new()
checkbox.text = "同意条款"
checkbox.toggled.connect(_on_toggled)

func _on_toggled(is_on: bool) -> void:
    print("选中:", is_on)
```

## 样式与主题

### 设置样式

```gdscript
# 按钮样式
var style = StyleBoxFlat.new()
style.bg_color = Color(0.2, 0.2, 0.2)
style.corner_radius_top_left = 5
style.set_border_width_all(2)
style.border_color = Color(1, 1, 1)

$Button.add_theme_stylebox_override("normal", style)
```

### 使用主题资源

1. 创建 Theme 资源
2. 在主题中设置控件样式
3. 应用到 Control 节点

```gdscript
# 代码加载主题
var theme = preload("res://my_theme.tres")
$Control.theme = theme
```

## 弹窗 (Popup)

### 消息弹窗

```gdscript
# 确认对话框
var popup = AcceptDialog.new()
popup.title = "确认"
popup.dialog_text = "确定要退出吗?"
popup.ok_button_text = "确定"
popup.cancel_button_text = "取消"
add_child(popup)
popup.popup_centered()

# 等待用户响应
await popup.confirmed
print("用户点击确定")
```

### 自定义弹窗

```gdscript
var popup = PopupPanel.new()
popup.size = Vector2(300, 200)

var label = Label.new()
label.text = "自定义弹窗"
popup.add_child(label)

popup.popup_centered()
```

## 响应式 UI

### 锚点 (Anchors)

```gdscript
# 设置锚点（全屏）
control.set_anchors_preset(Control.PRESET_FULL_RECT)

# 居中
control.set_anchors_preset(Control.PRESET_CENTER)

# 自定义
control.anchor_left = 0.0
control.anchor_right = 1.0
control.anchor_top = 0.0
control.anchor_bottom = 0.5
```

### 最小尺寸

```gdscript
# 设置最小尺寸
control.custom_minimum_size = Vector2(100, 50)

# HBoxContainer 中的尺寸
var btn = Button.new()
btn.size_flags_horizontal = Control.SIZE_EXPAND_FILL
```

## UI 信号

| 信号 | 说明 |
|------|------|
| pressed | 点击 |
| toggled | 切换（复选框） |
| text_changed | 文本改变 |
| value_changed | 数值改变 |
| item_selected | 选项选中 |

## 富文本 (RichTextLabel)

```gdscript
var rich = RichTextLabel.new()
rich.bbcode_enabled = true
rich.text = "[color=red]红色[/color] [b]粗体[/b] [url=https://godotengine.org]链接[/url]"
add_child(rich)
```

## 下一章

第七章我们将学习物理系统。
