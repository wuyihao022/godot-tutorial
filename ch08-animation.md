# 第八章：动画系统

## AnimationPlayer

Godot 的主要动画编辑器。

### 创建动画

1. 添加 AnimationPlayer 节点
2. 在底部动画面板点击「新建动画」
3. 设置动画属性（长度、循环）
4. 添加关键帧

### 关键帧类型

| 类型 | 说明 |
|------|------|
| 位置/旋转/缩放 | 变换动画 |
| 数值 | 属性动画 |
| 方法 | 调用函数 |
| 音频 | 播放音效 |

## 动画轨道

### 位置动画

```gdscript
# 在动画编辑器添加 Position 轨道
# 自动记录位置变化为关键帧
```

### 属性动画

```gdscript
# 添加任意属性的关键帧
$Sprite2D.modulate = Color(1, 0, 0)  # 红色
# 记录关键帧

$Sprite2D.modulate = Color(0, 0, 1)  # 蓝色
# 记录关键帧
```

### 方法轨道

```gdscript
# 添加方法轨道
# 调用函数
$Audio.play()  # 在某个时间点播放音效

# 参数传递
```

## AnimatedSprite2D

用于 2D 精灵图动画。

### 配置

1. 添加 AnimatedSprite2D
2. 在 SpriteFrames 创建动画
3. 添加帧图片
4. 设置 FPS

### 代码控制

```gdscript
# 播放
$AnimatedSprite2D.play("walk")

# 暂停
$AnimatedSprite2D.playing = false

# 停止
$AnimatedSprite2D.stop()

# 播放指定帧
$AnimatedSprite2D.frame = 3

# 速度
$AnimatedSprite2D.speed_scale = 2.0  # 2倍速

# 信号
$AnimatedSprite2D.animation_finished.connect(_on_finished)
```

### 动画状态机

```gdscript
func update_animation() -> void:
    var anim = "idle"
    
    if velocity.x != 0:
        anim = "walk"
    
    if velocity.y < 0:
        anim = "jump"
    
    if $AnimatedSprite2D.animation != anim:
        $AnimatedSprite2D.play(anim)
```

## AnimationTree

高级动画混合系统。

### 创建

1. 添加 AnimationTree 节点
2. 新建 AnimationNodeTree
3. 在节点图创建状态机

### 代码控制

```gdscript
extends AnimationTree

@onready var state_machine = self["parameters/playback"]

func _ready() -> void:
    # 启动
    active = true
    
    # 切换状态
    state_machine.travel("walk")

func _process(delta: float) -> void:
    # 根据速度切换动画
    if abs(velocity.x) > 0:
        state_machine.travel("walk")
    else:
        state_machine.travel("idle")
```

### 混合动画

```gdscript
# 在 AnimationTree 中设置
# 多个动画同时播放并混合
```

## 2D 骨骼动画

### 创建骨骼

1. 使用 Polygon2D 或 Sprite2D
2. 添加 Skeleton2D 节点
3. 添加 Bone2D 创建骨骼
4. 绑定骨骼到图形

### 代码控制

```gdscript
# 骨骼变换
$Skeleton2D/Bone2D.rotation = 0.5

# 绑定图形
$Bone2D.add_child(sprite)
```

## 视频动画

### VideoPlayer

```gdscript
var video = VideoPlayer.new()
video.stream = load("res://video.ogv")
video.autoplay = true
add_child(video)

# 控制
video.play()
video.pause()
video.stop()
video.position = 0.0
```

## 动画技巧

### 缓动函数

```gdscript
# 关键帧的缓动
# EASE_IN - 缓入
# EASE_OUT - 缓出
# EASE_IN_OUT - 缓入缓出
# EASE_ELASTIC - 弹性
# EASE_BOUNCE - 弹跳
```

### 关键帧插值

```gdscript
# 设置插值类型
track.set_interpolation_type(Animation.INTERPOLATION_LINEAR)
```

### 动画事件

```gdscript
# 在动画中添加方法轨道
# 在特定帧调用函数

func _on_anim_event() -> void:
    print("动画事件触发!")
```

## 动画最佳实践

1. **合理分层** - 身体/表情/特效分开
2. **使用混合** - 避免突兀切换
3. **优化性能** - 减少关键帧数量
4. **测试循环** - 确保动画循环流畅

## 下一章

第九章我们将学习音频系统。
