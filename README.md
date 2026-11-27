# doufu-loon-loopback

Loon 插件：把发往 `10.7.0.1` 的数据包收进 Loon TUN，交换源、目的 IP 后交回本机协议栈，替代 LocalDevVPN，给本机开发工具（如 SideStore）提供回环。需要 **Loon Build 1007+**。

## 安装

在 Loon 里添加插件，填下面这个地址：

```text
https://raw.githubusercontent.com/James-bot2/doufu-loon-loopback/main/LocalDeviceLoopback.lpx
```

启用插件后，把开发工具的目标地址设为 `10.7.0.1` 即可。本机服务仍需实际监听；插件不会创建服务，也不会把目标地址映射为 `127.0.0.1`。

## 插件内容

- `[General] ipv6-vif = off`：关闭整个 TUN 的 IPv6（SideStore 这类工具只认没有 IPv6 地址的 utun 接口）
- `[General] include-tun = 10.7.0.1/32`：把 `10.7.0.1/32` 收进 TUN
- `[IP Rewrite] 10.7.0.1 = reflect`：包层回环
