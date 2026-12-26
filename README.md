<div align="center">

# 铃奈 · 代理小助手

把本地代理和出口代理接起来，按应用选择哪些连接走直连。

**[下载 Windows x64 便携版](https://github.com/gfvnip-arch/proxy-helper/releases/download/v0.1.27.12/Proxy-Helper-0.1.27.12-windows-x64.zip)**　 · 　[0.1.27.12](https://github.com/gfvnip-arch/proxy-helper/releases/tag/v0.1.27.12)　 · 　[校验文件](https://github.com/gfvnip-arch/proxy-helper/releases/download/v0.1.27.12/SHA256SUMS.txt)

<img src="assets/proxy-helper-0.1.27.12.png" width="356" alt="铃奈代理小助手的连接页，显示当前出口、代理线路与断网守护">

</div>

## 第一次连接

1. **解压并打开**　完整解压下载包，运行 `代理小助手-0.1.27.12.exe`。让 `core` 和 `rules` 留在程序旁边。
2. **填入线路**　启动本地前置代理，在「线路与魔法」核对监听端口。用「智能粘贴」填入自己的出口代理，或手动填写地址和登录信息。
3. **开始连接**　回到「连接」，选择分流模式，点击「开始连接」。连接成功后，首页会显示当前出口 IP。

## 怎么选分流模式

| 你想做什么 | 在哪里设置 |
| --- | --- |
| 让国内网站按规则直连，其他流量走代理 | 连接 → 规则分流 |
| 让新连接统一走代理 | 连接 → 全局接管 |
| 让某个应用直连 | 守护与日志 → 应用直连 → 管理名单 |
| 切换出口地址或账号 | 线路与魔法 → 出口代理 |

## 断开后仍然无法上网？

开启断网守护后，断开代理或退出程序仍会保留保护。要继续使用代理，重新连接即可。要恢复普通网络，请在「守护与日志」中选择「解除保护」。
