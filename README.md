<div align="center">

# 次元生活状态栏 · Anime Life HUD

把专注、运动和每天的小目标，写进一份会升级的校园手账。

**iPhone · Scriptable · 单文件 · 可离线运行**

[下载主脚本](https://raw.githubusercontent.com/wx-squared/AnimeLifeHUD/main/outputs/AnimeLifeHUD.js) · [安装方法](#安装方法) · [桌面小组件](#桌面小组件) · [快捷指令](#快捷指令)

</div>

| 白天 · 樱花天台 | 黄昏 · 放学时分 | 夜晚 · 星光窗灯 |
| :---: | :---: | :---: |
| ![白天的女角色与状态栏](docs/images/day.jpg) | ![黄昏的男角色与主线进度](docs/images/sunset.jpg) | ![夜晚亮起的教学楼](docs/images/night.jpg) |

天台的光线随本地时间变化。傍晚 5 点到 7 点，天空从暖橙色渐渐转入夜色。点一下角色，看看专注、疲惫或刚完成主线时的不同独白。也可以在设置里固定喜欢的时段，切换背景音乐。

## 在天台上过一天

| ① 开一轮专注 | ② 记一次运动 | ③ 推进一条主线 |
| :---: | :---: | :---: |
| ![双环怀表专注计时器](docs/images/focus.jpg) | ![选择跑步 60 分钟并预览奖励](docs/images/sport.jpg) | ![校园速写主线已完成六格](docs/images/quest.jpg) |

假设你的主线是「画完第一本校园速写」。先定半小时画一页，完成后获得 **35 XP**。放学后跑步一小时，再获得 **60 XP**，次晨额外恢复 **20 HP**。如果这一页刚好是个里程碑，点一下「推进里程碑」，就能为主线再盖一枚章。

- **专注**：自选 1–180 分钟，支持暂停、继续和重置。按完成时长结算，60 分钟可获得 70 XP。
- **行动**：运动按类型和时长记录，力量训练按部位记录。运动消耗精力（HP），恢复专注（MP），降低过载（OVL）。确认前可预览变化。
- **主线**：同时管理三个目标，各自设置名称和截止日。每次手动推进 10%，集满十格后可开启下一阶段。

## 回看这个月，收藏自己的称号

| 生活手账 | 成就图鉴 |
| :---: | :---: |
| <img src="docs/images/journal.jpg" width="320" alt="每日评级和月度小结"> | <img src="docs/images/badge.jpg" width="320" alt="按品质和分类查看成就"> |
| 从「我的 → 生活手账」进入。点选日期查看当天状态，翻月回顾专注时长、运动次数和经验。 | 点首页昵称进入图鉴。共 73 枚成就，包含隐藏条件和生日限定成就，可佩戴已解锁的称号。 |

打开应用或完成行动会自动打卡，单纯刷新小组件不会打卡。日历上，绿色代表优秀，蓝色代表良好，黄色提醒疲惫，红色提示过载，灰色表示没有记录。生日标星，未完成主线的截止日标旗。

## 桌面小组件

![小号头像三环、中号半身状态栏和大号完整主线预览](docs/images/widgets.jpg)

| 尺寸 | 桌面显示 | 点按操作 |
| --- | --- | --- |
| 小号 2×2 | 角色头像与三环状态 | 打开首页 |
| 中号 4×2 | 半身立绘与 HP、MP、OVL | 直达专注、行动或主线 |
| 大号 4×4 | 天台全景、角色、等级和主线进度 | 直达专注、行动或主线 |

> 应用截图使用演示数据，小组件为模拟预览。实际布局随设备变化，桌面刷新时间由 iOS 调度，可能晚于应用内的状态变化。

## 安装方法

1. 在 iPhone 上安装 [Scriptable](https://scriptable.app/)，打开一次以创建脚本目录。
2. 下载 [AnimeLifeHUD.js](https://raw.githubusercontent.com/wx-squared/AnimeLifeHUD/main/outputs/AnimeLifeHUD.js)。若浏览器直接显示源码，用分享菜单存储到「文件」，确认文件名以 `.js` 结尾。
3. 将文件放入 **iCloud 云盘 → Scriptable**，在 Scriptable 中运行 `AnimeLifeHUD`，登记昵称、角色和选填生日。
4. 长按桌面添加 Scriptable 小组件，选择喜欢的尺寸。编辑小组件，将 **Script** 设为 `AnimeLifeHUD`。

角色、背景和音乐选段都在主脚本内。**无需下载整个仓库，也不用另装小组件脚本。**

## 快捷指令

在 iOS「快捷指令」中添加 Scriptable 的「运行脚本」操作，选择 `AnimeLifeHUD`，将下表中的英文参数作为文本传入。每次运行只传一个参数。

| 参数 | 用途 |
| --- | --- |
| `sleep_charge` | 睡前记录休眠时间 |
| `morning_wake` | 起床时记录唤醒时间，与休眠记录配对计算时长 |
| `distraction` | 记录一次分心 |
| `workout` | 快速记录运动，按 30 分钟标准奖励，不补记实际分钟数 |

要记录实际运动时长，请在「行动 → 运动」里选择类型和分钟数。睡眠时长来自快捷指令的时间差，并非健康传感器数据。

## 更新与备份

更新前请备份主存档 `anime_life_hud_academy01.json` 和所有月档 `anime_life_hud_academy01_YYYY-MM.json`。更新时只替换同名 JS 文件，保留 JSON 文件、小组件和快捷指令配置。

## 音乐署名

[Kevin MacLeod](https://incompetech.com/) 的 *Easy Lemon*、*Carefree*、*Bossa Antigua*、*Porch Swing Days - slower* 采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 授权。内嵌版本经过节选、单声道转码、响度调整和淡入淡出处理。
