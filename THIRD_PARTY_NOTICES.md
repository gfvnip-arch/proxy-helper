# 第三方组件

## sing-box

代理小助手通过独立进程调用 [sing-box](https://github.com/SagerNet/sing-box)。客户端的 MIT 许可只覆盖作者有权授权的部分。内核采用 GPL-3.0-or-later，保留上游版权、名称和关联声明。原文见 [sing-box LICENSE](LICENSES/sing-box-LICENSE.txt) 与 [GNU GPL v3](LICENSES/GPL-3.0.txt)。

- Copyright (C) 2022 by nekohasekai
- [上游 v1.14.3 源码](https://github.com/SagerNet/sing-box/tree/v1.14.3)
- [0.1.27.12 配套内核源码和构建文件](https://github.com/gfvnip-arch/proxy-helper/releases/download/v0.1.27.12/sing-box-1.14.3-ipfly.5-source.zip)

0.1.27.12 使用基于 1.14.3 修改的 Windows amd64 内核。修改涉及应用身份识别、进程树、规则匹配与地址记录核验。对应源码包包含修改后的构建输入、依赖源码及其许可。项目与上游作者没有官方隶属或背书关系。

## 运行组件和数据

- [Wintun 0.14.1](https://www.wintun.net/) 的预编译 DLL 归 WireGuard LLC 所有。随附预编译文件许可。
- [WinDivert](https://reqrypt.org/windivert.html) 的驱动依照随附的上游许可分发。
- 区域规则使用 [V2Fly](https://github.com/v2fly/v2ray-core/releases/tag/v5.53.0) 分发的 geosite 与 geoip 数据，经筛选、合并和格式转换。域名数据见 [domain-list-community](https://github.com/v2fly/domain-list-community)，IP 数据见 [v2fly/geoip](https://github.com/v2fly/geoip) 与 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。这些数据的权利归相应贡献者和上游数据提供者所有，衍生 IP 数据沿用相同许可。
- 其他 Go 依赖及原始声明收录在配套源码包中。Microsoft Windows 与 .NET Framework 由用户系统提供。前置代理软件和服务由用户另行准备。
