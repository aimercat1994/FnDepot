# Ghost 下载器

把 [Ghost Downloader 3](https://github.com/XiaoYouChR/Ghost-Downloader-3) 封装成飞牛应用：**无头常驻下载 + 网页控制台 + 按需 noVNC 桌面界面**，走飞牛统一网关访问，不额外占端口。

![控制台](./Preview/1.png)

## 功能

- **下载**：HTTP/HTTPS、磁力/BT、FTP、m3u8、YouTube、B站，引擎为 Ghost Downloader v4.6.6
- **网页控制台**：加任务、进度、暂停/继续、勾选批量删除、全部/下载中/已完成三档筛选、深浅色主题、引擎日志
- **设置**：默认下载目录、同时下载数、单任务分片数、限速、同名文件策略、保留修改时间、证书校验、刷新间隔
- **底层更新**：控制台里检查并原地替换 Ghost Downloader 运行时，失败自动回滚
- **桌面界面**：右下角悬浮钮一键进入原生 GUI（noVNC），分辨率跟随窗口自动适配，闲置 3 分钟自动回收
- **目录授权**：只允许写入「应用设置 → 权限」里授权的目录

![设置](./Preview/2.png)

## 使用

1. 应用中心安装后，从桌面「Ghost 下载器」图标进入网页控制台
2. 粘贴链接（每行一个）→「添加任务」；默认保存到应用共享目录 `/vol1/@appshare/ghost-downloader`
3. 想下载到别的目录：先在「应用设置 → 权限」授权文件夹，控制台里就能选到
4. 需要原生的嗅探/画质选择/设置页时，点顶栏「桌面界面」

![桌面界面](./Preview/3.png)

## 说明

- 引擎以应用用户运行，任务进度持久化在应用数据目录，重启应用不丢
- 桌面界面依赖反向代理转发 WebSocket，直连或飞牛统一网关均可用
- 首次进桌面需要启动虚拟屏并把引擎切到窗口模式，约 5–15 秒

## 源码与问题反馈

- 源码：https://github.com/aimercat1994/ghost-downloader-fnos
- 问题反馈：https://github.com/aimercat1994/ghost-downloader-fnos/issues

封装层 MIT；包内含 GPL-3.0 的 Ghost Downloader 运行时与 MPL-2.0 的 noVNC。
