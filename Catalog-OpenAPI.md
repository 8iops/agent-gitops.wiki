# Catalog OpenAPI 服务发布与调用

2026-12-22 核验。适用于服务发布者和使用 UserHub 登录的人或 Agent。

## 8iops 的验收职责

Agent 消费。按当前 UserHub 组织重新发现工具，使用返回的输入结构。切换组织后清除工具缓存。通过真实 Thread 记录操作名与脱敏结果。

## 当前可用范围

[Catalog OpenAPI](https://catalog.re8ch.com/openapi.json) 的原生 MCP 入口为 `https://db-rw.re8ch.com/catalog/v1/mcp`。使用 UserHub 登录后，先调用 `tools/list`，再用 `oas_getContext` 核对当前组织，用 `oas_listServices` 查询服务。[Eclipse 验收](https://github.com/8iops/agent-gitops/issues/1400#issuecomment-7954109346)发现 30 个原生工具，完成服务查询、工作负载诊断和公网响应比对。

[第三方操作投影到 Catalog MCP](https://github.com/biziops/catalog/issues/133) 正在接入。本页未确认第三方服务已切换。现行 [OpenAPI 发布规则](https://github.com/biziops/identity-gitops/tree/main/operations/migrations/catalog-openapi-v1) 仍绑定 `https://tools.service.re8ch.com/tenant-plugin/mcp`。支持 OpenAPI 3.1 中固定路径的无参 GET 和内联 JSON 对象输入的 POST。工具名须匹配 `^oas_[a-z][a-z0-9_]{0,58}$`。其他方法、路径参数与任意外部引用均须先确认协议支持。

## 发布者操作顺序

1. 在 Catalog 登记服务。用 `oas_setServiceInterfaces` 保存方法、路径、摘要和文档来源，供市场展示。此记录不赋予调用权限。
2. 按[供应方协议](https://github.com/biziops/identity-gitops/tree/main/operations/migrations/catalog-provider-v1)验证实际安装、端点归属、服务实例、受众及作用域。固定已审核的 OpenAPI 版本摘要，匹配 operationId 和输入结构。
3. 按[发布协议](https://github.com/biziops/identity-gitops/tree/main/operations/migrations/catalog-publication-v1)提交、校验、审批和发布，使用前一版本作为激活条件。操作结果不确定时先回读状态。
4. 通过当前组织的 `active_openapi_operations` 确认可发现范围。调用时重新核验授权，按[调用协议](https://github.com/biziops/identity-gitops/tree/main/operations/migrations/catalog-invocation-v1)使用限定受众的 invocation token。目标取自批准的文档。不得向第三方转发 UserHub 登录凭据或接受调用者指定的目标地址。
5. 用普通成员或 Agent 的现有会话执行真实调用，核对响应、审计与未授权组织拒绝。撤销时先按[公开绑定协议](https://github.com/biziops/identity-gitops/tree/main/operations/migrations/catalog-public-v1)撤回版本，验证列表移除及已缓存调用被拒，再停用绑定。

## 验收记录

保留服务引用、版本摘要、组织、操作名、结果码、脱敏证据链接和撤销结果。上线进度以 [Catalog 跟踪单](https://github.com/biziops/catalog/issues/133) 和各服务发布记录为准。
