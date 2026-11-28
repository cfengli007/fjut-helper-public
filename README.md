# 富丽宫助手

一款校园课程助手 App（课表 / 考试 / 成绩 / 校历），Flutter 开发，同时支持 Android 与 HarmonyOS（鸿蒙）。

> 个人学习与技术研究项目，与任何院校、机构无关；**禁止商用**（详见 [LICENSE](LICENSE)）。

## 功能

- **课表**：周视图课程格、当前周高亮、横滑切周
- **考试**：考试安排一览
- **成绩**：学期成绩与统计
- **校历**：月历视图（横滑切月）、节假日 / 调休标注、单日日程明细

## 平台与技术

| 平台 | 说明 |
|---|---|
| Android | 标准 Flutter 构建，armeabi-v7a / arm64-v8a 双 ABI 分包（R8 压缩） |
| HarmonyOS | flutter_ohos 混合栈；底部 / 侧边 Dock 为 ArkUI 原生「磨砂玻璃胶囊 + 触点光感」 |

- UI：Flutter（Dart），明暗主题自适应
- 出包：GitHub Actions 云构建（APK + HAP），应用内检查更新
- 诊断：启动即记录日志，崩溃 / 白屏可取回（`下载/fjut-helper-logs/`）

## 界面

- 浮动玻璃 Dock：横屏右侧竖条、竖屏底部横条；指尖触点光斑（浅色天蓝 / 深色白）跟手
- 选中 = 图标填色（无选中框）；划过不切页，松手定格到所指页签

## 构建

```bash
# 静态检查
flutter analyze

# Android
flutter build apk --release

# HarmonyOS（需 flutter_flutter ohos fork 工具链）
# 出包统一走 GitHub Actions：.github/workflows/build-all.yml
```

## 许可协议

本项目采用 **CC BY-NC-SA 4.0（署名-非商业性使用-相同方式共享）** 协议发布：

- **允许**：署名后进行非商业性使用、修改与再分发
- **禁止**：任何商业用途（包括但不限于售卖、广告变现、商业内部分发）
- **传染**：修改或衍生的作品须以相同协议共享

协议全文与条款说明见 [LICENSE](LICENSE)；
标准文本：<https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh>

## 免责声明

本项目为个人开发的非官方工具，不隶属、不背书于任何院校或机构；使用者应自行遵守所在学校的数据使用规定。软件按“现状”提供，不作任何担保。
