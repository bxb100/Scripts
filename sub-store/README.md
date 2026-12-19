## tailscale-dns.js

Settings -> Trust credentials -> 创建 OAuth with `Devices:Core:Read` 权限

# tailscale-override.yaml

Mihomo/Clash 需要配置的 proxy 和 rules, 记得也要配置 `tailscale-dns.js` 覆写

## ~~Tailscale.js~~ 

<https://tailscale.com/api#tag/devices/GET/tailnet/{tailnet}/devices>

参数:

- tailnetId
- token

就是给 mihomo 添加 tailscale 对应的 IpV4 host

## Resources

- <https://linux.do/t/topic/851874>
- <https://github.com/sub-store-org/Sub-Store/blob/master/scripts/demo.js>
