# MTP Node Agent AD Releases

本仓库**仅发布安装脚本与 Linux 二进制**（赞助商版 MTP 节点 Agent）。

| 项 | 值 |
|----|-----|
| 普通版（无赞助商） | https://github.com/727263/mtp-node-agent-releases |
| 版本号 | 根目录 `VERSION` |
| 二进制 | Releases 中的 `mtp-agent-ad-linux-amd64` |

**与 `mtp-node-agent` 不是同一套程序**：目录、服务名、面板标题都不同，**不能**在旧节点上直接「升级」就自动变成 AD 版。

| | 普通 MTP Agent | **MTP Agent AD**（本仓库） |
|--|----------------|---------------------------|
| 安装目录 | `/opt/mtp-agent` | `/opt/mtp-agent-ad` |
| systemd 服务 | `mtp-agent` | `mtp-agent-ad` |
| 面板标题 | MTP Agent | **MTP Agent AD** |
| 赞助商 ad_tag | ❌ | ✅ |
| Bot 面板类型 | MTP Agent | **MTP Agent AD** |

两台 Agent **默认都监听 `:9100`**。若旧 `mtp-agent` 仍在运行，浏览器看到的仍是旧面板；AD 可能起不来或你根本没访问到新服务。

---

## 一键安装（新机器推荐）

```bash
curl -fsSL https://raw.githubusercontent.com/727263/mtp-node-agent-ad-releases/main/install.sh | bash
```

带公网 IP、Bot 白名单、赞助商 tag：

```bash
curl -fsSL https://raw.githubusercontent.com/727263/mtp-node-agent-ad-releases/main/install.sh | \
  PUBLIC_IP=你的公网IP \
  PANEL_ALLOW_IP=Bot服务器IP,你的管理IP \
  AD_TAG=0123456789abcdef0123456789abcdef \
  bash
```

分步安装：

```bash
curl -fsSL -o install.sh https://raw.githubusercontent.com/727263/mtp-node-agent-ad-releases/main/install.sh
curl -fsSL -o mtp-agent-ad-linux-amd64 \
  https://github.com/727263/mtp-node-agent-ad-releases/releases/latest/download/mtp-agent-ad-linux-amd64
chmod +x install.sh mtp-agent-ad-linux-amd64
sudo PUBLIC_IP=1.2.3.4 PANEL_ALLOW_IP=1.2.3.4 bash install.sh
```

安装后：

| 项 | 值 |
|----|-----|
| 目录 | `/opt/mtp-agent-ad` |
| 服务 | `systemctl status mtp-agent-ad` |
| 面板 | `http://<公网IP>:9100/panel/`（标题应为 **MTP Agent AD**） |
| 配置 | `/opt/mtp-agent-ad/config.yaml` |

首次安装会打印 **面板用户名 / 密码 / API Token**，请保存。

验证是否在跑 AD 版：

```bash
curl -s http://127.0.0.1:9100/api/health
# 应含 "panel":"mtp-agent-ad"
```

---

## 从旧版 MTP Agent 迁移（已有 `/opt/mtp-agent`）

**Bot 里点「升级 Agent」只会更新普通版**，不会安装 AD。要赞助商必须按下面步骤手动迁移：

```bash
# 1. 确认当前是谁在占 9100
systemctl status mtp-agent mtp-agent-ad --no-pager
ss -lntp | grep 9100

# 2. 停掉旧服务（释放端口）
sudo systemctl stop mtp-agent
sudo systemctl disable mtp-agent

# 3. 安装 AD（环境变量按你的节点改）
curl -fsSL https://raw.githubusercontent.com/727263/mtp-node-agent-ad-releases/main/install.sh | \
  PUBLIC_IP=你的公网IP \
  PANEL_ALLOW_IP=Bot服务器IP \
  bash

# 4. 迁移账号（可选，否则 AD 是空账号）
sudo cp -a /opt/mtp-agent/data/accounts.json /opt/mtp-agent-ad/data/
sudo systemctl restart mtp-agent-ad
```

若需沿用旧 Bot 连接，把旧 `config.yaml` 里的 `api_token` 抄到新配置，或在 Bot 节点里更新 Token。

浏览器请 **强刷**（Ctrl+F5）或无痕窗口打开面板。

---

## Bot 后台（socks-bot-go v0.4.18+）

1. 节点 → 面板类型选 **MTP Agent AD**（不是 MTP Agent）
2. 面板地址：`http://节点IP:9100`（不要加 `/panel`）
3. API Token 与 Agent `config.yaml` 中 `api_token` 一致
4. 保存后 Bot 会同步 **公网 IP**、**赞助商 ad_tag** 到 Agent

---

## 赞助商简要流程

1. 面板「设置」填好 **公网 IP**
2. 「账号」新建 MTP，复制 **裸密钥**（32 hex）
3. Telegram [@MTProxybot](https://t.me/MTProxybot)：`/newproxy` → 登记 IP:端口与密钥 → **Set promotion** 获得 **ad_tag**
4. 在面板「设置」或 Bot 节点填入 ad_tag 并保存

---

## 安装环境变量

| 变量 | 说明 |
|------|------|
| `PUBLIC_IP` | 公网 IP（链接与赞助商握手必填） |
| `AD_TAG` | 全局赞助商 tag（32 hex） |
| `PANEL_ALLOW_IP` | 允许访问面板与 Bot API 的来源 IP（逗号分隔） |
| `FAKETLS_DOMAIN` | FakeTLS 伪装域名（默认 `storage.googleapis.com`） |
| `PORT_MIN` / `PORT_MAX` | MTP 端口范围（默认 20000–50000） |
| `SKIP_TZ=1` | 跳过设置 Asia/Shanghai 时区 |
| `SKIP_FIREWALL=1` | 跳过防火墙规则 |

---

## 升级 AD 版本身

在已安装 AD 的节点上（会同时更新二进制与 `/opt/mtp-agent-ad/VERSION`）：

```bash
curl -fsSL https://raw.githubusercontent.com/727263/mtp-node-agent-ad-releases/main/install.sh | bash
sudo systemctl restart mtp-agent-ad
```

或只换二进制时**务必同步版本文件**：

```bash
VER=$(curl -fsSL https://raw.githubusercontent.com/727263/mtp-node-agent-ad-releases/main/VERSION)
curl -fL -o /opt/mtp-agent-ad/bin/mtp-agent-ad \
  "https://github.com/727263/mtp-node-agent-ad-releases/releases/download/v${VER}/mtp-agent-ad-linux-amd64"
echo "$VER" > /opt/mtp-agent-ad/VERSION
chmod +x /opt/mtp-agent-ad/bin/mtp-agent-ad
systemctl restart mtp-agent-ad
```

或在 Bot 节点类型为 **MTP Agent AD** 时点「升级 Agent」（从本仓库拉取，v0.1.3+ 起会写 VERSION）。

---

## License

MIT
