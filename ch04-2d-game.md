# 第四章：2D 游戏开发

## 2D 节点类型

### 基础节点

| 节点 | 用途 |
|------|------|
| Node2D | 2D 基础节点 |
| Sprite2D | 显示图片 |
| AnimatedSprite2D | 动画精灵 |
| Label | 文本显示 |
| Button | 按钮 |

### 物理节点

| 节点 | 用途 |
|------|------|
| StaticBody2D | 静态刚体（墙壁、地板） |
| RigidBody2D | 物理模拟刚体 |
| CharacterBody2D | 角色控制刚体 |
| Area2D | 区域检测 |

### 地图节点

| 节点 | 用途 |
|------|------|
| TileMap | 瓦片地图 |
| TileSet | 瓦片集 |

## 创建 2D 角色

### 1. 创建角色场景

1. 新建场景 → 选择 CharacterBody2D
2. 添加子节点：
   - CollisionShape2D（碰撞体）
   - Sprite2D（图片）
   - AnimationPlayer（动画）

### 2. 添加碰撞体

```gdscript
# 在 CollisionShape2D 的 Shape 属性选择
# - RectangleShape2D 矩形
# - CircleShape2D 圆形
# - CapsuleShape2D 胶囊形
```

### 3. 角色移动脚本

```gdscript
extends CharacterBody2D

const SPEED = 300.0
const JUMP_VELOCITY = -400.0

# 获取重力
var gravity = ProjectSettings.get_setting("physics/2d/default_gravity")

func _physics_process(delta: float) -> void:
    # 重力
    if not is_on_floor():
        velocity.y += gravity * delta
    
    # 获取输入方向
    var direction = Input.get_axis("ui_left", "ui_right")
    
    # 移动
    if direction:
        velocity.x = direction * SPEED
    else:
        velocity.x = move_toward(velocity.x, 0, SPEED)
    
    # 跳跃
    if Input.is_action_just_pressed("ui_accept") and is_on_floor():
        velocity.y = JUMP_VELOCITY
    
    # 应用移动
    move_and_slide()

func _ready() -> void:
    print("角色初始化完成")
```

## 输入映射

### 设置输入

1. 项目 → 项目设置 → 输入映射
2. 添加新动作（如 `move_left`）
3. 绑定按键（键盘/手柄）

### 代码中检测输入

```gdscript
# 检测按键按下（每帧）
if Input.is_action_pressed("ui_right"):
    print("按住右键")

# 检测按键点击（一次）
if Input.is_action_just_pressed("ui_accept"):
    print("按下确认键")

# 检测按键释放
if Input.is_action_just_released("ui_cancel"):
    print("释放取消键")

# 模拟按键（用于测试）
Input.action_press("ui_right")
Input.action_release("ui_right")
```

## 瓦片地图 (TileMap)

### 创建 TileSet

1. 创建 TileMap 节点
2. 在 TileMap 面板点击「新建 TileSet」
3. 导入瓦片图片
4. 在图片上绘制碰撞区域

### 使用 TileMap

```gdscript
# 设置单个瓦片
$TileMap.set_cell(0, Vector2i(5, 3), 0, Vector2i(0, 0))

# 获取瓦片
var tile = $TileMap.get_cell_source_id(0, Vector2i(5, 3))

# 坐标转换
var world_pos = $TileMap.map_to_world(grid_pos)
var grid_pos = $TileMap.world_to_map(world_pos)
```

## 粒子效果

### 创建粒子

1. 添加 GPUParticles2D 节点
2. 设置以下属性：

| 属性 | 说明 |
|------|------|
| Amount | 粒子数量 |
| Lifetime | 粒子存活时间 |
| Process Material | 粒子材质 |
| Texture | 粒子纹理 |

### 粒子材质配置

```gdscript
# 创建粒子材质
var material = ParticleProcessMaterial.new()
material.direction = Vector3(0, -1, 0)  # 向上
material.spread = 15  # 扩散角度
material.gravity = Vector3(0, 98, 0)  # 重力
material.initial_velocity_min = 100
material.initial_velocity_max = 200
material.scale_min = 0.5
material.scale_max = 1.0

$Particles2D.process_material = material
```

## 摄像机 (Camera2D)

### 添加摄像机

1. 添加 Camera2D 节点
2. 设置以下属性：

| 属性 | 说明 |
|------|------|
| Position Smoothing | 位置平滑 |
| Zoom | 缩放 |
| Limit Left/Right | 边界限制 |

### 跟随角色

```gdscript
extends Camera2D

@export var target: Node2D

func _process(delta: float) -> void:
    if target:
        global_position = global_position.lerp(target.global_position, 5 * delta)
```

## 2D 光照

### 添加光照

1. 添加 Node2D 作为光源容器
2. 添加 OmniLight2D（点光源）或 DirectionalLight2D（方向光）
3. 添加 LightOccluder2D 制作阴影

```gdscript
# 控制光照
$Light2D.energy = 0.5  # 亮度 0-1
$Light2D.color = Color(1, 0.5, 0)  # 橙色光
```

## 动画 (AnimatedSprite2D)

### 配置动画

1. 添加 AnimatedSprite2D
2. 在 SpriteFrames 面板创建动画
3. 添加帧（图片）

### 播放动画

```gdscript
# 播放动画
$AnimatedSprite2D.play("walk")

# 暂停
$AnimatedSprite2D.playing = false

# 停止
$AnimatedSprite2D.stop()

# 播放并等待
await $AnimatedSprite2D.animation_finished

# 获取动画状态
if $AnimatedSprite2D.animation == "walk":
    print("正在行走")
```

## 碰撞检测

### Area2D 检测

```gdscript
# 连接信号
func _ready() -> void:
    $Area2D.body_entered.connect(_on_body_entered)
    $Area2D.body_exited.connect(_on_body_exited)

func _on_body_entered(body: Node) -> void:
    print("进入:", body.name)

func _on_body_exited(body: Node) -> void:
    print("离开:", body.name)
```

### 碰撞层

```gdscript
# 设置碰撞层（自己的层）
collision_layer = 1  # 第1层

# 设置碰撞掩码（要检测的层）
collision_mask = 2  # 检测第2层

# 代码检测
if body.is_in_group("enemies"):
    print("敌人!")
```

## 下一章

第五章我们将学习 3D 游戏开发。
