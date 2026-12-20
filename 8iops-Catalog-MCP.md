# 8iops 首次贯通 Catalog、组织授权和公网工具调用

2026-12-20 UTC 生产验收快照。服务已可用。用量登记、钱包转账、扣款分别核对，尚未取得三者的成功回执。后续变化看下方跟踪单。

## 从哪里查起

| 要回答的问题 | 负责人和证据 |
|---|---|
| 谁在提供工具，工具实际做了什么 | [8iops 运行记录](https://github.com/8iops/agent-gitops/discussions/1216#discussioncomment-20558054) |
| 谁登录、谁订阅、谁付钱 | [biziops 身份与计费记录](https://github.com/biziops/identity-gitops/discussions/473#discussioncomment-20558055) |
| 请求从哪里进集群，部署了哪个版本 | [Re8ch 交付记录](https://github.com/re8ch/service-backend/discussions/5451#discussioncomment-20558144) |

```mermaid
flowchart LR
  A[用户选择 8iops] -->|OAuth| B[UserHub 与 biziops]
  A -->|MCP| C[tools.service.re8ch.com/8iops/mcp]
  B -->|组织身份与工具授权| C
  C -->|签名调用| D[Re8ch 集群 eighti-runtime]
  E[8iops 发布方] -->|资源绑定和定价| F[Catalog]
  G[Re8ch 付款组织] -->|订阅| F
  F -->|可授权的服务| B
  D -->|成功回执| H[用量证据]
  H -.待登记.-> I[计费账本]
  I -.待结算.-> G
```

Re8ch 保留模型网关、沙箱和网络。8iops 发布自己的服务。Re8ch 订阅付款不会让其他组织自动看到 8iops 工具。原 /tenant-plugin/mcp 保留，现有客户端需核对连接地址和当前组织。

## 已验证的路径

1. 在 [Catalog](https://catalog.re8ch.com/) 用 8iops 管理员登记。旧网页请求的后端调用参数从 p_tenants 修正为 p_manage_tenants。[修复](https://github.com/biziops/catalog/pull/65)经[客户专属交付](https://github.com/re8ch/service-backend/actions/runs/50629856702)更新 payments/re8ch-catalog。[临时权限已撤回](https://github.com/re8ch/service-backend/issues/5496#issuecomment-7887814095)。复测已有两项均返回 409，说明已识别重复，未用新商品测试首次插入。不要重新登记或恢复冻结的发布通道。
2. [核对真实安装和资源绑定](https://github.com/biziops/identity-gitops/actions/runs/50631120482)，[确认预绑定](https://github.com/biziops/identity-gitops/actions/runs/50632086076)，用[运行回执验证健康](https://github.com/biziops/identity-gitops/actions/runs/50643280091)。两个服务均 published 且健康。Re8ch 完成[零预扣订阅](https://github.com/biziops/identity-gitops/actions/runs/50633740998)，两份订阅和权益均 active。
3. [UserHub 工具审批](https://github.com/re8ch/user-hub/pull/229)按修订登记、校验、审批、发布、启用。撤销 v2 后同一公网客户端 tools/list 从 2 项降到仅 oas_list_agents，再降到 0。两次调用旧名称均为 HTTP 200 包含 JSON-RPC -32602，未产生成功回执。用[后续修订](https://github.com/re8ch/user-hub/pull/233)发布 v3 后恢复 2 项。
4. [公网 HTTPRoute](https://github.com/re8ch/service-backend/issues/5509#issuecomment-7889223876)匿名返回 401。[内部签名入口](https://github.com/8iops/agent-gitops/issues/1242#issuecomment-7889189048)使用 TLS 19451，匿名返回 403。先检查[OAuth 元数据](https://tools.service.re8ch.com/.well-known/oauth-protected-resource/8iops/mcp)、组织、授权修订，再核对[实际运行实例](https://github.com/8iops/agent-gitops/issues/1247#issuecomment-7889248737)。本次沿用原实例。

## 续办时直接查这两条，勿重复调用

| 服务 | 工具 | 运行回执 UTC | 成功单价 |
|---|---|---|---|
| 8iops/agent-runtime.v1 | oas_list_agents | 15:34:54.248149 /v1/agents Completed 200 | 1 Credit |
| 8iops/tool-catalog.v1 | oas_list_catalog | 15:35:04.547887 /v1/catalog Completed 200 | 1 Credit |

两次 tools/call 均 isError=false。15:16 的两条订阅前探测、失败、拒绝均排除。余额为零仍可调用。应计 2 Credit，快照时 billing.usage_events 对应 0 条，实际扣款 0。

- [供应方筛选 #490](https://github.com/biziops/identity-gitops/pull/490)与[客户投递 #5519](https://github.com/re8ch/service-backend/issues/5519)、[实现 #5520](https://github.com/re8ch/service-backend/pull/5520)负责限定两条事件。先按固定事件标识只读查重，再核对两条入账回执。收到请求不代表已结算。
- [结算 #498](https://github.com/biziops/identity-gitops/issues/498)及[草稿 #499](https://github.com/biziops/identity-gitops/pull/499)跟踪付款认证、受限执行与对账。修订 cd02abf 在隔离 PostgreSQL 18 使用真实 GnuCash 写账函数验证一笔转入、两笔结算和失败回滚。生产执行默认关闭，转账分类、付款授权核验与受限写入仍待落实。勿启动全局结算。完成标准为组织付款记录与两笔各 1 Credit 的账本流水逐笔对应，重放不新增扣款。
- 一次性投递不能证明持续计费正常。另查 observability-ai/birfucate-metering 的存储容量、积压及 8i 用量映射。后续结果更新到对应跟踪单和上方 Discussion。
