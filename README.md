![Moo — macOS 原生轻量桌面宠物](./assets/hero-banner.png)

# Moo（陌）— macOS 原生轻量桌面宠物

**在 Mac 刘海与屏幕边缘，养一群安静又不打扰你的小家伙**

`macOS 13.0+` · `Apple Silicon & Intel` · `免费内测`

[立即下载最新版本](https://github.com/beekim123/moo-releases/releases/latest) · [问题反馈与许愿](https://github.com/beekim123/moo-releases/issues)

![Moo 7 只桌面宠物演示](./assets/demo-overview.gif)

## 为什么做 Moo？

Moo 是一款纯原生 **SwiftUI + AppKit** 打造的 macOS 轻量桌面宠物：不占底部程序坞（Dock）、不弹烦人气泡、零隐私权限，平时静静陪你敲代码和摸鱼，开会共享屏幕时一键或自动隐身。

- **全机型自适应停靠**：支持物理刘海屏；无刘海 Mac 或外接显示器可自由切换 **虚拟刘海 / 灵动岛 / 屏幕左右侧边**。
- **7 只可随时切换的小宠**：每只都有独立物理动作、互动反应与切宠交接动画，顶部菜单栏图标还会跟着眨眼换表情。
- **零权限实时天气**：默认关闭，按城市手动开启后即可同步晴、雨、雪、雷，无需授予系统定位权限。
- **陪伴灵气记录**：不读取屏幕和隐私数据，仅根据办公、深夜加班、高负载、听歌与互动状态生成每日陪伴小图表。
- **开会安心避让**：全局快捷键 `⌘ + ⇧ + H` 一键隐藏/唤出；Zoom、腾讯会议、Teams、Keynote、PowerPoint、OBS 等位于前台时自动隐身。

![物理刘海、灵动岛与屏幕侧边停靠模式](./assets/dock-modes.png)

## 7 位小家伙

| 预览 | 宠物名 | 性格与小动作 |
| :---: | :--- | :--- |
| ![陌](./assets/pets/moo.png) | **陌 (Moo)** | 爱在屏幕边打盹、偷看鼠标的小黑猫，有点傲娇但很好哄 |
| ![嘟嘟鸡](./assets/pets/dudu-bird.png) | **嘟嘟鸡 (DuduBird)** | 圆滚滚的墨黑小胖鸟，爱倒挂发呆、生气鼓成气球，兴致来了会下妖蛋 |
| ![黏黏](./assets/pets/nian-nian.png) | **黏黏 (NianNian)** | 晶莹 Q 弹的小果冻，能换色变造型、分裂成小团，爱把路过的小生灵吞进肚里 |
| ![奶虫](./assets/pets/milk-bug.png) | **奶虫 (Milkbug)** | 软乎乎的明黄小软糖虫，喜欢钻黑土、拉丝伸懒腰，心情好会吐丝化蝶 |
| ![咔嗒](./assets/pets/kata.png) | **咔嗒 (Kata)** | 浮在刘海边的磁力方块，自带 5 套配色，一戳就炸散错拼，还能挂成磁力链 |
| ![呼呼噗噗哒哒](./assets/pets/hoo-poo-da.png) | **呼呼噗噗哒哒 (HooPooDa)** | 三只贴在刘海上的黑绒小毛球，轮流当支点玩叠叠乐，没事偷偷演小剧场 |
| ![仔仔](./assets/pets/zai-zai.png) | **仔仔 (ZaiZai)** | 藏在刘海黑云里的金眼小黑龙，爱钻云、打喷嚏会打雷电卷胡子，睡觉还偷看你 |

## 下载安装

**系统要求**：macOS 13.0（Ventura）及以上

1. 前往 [**Releases 页面**](https://github.com/beekim123/moo-releases/releases/latest) 下载对应芯片的安装包：
   - **Apple Silicon（M1 / M2 / M3 / M4）**：下载 `Moo-x.y.z-apple-silicon.zip`
   - **Intel Mac**：下载 `Moo-x.y.z-intel.zip`
2. 解压后将 `Moo.app` 拖入「应用程序」文件夹即可使用。
3. 首次打开指引与常见说明详见安装包内随附的 `使用说明.txt`。

## 常用操作与反馈

- **状态栏入口**：Moo 仅驻留在屏幕顶部菜单栏，不占 Dock 也不出现在 `⌘ + Tab`；点击菜单栏图标即可切宠、喂食、切换停靠模式或打开控制面板。
- **一键隐身**：随时按 `⌘ + ⇧ + H` 立即隐藏或恢复。
- **问题反馈与日志导出**：在控制面板「通用」中开启诊断日志后，可前往 `~/Library/Logs/Moo/` 获取对应日期的 `.log` 文件，并在 [GitHub Issues](https://github.com/beekim123/moo-releases/issues) 提交反馈。

## 说明

本仓库仅用于 **Moo** 的版本发布、使用文档与社区反馈，不包含应用源代码。应用免费提供给个人日常使用，未经授权请勿反编译或用于商业再分发。
