# 空空大模型 · 自动更新仓库

客户端启动时会自动向本仓库检查新版本，用户无需任何操作。

## 发新版本（两步）

1. 在 **Releases** 里点 `Draft a new release`，Tag 填版本号，例如 `v1.8.0`（客户端取的就是这个 tag）。
2. 上传安装包，**文件名固定**，方便老版本客户端永远从同一个地址下载：
   - Mac：`kongkong-mac.dmg`
   - Windows：`kongkong-win.exe`

发布即可。老客户端下次启动（或点齿轮里的「自动更新」）会提示有新版本。

## 说明

- 版本比较：客户端 `/api/version` 的版本 vs Release 的 tag（去掉开头的 v）。
- 找不到 Release 时，客户端会退回到本仓库根目录的 `update-mac.json` / `update-win.json` 清单。
- 清单字段：`version` `notes` `url` `size` `sha256` `published`。
