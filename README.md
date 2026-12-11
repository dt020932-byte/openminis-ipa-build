# OpenMinis IPA 自行编译

用 GitHub Actions 在云端 Mac 上，从 [OpenMinis](https://github.com/OpenMinis/OpenMinis) 官方源码编译出**未签名 IPA**，自己签名安装。

## 为什么需要这个

OpenMinis 已从 App Store 下架（下架前最后一个正式版 1.16），官方仓库只提供安卓 APK，不提供 IPA。

网上流传的第三方提取 IPA 来源不明，有些还要你登录 Apple ID 才能下载，不建议用。

这个仓库的做法是：源码直接拉官方仓库，在 GitHub 自己的 Mac 机器上编译，全程公开可查，编出来的包干净可信。没有 Mac 电脑也能编。

## 怎么用

### 方式一：直接下载编译好的包

打开本仓库右侧的 **Releases**，下载最新版的 `OpenMinis-unsigned.ipa`，用你自己的方式签名安装，比如 AltStore、SideStore、爱思助手，或者自己的开发者证书。

### 方式二：不放心就自行编译

编译脚本已经提供在本仓库里，自己编出来的最放心：

1. **Fork 这个仓库**到你自己的 GitHub 账号。
2. 打开你 Fork 后的仓库，点顶部的 **Actions** 标签。
3. 左边选 **Build OpenMinis IPA**，右边点 **Run workflow** 开始编译。
4. 等大约 30 分钟，编译完成后点进这次运行记录，拉到最下面 **Artifacts**，下载 **OpenMinis-unsigned-ipa**。
5. 解压得到 `OpenMinis-unsigned.ipa`，自己签名安装。

## 说明

- 编出来的是**未签名** IPA，不能直接安装，必须自己签名。
- 免费 Apple ID 签名有效期 7 天，到期需要重新签；付费开发者证书一年。
- 编译的是官方仓库当前最新源码，版本以源码为准，不一定和 App Store 的 1.16 完全一致。
- 每次想更新，重新 Run workflow 编一次就行，不用改任何东西。
- 编译过程分 11 步，其中编底层依赖最久，属正常现象，不要中途取消。

## 免责声明

本仓库只提供编译脚本，不包含 OpenMinis 源码，源码版权归原作者所有。编译产物仅供个人学习使用，请勿用于商业用途或二次分发。
