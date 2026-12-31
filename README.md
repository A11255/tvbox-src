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

<!-- IDJ-BEGIN -->
## iDuanJu 插件（idj1）

iDuanJu 客户端只认 idj1 单文件 JS 插件，不读 TVBox / 苹果CMS 订阅。本仓库同时提供配套插件订阅：

```
https://cdn.jsdelivr.net/gh/A11255/tvbox-src@main/idj/subscription.json
```

- 插件 id `com.a11255.ouonnki`，名称「OuonnkiTV 资源站」，类型 `video`，当前版本 **v1.0.44**。
- 插件包：`idj/ouonnki-tv.idjplugin`；订阅清单：`idj/subscription.json`（`manifest` 指向同目录包）。随常规池刷新自动重建、版本号自动递增，**每次插件更新同步改写本段**。
- 首页 = TMDB 榜单：**12 个分组 / 49 个榜单**——推荐（热门推荐、正在热映、最受欢迎的电影、口碑最佳的电影、即将上映、今日播出、最受欢迎的剧集、口碑最佳的剧集）、电影、剧集、类型（科幻、喜剧、动作/冒险、爱情、动画、惊悚、悬疑、犯罪）、短剧（MacCMS 短剧分类）。条目 = TMDB 海报 + 中文类型 + 「★ 评分 · 年份」。
- 播放：进详情时按片名从常规池 28 个 MacCMS 采集源顺序命中线路（优先源优先、命中即停、直链排前），只列可直链播放的线路（无直链的「网页」线路组直接丢弃，不再出现在 App 里）；线路名按「源名」或「源名 · 线路N」显示，不暴露 subyun/subm3u8 等原始线路代码。
- 采集源网络路由（v1.0.44）：MacCMS 采集源的搜索/详情/短剧分类请求默认按 `direct: true` 直连（绕过系统代理/VPN，国内采集站很多只认直连出口、开代理时 403/404），失败自动回退系统网络，并按域名记住哪条通（下次直接用）；TMDB 榜单/搜索仍跟随系统网络（国内需代理）；爱电影另有上条的双模式；播放流由客户端播放器拉取，不经过插件网络层。
- 爱电影线路补漏：额外接入爱电影（2bwmv4）签名 API 作为补漏线路源——MacCMS 一段未凑满 12 条且预算内时追加一条「爱电影」线路，播放时实时取其直链；**登录入口 `https://m.2bwmv4.com/login`**（manifest `loginUrl`；登录后解锁蓝光/高清，未登录只回免登录画质）；支持 `authToken` 手动 token 设置。播放直链绑定出口 IP（URL 带 whip），取链与播放须同一出口：play 默认走系统网络（与播放器一致）、预检 m3u8 后再返回，失败回退直连模式；仍 403 时提示关闭/调整 VPN 代理，勿让 2bwmv4 与播放 CDN 分流到不同节点。
- 线路分段解析：详情线路最多 **12 条**（上限）；每段最多 **5 个源**，单次 detail 只跑一段（通常 2~3s），断点存后台缓存，5 分钟后/再次进详情自动续下一段，凑满 12 条或源试完即稳定 30 分钟；已试过的源不重复搜、失败源冷却 10 分钟。
- 后台缓存：插件常驻内存 LRU+TTL 缓存，总量上限 **64MB**（单条 >1MB 不缓存，超限淘汰最久未用）——TMDB 响应（榜单/搜索 30 分钟、影片详情 6 小时）、采集源搜索（10 分钟/空 3 分钟）、采集源详情 30 分钟、线路解析结果与详情输出（有线路 30 分钟/无线路 5 分钟）、分类与搜索输出 10 分钟；二次打开同一部片 0 请求秒开。
- 电脑侧控制台 `tools/source_lab.py`：手动调源优先级 / 设详情带几路源的线路 / 单源线路测试（搜索→详情→直链探活）与本地 HTTP 接口；改完重建插件生效（手机端运行时不探测，零额外耗电）。
- 搜索：TMDB 多类型在前、采集源少量补漏；短剧分组直接取 MacCMS 源。
- 权限：`http` 30 条（源站域名 + `api.tmdb.org`），`media` 163 条（源站域名 + 播放 CDN 域名族 + 封面域名 + `image.tmdb.org`）。
<!-- IDJ-END -->

## PY 版配置（影视仓 / FongMi / OK影视 等）

`tvbox-py.json` = 常规池 30 个 MacCMS 站 + 184 个 Python spider 源（`type: 3`，`api` 指向 `zc1230/tvbox-py` 的 `.py` 文件，列表取自其 `tvbox.json`），共 214 个站点。

```
https://cdn.jsdelivr.net/gh/A11255/tvbox-src@main/tvbox-py.json
https://raw.githack.com/A11255/tvbox-src/main/tvbox-py.json
https://raw.githubusercontent.com/A11255/tvbox-src/main/tvbox-py.json
```

- 支持 Python spider 的客户端（影视仓 / FongMi / OK影视 等带 py 引擎的版本）可用全部 214 个站点；不带 py 引擎的 TVBox 会忽略 `type: 3` 的条目，前面的 MacCMS 站照常可用。
- 这是附加配置（站点数 214，不受常规池 30 上限约束），只在手动重建时更新；常规池刷新仍以 `tvbox.json` 为准。
- 来源：`https://github.com/zc1230/tvbox-py`（第三方聚合，py 源与内容不由本仓库维护；仅每类抽样验证可拉取）。
- 生成：`python tools/build_tvbox_py.py`（拉 zc1230 列表 → 合并 `tvbox-site/tvbox.json` → `tvbox-site/tvbox-py.json`）。

## 说明

- `tvbox.json` 为明文配置，`tvbox.b64.txt` 为同一份配置的 base64 版本，按客户端要求选用；`tvbox-py.json` 为附加的 PY 混合配置（见上，无 b64 版）。
- 配置由本地脚本每轮实测生成：每条源连测 3 轮、至少 2 轮通过才入选；播放抽检全灭的源不剔除，只降权。
- 仓库只放常规源。更新靠强制推送覆盖，不保留历史。
- 第三方接口列表，不托管任何内容。接口可用性随时间变化，失效请提 issue。
