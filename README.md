# Uncloud-music-Android

<p align="center">
  <strong>极简低运存的网易云音乐 LibXposed API 102 模块</strong><br />
  内置 QuickJS-NG 懒加载落雪音源跨平台替换 · 网易云原生风格界面精简
</p>

<p align="center">
  <img alt="LibXposed API 102" src="https://img.shields.io/badge/LibXposed-API%20102-EC4141?style=flat-square" />
  <img alt="ABI" src="https://img.shields.io/badge/ABI-arm64--v8a-262A30?style=flat-square" />
  <img alt="Android" src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=flat-square" />
  <img alt="License" src="https://img.shields.io/badge/License-AGPL--3.0-blue?style=flat-square" />
</p>

---

## 项目简介

**Uncloud-music-Android** 是一款面向网易云音乐 Android 客户端的轻量级 LibXposed (API 102) 模块。  
模块专注于**极低内存开销**与**原生级 UI 融合**：平时无独立后台进程驻留，仅在需要换源时懒加载嵌入式 QuickJS-NG 引擎执行用户自备的落雪音乐（LX Music）自定义 `.js` 音源脚本，空闲后自动销毁回收原生内存；同时内置可精细开关的网易云界面净化套件。

> 本仓库仅提供已编译的 **Release 安装包**、`README.md` 与 `AGPL-3.0` 许可证文件，不托管源代码，也不内置任何第三方音源脚本或音频资源。

---

## 核心特性

### 1. 极致低运存架构
- **零独立进程 & 无桌面图标**：配置与脚本管理完整寄生在网易云「设置」内，模块自身平时不占用后台进程内存（0 MB）。
- **嵌入式 QuickJS-NG 懒加载**：采用原生 `arm64-v8a` 编译的 QuickJS-NG 引擎，16 MB 堆上限保护；仅在触发换源时按需启动，空闲超时（默认 60 秒，可调 30–300 秒）后自动销毁归零。
- **零重型依赖 & 极速冷启动**：纯 Android 原生 View + Canvas 矢量自绘 UI（零 AndroidX / Compose / Material / OkHttp 依赖），非主进程直接 `detach()`，实测主线程同步冷启动耗时约 20–26 ms。

### 2. 落雪音源跨平台替换
- **播放页一键换源**：在歌曲播放页单击歌曲名称，即可呼出跨平台选歌面板。
- **全平台搜索与自主选择**：自动识别当前脚本声明的支持平台（`wy` / `tx` / `kg` / `kw` / `mg`），展示候选曲目时长与可点击音质标签。
- **最高音质优先与严格排序**：默认目标音质为最高档 **`母带 (master)`** 并支持自动逐级降级；选歌页音质标签严格按 `母带 → 全景声+ → 全景声 → Hi-Res → 24bit → FLAC → 320k → 128k` 从左到右降序排列。
- **单曲记忆与下载覆写**：支持勾选「记住此曲替换选择」，后续再次播放或下载该曲目时自动复用所选跨平台音源。

### 3. 深度同步网易云原生设置体验
- **双端设置页无缝注入**：同时兼容网易云现代 React Native 设置页与经典原生设置页，入口自动跟随浅色 / 深色皮肤主题。
- **全屏沉浸式二级设置页**：采用与网易云官方一致的沉浸式返回导航、无边框分组卡片、自绘网易红白胶囊开关与底部单选面板，所有配置一目了然。

### 4. 界面精简（总开关 + 4 大类 15 项二级菜单）
- **开屏与弹窗净化**：跳过开屏广告、禁用摇一摇广告、隐藏底部与首页推广引导气泡。
- **底部导航栏精简**：可按需隐藏「播客 / 漫游」「笔记 / 广场」「关注 / 社区」「K歌 / 直播 / 派对」，剩余 Tab 自动均分补位居中。
- **播放页与 VIP 推销清理**：移除「正在试听中」与 VIP 价格推销胶囊、右上角「免 · 续时长」、首页「开启免费听歌模式」及各类 VIP 推广弹窗，保留完整听歌与播控体验。
- **侧边栏与信息流净化**：隐藏侧边栏黑胶 VIP 卡片与商城/云贝等营销项并实现零闪烁纵向紧缩去留白；在网络层置空首页 Banner 与评论区/信息流广告。

---

## 环境要求

| 项目 | 要求 |
| :--- | :--- |
| 系统版本 | Android 8.0 (API 26) 及以上 |
| CPU 架构 | `arm64-v8a` |
| Xposed 框架 | 支持 **LibXposed API 102** 的 LSPosed |
| 目标应用 | 网易云音乐 Android 版（已在 `v9.6.50` 真机实测验证） |

---

## 安装与使用

1. 前往本仓库 [Releases](https://github.com/TimeseekerKK/Uncloud-music-Android/releases) 页面下载最新版本的 `Uncloud-music-Android-v*.apk` 并安装。
2. 打开 **LSPosed 管理器** → 模块列表启用 **Uncloud-music-Android** → 仅勾选 **网易云音乐** 作为作用域。
3. 强行停止并重新启动网易云音乐。
4. 进入网易云音乐 **设置** 页，点击顶部的 **Uncloud-music-Android** 进入全屏配置页：
   - 点击 **「+ 导入 .js」** 导入你自备的落雪音乐（LX Music）音源脚本，可点击「自检」确认平台与音质加载正常；
   - 按需开启 **「启用界面精简」** 总开关，并在 **「自定义精简项目」** 中自由勾选要精简的模块。
5. 播放任意歌曲时，**轻点播放页的歌曲名称** 即可打开跨平台搜歌与音质选择面板。

---

## 隐私说明

- 所有模块设置、导入的 `.js` 脚本与已记忆的换源映射均仅保存在本机网易云私有目录（`files/lx_ncm/`），不向任何第三方服务器回传配置或隐私数据。
- 调试日志默认关闭，开启后亦自动对 URL 中的 `key` / `token` / `apiKey` 等敏感参数执行脱敏处理。

---

## 开源许可与免责声明

- 本项目采用 **GNU Affero General Public License v3.0 (AGPL-3.0)** 许可协议，完整条款请参阅 [LICENSE](./LICENSE)。
- 本模块仅用于 Android Hook 技术研究与个人界面优化交流，不内置、不提供、不分发任何版权音频或第三方音源接口；请尊重并支持正版音乐，使用本模块及第三方脚本所产生的一切风险与法律责任由使用者自行承担。
