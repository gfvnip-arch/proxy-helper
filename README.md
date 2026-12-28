<div align="center">

# 铃奈 · 代理小助手

将本机前置代理接到指定出口，按规则或按应用分流。

**[下载 Windows x64 便携版](https://github.com/gfvnip-arch/proxy-helper/releases/download/v1.0.0/Proxy-Helper-1.0.0-windows-x64.zip)**　 · 　[1.0.0](https://github.com/gfvnip-arch/proxy-helper/releases/tag/v1.0.0)　 · 　[SHA-256](https://github.com/gfvnip-arch/proxy-helper/releases/download/v1.0.0/SHA256SUMS.txt)

<img src="assets/proxy-helper-light.png" width="44%" alt="铃奈日间模式的连接页">　<img src="assets/proxy-helper-dark.png" width="44%" alt="铃奈夜间模式的连接页">

</div>

## 第一次连接

1. 完整解压便携包，保留同目录的 `core` 和 `rules`，运行 `代理小助手-1.0.0.exe`。
2. 启动本机前置代理。在「线路」中添加自己的出口代理，支持 SOCKS5、HTTP 和 HTTPS。
3. 回到「连接」，选择「规则分流」或「全局接管」，点击「开始连接」。

## 应用分流

在「分流」中可以按实际走向筛选应用。需要让某个应用绕过代理时，打开它右侧的直连开关。如果显示「重连生效」，请在当前传输结束后再重连。

## 解除保护

开启断网守护后，断开代理或退出程序仍会保留保护。要恢复普通网络，在「连接」页点击「断网守护」，选择「解除保护」。
