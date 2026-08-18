# K8s 复盘器

Deployment + Service 两章的复盘 App，手机上随时翻。

七个页签：**Deploy / Service / 易错 / 排查 / 闪卡 / 测验 / 卡壳**

- **易错** —— 11 处你自己写错过的地方，点开看原因不看答案
- **闪卡** —— 20 张，答不上按「不会」会再出现
- **测验** —— 12 题，即时判对错带解析
- **卡壳** —— 记「我不懂的是 X」，存手机本地，可一键复制

---

## 怎么生成 APK

### 1. 建仓库

GitHub 上新建一个仓库（Public 或 Private 都行）。

### 2. 上传

把这个文件夹里的**全部内容**传上去，注意 `.github` 是隐藏文件夹，别漏了。

网页拖拽上传可能会漏掉隐藏文件夹，建议用命令行：

```bash
cd k8s-review
git init
git add -A
git commit -m "init"
git branch -M main
git remote add origin https://github.com/你的用户名/仓库名.git
git push -u origin main
```

### 3. 等构建

推上去后打开仓库的 **Actions** 页签，会看到一个正在跑的任务，大约 5–8 分钟。

### 4. 下载 APK

两个地方都能拿：

- **Actions** → 点进那次构建 → 底部 **Artifacts** → `k8s-review-apk`（是个 zip，解压得到 apk）
- **Releases** 页面 → 直接下载 `app-debug.apk`

### 5. 装到手机

传到手机后点击安装。系统会提示「未知来源」，允许即可——这是 debug 签名包，正常现象。

---

## 常见问题

**Actions 页面没有任何任务？**
仓库 Settings → Actions → General → 确认 Actions 权限是启用的。

**构建失败在最后一步（发布 Release）？**
Settings → Actions → General → Workflow permissions → 选 **Read and write permissions**。
APK 在 Artifacts 里还是能下载的，不影响使用。

**想改内容？**
只需要改 `www/index.html` 一个文件，推上去自动重新构建。
易错点在 `ERRS` 数组，闪卡在 `CARDS`，测验在 `QS`，都在文件底部的 script 里。
