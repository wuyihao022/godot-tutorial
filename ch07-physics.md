# 第七章：物理系统

## 物理引擎

Godot 内置物理引擎，支持 2D 和 3D 物理。

### 物理节点分类

| 2D | 3D | 说明 |
|----|----|------|
| StaticBody2D | StaticBody3D | 静态刚体 |
| RigidBody2D | RigidBody3D | 动态刚体 |
| CharacterBody2D | CharacterBody3D | 角色控制 |
| Area2D | Area3D | 区域检测 |

## 碰撞体 (CollisionShape)

### 2D 碰撞形状

```gdscript
# 矩形
var rect = RectangleShape2D.new()
rect.size = Vector2(32, 32)

# 圆形
var circle = CircleShape2D.new()
circle.radius = 16

# 胶囊
var capsule = CapsuleShape2D.new()
capsule.radius = 8
capsule.height = 32

# 多边形
var polygon = PolygonShape2D.new()
polygon.points = PackedVector2Array([...])
```

### 碰撞层与掩码

```gdscript
# collision_layer: 自己的层（被谁检测）
# collision_mask: 要检测的层（检测谁）

# 层设置
body.collision_layer = 1  # 第1层
body.collision_mask = 2  # 检测第2层

# 组合
body.collision_layer = 1 | 4  # 第1和第4层
body.collision_mask = 2 | 8   # 检测第2和第8层
```

## StaticBody

静态刚体，不受物理力影响，用于墙壁、地板。

```gdscript
var static = StaticBody2D.new()

# 添加碰撞形状
var shape = CollisionShape2D.new()
shape.shape = RectangleShape2D.new()
static.add_child(shape)

# 添加图形（可选）
var sprite = Sprite2D.new()
sprite.texture = load("res://wall.png")
static.add_child(sprite)
```

## RigidBody

物理模拟刚体，受重力、碰撞力影响。

### 属性

| 属性 | 说明 |
|------|------|
| Mass | 质量 |
| Gravity Scale | 重力倍数 |
| Linear Damping | 线性阻尼 |
| Angular Damping | 角阻尼 |
| Can Sleep | 是否休眠 |

### 代码控制

```gdscript
extends RigidBody2D

func _ready() -> void:
    # 唤醒刚体
    awake = true
    
    # 应用脉冲
    apply_central_impulse(Vector2(100, 0))
    
    # 应用力
    apply_force(Vector2(50, 0))

func _on_body_entered(body: Node) -> void:
    # 碰撞检测
    print("碰撞:", body.name)
```

### 模式

```gdscript
# 刚体模式
rigid_body.mode = RigidBody2D.MODE_RIGID  # 默认
rigid_body.mode = RigidBody2D.MODE_CHARACTER  # 角色模式
rigid_body.mode = RigidBody2D.MODE_KINEMATIC  # 运动学
rigid_body.mode = RigidBody2D.MODE_STATIC  # 静态
```

## CharacterBody

角色控制刚体，手动控制移动。

### 2D 角色

```gdscript
extends CharacterBody2D

const SPEED = 300.0

func _physics_process(delta: float) -> void:
    var direction = Input.get_axis("ui_left", "ui_right")
    
    velocity.x = direction * SPEED
    
    # 移动并处理碰撞
    move_and_slide()
    
    # 检测碰撞
    for i in get_slide_collision_count():
        var collision = get_slide_collision(i)
        print("碰撞:", collision.get_collider().name)
```

### 跳跃与重力

```gdscript
extends CharacterBody2D

var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")
var jump_velocity = -400.0
var is_on_ground = false

func _physics_process(delta: float) -> void:
    # 应用重力
    if not is_on_floor():
        velocity.y += gravity * delta
    
    # 地面检测
    is_on_floor()
    
    # 跳跃
    if Input.is_action_just_pressed("ui_accept") and is_on_floor():
        velocity.y = jump_velocity
    
    move_and_slide()
```

## Area

区域检测，触发事件但不产生物理碰撞。

### 2D Area

```gdscript
extends Area2D

func _ready() -> void:
    # 连接信号
    body_entered.connect(_on_body_entered)
    body_exited.connect(_on_body_exited)

func _on_body_entered(body: Node) -> void:
    if body.name == "Player":
        print("玩家进入区域")

func _on_body_exited(body: Node) -> void:
    print("离开:", body.name)
```

### 区域重叠

```gdscript
# 检测重叠
func _process(delta: float) -> void:
    var bodies = get_overlapping_bodies()
    for body in bodies:
        if body.is_in_group("enemies"):
            print("附近有敌人")
```

## 射线检测 (RayCast)

### 2D 射线

```gdscript
extends Node2D

@onready var ray = $RayCast2D

func _physics_process(delta: float) -> void:
    if ray.is_colliding():
        var collider = ray.get_collider()
        print("检测到:", collider.name)
        
        # 获取碰撞点
        var point = ray.get_collision_point()
        print("位置:", point)
```

### 射线属性

```gdscript
# 启用/禁用
ray.enabled = true

# 设置目标位置（相对）
ray.target_position = Vector2(100, 0)

# 排除特定对象
ray.add_exception(self)
```

## 碰撞回调

### 碰撞信号

```gdscript
# RigidBody 碰撞信号
rigid_body.body_entered.connect(_on_body_entered)
rigid_body.body_exited.connect(_on_body_exited)

# 参数
func _on_body_entered(body: Node) -> void:
    print("碰撞:", body.name)
```

### 物理材质

```gdscript
# 创建物理材质
var physics_material = PhysicsMaterial.new()
physics_material.friction = 0.5  # 摩擦力
physics_material.bounce = 0.5   # 弹性

body.physics_material_override = physics_material
```

## Jolt 物理

Godot 4 支持 Jolt 物理引擎，性能更好。

### 安装

1. 下载 Jolt 扩展
2. 放入项目目录
3. 在项目设置启用

### 配置

```gdscript
# 项目设置
# 物理 → 引擎 → Jolt Physics
```

## 物理调试

### 显示碰撞

```gdscript
# 项目设置 → 调试 → 显示碰撞
# 或代码
PhysicsServer2D.set_active(true)
```

## 下一章

第八章我们将学习动画系统。
