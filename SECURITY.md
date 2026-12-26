# 安全策略

## 支持版本

本仓是多模块插件库（每个子模块独立 `go.mod`，由 `go.work` 组织），仅对 `main` 最新代码与各模块最新 tag 提供安全维护。

| 版本 | 支持状态 |
|------|---------|
| `main` 与各模块最新 tag | ✅ 支持安全更新 |
| 历史 tag | ⚠️ 仅作归档，不回溯修复 |

## 上报漏洞

我们鼓励**私下上报**安全漏洞，避免在修复前被公开利用。**首选通过邮件上报**：

- **邮件（首选）**：[yanglinbo@gmail.com](mailto:yanglinbo@gmail.com)（主题建议注明 `go-wind-plugins security`）
- **GitHub 私密上报（备选）**：仓库页 **Security → Report a vulnerability**
- **微信个人号（备选）**：`yang_lin_bo`（备注：`go-wind-plugins security`）

上报时请尽量包含：

1. **受影响模块与版本**：包 / 子模块名，commit hash 或 tag
2. **复现步骤**：最小可复现的代码片段 / 配置 / 测试用例
3. **影响范围**：是否存在认证 / 授权绕过、注入、数据泄露、远程代码执行等
4. **建议方案**：如果你已有修复思路，欢迎一并告知

### 期望流程

1. 收到上报后，我们会在 **3 个工作日内**确认收悉
2. 评估严重程度并反馈初步结论（通常 **7 个工作日内**）
3. 修复后在 PR 与发布说明中说明，必要时致谢上报者
4. 重大漏洞会在修复发布后公开披露，并标注 CVE（如适用）

请勿在修复前直接开 Issue 或在社交平台公开漏洞细节，以便我们协调发布。

## 受理范围

本仓是 **go-wind 框架的官方插件库**：为认证、授权、传输、配置、注册发现等提供统一抽象与多引擎适配实现，由宿主应用（或 go-wind-bootstrap）选择性装配，自身不是可部署服务。以下边界帮你判断问题是否属于本仓。

### ✅ 属于本仓受理

- 认证引擎（`security/authn/*`：jwt、hmac、oidc、oauth2、mtls、apikey、session、presharedkey 等）：签名 / 令牌校验缺陷、认证绕过
- 授权引擎（`security/authz/*`：casbin、opa、rbac、zanzibar、acl 等）与 HTTP / gRPC 的 authn / authz 中间件：策略被绕过或 fail-open
- 租户强制（`crud/viewer` 的 `EnforceTenant`）与数据权限上下文（UserID / TenantID / DataScope 等）被绕过或串号
- 透明加解密中间件（`transport/*/middleware/crypto`）与 `security/crypto` 的加密实现缺陷
- 传输实现（HTTP / gRPC / WebSocket / MQTT / SSE 等）中的协议解析与握手缺陷
- 配置源、对象存储、注册中心等适配器的凭据处理缺陷（泄露到日志、未授权访问）
- `pprof` handler 暴露导致的内部运行时数据泄露

### ⚠️ 不在范围

以下情况一般不在受理范围，但仍欢迎反馈：

- 使用者编写的策略与配置本身有误导致的越权（Casbin 策略、Rego 规则、RBAC 数据等）
- 装配层的问题——请报 [go-wind-bootstrap](https://github.com/tx7do/go-wind-bootstrap/blob/main/SECURITY.md)
- 基于本仓构建的业务应用自身的安全问题
- 第三方依赖自身的漏洞（请同时向上游报备，我们会跟进升级）

## 使用者安全建议

- `noop` 认证 / 授权实现仅用于开发联调，生产必须显式选用真实的 authn / authz 引擎并配置策略
- KCP 传输未配置口令时会回落到内置默认口令（带告警日志），生产必须显式设置加密口令与盐
- `pprof` 仅在需要时启用，并加认证或限制在内网
- 凭据走环境变量或 Vault / Kubernetes Secret 等托管配置源，不要写进代码或提交进版本库
- 定期执行 `go get -u && go mod tidy` 关注上游更新

## 致谢

感谢每一位帮助我们提升安全性的朋友。已修复的漏洞将在发布说明中记录，并在征得同意后致谢上报者。
