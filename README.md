# Q 音助手（QMHelper）

用于 Android 版 QQ 音乐的 Xposed 模块，可精简界面、过滤推广，也能帮你整理本地音乐。

[下载最新版](https://github.com/Xposed-Modules-Repo/io.github.xiangfa_test.qmhelper/releases/latest) · [源码仓库](https://github.com/xiangfa-test/QMHelper) · [问题反馈](https://github.com/xiangfa-test/QMHelper/issues)

## 安装与设置

1. 安装 APK（`io.github.xiangfa_test.qmhelper`）。如果装过旧版 `me.kofua.qmhelper`，请先在 LSPosed 中停用旧模块。
2. 在支持 libxposed API 102 或更高版本的 LSPosed 中启用 Q 音助手，作用域选择 QQ 音乐（`com.tencent.qqmusic`）。
3. 重启 QQ 音乐，打开 **我的 → 更多 → Q 音助手**，按提示完成首次设置。

## 主要功能

- **界面精简**　隐藏首页、搜索页和播放器中不常用的入口。
- **推广过滤**　减少开屏广告、推荐流广告和运营弹窗。
- **本地音乐**　修正下载文件名，为未加密的 FLAC、MP3 补齐封面。
- **日常工具**　支持长按复制、自动签到和配置导入导出。

可用选项随 QQ 音乐版本而异，详情见模块设置。

## 使用与反馈

这是非官方项目，与腾讯、QQ 音乐无关。使用模块可能违反服务条款，带来账号受限、闪退等风险。使用前请阅读[免责声明](https://github.com/xiangfa-test/QMHelper/blob/master/app/src/main/res/raw/disclaimer_zh_cn.md)。

反馈时请附上 QQ 音乐版本、模块版本和复现步骤。分享截图或诊断日志前，请先遮盖账号、设备信息和访问记录。

## 相关链接

由 [xiangfa-test](https://github.com/xiangfa-test/QMHelper) 继续维护，感谢 [Kofua（zjns）](https://github.com/zjns/QMHelper) 开发原版。

- 软件发布频道 [@QMhelper_new](https://t.me/QMhelper_new)
- 原作者频道 [@bb_show](https://t.me/bb_show)
- 个人频道 [@xiangfa_channel](https://t.me/xiangfa_channel)
- 个人频道 [@onelazyfish](https://t.me/onelazyfish)

## 许可证

[GNU General Public License v3.0](https://github.com/xiangfa-test/QMHelper/blob/master/LICENSE)
