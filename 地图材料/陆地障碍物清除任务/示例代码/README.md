# 陆地障碍物清除任务 · 示例代码

本目录提供**陆地障碍物清除任务（射击赛项）**的实车示例代码，供选手参考工程组织、话题/服务接口与瞄准射击链路实现。

## 文件

- `car_ws_code.tar.gz` —— 完整示例工作空间压缩包（ROS 2 工作空间，含 `src/` 与 `scripts/`）。

## 内容概览

解压后为 `src/`（功能包源码）+ `scripts/`（启动与运维脚本）：

- `src/`：底盘驱动 `ican_base_driver`、相机 `car_camera`、识别 `car_vision` / `car_ar_vision` / `car_ring_target`、三靶瞄准 `car_target_ring` / `car_target_wheel` / `car_target_moving`、射击 `car_shooter`、语音 `car_speech`、导航 `car_navigation`、主流程 `car_mission` 等。
- `scripts/`：`aim_ring.sh` / `aim_wheel.sh` / `aim_moving.sh`（三靶各自一键瞄准射击）、`run_mission.sh`（整车全流程总启动）、`stop_all.sh`（整车停止）、`setup_system.sh`、`environment.sh` 等，以及接口说明 `三靶瞄准射击-使用与接口说明.md`。

> 注：三靶瞄准节点**不含预览页 / Web 调试页**（该功能已按需求移除）。节点只订阅目标话题与 `/camera/image`（仅取画面尺寸、不做解码），通过 ROS 服务对外交互。

## 关键接口

| | 环靶 ring | 旋转靶 wheel | 平移靶 moving |
|---|---|---|---|
| ROS 包 | `car_target_ring` | `car_target_wheel` | `car_target_moving` |
| 启动脚本 | `aim_ring.sh` | `aim_wheel.sh` | `aim_moving.sh` |
| 识别来源 | 圆靶识别 `car_ring_target` | AR 识别 `car_ar_vision` | AR 识别 `car_ar_vision` |
| 允许编号 | 无 | 1–5 | 6–8 |

- 目标话题：`/ring_target/center_offset`（环靶）、`/ar_target/center_offsets`（旋转/平移）。
- 输出：`/cmd_vel`（仅 `angular.z` 原地转向）、开火服务 `/shooter/shoot`。
- 节点服务：`/<前缀>/start`、`/<前缀>/stop`、`/<前缀>/fire`、`/<前缀>/get_state`（`std_srvs/srv/Trigger`）。

## 使用提示

- 示例代码为**参考**，请按当轮公开任务信息与竞赛页面为准，不要把示例中的坐标、编号、贴图类别当作固定答案。
- 环境：Ubuntu 22.04 · ROS 2 Humble。
