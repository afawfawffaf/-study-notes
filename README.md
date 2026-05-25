# 关于我的人物 —— Godot 4 学习笔记索引

## 我的项目路径
`E:\Godot_kaifa\Godot\dodot-demo`

## 人物脚本 `sence/player.gd`

- 俯视角 RPG 移动（WASD）
- 帧动画跟随朝向自动切换
- 按 E 切换 NORMA / ARMED 模式
- ArmedEffectSprite 随模式显示/隐藏

## 笔记目录

| 文件名 | 内容 |
|--------|------|
| [1_GDScript基础.md](1_GDScript基础.md) | 变量、函数、类型、Vector2方向常量 |
| [2_节点与场景.md](2_节点与场景.md) | 节点类型、场景实例化、preload/load、节点引用 |
| [3_节点生命周期.md](3_节点生命周期.md) | _init → _ready → _process 执行顺序 |
| [4_信号系统.md](4_信号系统.md) | signal 声明/发射/连接、await 等待 |
| [5_动画系统.md](5_动画系统.md) | AnimatedSprite2D、动画拼接命名、切换优化 |
| [6_输入系统.md](6_输入系统.md) | Input Map、_input、直接检测键位 |
| [7_移动与物理.md](7_移动与物理.md) | 俯视角移动、平台跳跃、move_and_slide |
| [8_注解系统.md](8_注解系统.md) | @export、@onready、@tool、属性 setter |
| [9_Autoload与协程.md](9_Autoload与协程.md) | 全局单例、await 替代 yield |
| [10_调试与错误处理.md](10_调试与错误处理.md) | print、push_error、assert、常见报错 |
| [11_综合示例_玩家脚本.md](11_综合示例_玩家脚本.md) | 当前完整人物代码 + 逐行解析 |
