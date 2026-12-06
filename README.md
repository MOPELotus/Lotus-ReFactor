# **`#迁移荷花云崽` 推荐迁移至 Lotus-Yunzai**

建议迁移至 [Lotus-Yunzai](https://github.com/MOPELotus/Lotus-Yunzai)。由机器人主人先更新当前插件并重启后发送 `#迁移荷花云崽`，具体步骤见下文 [迁移到 Lotus-Yunzai](#迁移到-lotus-yunzai)。

## 维护状态

本仓库（二代）目前仍保持缓更，并未停更。后续会将 Lotus-Yunzai 的部分功能迁回本仓库，但不承诺具体时间或全量回迁。

# **警告：使用本插件会禁用或替代部分插件的部分功能，安装即同意此条款！**

# Lotus-Plugin ReFactor

`Lotus-Plugin` 的重构版，目标是把旧插件拆成可维护、可测试、profile-aware 的实现。主页面只保留概览，完整使用说明请看 [文档目录](docs/README.md)。

本项目为源码可见的专有软件（Source-Available Proprietary Software）。允许个人非商业原样使用；禁止二次修改发布、搬运、商用、售卖及去除署名。完整条款见 [LICENSE](LICENSE)。

## 迁移到 Lotus-Yunzai

由主人发送 `#迁移荷花云崽`。指令会在旧安装旁创建独立目录，自动准备 Bun、子模块、依赖并初始化。正式导入前停止旧机器人，导入成功后启动新机器人；失败时尝试恢复旧端。账号、设备与既定签到时刻保留，旧目录和原始数据不删除，已有同名目录不覆盖。仅支持 Linux，需要 Git 和安装旁目录的写权限。

迁移记录保存在安装旁 `.lotus-yunzai-migration-<旧目录名>/` 私有目录。

## 文档

完整使用说明请从 [文档目录](docs/README.md) 进入。

## 鸣谢

感谢以下项目提供的思路及技术支持：

- [MOPELotus/xiaoyao-cvs-plugin](https://github.com/MOPELotus/xiaoyao-cvs-plugin)
- [ctrlcvs/xiaoyao-cvs-plugin](https://github.com/ctrlcvs/xiaoyao-cvs-plugin)
- [Womsxd/MihoyoBBSTools](https://github.com/Womsxd/MihoyoBBSTools)
- [luguoyixiazi/test_nine](https://github.com/luguoyixiazi/test_nine)
- [luguoyixiazi/model_save](https://huggingface.co/luguoyixiazi/model_save)
- [device-plugin](https://gitee.com/liangho-ng/device-plugin)
- [kissnavel/loveMys](https://github.com/kissnavel/loveMys/)
- [ttocr 文档](https://www.ttocr.com/docs)
- [ZZZure/ZZZ-Plugin](https://github.com/ZZZure/ZZZ-Plugin)
- [Nwflower/Atlas](https://github.com/Nwflower/Atlas)
- [MOPELotus/calendar-plugin](https://github.com/MOPELotus/calendar-plugin)
- [MOPELotus/nanoka-atlas-backend](https://github.com/MOPELotus/nanoka-atlas-backend)
- [zolay-poi/achievements-plugin](https://gitee.com/zolay-poi/achievements-plugin)
- [AFanSKyQs/FanSky_Qs](https://github.com/AFanSKyQs/FanSky_Qs)
- [TimeRainStarSky/Yunzai](https://github.com/TimeRainStarSky/Yunzai)
- [yoimiya-kokomi/miao-plugin](https://github.com/yoimiya-kokomi/miao-plugin)
- [guoba-yunzai/guoba-plugin](https://github.com/guoba-yunzai/guoba-plugin)
- [Black-Cyan/napcat-plugin-douyin](https://github.com/Black-Cyan/napcat-plugin-douyin)
- [ikenxuan/karin-plugin-kkk](https://github.com/ikenxuan/karin-plugin-kkk)
- [ikenxuan/kkkkkk-10086](https://github.com/ikenxuan/kkkkkk-10086)
- [misaka20002/siliconflow-plugin](https://github.com/misaka20002/siliconflow-plugin)
- [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API)
- [HDTianRu/TianRu-plugin](https://github.com/HDTianRu/TianRu-plugin)
- [Marchen-orz/MiyoQian](https://github.com/Marchen-orz/MiyoQian)
- [kissnavel/genshin](https://github.com/kissnavel/genshin)
- [MOPELotus/TuneWeave](https://github.com/MOPELotus/TuneWeave)
- [xfdown/xiaofei-plugin](https://github.com/xfdown/xiaofei-plugin)
- [SmallK111407/earth-k-plugin](https://github.com/SmallK111407/earth-k-plugin)
- [microsoft/onnxruntime](https://github.com/microsoft/onnxruntime)
- [nilaoda/BBDown](https://github.com/nilaoda/BBDown)
- [aria2/aria2](https://github.com/aria2/aria2)
- [python-pillow/Pillow](https://github.com/python-pillow/Pillow)
- [Ljzd-PRO/nonebot-plugin-mystool](https://github.com/Ljzd-PRO/nonebot-plugin-mystool)
- [PaiGramTeam/SIMNet](https://github.com/paigramteam/simnet)
- [taskmgr818/geetest-v3-click-server](https://github.com/taskmgr818/geetest-v3-click-server)
- [MOPELotus/GT-Manual](https://github.com/MOPELotus/GT-Manual)
- [Hlhs/GT-Manual](https://gitee.com/QQ1146638442/GT-Manual)
- [UIGF-org/mihoyo-api-collect](https://github.com/UIGF-org/mihoyo-api-collect)
- [Android Open Source Project](https://source.android.com/)
- [Google Pixel 固件透明日志](https://developers.google.com/android/binary_transparency/image_info.txt)

敏感数据只允许写入 `data/` 或用户本地配置，不要提交 cookie、stoken、mid、打码平台 key、OTP secret 或远程 spawn 输出。

## 交流与反馈

使用中遇到问题，欢迎加入荷花的小群 `702211431` 反馈。
