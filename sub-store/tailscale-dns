// 支持通过 URL Query (?tailnet=-&appender=true&cid=xxx&csec=xxx)
// 或 Sub-Store 脚本参数 (#tailnet=-&appender=true&cid=xxx&csec=xxx) 传入
const args = $arguments || {}

const tailnet = args.tailnet ?? '-'
const clientId = args.cid ?? ''
const clientSecret = args.csec ?? ''

async function getAccessToken(id, secret) {
  const body = new URLSearchParams({
    client_id: id,
    client_secret: secret,
  })

  const res = await fetch('https://api.tailscale.com/api/v2/oauth/token', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/x-www-form-urlencoded',
    },
    body: body.toString(),
    signal: AbortSignal.timeout(8000),
  })

  if (!res.ok) throw new Error(`OAuth token error: ${res.status}`)
  const data = await res.json()
  return data.access_token
}

async function fetchTailscaleHosts() {
  if (!clientId || !clientSecret) return {}

  const token = await getAccessToken(clientId, clientSecret)
  const url = `https://api.tailscale.com/api/v2/tailnet/${encodeURIComponent(tailnet)}/devices`

  const res = await fetch(url, {
    headers: {
      Authorization: `Bearer ${token}`,
    },
    signal: AbortSignal.timeout(8000),
  })

  if (!res.ok) throw new Error(`Tailscale API error: ${res.status}`)
  const {
    devices = []
  } = await res.json()
  const hosts = {}

  for (const d of devices) {
    const ipv4 = (d.addresses || []).find((ip) => ip.includes('.'))
    if (!ipv4) continue

    const host = (d.name || '').replace(/\\.$/, '').toLowerCase()
    const alias = host.split('.')[0]

    if (host) {
      hosts[host] = ipv4
      if (alias && alias !== host) {
        hosts[alias] = ipv4
      }
    }
  }
  return hosts
}

// 容错：拉取失败不阻塞订阅输出
let tsHosts = {}
try {
  tsHosts = await fetchTailscaleHosts()
} catch (e) {
  console.log(`[Tailscale DNS] 同步失败，跳过注入: ${e.message}`)
}

const rawContent = $content ?? $files[0] ?? ''

if (Object.keys(tsHosts).length > 0) {
  const config = ProxyUtils.yaml.safeLoad(rawContent) || {}
  config['hosts'] = {
    ...(config['hosts'] || {}),
    ...tsHosts,
  }
  $content = ProxyUtils.yaml.dump(config)
}
