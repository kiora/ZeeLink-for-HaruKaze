# ZeeLink for HaruKaze

ZeeLink 是面向 HaruKaze 仪表运行时的无线 CarPlay 接收端，目前已在 Zeeho AE5i / AE7 实车测试通过。应用通过 `.hkp` 安装，并可在 HaruKaze 应用列表中显示自定义详情卡。

密钥自备！密钥自备！密钥自备！

## 详情卡预览

![ZeeLink 0.6.27 详情卡预览](https://github.com/user-attachments/assets/dee09ccd-5663-4c63-b6b2-1a98f9b29a03)

## 下载与安装

1. 先更新到 **HaruKaze runtime 0.6.15** 及以上，安装后重启仪表。
2. 到 [Releases](https://github.com/kiora/ZeeLink-for-HaruKaze/releases) 下载 **`zeelink-0.6.27.hkp`**，将其导入 HaruKaze 收件箱。
3. 在仪表「应用安装」中选中 **ZeeLink for HaruKaze**，按 SET 安装。


## 按键说明

- **上 / 下短按**：焦点上移 / 下移
- **上 / 下长按**：上一曲 / 下一曲
- **SET 短按**：确认选择
- **SET 长按**：Siri
- **BACK 短按**：返回
- **BACK 按住 2 秒到不足 5 秒松手**：回 CarPlay 主页
- **BACK 连续短按 5 次**（相邻间隔 ≤800 毫秒）：退出 CarPlay

## 版本说明

| 版本 | 运行时要求 | 变更 |
| --- | --- | --- |
| **0.6.27** | HaruKaze runtime **0.6.15** 及以上| 应用版本保持 0.6.27，应用 ID 为 `ZeeLink`，入口为 `bin/ZeeLink`。更新包内详情卡并启用自定义主题。 |
