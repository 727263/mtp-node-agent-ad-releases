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

## 从普通版切换为赞助商版

两种程序各自使用独立的服务和数据目录。迁移前先备份配置与账号并停止原服务，避免两个进程共用同一份数据或争用同一端口。多机器人环境需同时迁移配置中的机器人编号、令牌摘要及范围和对应账号文件，并调整新服务的数据目录。只复制账号文件会丢失归属对应关系。

---

## Bot 后台（socks-bot-go v0.4.18+）

1. 节点 → 面板类型选 **MTP Agent AD**（不是 MTP Agent）
2. 面板地址：`http://节点IP:9100`（不要加 `/panel`）
3. 使用该机器人在节点面板获得的访问令牌
4. 在「机器人管理」分别设置默认赞助商，支持同步的客户端也可下发本机器人的赞助商标识

---

## 赞助商简要流程

1. 面板「设置」填好 **公网 IP**
2. 「账号」新建 MTP，复制 **裸密钥**（32 hex）
3. Telegram [@MTProxybot](https://t.me/MTProxybot)：`/newproxy` → 登记 IP:端口与密钥 → **Set promotion** 获得 **ad_tag**
4. 在面板「设置」或 Bot 节点填入 ad_tag 并保存

---

安装脚本会校验 Linux AMD64 静态程序的 SHA-256。仅下载并校验、不安装时可执行

```bash
curl -fsSL https://raw.githubusercontent.com/727263/mtp-node-agent-ad-releases/main/install.sh | bash -s -- --verify
```

## 多机器人接入

同一节点可以连接多个机器人。每台机器人使用同一节点地址与各自的访问令牌，账号、密钥、配额和连接数按归属隔离。服务器网卡流量和主机信息共用。

1. 新装只生成机器人 1，默认端口为 `20000–30000`。在 `http://节点地址:9100/panel/` 登录，打开「机器人管理」。
2. 点击「添加机器人」，填写名称、起始和结束端口。新装的第二段建议用 `30001–40000`。端口包含两端，不能与其他机器人或管理端口重叠。
3. 保存并立即复制访问令牌。进入对应的机器人后台，选择 **MTP Agent AD**，填写相同节点地址和新令牌。重置令牌后旧令牌立即失效。
4. 机器人主动选择端口时，配置必须与本节点的专属范围一致。使用 socksbot v0.4.49 或更高版本时，可以在已有的 `xui` 下单独指定端口段。可点击「复制单节点配置」输入节点编号，复制生成的条目并合并到已有的 `xui.node_port_ranges` 下。以下示例使用节点 9。

```yaml
  node_port_ranges:
    9: [30001, 40000]
```

如果所有节点都使用同一范围，可以直接使用「复制端口配置」更新已有的 `xui.port_range_start` 和 `xui.port_range_end`。修改配置后重启机器人。按需放行云安全组，管理端口仅对管理员和所有机器人服务器的来源 IP 开放。请通过私网或受保护的 HTTPS 管理节点。

停用接口会保留已售账号和端口段。删除机器人前须先清空其账号。到期、超额和停用的账号仍占用原端口。删除账号后，端口和空缺编号可以复用。面板可按归属筛选全部账号，新建的手工账号仅管理员可见。主机器人保留节点升级及公共设置权限。

### 赞助商配置

先升级 MTP 广告节点到 v0.2.1，再升级销售机器人到 v0.4.50。请在每个机器人的后台编辑对应的 MTP Agent AD 节点，核对地址和访问令牌，填写 @MTProxybot 提供的 32 位赞助商标识并保存。**留空保存会关闭该机器人在本节点所有账号的赞助商**。启用、切换或关闭标识时，受影响的连接可能短暂重连。

首次同步后，「机器人管理」会标注「机器人统一管理」。这台机器人的所有新老账号都使用销售机器人后台的设置。旧账号的单独标识保留在数据文件中，但不再生效。同步不会改变其他机器人、面板手工账号、公共 IP、端口、密钥和流量计数。主机器人首次同步时，手工账号保留同步前的默认赞助商，可在节点「设置」中单独调整。

未同步的机器人保留原有优先级，账号单独设置优先于所属机器人的默认值。仅升级程序不会主动接管赞助商配置。

## 升级现有节点

升级前备份 `/opt/mtp-agent-ad/config.yaml`、`data/accounts.json` 和旧程序。按原版本类型升级，服务重启时现有连接需要重连。旧配置中的 `api_token`、`port_min` 和 `port_max` 继续用于机器人 1，无归属字段的旧账号也归机器人 1，原端口、密钥和流量继续保留。

旧节点如果仍用 `20000–50000`，可给第二台机器人分配 `50001–60000`。调整范围不会批量修改已售账号。超出范围的旧账号可按原端口续费，其端口在删除或迁移之前不能分给其他机器人。新增和换端口都需在专属范围内。

升级后请同时保留配置文件和账号文件。旧版不能识别多机器人归属，多机器人投入使用后，请勿直接替换为旧程序。需要回退时先停服，使用同一时间点的备份并核对之后新增的订单。

## 安装环境变量

| 变量 | 说明 |
|------|------|
| `PUBLIC_IP` | 公网 IP（链接与赞助商握手必填） |
| `AD_TAG` | 主机器人默认赞助商标识（32 hex） |
| `PANEL_ALLOW_IP` | 允许访问面板与 Bot API 的来源 IP（逗号分隔） |
| `FAKETLS_DOMAIN` | FakeTLS 伪装域名（默认 `storage.googleapis.com`） |
| `PORT_MIN` / `PORT_MAX` | MTP 端口范围（新装默认 20000–30000） |
| `SKIP_TZ=1` | 跳过设置 Asia/Shanghai 时区 |
| `SKIP_FIREWALL=1` | 跳过防火墙规则 |

---

## 同版本升级

使用上方安装命令即可保留配置并重启服务，也可以从主机器人后台选择「升级 Agent」。

---

## License

MIT
