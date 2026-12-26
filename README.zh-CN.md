# 全平台去水印

**中文** · [English](README.md)

**一个开源的 agent skill，在你自己的 Muse 里重建一个无水印视频下载工具。**

粘贴 TikTok、YouTube、Facebook、Bilibili、Instagram、X 或抖音的链接，就能提取原视频——无水印，可选最高画质（最高 4K），输出 iPhone 可直接保存到相册的 MP4（H.264 + AAC）。

## 为什么是 skill，不是 app？

大多数下载站要你把链接交给陌生网站。这个包反过来：它只是一份 `SKILL.md` 说明，你自己的 AI agent 读完后在你自己的账号里帮你把工具建好。不用安装，不用第三方下载站，不用注册账号。

## 怎么用

1. 把这个仓库的链接发给你的 Muse，不用下载文件。
2. 说：*“读这个链接里的 skill，帮我建全平台去水印。”*
3. Muse 会在你的账号里建一个专属 Space，用真实公开链接验证后交给你使用。

## 功能

- **七个平台** — TikTok、YouTube、Facebook、Bilibili、Instagram、X、抖音
- **无水印原视频** — 提取源视频，不是录屏
- **画质可选** — 自选分辨率，最高 4K
- **iPhone 友好** — MP4（H.264 + AAC），可直接存相册
- **下载历史** — 每次下载都留记录，一键重新下载
- **报错说人话** — 失败会报真实原因（私密视频、平台拦截、文件过大），不报笼统错误
- **中英文切换** — 界面内置 English / 中文 切换

## 原理

[`quanpingtai-qu-shuiyin/SKILL.md`](quanpingtai-qu-shuiyin/SKILL.md) 是完整的建造说明：界面、后端行为和实测得出的硬规则。后端用 yt-dlp + ffmpeg 在服务端解析公开链接，必要时转码为 H.264 + AAC，yt-dlp 丢失时自动自愈。

## 限制

- 只支持公开视频，单次下载最大 80MB
- 短视频效果最好；长视频高画质可能需要降低画质
- Bilibili 元数据可解析，但其 CDN 可能拦截部分服务器 IP 的下载
- 你的副本历史为空，运行在你自己的 Muse 账号下

## 许可

MIT — 欢迎 Fork 和复用，这正是把它发布为 skill 的意义。
