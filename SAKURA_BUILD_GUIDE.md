# SakuraRemote 专属定制版（基于 RustDesk 1.5.5 开源源码）

## 已完成的专属定制内容

1. **专属品牌与独立包名**
   - 软件名：`SakuraRemote`（Windows 窗口/元数据、托盘、Android 桌面名称）
   - Android 包名：`com.sakurajh.sakuraremote`（可与原版 RustDesk 共存）
2. **阿里云私有服务器内置免配置**
   - 直接编译内置你的阿里云服务器 `47.96.185.219`（中继 `47.96.185.219:21117`）与公钥 `62iohZy4TqLyttjmG1xcfCkk1qa5H9InqfZH9mFvkSQ=`，移除官方公网 `rs-ny.rustdesk.com` 回退；
   - 电脑和手机装完打开即直连你的阿里云，无需手填任何服务器参数。
3. **类 UU 远程“一键息屏防窥 + 连入自动息屏”**
   - 保留 Windows 10/11 原生 `WDA_EXCLUDEFROMCAPTURE` 息屏引擎（不打乱桌面窗口、不依赖复杂虚拟屏）；
   - **一级工具栏直达**：手机端底部控制栏和电脑端顶部工具栏均新增 **眼睛图标（一键息屏防窥）**，点一下电脑立刻黑屏防窥，再点一下立刻亮屏；
   - **自动息屏开关**：默认开启“远控连入自动息屏、断开自动亮屏”，**手机长按眼睛图标 / 电脑右键眼睛图标** 可随时切换开关。
4. **去除冗余入口 + RTX 3060 / 手机端极致默认参数**
   - 去掉 Pro 付费升级引导横幅、账号登录与企业通讯录/分组面板、手机端多余的独立聊天底栏；
   - 默认开启硬件编解码（RTX 3060 NVENC / 安卓硬解）、关闭 AV1 探测、默认 **最佳画质（best）+ H.265 优先 + 手机触控板模式 + 局域网直连**。

---

## 一键云端编译打包步骤（GitHub Actions，约 15–20 分钟）

1. 在你的 GitHub（`sakurajh`）新建一个空仓库，例如 **`SakuraRemote`**（建议设为 **Private 私有仓库**，保护你的服务器 IP 与公钥）。
2. 在本机打开 PowerShell 执行以下命令推送代码（只需执行一次）：

```powershell
cd f:\Gemini-program\远程\SakuraRemote
git remote set-url origin git@github.com:sakurajh/SakuraRemote.git
git push -u origin main
```

3. 打开 GitHub 仓库的 **Actions** 页面 → 左侧选择 **`Build SakuraRemote (Windows x64 + Android ARM64)`** → 点击右上角 **`Run workflow`**。
4. 等待编译完成后，在页面底部的 **Artifacts** 区域直接下载：
   - **`SakuraRemote-Windows-x64`** → 解压得 `SakuraRemote-1.5.5-x86_64.exe`（装在电脑）
   - **`SakuraRemote-Android-arm64`** → 解压得 `SakuraRemote-1.5.5-arm64.apk`（装在手机/平板）

> 提醒：请确保阿里云 `47.96.185.219` 安全组入方向已放行 `21115/tcp`、`21116/tcp`、`21116/udp`、`21117/tcp`。
