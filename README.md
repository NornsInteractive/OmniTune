# OmniTune · 私有音乐库播放器

[English](README.en.md) · 简体中文

Flutter 跨平台音乐播放器，使用 Riverpod 和 go_router。

## 功能

- WebDAV / OpenList、SFTP、FTP、Samba、天翼网盘及本地目录音源（本地使用区别见平台支持）。
- 文件浏览、多目录扫描、排除目录、文件夹或元数据专辑分组。
- 播放队列、循环与随机播放、播放缓存、系统媒体控制。
- 自动/手动元数据和歌词刮削，收藏与喜欢。
- 明暗主题、主题颜色、字号和界面密度设置，中英文界面；保留已保存背景的显示。

天翼新建音源提供账号密码和应用授权。TV 扫码/短信的数据读取链路尚未完成，暂不开放。
Web 的 SFTP/FTP/Samba/原生本地目录不可用；天翼直连受服务端跨域策略影响。各平台实际验证范围见项目进度。

## 五分钟体验：把自己的音乐加入曲库

1. 从 [Releases](https://github.com/NornsInteractive/OmniTune/releases) 下载适合系统的包；不需要购买音源服务。已安装旧版先检查签名兼容性。
2. 设置 → 添加音源。以自己控制的 WebDAV 为例：填写提供方给出的 URL（示例 `https://music.example.com/dav/`）、已授权账号及密码；选择存放音乐的一个小目录。不要把真实用户名和密码提交到源码。
3. 扫描目录，然后在曲库浏览文件夹或按专辑分组、选择一首自己有权播放的曲目、加入队列，试暂停、切换及随机。可按需开启歌词/封面刮削；它会访问配置的外部元数据服务。
4. Android 或其他支持本地文件的平台也可以直接选择自己的本地音乐目录。Web 只适用可通过浏览器访问的协议；CORS、认证和媒体解码由实际服务与设备决定。
5. 登录天翼云盘仅使用本人账号和受支持的认证；TV 扫码/短信读取链路尚未完成。没有内置公共曲库或音乐授权。

| 问题 | 排查 |
|---|---|
| 无法连接 | 检查协议、服务器地址、账户权限、TLS 和网络；Web 还需站点允许跨域。 |
| 扫描不到歌曲 | 核对目录访问权限、排除规则、受支持的音频格式和目录路径。 |
| 播放断断续续 | 尝试更小目录、检查网络稳定性、解码及系统缓存；不保证所有设备编解码兼容。 |
| Linux 凭证/启动错误 | 确保 keyring 解锁，运行依赖与配套 lib/data 同时存在。 |

## 下载与运行

安装包位于 [GitHub Releases](https://github.com/NornsInteractive/OmniTune/releases)。Android 提供签名 APK 和 AAB；Linux 提供 x86_64 压缩包。

Linux 包基于 Debian 12 构建，需要 glibc 2.36 或更新版本，以及 GTK 3、libsecret、libjsoncpp 和 libmpv。Debian 12 / Ubuntu 24.04 可安装运行依赖：

```bash
sudo apt install libgtk-3-0 libsecret-1-0 libjsoncpp25 libmpv2 gnome-keyring
tar -xzf OmniTune-*-linux-x86_64.tar.gz
cd OmniTune-*-linux-x86_64
./music
```

认证信息需要桌面会话中可用且已解锁的 Secret Service/keyring。不能仅复制 `music` 可执行文件，必须保留包内 `lib/` 和 `data/`。
当前 Android 上传签名与旧 Release 1.0.254 不同，无法覆盖旧安装；请使用原发布签名重建覆盖升级，避免卸载丢失已有数据。

## 开发

```bash
flutter pub get
./scripts/generate_l10n.sh
dart run build_runner build --delete-conflicting-outputs
flutter test
dart analyze
./scripts/build_apk.sh
```

APK 脚本会自动增加版本号，生成 release APK 和 AAB；首次构建生成上传签名文件，后续必须保留同一份签名。

## 文档与协议

- [开源许可 (License)](LICENSE)：本项目采用 [PolyForm Noncommercial License 1.0.0](LICENSE) 非商用源码许可（非 OSI 开源许可证，不自动授权商业使用）。
- [隐私政策 (Privacy Policy)](PRIVACY.md)：中英文双语隐私保护指引与权限说明。
- [应用商店上架物料指南 (App Store Listing Kit)](docs/APP_STORE_LISTING.md)：各大平台提审元数据、描述文案、权限申明与审核说明。
- [开发规则](AGENTS.md)：UI 全部由 Antigravity 使用固定 OmniTune 会话实现。
- [开发与架构](docs/DEVELOPMENT.md)：模块、生成代码、测试与平台边界。
- [项目进度与路线图](docs/PROJECT_PROGRESS.md)：会话 ID、待办和验证结果。
- [Web 部署](docs/WEB_DEPLOYMENT.md)：本地服务、WebDAV 代理及 Cloudflare Workers。
- [版本记录](CHANGELOG.md)
