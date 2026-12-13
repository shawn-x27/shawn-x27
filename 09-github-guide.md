# GitHub 私有仓库 · 傻瓜操作手册（全程点鼠标，零命令行）

> 适用：Mac 电脑。不用敲任何 `git` 命令，不用配 SSH 钥匙。
> 原理：装一个叫 **GitHub Desktop** 的软件，它把所有命令变成了按钮。

---

## 动手前：先看一眼敏感信息（我已经替你查过一遍）

我逐字检查过这 10 个档案文件：
- 没有密码、Token、密钥、完整银行卡号、身份证号 ✅
- 有：手机号、邮箱（01-basic.md）、财务金额（05-projects.md）

私有仓库 = 只有你自己能看，别人搜不到。如果你连手机号/邮箱/金额都不想放，跟我说一声，我改成"见本地备份"再帮你重存一份。

---

## 第一部分：今天先把档案传上去（约 10 分钟）

### 第 1 步 · 装软件
1. 打开浏览器（Safari 或 Chrome），地址栏输入 `desktop.github.com`，回车。
2. 点绿色的 **Download for macOS**，下载一个 `.dmg` 文件。
3. 双击打开下载的文件，把出现的图标拖进"应用程序"文件夹。
4. 打开"启动台"（Launchpad），找到 **GitHub Desktop** 点开。

### 第 2 步 · 登录
1. 软件打开后，点 **Sign in with your browser**（用浏览器登录）。
2. 浏览器会自动跳到 GitHub 网页；如果没登录，先输你自己的账号密码登录。
3. 网页上点 **Authorize desktop**（授权桌面软件）。看到成功后，切回软件。
   > 这一步之后，推送/拉取都自动用浏览器授权，**不用再配 SSH 钥匙**。

### 第 3 步 · 建私有仓库
1. 软件顶部菜单：**File → New repository**。
2. **Name** 填：`personal-profile`
3. **Local path** 点 **Choose...**，选"桌面"（好找）。
4. ⚠️ 这个窗口**没有** Private 选项——正常，GitHub Desktop 建仓库时不问这个，私有设置在推送那一步（第 5 步）。
5. **不要**勾 "Initialize this repository with a README"。
6. 点 **Create Repository**。

### 第 4 步 · 把档案文件放进去（Windows 版）

档案文件在 Mac 上，要先传到 Windows。已打包成 `personal-profile.zip`（11 个 md，英文文件名，Windows 解压不乱码）。

1. **传文件**：在 Mac 上把 `personal-profile.zip` 用微信文件传输助手发给自己，Windows 端接收并保存到桌面。
2. **解压**：在桌面右键 zip → "全部解压缩"，得到 `personal-profile` 文件夹。
3. **放进仓库**：把解压出的 `personal-profile` 文件夹整个拖进 `~/Desktop/workbuddy/`，跟已建的仓库目录合并。
   - ⚠️ 里面有个隐藏的 `.git` 文件夹，**不要删、不要覆盖**，那是仓库记录。若提示"是否替换"，选"跳过/合并"，只让 md 文件进去。
4. 切回 GitHub Desktop，左侧 Changes 会从 `0 changed files` 变成 **11 个文件**，前面都打了勾。

> 附：如果以后在 Mac 上操作，直接访达 `Shift+Command+G` 粘贴
> `~/WorkBuddy/.../personal-profile`，
> 全选 11 个 md 复制到仓库目录即可，传输这步可省。

### 第 5 步 · 提交并推送（上传）
1. 软件**左下角**有个输入框（Summary），输入一句话：`初始化个人档案`
2. 点下面的蓝色按钮 **Commit to main**。
3. 第一次推送时右上角按钮是 **Publish repository**，点它。
4. ⚠️ 弹出的窗口里**一定勾上 "Keep this code private"**（这就是私有设置，漏勾仓库就是公开的），点 Publish。
   - 仓库名保持 `personal-profile`，别改成 `shawn-x27`。
5. 完成。打开浏览器进 github.com 你的主页，能看到 `personal-profile` 仓库，点进去有 11 个文件，右上角有个 **Private** 标记。

---

## 第二部分：以后每次更新（3 下鼠标）

只要档案有改动，重复这三下：

1. 改完文件 → 打开 GitHub Desktop（左侧自动列出改动的文件）。
2. Summary 框写一句本次改了啥，比如"更新职业信息"，点 **Commit to main**。
3. 点右上角 **Push origin**。

> 每次commit都会留一条历史记录，随时能看"什么时候改了什么"。

---

## 第三部分：开工前拿最新版 / 换新电脑

**每天开工前（在已经装好软件的电脑上）：**
- 打开 GitHub Desktop，点上方 **Fetch origin**；如果有新版本，会出现 **Pull origin** 按钮，点一下就同步到本地了。
- 然后让 AI 读本地档案即可（先读 SKILL.md）。

**换新电脑时：**
1. 新电脑装 GitHub Desktop → 用浏览器登录同一个账号。
2. 菜单 **File → Clone repository...** → 选 `personal-profile` → 选保存位置 → 点 **Clone**。
3. 全部档案自动下载到新电脑，完成。

---

## 第四部分：改错了，恢复旧版本

1. GitHub Desktop 上方点 **History**（历史）标签，会看到一列提交记录。
2. 点开某一条，右侧显示那次改了哪些文件。
3. 找到改错之前的那一条，点 **Revert this commit**（撤销这次改动）。
4. 再走一遍第二部分的 Commit + Push，旧版本就恢复了。
   > 撤销也会被记录成一次新提交，历史不会丢，放心操作。

---

## 常见问题

| 现象 | 怎么办 |
|---|---|
| Push 报错让重新登录 | 菜单 File → Sign out，再 Sign in with your browser 重登一次 |
| 网页上找不到仓库 | 确认第 3 步勾了 Private；确认第 5 步 Push origin 点成功了 |
| 看不到 10 个文件 | 确认文件粘贴到了桌面的 personal-profile 文件夹里，而不是原工作区 |
| 两台电脑改冲突了 | 先 Pull，软件会提示冲突，手动选保留哪版；实在不行用第四部分恢复 |

---

## 更省事的选择（可选）

如果你不想折腾这些，我可以用 GitHub CLI 一口气帮你建好私有仓库并推送——你只需要告诉我 GitHub 用户名，并授权我使用命令行。你之前说授权由你自己做，所以我先按"教你操作"走；想让我代劳随时说。
