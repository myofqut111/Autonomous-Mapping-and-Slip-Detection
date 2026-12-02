# Mybot · 自主建图 + 打滑检测

**v0.1.0**（`mybot_mapping 0.1.0` / `mybot_explore 0.2.19` / `mybot_slip 0.27.6`）· 发布说明见 [docs/RELEASE.md](docs/RELEASE.md)

> ROS 2 Humble + Nav2 + slam_toolbox 的差速小车自主建图框架：
> **进一个没建过图的场地，一条命令让它自己跑完、边跑边建图、收工自动存图**，
> 并且**打滑时不让错误位姿写进地图**。

```bash
ros2 launch mybot_mapping mapping.launch.py
```

## 两个能力

### ① 自主建图 —— 没建过图的房间，它自己跑完

按「未探索边界」选目标、逐个跑过去，slam_toolbox 边跑边建图，收工自动存 `~/maps/explore_*.pgm`。
不需要人遥控，也不需要事先有地图。

最容易被忽视的一点：**建图中途一旦打滑，错误位姿会被直接写进地图**——同一面墙画两遍、
走廊边缘长出扇形毛刺，后面所有定位都建立在歪掉的地图上。所以这个入口默认把打滑保护一起带起来。

| 指标 | 无保护 | 当前 |
|---|---|---|
| 地图已知率 | 40.7% | **65.6%** |
| 孤立障碍占比（越小越干净） | 40.1% | **3.4%** |

```bash
ros2 launch mybot_mapping mapping.launch.py                    # 建图 + 导航 + 打滑保护 + 自主探索
ros2 launch mybot_mapping mapping.launch.py with_console:=true # 要网页看画面
ros2 launch mybot_mapping mapping.launch.py explore:=false     # 只建图，自己遥控走
```

### ② 打滑检测 —— 不让错误位姿进地图

差速轮打滑时编码器会说谎：轮子在转、车没动，位姿却一路往前跑。
这套东西在打滑发生时**冻结位姿、挡住扫描写图**，解冻时把已经算错的位移**扣回来**，
并在每次解冻打一行自检三个数（`实际 / 净位移 / 扣除`，误差应 < 5 cm）。

判据五条并行打分（堵转 / 旋转滑移 / 单轮滑移 / 直行滑移 / 传感器冲突），
连续 2 个窗口才确认；只判到 1 窗时只冻结、不动作，避免误报把车拽下来。

| 场景 | 结果 |
|---|---|
| 真机三次直行打滑 | 位姿纠正误差 **8 / 20 / 24 mm**，地图无重影 |
| 建图时孤立障碍 | 40.1% → **3.4%** |
| 顶住箱子 | 退不动就停车上报（`后退顶死`），不硬冲 |

## 一次探索的完整流程

```
等 /map 与定位就绪
   ↓
更新占据栅格 → 找前沿 → 过滤（太小/不可达/贴障碍）
   ↓
打分：信息增益 × w1 − 距离代价 × w2 − 转向代价 × w3 + 未访问加成
   ↓
选最高分 → 发给 Nav2 → 到了再找
   ↓
没有前沿 / 超时 / 目标数够 → 收工：停车 → 存图 → 打日志
```

## 快速开始

```bash
# 1. 编译（不要用 --symlink-install）
colcon build

# 2. 建图 + 探索（纯命令行）
source install/setup.bash
ros2 launch mybot_mapping mapping.launch.py

# 3. 想用网页看：控制台 8080
ros2 launch mybot_mapping mapping.launch.py with_console:=true
```

## 包结构

| 包 | 职责 |
|---|---|
| `mybot_mapping` | 入口包：一条命令拉起 slam + 导航 + 打滑保护 + 探索 |
| `mybot_explore` | 前沿检测、打分、选点、收工判定、自动存图 |
| `mybot_slip` | 打滑判据（P1~P5）、冻结/回拉/扣除、恢复动作、速度仲裁 |
| `mybot_navigation` | Nav2 参数、EKF、slam/amcl 启动 |
| `mybot_console` | HTTP 控制台（可选，`with_console:=true` 才起） |
| `mybot_safety` | 看门狗，底盘掉线刹车 |
| `mybot_vision` / `mybot_description` / `mybot_bringup` | 相机、模型、底盘描述与 bringup |
| `ydlidar_ros2` / `ros_serial2wifi` | 雷达与串口驱动 |

## 文档

| 文档 | 内容 |
|---|---|
| [docs/RELEASE.md](docs/RELEASE.md) | **v0.1.0 发布说明**：能力、实测数字、验证记录、已知限制 |
| [docs/自主探索命令手册.md](docs/自主探索命令手册.md) | 命令行速查 + 打滑参数表（§4.10） |
| [docs/自主探索_打滑与低矮障碍_方案.md](docs/自主探索_打滑与低矮障碍_方案.md) | 打滑与矮障碍的历史方案 |

## 已知边界

- **不能上台阶、不能过窄门**：`traversable_clearance_m` 以下不计入可通行；
- **玻璃/镜面**：激光会穿过去，玻璃后的区域永远"可探索"，表现为反复去同一个点；
- **打滑保护只保位姿**：它不让错误位姿进图，但不会让车从物理上脱困（顶死会停车上报）；
- **激光退化环境**（长走廊、空旷场地）：激光位移不可信时走"保守全扣"，会多扣一点。

## 许可

Apache-2.0，见 [LICENSE](LICENSE)。
