# MicroDuck S288

我的桌面双足机器人项目。用宇树 S288 舵机驱动关节，Radxa Zero 3W 运行控制和感知服务，搭配自制 HAT 扩展板与 AT32F405 六轴 IMU。下一步计划把仿真训练的步行策略接入板端控制。

这个仓库记录一台机器对应的机械、电路和软件版本。各模块独立开发，整机仓库用 Git 子模块固定每次选用的提交。

## 项目导航

| 目录 | 仓库 | 内容与进度 |
| --- | --- | --- |
| `cad/` | [microduck-s288-cad](https://github.com/ZhangStudyLife/microduck-s288-cad) | SolidWorks 总装和零件，首版待选，当前为空 |
| `pcb/hat/` | [microduck-s288-pcb](https://github.com/ZhangStudyLife/microduck-s288-pcb) | Zero 3W HAT V2，含 KiCad 工程、封装库和交互式 BOM |
| `pcb/imu/` | [AT32F405_IMU](https://github.com/ZhangStudyLife/AT32F405_IMU/tree/hardware/v2-23mm/hardware_V2) | 由 PCB 仓库锁定，使用 `hardware_V2/` 下的 23 mm 版 |
| `onboard/` | [microduck-zero3w](https://github.com/ZhangStudyLife/microduck-zero3w) | 板端软件、Debian 安装包、系统服务与网页调试台 |
| `rl/` | [强化学习计划](rl/) | 预留仿真、训练与策略评估入口 |

> **硬件状态**　IMU 的四孔中心距为 18 × 18 mm。HAT V2 还有 3 处铜间距违规，位置和复查命令见 [PCB 检查记录](https://github.com/ZhangStudyLife/microduck-s288-pcb#入库检查)。

## 获取完整项目

```sh
git clone --recurse-submodules https://github.com/ZhangStudyLife/microduck-s288.git
cd microduck-s288
git submodule status --recursive
```

已经克隆过的工作区，拉取总仓库后按它记录的版本同步所有子模块，包括第二层的 `pcb/imu`。

```sh
git pull --ff-only
git submodule update --init --recursive
```

## 在 Zero 3W 上运行

板端目标系统是 Debian 12 Bookworm（arm64）。按 [安装与升级](https://github.com/ZhangStudyLife/microduck-zero3w#安装与升级) 配置 APT 源并安装 `microduck-zero3w-full`。首次安装重启后，在板上执行自检。

```sh
sudo -u microduck microduck-selftest
```

网页调试台地址为 `http://<板子IP>:8080`。舵机服务默认关闭，接管总线前请先阅读 [S288 关节控制说明](https://github.com/ZhangStudyLife/microduck-zero3w/blob/main/daemons/control/README.md)。

APT 安装的是软件源提供的版本。要复现整机仓库锁定的源码版本，请从 `onboard/` 中的 [构建说明](https://github.com/ZhangStudyLife/microduck-zero3w/blob/main/docs/architecture.md) 入手，并核对本地 `onboard/debian/changelog`。

## 记录新的整机组合

先在对应子仓库提交并推送改动，再在上一级仓库提交更新后的指针。比如要采用 Zero 3W 的最新 `main`，在干净的整机工作区执行以下命令，复查提交范围后再提交。

```sh
git submodule update --remote onboard
git diff --submodule=log -- onboard
git add onboard
git commit -m "Update Zero 3W onboard software"
git push
```

IMU 有两层指针。先在 `pcb/` 更新并提交 `imu`，再回到整机仓库更新并提交 `pcb`。这样回到任一整机提交后，都能取回当时选用的两块板和板端源码。
