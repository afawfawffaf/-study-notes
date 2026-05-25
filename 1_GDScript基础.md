# GDScript 基础

## 变量声明

```gdscript
var a = 5                    # 自动推断
var b: int = 5               # 类型标注
var c := 5                   # 冒号等号自动推断类型
```

## 常量与枚举

```gdscript
const SPEED = 300.0
const JUMP_VELOCITY = -400.0

enum AnimStyle { NORMA, ARMED }
```

## 内置类型

| 类型 | 说明 |
|------|------|
| `int` | 整数 |
| `float` | 浮点数 |
| `bool` | 布尔值 |
| `String` | 字符串 |
| `Vector2` | 二维向量 `Vector2(1, 0)` 等同 `Vector2.RIGHT` |
| `Vector2i` | 整数二维向量 |
| `Color` | 颜色 |
| `Array` | 数组，可类型化 `Array[int]` |
| `Dictionary` | 字典 |

## Vector2 方向常量

```gdscript
Vector2.ZERO    # (0, 0)
Vector2.UP      # (0, -1)
Vector2.DOWN    # (0, 1)
Vector2.LEFT    # (-1, 0)
Vector2.RIGHT   # (1, 0)
```

## 函数定义

```gdscript
func 函数名(参数: 类型) -> 返回类型:
    return 值

# 示例
func sum(a: float, b: float) -> float:
    return a + b
```

## 条件与循环

```gdscript
# if/elif/else
if condition:
    pass
elif other_condition:
    pass
else:
    pass

# for 循环
for i in range(10):
    print(i)

for child in get_children():
    print(child.name)

# while 循环
while condition:
    pass
```

## 三目运算符

```gdscript
var value = A if condition else B
# 示例
var prefix = "norma_" if anim_style == AnimStyle.NORMA else "armed_"
```
