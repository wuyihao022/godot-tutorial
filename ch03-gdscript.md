# 第三章：GDScript 脚本编程基础

## 什么是 GDScript？

GDScript 是 Godot 内置的脚本语言，语法类似 Python，专门为游戏开发设计。

**特点：**
- 类似 Python，易学易用
- 完全集成到 Godot
- 静态类型支持（可选）
- 协程支持

## 第一个脚本

### 创建脚本

1. 在场景面板选择节点
2. 点击检查器面板的「Script」属性
3. 点击「新建脚本」
4. 输入脚本名称

### 脚本结构

```gdscript
extends Node

# 变量声明
var speed: int = 100
var health: float = 100.0
var name: String = "Player"
var is_alive: bool = true

# 常量
const MAX_SPEED = 500
const GRAVITY = 9.8

# 节点引用
@onready var sprite: Sprite2D = $Sprite2D

func _ready() -> void:
    """节点进入场景时调用"""
    print("游戏开始!")
    health = 100

func _process(delta: float) -> void:
    """每帧调用"""
    # 移动逻辑
    position.x += speed * delta

func _physics_process(delta: float) -> void:
    """物理每帧调用"""
    pass
```

## 基础语法

### 变量和数据类型

```gdscript
# 基础类型
var num: int = 42
var decimal: float = 3.14
var text: String = "Hello"
var is_true: bool = true

# 数组
var fruits: Array = ["apple", "banana", "orange"]
var numbers: Array = [1, 2, 3, 4, 5]

# 字典
var player: Dictionary = {
    "name": "Tom",
    "level": 5,
    "hp": 100
}

# 向量
var pos2d: Vector2 = Vector2(100, 200)
var pos3d: Vector3 = Vector3(1, 2, 3)
```

### 条件语句

```gdscript
var health: int = 50

if health > 80:
    print("状态良好")
elif health > 50:
    print("状态一般")
else:
    print("状态危险")

# 三元运算符
var status: String = "生还" if health > 0 else "死亡"
```

### 循环

```gdscript
# for 循环
for i in range(5):
    print(i)  # 0, 1, 2, 3, 4

for fruit in ["apple", "banana"]:
    print(fruit)

# while 循环
var count: int = 0
while count < 5:
    count += 1
    print(count)

# 跳出循环
for i in range(10):
    if i == 5:
        break
    print(i)
```

### 函数

```gdscript
# 无返回值
func greet(name: String) -> void:
    print("你好, " + name)

# 有返回值
func add(a: int, b: int) -> int:
    return a + b

# 默认参数
func say(message: String, times: int = 1) -> void:
    for i in range(times):
        print(message)

# 可变参数
func sum_numbers(base: int, *numbers) -> int:
    var total = base
    for n in numbers:
        total += n
    return total
```

## 节点操作

### 获取节点

```gdscript
# 根据路径获取
var sprite: Sprite2D = $Sprite2D
var sprite: Sprite2D = get_node("Sprite2D")

# 相对路径
var child: Node = $"../OtherNode/Child"

# 从父节点获取
var parent: Node = get_parent()

# 查找子节点
var found: Node = find_child("Sprite2D")
```

### 节点信号

```gdscript
# 连接信号（编辑器方式）
# 节点 → 节点面板 → 节点 → 信号

# 代码连接
func _ready() -> void:
    $Button.pressed.connect(_on_button_pressed)

func _on_button_pressed() -> void:
    print("按钮被点击!")
```

### 实例化场景

```gdscript
# 预加载场景
var bullet_scene = preload("res://scenes/Bullet.tscn")

func shoot() -> void:
    var bullet = bullet_scene.instantiate()
    bullet.position = position
    add_child(bullet)
```

## 游戏循环

| 函数 | 调用时机 | 用途 |
|------|----------|------|
| `_ready()` | 节点进入场景 | 初始化 |
| `_process(delta)` | 每帧 | 游戏逻辑 |
| `_physics_process(delta)` | 物理每帧 | 物理计算 |
| `_input(event)` | 输入事件 | 处理输入 |
| `_exit_tree()` | 节点退出场景 | 清理 |

## 常用内置函数

```gdscript
# 随机数
var num = randi()  # 0-2^31
var num = randf()  # 0.0-1.0
var num = randf_range(1, 10)  # 1-10

# 计时器
await get_tree().create_timer(2.0).timeout

# 场景切换
get_tree().change_scene_to_file("res://scenes/Game.tscn")

# 打印调试
print("调试信息")
print_rich("[color=red]红色文字[/color]")
```

## 下一章

第四章我们将学习 2D 游戏开发。
