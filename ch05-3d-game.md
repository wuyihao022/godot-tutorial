# 第五章：3D 游戏开发

## 3D 节点类型

### 基础节点

| 节点 | 用途 |
|------|------|
| Node3D | 3D 基础节点 |
| MeshInstance3D | 显示 3D 模型 |
| DirectionalLight3D | 方向光 |
| OmniLight3D | 点光源 |
| SpotLight3D | 聚光灯 |
| Camera3D | 3D 摄像机 |

### 物理节点

| 节点 | 用途 |
|------|------|
| StaticBody3D | 静态刚体 |
| RigidBody3D | 物理模拟刚体 |
| CharacterBody3D | 角色控制刚体 |
| Area3D | 区域检测 |
| VehicleBody3D | 车辆 |

## 创建 3D 场景

### 1. 创建基础场景

1. 新建 3D 场景
2. 默认包含 Node3D 根节点
3. 添加必要的节点：
   - DirectionalLight3D（光照）
   - WorldEnvironment（环境）
   - Camera3D（摄像机）

### 2. 添加 3D 模型

```gdscript
# 创建 MeshInstance3D
var mesh_instance = MeshInstance3D.new()

# 创建球体
var sphere = SphereMesh.new()
sphere.radius = 1.0
sphere.height = 2.0
mesh_instance.mesh = sphere

# 添加到场景
add_child(mesh_instance)

# 添加碰撞体
var static_body = StaticBody3D.new()
var collision_shape = CollisionShape3D.new()
collision_shape.shape = sphere.create_trimesh_shape()
static_body.add_child(collision_shape)
mesh_instance.add_child(static_body)
```

## 3D 角色控制

### 角色移动

```gdscript
extends CharacterBody3D

const SPEED = 5.0
const JUMP_VELOCITY = 4.5

# 重力
var gravity = ProjectSettings.get_setting("physics/3d/default_gravity")

@onready var navigation_agent: NavigationAgent3D = $NavigationAgent3D

func _physics_process(delta: float) -> void:
    # 重力
    if not is_on_floor():
        velocity.y -= gravity * delta
    
    # 获取输入方向
    var input_dir = Input.get_vector("ui_left", "ui_right", "ui_up", "ui_down")
    var direction = (transform.basis * Vector3(input_dir.x, 0, input_dir.y)).normalized()
    
    if direction:
        velocity.x = direction.x * SPEED
        velocity.z = direction.z * SPEED
    else:
        velocity.x = move_toward(velocity.x, 0, SPEED)
        velocity.z = move_toward(velocity.z, 0, SPEED)
    
    # 跳跃
    if Input.is_action_just_pressed("ui_accept") and is_on_floor():
        velocity.y = JUMP_VELOCITY
    
    move_and_slide()
```

## 3D 摄像机

### 摄像机控制

```gdscript
extends Camera3D

var mouse_sensitivity = 0.002

func _input(event: InputEvent) -> void:
    if event is InputEventMouseMotion:
        # 旋转摄像机
        rotation.y -= event.relative.x * mouse_sensitivity
        rotation.x -= event.relative.y * mouse_sensitivity
        rotation.x = clamp(rotation.x, -1.5, 1.5)

func _ready() -> void:
    # 锁定鼠标
    Input.mouse_mode = Input.MOUSE_MODE_CAPTURED
```

### 第三人称摄像机

```gdscript
extends Camera3D

@export var target: Node3D
@export var distance = 5.0
@export var height = 2.0

func _process(delta: float) -> void:
    if target:
        var target_pos = target.global_position
        global_position = target_pos + Vector3(0, height, distance)
        look_at(target_pos)
```

## 3D 光照

### 方向光

```gdscript
var light = DirectionalLight3D.new()
light.rotation_degrees = Vector3(-45, 45, 0)  # 角度
light.light_energy = 1.0  # 亮度
light.shadow_enabled = true  # 开启阴影
add_child(light)
```

### 点光源

```gdscript
var light = OmniLight3D.new()
light.position = Vector3(0, 3, 0)
light.omni_range = 10.0  # 范围
light.omni_attenuation = 1.0  # 衰减
add_child(light)
```

## 环境 (WorldEnvironment)

### 创建环境

1. 添加 WorldEnvironment 节点
2. 新建 Environment 资源
3. 配置属性：

| 属性 | 说明 |
|------|------|
| Background | 背景（天空/颜色/纹理） |
| Ambient Light | 环境光 |
| Fog | 雾效果 |
| Glow | 光晕 |
| Adjustments | 颜色调整 |

```gdscript
# 代码创建
var env = Environment.new()
env.background_mode = Environment.BG_SKY
env.ambient_light_source = Environment.AMBIENT_SOURCE_COLOR
env.ambient_light_color = Color(0.3, 0.3, 0.3)
env.fog_enabled = true
env.fog_light_color = Color(0.8, 0.8, 0.9)

$WorldEnvironment.environment = env
```

## 3D 模型导入

### 支持格式

| 格式 | 说明 |
|------|------|
| .gltf / .glb | 推荐格式 |
| .fbx | 通用格式 |
| .obj | 通用格式 |
| .blend | Blender 专用 |

### 导入设置

1. 将模型文件拖入项目
2. 在导入面板设置：
   - 压缩格式
   - 动画选项
   - 材质选项

## 动画

### AnimationPlayer

```gdscript
# 播放动画
$AnimationPlayer.play("walk")

# 播放并等待
await $AnimationPlayer.animation_finished

# 获取当前动画
var anim = $AnimationPlayer.current_animation
```

### 混合动画

```gdscript
# 同时播放多个动画
$AnimationPlayer.play("walk")
$AnimationPlayer.play("arm_movement", 0.5)  # 0.5 混合

# 设置动画权重
$AnimationPlayer.set_weight("run", 0.8)
```

## 3D 碰撞

### 碰撞形状

| 形状 | 创建方法 |
|------|----------|
| BoxShape3D | new BoxShape3D() |
| SphereShape3D | new SphereShape3D() |
| CapsuleShape3D | new CapsuleShape3D() |
| ConvexPolygonShape3D | 凸包 |
| ConcavePolygonShape3D | 凹面 |

```gdscript
# 创建碰撞体
var body = RigidBody3D.new()
var shape = CollisionShape3D.new()
shape.shape = BoxShape3D.new()
body.add_child(shape)
add_child(body)
```

## 渲染器选择

### Godot 4 渲染器

| 渲染器 | 特点 | 适用 |
|--------|------|------|
| Forward+ | 高级 3D，光追支持 | 桌面 3A |
| Mobile | 移动端优化 | 手机/平板 |
| Compatibility | 兼容模式 | 老设备/Web |

```gdscript
# 项目设置中切换
# 项目 → 项目设置 → 渲染 → 渲染器
```

## 下一章

第六章我们将学习 UI 用户界面设计。
