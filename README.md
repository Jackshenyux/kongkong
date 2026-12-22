# 空空大模型 · KongKong

**给白领用的桌面生活助手：聊天、干活、点外卖、查快递、比价格，一个窗口全搞定。**

A desktop assistant for people who work all day — chat, get things done, order food, track parcels, compare prices, all in one window.

<p>
  <img alt="platform" src="https://img.shields.io/badge/macOS-Apple%20Silicon-000?logo=apple&logoColor=white">
  <img alt="platform" src="https://img.shields.io/badge/Windows-10%2F11-0078D4?logo=windows&logoColor=white">
  <img alt="version" src="https://img.shields.io/badge/version-1.7.21-6C5CE7">
</p>

---

## 中文

### 它能做什么

- **一个界面管所有模型**：本地模型、云端自定义模型、免费模型通道并存，随时切换；免费额度每天自动同步。
- **查快递**：只填一个快递单号就行，快递公司自动识别；取件码、取餐码直接显示，并有一次「叮」的提醒。
- **管外卖**：首次扫码授权一次，之后自动同步订单；出餐、即将送达会主动提示。
- **购物比价**：对话里直接给出各平台叠券后的价格，选好平台确认下单。
- **双端同步**：Mac 和 Windows 连同一个 WiFi，一台生成 6 位配对码、另一台输入，对话记录和设置自动互通，不用注册账号。
- **Mac 灵动岛 / Windows 系统通知**：两端体验一致，只有通知形态不同。
- **主题与语言**：5 套主题（含纯黑），中英文一键切换。
- **Token 用量、推理等级（low / high / ultra）**：省额度还是多思考，自己定。
- **意见反馈**：设置里直接写，发到作者邮箱。
- **自动更新**：启动时自动检查新版本，带进度条下载，装完自动重开。
- **本地优先**：会话记录留在你自己的电脑上。

### 下载

当前版本 **v1.7.21**（2026-12-22）。装完打开就能用，不用注册。

- **macOS（Apple Silicon）**：[kongkong-mac.dmg](https://aka.doubaocdn.com/s/bJ3CBs7GMx) · 2.1 MB
- **Windows 10 / 11（64 位）**：[kongkong-win.exe](https://aka.doubaocdn.com/s/16SZVOTfrU) · 35 MB

Mac 第一次打开如果提示「无法验证开发者」，右键软件图标 → 打开即可。

### 双端同步怎么用

1. 两台电脑连同一个 WiFi；
2. 在 A 台打开设置 → 双端同步 → 「生成配对码」，屏幕会显示 6 位数字；
3. 在 B 台同一个位置输入这 6 位数字，点「配对」；
4. 连上以后两边的对话、主题、模型设置每十几秒自动对齐。

如果一端连不上（常见于开了防火墙的 Windows），就反过来：让 B 台生成配对码，在 A 台输入。

### 自动更新怎么工作

客户端启动时先读仓库根目录的 `update-mac.json` / `update-win.json` 清单，再读 Latest Release，两端取所有来源里版本最高的那个，下载时显示进度条并校验 SHA256。

发新版：更新两个清单里的 `version` `url` `size` `sha256` `published`，必要时再建一个 Release 挂安装包（文件名固定 `kongkong-mac.dmg` / `kongkong-win.exe`）。

---

## English

### What it does

- **Every model in one window**: local models, your own cloud models and free channels side by side. Free quotas refresh daily.
- **Parcel tracking**: paste one tracking number, the courier is detected automatically; pickup codes show in the card with a single soft "ding".
- **Food delivery**: authorize once by QR, orders then sync automatically.
- **Price comparison**: coupon-adjusted prices across platforms appear in the chat; you confirm where to order.
- **Device sync**: put your Mac and PC on the same Wi-Fi, create a 6-digit code on one, enter it on the other — chats and settings stay aligned. No account needed.
- **Mac Dynamic Island / Windows native notifications**: same experience, only the notification style differs.
- **Themes and language**: five themes including pure black, one-click Chinese/English switch.
- **Token usage and reasoning levels** (low / high / ultra).
- **Feedback** built into Settings.
- **Auto update** with a download progress bar and SHA256 verification.
- **Local first**: conversations stay on your own machine.

### Download

Current version **v1.7.21** (2026-12-22).

- **macOS (Apple Silicon)**: [kongkong-mac.dmg](https://aka.doubaocdn.com/s/bJ3CBs7GMx) · 2.1 MB
- **Windows 10 / 11 (x64)**: [kongkong-win.exe](https://aka.doubaocdn.com/s/16SZVOTfrU) · 35 MB

On first launch macOS may warn about an unidentified developer — right-click the app icon and choose Open.

### How device sync works

1. Both computers on the same Wi-Fi.
2. On computer A: Settings → Device sync → Create code; a 6-digit number appears.
3. On computer B: enter that code and press Pair.
4. Chats, theme and model settings then align every few seconds.

If one side cannot reach the other (common on Windows with the firewall on), do it in reverse: create the code on B and enter it on A.

### How auto update works

On launch the client reads `update-mac.json` / `update-win.json` at the repo root, then the latest Release, and takes the highest version across sources. Downloads show progress and are checked against SHA256.

---

<sub>更新清单字段 / Manifest fields: `version` `notes` `url` `size` `sha256` `published`</sub>
