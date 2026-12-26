# 贡献指南

感谢关注 Go Wind Plugins！提交 PR 前请花两分钟读完本页。

## 行为准则

参与本项目即代表你同意遵守[行为准则](./.github/CODE_OF_CONDUCT.md)。请在讨论、Issue 与 PR 中保持友善与专业。

## 仓库结构：一个仓库、两百多个独立 Go 模块

仓库根**没有** `go.mod`：每个子模块（如 `config/etcd`、`registry/nacos`、`log/zap`）是独立的 `go.mod`，独立打标签发版（`<module>/vX.Y.Z`），使用者按需 `go get` 单个模块。根目录的 `go.work` 只服务于本地联调——**改哪个模块就进哪个模块目录构建与测试**，Go 版本以各子模块的 `go.mod` 为准。

## 本地验证

与 CI 同口径。CI 以 `GOWORK=off` 逐模块构建，保证模块被单独拉取时也能编译：

```bash
cd <module-dir> && env GOWORK=off go build ./... && go vet ./... && go test -count=1 ./...
```

CI 只对全部模块做编译，vet / test 目前只跑不依赖外部服务的 `selector` 与 `resolver` 两个模块——**其余模块的测试要靠你在本地跑过再提交**。依赖 Kafka、etcd、数据库等外部服务的用例，请在没有服务时自动跳过，并在 PR 描述里写明本地如何验证。

## 提交前自检

1. **新增插件**：放进对应分类目录（`config/` / `registry/` / `log/` / `transport/` / `broker/` / `security/` 等），带独立 `go.mod`，实现该分类的统一接口，并在 README 的「插件矩阵」登记。
2. **认证 / 授权 / 租户类改动必须带测试**（`security/authn/*`、`security/authz/*`、`crud/viewer` 的 `EnforceTenant` 等），并保持 fail-closed：不确定态一律拒绝。不要改变 `noop` 实现的语义——它只用于开发联调。
3. **上游同步来的模块**：`crud/` 与部分 transport / middleware 模块分别镜像自 go-crud 与 kratos-transport，同步规则见 [`.zcode/SYNC_PROTOCOL.md`](./.zcode/SYNC_PROTOCOL.md)。这些目录里与上游同源的修复请同时提到上游，避免被下一次同步覆盖。
4. **默认值要留告警**：凡是在配置缺失时回落到内置默认值的路径（如 KCP 未配置口令时的回退），必须打警告日志提示生产环境显式配置。
5. **文档**：README 是三语（`README.md` / `README_en.md` / `README_ja.md`），改了功能请三份同步；跨模块或需要特别说明的变更在 [CHANGELOG.md](./CHANGELOG.md) 的 Unreleased 下加一条。

## 提交规范

采用 [Conventional Commits](https://www.conventionalcommits.org/zh-hans/)：`<type>(<scope>): <subject>`，`scope` 用子模块名（如 `feat(registry/nacos): ...`），跨模块文档用 `docs:`，CI 用 `ci:`。标题中英文均可，结尾不加句号。

## 提交 Pull Request

1. 基于最新的 `main` 创建特性分支，不要直接在 `main` 上开发
2. 标题遵循提交规范；描述里写清动机、改动内容与本地验证方式
3. 新增子模块时确认它已被 CI 的「逐模块编译」覆盖（根目录下除 `.zcode/` 外的每个 `go.mod` 都会被编译）
4. 一个 PR 只解决一个问题，便于评审与回退

## 报告问题

提 Issue 请附：子模块名与版本（tag 或 commit hash）、Go 版本、最小复现（配置 + 调用序列）。**安全漏洞请按 [SECURITY.md](./SECURITY.md) 私下上报，勿开公开 Issue。**
