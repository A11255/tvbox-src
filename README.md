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

## 说明

- `tvbox.json` 为明文配置，`tvbox.b64.txt` 为同一份配置的 base64 版本，按客户端要求选用。
- 配置由本地脚本每轮实测生成：每条源连测 3 轮、至少 2 轮通过才入选；播放抽检全灭的源不剔除，只降权。
- 仓库只放常规源。更新靠强制推送覆盖，不保留历史。
- 第三方接口列表，不托管任何内容。接口可用性随时间变化，失效请提 issue。
