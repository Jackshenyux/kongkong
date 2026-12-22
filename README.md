# 空空大模型 · KongKong

**给白领用的桌面生活助手：聊天、干活、点外卖、查快递、比价格，一个窗口全搞定。**

A desktop assistant for people who work all day — chat, get things done, order food, track parcels, compare prices, all in one window.

<p>
  <img alt="platform" src="https://img.shields.io/badge/macOS-Apple%20Silicon-000?logo=apple&logoColor=white">
  <img alt="platform" src="https://img.shields.io/badge/Windows-10%2F11-0078D4?logo=windows&logoColor=white">
  <img alt="version" src="https://img.shields.io/badge/version-1.7.18-6C5CE7">
</p>

---

## 中文

### 它能做什么

- **一个界面管所有模型**：本地模型、云端自定义模型、免费模型通道并存，随时切换；免费额度每天自动同步，不需要你手动刷新。
- **查快递**：只填一个快递单号就行，快递公司自动识别；取件码、取餐码直接显示在卡片里，并有一次「叮」的提醒。
- **管外卖**：首次扫码授权一次，之后自动同步订单；出餐、即将送达都会主动提示，不用反复点进 App 看。
- **购物比价**：对话里直接给出各平台叠券后的价格，选好平台确认下单；不用在被窝里翻三个 App。
- **Mac 灵动岛**：贴着摄像头的位置展开，刘海机型和胶囊机型都自适应，不挡内容、不抢焦点。
- **Windows 系统通知**：走系统原生通知中心，和 Mac 版本体验一致。
- **主题与语言**：5 套主题（含纯黑），中英文一键切换。
- **Token 用量**：按天统计输入 / 输出，随时知道这个月还剩多少额度。
- **推理等级**：low / high / ultra 三档，简单问答省额度，复杂任务给足思考。
- **意见反馈**：设置里直接写，发到作者邮箱。
- **自动更新**：启动时自动检查新版本，一键下载并安装，装完自动重开。
- **本地优先**：会话记录留在你自己的电脑上。

### 亮点

1. **免费额度自动到账** —— 每天自动拉取最新免费模型清单，零操作。
2. **生活三件套** —— 快递、外卖、比价，说一句就办，全在对话里完成。
3. **通知不打扰** —— 只有取餐码、取件码、送达这类真正要紧的事才响，并且只响一次。
4. **双端同源** —— Mac 和 Windows 用同一套界面与代码，唯一区别是通知形态。
5. **发版即更新** —— 推一个 Release，所有在用的电脑下次启动就会提示升级。

### 下载

当前版本 **v1.7.18**（2026-12-22）。装完打开就能用，不用注册、不用配置。

- **macOS（Apple Silicon）**：[kongkong-mac.dmg](https://github.com/Jackshenyux/kongkong/releases/latest/download/kongkong-mac.dmg) · 2.1 MB
- **Windows 10 / 11（64 位）**：[kongkong-win.exe](https://github.com/Jackshenyux/kongkong/releases/latest/download/kongkong-win.exe) · 35 MB

Mac 第一次打开如果提示「无法验证开发者」，右键软件图标 → 打开即可。

### 自动更新怎么工作

客户端启动时先读本仓库的 Latest Release：用 tag 作版本号，挑对应平台的安装包；读不到时退回仓库根目录的 `update-mac.json` / `update-win.json` 清单。两端都会取所有来源里版本最高的那个，避免缓存旧版本误判「已是最新」。

发新版只需两步：

1. 新建 Release，tag 填版本号，例如 `v1.8.0`；
2. 上传安装包，文件名固定为 `kongkong-mac.dmg` 和 `kongkong-win.exe`。

---

## English

### What it does

- **Every model in one window**: local models, your own cloud models and free channels side by side, switchable anytime. Free model quotas refresh every day on their own — no button to press.
- **Parcel tracking**: just paste the tracking number; the courier is detected automatically. Pickup and meal-collection codes show right in the card, with a single soft "ding".
- **Food delivery**: scan once to authorize, then orders sync automatically; ready-for-pickup and arriving-soon notices come to you instead of you refreshing an app.
- **Price comparison**: coupon-adjusted prices across platforms are shown right in the chat, then you confirm where to order.
- **Mac Dynamic Island**: expands right around the camera area, adapting to both notch and pill layouts, without covering content or stealing focus.
- **Windows native notifications**: goes through the system notification center, behaviour matches the Mac build.
- **Themes and language**: five themes including pure black, one-click Chinese/English switch.
- **Token usage**: daily input/output accounting so you always know what's left.
- **Reasoning levels**: low / high / ultra — save quota on quick questions, spend it on hard ones.
- **Feedback**: built into Settings, goes straight to the author's inbox.
- **Auto update**: checks at launch, downloads and installs in one click, then reopens itself.
- **Local first**: your conversations stay on your own machine.

### Highlights

1. **Free quota, automatically** — the free-model list refreshes daily with zero interaction.
2. **The daily-life trio** — parcels, food delivery and price comparison, all handled inside the chat.
3. **Notifications that stay out of the way** — only pickup codes, collection codes and arrivals make a sound, and only once.
4. **One codebase, two platforms** — Mac and Windows share the same UI; only the notification style differs.
5. **Ship a release, everyone updates** — publish a Release and every running copy offers the upgrade on next launch.

### Download

Current version **v1.7.18** (2026-12-22). Install and go — no sign-up, no setup.

- **macOS (Apple Silicon)**: [kongkong-mac.dmg](https://github.com/Jackshenyux/kongkong/releases/latest/download/kongkong-mac.dmg) · 2.1 MB
- **Windows 10 / 11 (x64)**: [kongkong-win.exe](https://github.com/Jackshenyux/kongkong/releases/latest/download/kongkong-win.exe) · 35 MB

On first launch macOS may warn about an unidentified developer — right-click the app icon and choose Open.

### How auto update works

On launch the client reads this repository's latest Release: the tag is the version, and the matching platform asset is the download. If no Release is found it falls back to `update-mac.json` / `update-win.json` at the repo root. Both platforms take the highest version across all sources, so a cached old manifest can't fake an "already latest".

Publishing a new version takes two steps:

1. Create a Release with the version as the tag, e.g. `v1.8.0`;
2. Attach the installers named exactly `kongkong-mac.dmg` and `kongkong-win.exe`.

---

<sub>更新清单字段 / Manifest fields: `version` `notes` `url` `size` `sha256` `published`</sub>
