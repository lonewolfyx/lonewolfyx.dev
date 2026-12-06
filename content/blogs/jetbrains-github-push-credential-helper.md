---
title: JetBrains IDE 推送到 GitHub 失败？
date: 2026-12-06
---

在 IntelliJ IDEA、WebStorm 等 JetBrains IDE 中，通过 HTTPS 向 GitHub 推送时，可能会弹出「登录 GitHub」的对话框，或收到 `remote: Repository not found.` 的报错。如果同一个仓库在终端里可以正常推送，可以让 IDE 使用 Git 已配置的凭据帮助程序。

![JetBrains IDE 弹出「登录 GitHub」对话框](/blogs/jetbrains-github-push-credential-helper/github-sign-in.png)

![JetBrains IDE 推送失败，提示 Repository not found](/blogs/jetbrains-github-push-credential-helper/github-push-failed.png)

## 勾选 Use credential helper 并重新推送

1. 打开 **Settings → Version Control → Git**（**设置 → 版本控制 → Git**）。
2. 在 Git 设置页向下滚动，勾选 **Use credential helper（使用凭据帮助程序）**，然后点击 **确定**保存。

![「版本控制 → Git」设置页，红框标出已勾选的「使用凭据帮助程序」](/blogs/jetbrains-github-push-credential-helper/use-credential-helper.png)

保存后，回到项目，从 **Git → Push（推送）** 打开推送窗口，确认目标仓库和分支，再点击 **Push**。已经在本地提交的改动可以直接重新推送。推送完成后，到 GitHub 的目标分支确认这笔提交已出现。

## 为什么勾选后可以推送？

JetBrains IDE 默认使用自己的凭据管理机制，执行推送等远程 Git 操作时会覆盖 Git 配置中的凭据帮助程序。勾选后，Git 就可以使用已配置的凭据帮助程序为 HTTPS 推送提供凭据。例如，终端已经通过 macOS 钥匙串或 Git Credential Manager 登录 GitHub 时，IDE 推送也可以使用相应的凭据。[JetBrains 官方说明](https://support.jetbrains.com/hc/en-us/articles/40159198237330-Remote-git-operations-in-the-IDE-override-credential-helper-option)

如果终端也报 `Repository not found`，先执行 `git remote -v` 核对推送地址，再确认当前 GitHub 账号有目标仓库的写入权限。私有仓库在当前凭据无权访问时也可能返回这条错误。[GitHub 官方排查文档](https://docs.github.com/en/repositories/creating-and-managing-repositories/troubleshooting-cloning-errors#error-repository-not-found)
