# v0.1.0 发布说明

> 自主建图 + 打滑检测，第一版定版。
> 版本：`mybot_mapping 0.1.0` / `mybot_explore 0.2.19` / `mybot_slip 0.27.6`

## 1. 这一版能做什么

| 能力 | 一句话 | 入口 |
|---|---|---|
| 自主建图 | 进没建过图的场地，一条命令自己跑完、边跑边建、收工自动存图 | `ros2 launch mybot_mapping mapping.launch.py` |
| 打滑检测与恢复 | 打滑时冻结位姿、挡住扫描写图，解冻时把算错的位移扣回来 | 随建图入口自动启动 |
| 打滑联动探索 | 打滑期间暂停探索并取消当前目标（不计失败），位姿恢复 2 s 后继续 | 自动 |

## 2. 跑起来

```bash
ros2 launch mybot_mapping mapping.launch.py                    # 建图 + 导航 + 打滑保护 + 自主探索
ros2 launch mybot_mapping mapping.launch.py with_console:=true # 加网页画面
ros2 launch mybot_mapping mapping.launch.py explore:=false     # 只起建图，自己遥控走
```

收工后地图在 `~/maps/explore_*.pgm`（`auto_save` 默认开）。

## 3. 实测数字（真机，2026-12-02）

| 指标 | 改前 | 本版 |
|---|---|---|
| 地图已知率 | 40.7% | **60.3% ~ 65.6%** |
| 孤立障碍占比（越小越干净） | 40.1% | **3.4% ~ 4.2%** |
| 打滑解冻位姿自检误差 | 0.47 ~ 0.54 m | **0.008 / 0.020 / 0.024 m** |
| 进冻结当场回拉量 | — | 0.205 / 0.214 m（实测触发） |

自检一行长这样（误差应 < 5 cm）：

```
解冻跳变自检：实际 0.340 m ｜ 冻结期净位移 0.340 m ｜ 扣除 0.672 m ｜ 误差 0.008 m
```

## 4. 验证记录

- 单元测试：`mybot_slip` 179 例、`mybot_explore` 167 例（1 skip）全过（VM，ROS 2 Humble）。
- 回放：`base_1202_1517`（离线保守分支）扣除 0.432 m、误差 0.000 m。
- 真机：`base_1202_1534` 三次连续打滑，误差 8/20/24 mm；`base_1202_1648` 回拉两次生效。

## 5. 已知限制（封版时明确不做）

1. **横向侧滑兜底未做**：重配准失败时扣除只沿车头方向，横向 `dy` 扣不掉。
2. **激光速度积分未做时间加权**：8~9 Hz 保持法会略微少算，表现为扣除量偏多（误差 2 cm 量级，已可接受）。
3. **固定路线 ×3 重现性验证未做**（只做过单次与连续三次打滑）。
4. `base_1202_1648` 中 151.6 s 有一次守卫位姿跳 0.524 m，原因未查清（不影响地图指标，但属未解释现象）。
5. 打滑动作（后退/转向）在"车被顶死"时仍会失败——本版改为**失败立即结束本轮并停车上报**，不再反复试。
6. VM 上的巡检栈仍是纯巡检 17 个包，本仓库的 `mybot_mapping` / `mybot_patrol` 入口包**尚未装到 VM**。

## 6. 环境

- ROS 2 Humble、Ubuntu 22.04
- 依赖：`nav2_bringup`、`slam_toolbox`、`robot_localization`、`rosbridge_server`
- 底盘：ESP32 micro-ROS，发 `/scan`、`/odom`、`/imu`、`/wheel_joints`

## 7. 目录

```
src/mybot_mapping     两个入口之一（本仓库的主入口）
src/mybot_explore     前沿探索 + 存图 + 打滑联动
src/mybot_slip        打滑检测 / 位姿守卫 / 恢复动作 / 速度仲裁
src/mybot_navigation  Nav2 + slam_toolbox + EKF + 扫描门控
src/mybot_console     网页控制台（建图入口默认不启）
docs/                 命令手册、打滑方案、本文件
```
