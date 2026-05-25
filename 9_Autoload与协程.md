# Autoload 与 await 协程

## Autoload（自动加载 / 单例）

全局唯一的脚本或场景，所有地方都可以直接访问。

### 设置方法
**项目 → 项目设置 → 全局 → Autoload** → 选择脚本 → 添加

### 使用示例

```gdscript
# GameManager.gd (设为 Autoload)
extends Node

var score: int = 0
var player_health: int = 100

func add_score(points: int) -> void:
    score += points
    print("Score: ", score)
```

```gdscript
# 任何脚本中直接使用（无需 preload 或引用）
GameManager.add_score(10)
print(GameManager.score)

# 通过节点路径
get_node("/root/GameManager")
```

### 适用场景
| 用途 | 说明 |
|------|------|
| 全局数据 | 分数、生命值、设置 |
| 场景切换管理器 | 淡入淡出切换 |
| 音频管理器 | 全局音效控制 |
| 事件总线 | 发射全局信号 |

### 注意事项
- ❌ 不要 `free()` 或 `queue_free()` Autoload 节点
- ✅ 场景切换时 Autoload 不会被销毁

## await 协程（Godot 4替代了 yield）

### 等待信号

```gdscript
# 等待按钮抬起
await $Button.button_up

# 等待定时器超时
await get_tree().create_timer(3.0).timeout
print("3秒后执行")
```

### 等待协程函数

```gdscript
# 协程函数
func wait_and_return() -> int:
    await get_tree().create_timer(1.0).timeout
    return 42

# 调用并等待
var result = await wait_and_return()
print(result)  # 42
```

### yield → await 迁移

| Godot 3 | Godot 4 |
|---------|---------|
| `yield(object, "signal")` | `await object.signal` |
| `yield(get_tree().create_timer(t), "timeout")` | `await get_tree().create_timer(t).timeout` |
| `yield(func_call(), "completed")` | `await func_call()` |

### 性能提示
- `await` 开销很小
- 成百上千并发协程才会有性能问题
- 重量级计算用 `Thread` 类
