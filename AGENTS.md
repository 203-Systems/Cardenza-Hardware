# Cardenza 硬件资料

若本仓位于 203 工作区，先读取上级目录的 `../AGENTS.md`，再按本文件和仓内维护文档处理项目细节。

本仓发布鸣片硬件资料。`Cardenza_V1.0_SCH.pdf` 是原理图，`Cardenza-PCB-3D.step` 是 PCB 三维模型，`docs/i2c-port.png` 与双语 README 记录外部接口。[README](README.md)

- 更新外部 I²C 说明时，对照 V1.0 原理图第 08 区的 CN2、[接口正面图](docs/i2c-port.png)与 HAL 的 `board/pins.h`。原理图信号脚 1–4 为 SCL、SDA、VIN、GND，正面图从左到右对应 4–1。SCL/SDA 为 GPIO1/2，R24/R25 将信号上拉至 3.3 V，接口供电走 VIN。
- 原理图用于核对网络和器件，STEP 用于核对机械位置和外形。记录对应的板版本和观察方向，中英文接口资料一起更新。
- 验证交付文件能打开，链接、文件名和版本相互对应。替换二进制交付资产时注明来源板版本及变更内容。
- 修改影响固件时检查 `CardenzaHAL` 的引脚和 `203-launcher`、工厂工具的板级实现，并按是否涉及这些仓库的任务范围处理。[HAL 引脚定义](https://github.com/203-Systems/CardenzaHAL/blob/main/board/pins.h)
