# Q 音助手（QMHelper）

[![下载最新版](https://img.shields.io/badge/release-下载最新版-238636)](https://github.com/Xposed-Modules-Repo/io.github.xiangfa_test.qmhelper/releases/latest)
[![LSPosed](https://img.shields.io/badge/LSPosed-API%20102-6f42c1)](https://modules.lsposed.org/module/io.github.xiangfa_test.qmhelper)
[![License](https://img.shields.io/badge/license-GPL--3.0-8957e5)](https://github.com/xiangfa-test/QMHelper/blob/master/LICENSE)

适配 QQ 音乐 Android 的 Xposed 模块，提供界面净化、自动签到和本地音乐工具。原作者 [Kofua（zjns）](https://github.com/zjns/QMHelper)，现由 [xiangfa-test](https://github.com/xiangfa-test) 维护。

- [源码仓库](https://github.com/xiangfa-test/QMHelper)
- [问题反馈](https://github.com/xiangfa-test/QMHelper/issues)

## 安装

1. 下载并安装包名为 `io.github.xiangfa_test.qmhelper` 的 APK。[下载最新版](https://github.com/Xposed-Modules-Repo/io.github.xiangfa_test.qmhelper/releases/latest)
2. 如果装过旧包 `me.kofua.qmhelper`，先在 LSPosed 中关闭旧模块。
3. 在支持 libxposed API 102 的 LSPosed 中启用新模块，作用域选择 QQ 音乐（`com.tencent.qqmusic`）。
4. 重启 QQ 音乐，进入「我的 → 更多 → Q 音助手」调整设置。

当前适配目标为 QQ 音乐 Android 21.0.5.8（7758）。正式版 1.4.3 修复首页「听书／有声」标签过滤，新增「AI 作歌」隐藏选项和「实验性功能」设置页。

## 功能概览

| 范围 | 功能 |
| --- | --- |
| 首页 | 隐藏顶部标签、直播推荐、运势牌、赚钱入口及会员推广。 |
| 我的与更多 | 隐藏签到日历、换肤和下拉活动入口，精简个人卡片及头像下方推广，按项隐藏「更多」页条目。 |
| 搜索与评论 | 隐藏滚动热词、推荐热词、快捷入口、元宝及推广，隐藏评论横幅和评论列表推荐。 |
| 播放与广告 | 隐藏直播引导、当前收听、分享引导、音乐宠物、赚钱和换肤入口，关闭上滑看视频、律动光效和 QQ 音乐锁屏。可隐藏开屏推广、第三方推广及部分广告页面。 |
| 便捷功能 | 长按自由复制，金币中心与会员星动福利站自动签到。 |
| 下载与本地音乐 | 修正下载文件名，解密已下载的音乐，自动或手动补齐未加密 FLAC、MP3 的专辑封面。扫描时跳过已有封面的文件。 |
| 实验性功能 | 入口在 Q 音助手设置页顶部。可禁止首页自动刷新、减少视频组件预加载、减少网页预建和减少后续歌曲预取。实验性功能可能无法按预期工作。 |
| 设置与诊断 | 导入和导出配置，查看功能加载状态，记录和分享广告接口日志。 |

## 待办

- [ ] 在有声书自动购买提醒再次投放时，复核弹窗拦截效果。
- [ ] 补测 3D 播放样式中的音乐宠物场景。

## Telegram 频道

- 软件发布频道 [@QMhelper_new](https://t.me/QMhelper_new)
- 原作者频道 [@bb_show](https://t.me/bb_show)
- 个人频道 [@xiangfa_channel](https://t.me/xiangfa_channel)
- 个人频道 [@onelazyfish](https://t.me/onelazyfish)
