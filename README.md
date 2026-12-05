# 咻咿待办 · TodoMaster

[![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](#环境要求)
[![Java 17](https://img.shields.io/badge/Java-17-E76F00)](#环境要求)
[![Gradle 8.14.3](https://img.shields.io/badge/Gradle-8.14.3-02303A?logo=gradle&logoColor=white)](#构建与安装)
![本地存储](https://img.shields.io/badge/数据-本地存储-8D73E8)

咻咿待办是一款原生 Android 待办应用，用来管理日常任务、截止日期和周期提醒。任务保存在本机，无需注册或登录。你可以在清单、日历和桌面小组件中查看任务。

## 功能

| 功能 | 说明 |
| --- | --- |
| 待办清单 | 新建、编辑、完成和删除待办，设置备注、分类、优先级和截止时间。误删后可从回收站恢复。 |
| 子任务 | 把普通待办拆成可独立勾选的步骤，首页卡片显示完成进度。 |
| 搜索与筛选 | 按标题搜索，并按分类、完成状态、优先级或截止时间筛选。 |
| 拖动排序 | 长按卡片右侧把手，拖动时其他卡片会滑开让位，松手后保存新顺序。 |
| 待办提醒 | 设置截止时间后，可添加多个提前提醒或指定日期和时间。支持自定义提醒音。 |
| 定时任务 | 设置下次执行时间和固定间隔，间隔可按天、小时、分钟组合。到执行时间提醒，可随时暂停或继续。 |
| 日历 | 以月视图查看有截止时间的普通待办，点选日期查看当天安排，再点卡片查看详情。 |
| 桌面小组件 | 为普通待办和定时任务提供紧凑与宽版小组件，可快速查看或新建任务。 |
| 本地备份 | 导出任务和设置，换机或重装后可手动恢复。 |

## 使用说明

1. 点击首页底部的 **添加待办**，填写标题并保存。需要提醒时，先设置截止时间，再点 **添加提醒时间**。
2. 点击首页的 **我的待办 ⌄** 切换到 **定时任务**。例如将下次执行时间设为 09:00、间隔设为 1 小时 30 分钟，对应的提醒时间为 09:00、10:30、12:00。
3. 从右上角 **更多 → 日历** 查看按日期排列的待办。从 **更多 → 设置** 可管理提示音、精准提醒和备份。
4. 如果收不到提醒，打开 **设置 → 提醒状态检查**，核对通知权限和精准提醒授权，再发送一条测试提醒。

## 界面预览

下图为日历设计稿，实际界面会随屏幕大小和任务内容调整。

<img src="design/咻咿待办-日历首页美术稿.png" width="280" alt="咻咿待办月历与当日安排设计稿">

## 构建与安装

### 环境要求

- JDK 17
- Android SDK Platform 37 和 Android SDK Build Tools 36.0.0
- 运行设备为 Android 8.0（API 26）或更高版本

在 Android Studio 中打开仓库根目录，完成 Gradle 同步后运行 `app` 模块。也可以在配置好 Android SDK 的环境中使用仓库自带的 Gradle Wrapper：

```powershell
# Windows
.\gradlew.bat :app:assembleDebug
```

```bash
# macOS / Linux
./gradlew :app:assembleDebug
```

APK 输出到 `app/build/outputs/apk/debug/app-debug.apk`。将它复制到手机安装，或连接测试设备后运行：

```sh
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## 设计文档

- [移动端界面视觉规范](design/移动端界面视觉规范.md)
- [子任务清单设计方案](design/子任务清单设计方案.md)
- [日历功能设计方案](design/日历功能设计方案.md)
- [桌面小组件设计方案](design/桌面小组件设计方案.md)
- [本地备份与恢复方案](design/本地备份与恢复方案.md)

## GitHub Topics

可在仓库的 **About → Topics** 中使用以下标签：

`android` · `java` · `todo-app` · `task-management` · `reminders` · `offline-first`
