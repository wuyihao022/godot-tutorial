# 第九章：音频系统

## 音频节点

### 2D 音频

| 节点 | 用途 |
|------|------|
| AudioStreamPlayer | 单次播放 |
| AudioStreamPlayer2D | 2D 空间音频 |
| AudioStreamPlayer3D | 3D 空间音频 |

### 流类型

| 格式 | 说明 |
|------|------|
| .wav | 无损，推荐 |
| .ogg | 有损，压缩 |
| .mp3 | 有损，兼容 |

## 基本播放

### AudioStreamPlayer

```gdscript
var player = AudioStreamPlayer.new()
player.stream = load("res://sounds/jump.wav")
player.volume_db = 0.0  # 音量
add_child(player)

# 播放
player.play()

# 停止
player.stop()

# 暂停
player.playing = false
```

### 播放完成信号

```gdscript
player.finished.connect(_on_finished)

func _on_finished() -> void:
    print("播放完成")
```

## 空间音频

### AudioStreamPlayer2D

```gdscript
var player = AudioStreamPlayer2D.new()
player.stream = load("res://sounds/footstep.wav")
player.position = Vector2(100, 0)
player.unit_db = 0.0  # 衰减基准音量
player.unit_size = 100.0  # 声音范围
player.max_db = 3.0  # 最大音量
player.max_distance = 500.0  # 最大距离
add_child(player)
```

### AudioStreamPlayer3D

```gdscript
var player = AudioStreamPlayer3D.new()
player.stream = load("res://sounds/explosion.wav")
player.position = Vector3(0, 0, 0)
player.unit_db = 0.0
player.max_db = 4.0
player.max_distance = 50.0
player.pitch_scale = 1.0  # 音调
add_child(player)
```

## 音频总线

### 总线系统

Godot 使用音频总线系统，可添加效果器。

### 代码控制

```gdscript
# 获取总线
var bus = AudioServer.get_bus_index("Master")

# 设置音量
AudioServer.set_bus_volume_db(bus, -10.0)  # 分贝

# 静音
AudioServer.set_bus_mute(bus, true)

# 添加效果
var reverb = AudioEffectReverb.new()
reverb.room_size = 0.5
AudioServer.add_bus_effect(bus, reverb)
```

## 背景音乐

### 循环播放

```gdscript
var music = AudioStreamPlayer.new()
music.stream = load("res://music/bgm.ogg")
music.autoplay = true
music.loop = true  # 循环
add_child(music)
```

### 淡入淡出

```gdscript
# 淡入
var tween = create_tween()
tween.tween_property(music, "volume_db", 0.0, 2.0)
tween.tween_property(music, "volume_db", -80.0, 2.0).set_delay(8.0)
```

## 音效管理

### 声音池

```gdscript
class_name SoundManager

var sfx_players: Array = []
var pool_size = 10

func _ready() -> void:
    # 创建音效池
    for i in range(pool_size):
        var player = AudioStreamPlayer.new()
        add_child(player)
        sfx_players.append(player)

func play_sfx(stream: AudioStream) -> void:
    for player in sfx_players:
        if not player.playing:
            player.stream = stream
            player.play()
            return
```

## 音频效果

### 可用效果

| 效果 | 说明 |
|------|------|
| AudioEffectEQ | 均衡器 |
| AudioEffectReverb | 混响 |
| AudioEffectLowPassFilter | 低通滤波 |
| AudioEffectHighPassFilter | 高通滤波 |
| AudioEffectCompressor | 压缩器 |
| AudioEffectLimiter | 限制器 |

### 添加效果

```gdscript
var bus_idx = AudioServer.get_bus_index("Master")

# 混响
var reverb = AudioEffectReverb.new()
reverb.wet = 0.3
AudioServer.add_bus_effect(bus_idx, reverb)

# 均衡器
var eq = AudioEffectEQ.new()
eq.band_0_db = 3.0  # 低音
eq.band_7_db = -3.0  # 高音
AudioServer.add_bus_effect(bus_idx, eq)
```

## 3D 音频属性

### 衰减模型

```gdscript
player.attenuation_model = AudioStreamPlayer3D.ATTENUATION_INVERSE_DISTANCE
player.attenuation_model = AudioStreamPlayer3D.ATTENUATION_EXPONENTIAL_DISTANCE
player.attenuation_model = AudioServer.ATTENUATION_EXPONENTIAL_DISTANCE_SQUARED
```

### 方向性

```gdscript
player.max_db = 3.0
player.max_distance = 100.0
player.directional_angle = 90  # 角度
```

## 最佳实践

1. **使用 .wav** - 无损音质
2. **预加载音频** - 避免延迟
3. **音量管理** - 统一总线控制
4. **空间化** - 合理设置距离
5. **避免重叠** - 音效池复用

## 下一章

第十章我们将学习游戏导出与发布。
