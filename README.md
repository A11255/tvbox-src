# tvbox-src

TVBox / 影视仓 / OK影视 配置源（常规池，接口上限30个）。

## 用法

客户端里填下面任一地址：

```
https://cdn.jsdelivr.net/gh/A11255/tvbox-src@main/tvbox.json
https://raw.githack.com/A11255/tvbox-src/main/tvbox.json
```

备选（GitHub 直连，返回 text/plain，多数客户端可解析）：

```
https://raw.githubusercontent.com/A11255/tvbox-src/main/tvbox.json
```

## iDuanJu 插件（idj1）

iDuanJu 客户端只认 idj1 单文件 JS 插件，不读 TVBox / 苹果CMS 订阅。本仓库同时提供配套插件订阅：

```
https://cdn.jsdelivr.net/gh/A11255/tvbox-src@main/idj/subscription.json
```

- 插件 id `com.a11255.ouonnki`，名称「OuonnkiTV 资源站」，类型 video，当前版本 v1.0.4。
- 内容：常规池里的 MacCMS 采集源（排除直连 IP / 非标端口源，当前 24 个），支持按源浏览、关键词聚合搜索、详情与直链 HLS 播放。
- 插件包为 `idj/ouonnki-tv.idjplugin`，随常规池刷新自动重建，版本号自动递增；`idj/subscription.json` 为订阅入口。
- 权限：`permissions.http` 列出源站域名，`permissions.media` 列出允许播放的媒体域名（源站域名 + HLS/CDN 白名单）。客户端要求域名走 HTTPS 443，非标端口会被拒。

## 说明

- `tvbox.json` 为明文配置，`tvbox.b64.txt` 为同一份配置的 base64 版本，按客户端要求选用。
- 配置由本地脚本每轮实测生成：每条源连测 3 轮、至少 2 轮通过才入选；播放抽检全灭的源不剔除，只降权。
- 仓库只放常规源。更新靠强制推送覆盖，不保留历史。
- 第三方接口列表，不托管任何内容。接口可用性随时间变化，失效请提 issue。
