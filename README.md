# 富丽宫助手

福建理工大学校园助手 Android 客户端：**课表 / 考试成绩 / 考试时间 / 校历**。

- 通过学校 WebVPN / 校园网直连登录统一认证与教务系统，纯 Dart 抓取，无第三方后端
- 会话持久化：有效期内打开即用，免重复登录
- 校历支持法定节假日与调休（班/休标记，与校历一致处接管国务院放假安排，不一致按校历）
- 深色模式、edge-to-edge 透明导航栏、大屏横竖屏自适应
- 内置检查更新（启动时 + 设置页）

## 下载

前往 [Releases](https://github.com/cfengli007/fjut-helper/releases) 下载最新 APK。

国内镜像（Cloudflare R2 对象存储，同步自本仓库 Release）：

```
https://pub-9af78198773a4c3ba438f3fd34a748a4.r2.dev/apk/fjut-helper-v1.4.0.apk
```

更新清单 `latest.json`（App 检查更新读取，Cloudflare / jsDelivr / GitHub 三路）：

```
https://fjut-helper.pages.dev/latest.json
https://cdn.jsdelivr.net/gh/cfengli007/fjut-helper@main/latest.json
https://raw.githubusercontent.com/cfengli007/fjut-helper/main/latest.json
```

## 版本

| 版本 | 说明 |
| --- | --- |
| v1.4.0 | 课表块顶格排满课程名不再截断、检查更新修复（失败不再误报已是最新+缓存穿透）、设置页拆分版本/检查更新/关于 |
| v1.3.0 | 校历日期数字居中、课表教室格式统一「楼 教室号」并完整显示、深色底部灰条根治、Dock 降高、Dock 左右滑动切页 |
| v1.2.0 | 课表格子显示教师名并居中填满、浮动圆角玻璃 Dock 根治深色白条、校历色点居中、901 会话失效自动重登+cookie 保活、成绩页当前学期优先 |
| v1.1.0 | 深色导航条修复（edge-to-edge 透明导航栏）、课表格子拉高首屏 8 节、校历班/休与事项色点重构、启动/设置页检查更新 |
| v1.0.0 | 首个版本：课表 / 成绩 / 考试 / 校历，双通道登录（校园网直连 / WebVPN），深色模式 |

## 发布流程（维护者）

```bash
# 1. 构建（源码仓库 github.com/cfengli007/fjut-app）
flutter build apk --release

# 2. 发布到本仓库（GitHub Release，国内慢但可作回退源）
gh release create v1.4.0 app-release.apk \
  --repo cfengli007/fjut-helper \
  --title "v1.4.0" --notes "更新说明"

# 3. 同步国内镜像（Cloudflare R2，wrangler CLI 已登录）
#    从 GitHub 公开库直接同步：
gh release download v1.4.0 -R cfengli007/fjut-helper -p "fjut-helper-v1.4.0.apk" -D /tmp/dist/apk
wrangler r2 object put fjut-helper/apk/fjut-helper-v1.4.0.apk --file /tmp/dist/apk/fjut-helper-v1.4.0.apk --remote
wrangler r2 object put fjut-helper/latest.json --file latest.json --remote   # 更新清单同步（wrangler 4 必须 --remote，否则只写本地模拟器）

# 4. 清单同步到 Pages / git（App 三路读取）
wrangler pages deploy /tmp/dist --project-name fjut-helper   # 仅 latest.json 即可
git add latest.json && git commit -m "release: v1.1.0" && git push
```

> R2 公网地址：`https://pub-9af78198773a4c3ba438f3fd34a748a4.r2.dev`（bucket `fjut-helper`）。

## 项目结构

源码仓库（私有）：[cfengli007/fjut-app](https://github.com/cfengli007/fjut-app)

- `lib/core`：WebVPN / CAS 加密 / 裸 Socket 容错通道
- `lib/services`：教务接口 / 校历接口 / 会话存储 / 更新检查
- `lib/models`：数据模型 + 校历「班/休」合并引擎
- `lib/ui`：Material 3 界面（课表 / 考试 / 成绩 / 校历 / 设置）

## 免责

仅供本校学生个人学习使用，请勿高频访问教务接口。
