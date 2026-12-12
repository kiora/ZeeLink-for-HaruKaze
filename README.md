# ZeeLink for HaruKaze

ZeeLink 是面向 HaruKaze 仪表运行时的无线 CarPlay 接收端，适配 Zeeho AE5i / AE7。应用通过 `.hkp` 安装，并可在 HaruKaze 应用列表中显示自定义详情卡。

## 详情卡预览

![ZeeLink 0.6.26 详情卡预览](./preview.webp)

## 下载与安装

1. 先更新到 **HaruKaze runtime 0.6.15**，安装后重启仪表。
2. 到 [Releases](https://github.com/kiora/ZeeLink-for-HaruKaze/releases) 下载 **`zeelink-0.6.26-r15.hkp`**，将其导入 HaruKaze 收件箱。
3. 在仪表「应用安装」中选中 **ZeeLink for HaruKaze**，按 SET 安装。

旧版手机推包客户端可能会拒绝大写应用 ID。遇到此情况，请通过支持大写 ID 的收件箱导入方式安装。

## 版本说明

| 版本 | 运行时要求 | 变更 |
| --- | --- | --- |
| **0.6.26-r15** | HaruKaze runtime **0.6.15** | 应用版本保持 0.6.26，应用 ID 为 `ZeeLink`，入口为 `bin/ZeeLink`。更新包内详情卡并启用自定义主题。 |

本版已完成本地安装和详情卡渲染验证，AE5i / AE7 实车待验证。
