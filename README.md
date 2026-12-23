# mall4cloud-frontend-platform

- **所属系统**：mall4cloud 微服务商城（开源版）
- **仓库角色**：FRONTEND

## 仓库内容

平台端管理后台（Vue 3 + Vite + Pinia + Element Plus），通过网关访问平台端接口。

## 技术栈

Vue 3.5 / Vite 8 / Pinia / Element Plus / pnpm

## 构建与测试

- 构建命令：`pnpm install && pnpm build`
- 测试命令：`pnpm run lint`

## 仓库依赖关系

- 依赖上游（提供方）：`mall4cloud-gateway`
- 被以下仓库依赖（调用方）：无

## 同系统仓库

- [mall4cloud-common-api](https://github.com/shenpe/mall4cloud-common-api) — LIBRARY
- [mall4cloud-gateway](https://github.com/shenpe/mall4cloud-gateway) — ENTRY
- [mall4cloud-auth](https://github.com/shenpe/mall4cloud-auth) — SERVICE
- [mall4cloud-rbac](https://github.com/shenpe/mall4cloud-rbac) — SERVICE
- [mall4cloud-leaf](https://github.com/shenpe/mall4cloud-leaf) — SERVICE
- [mall4cloud-platform](https://github.com/shenpe/mall4cloud-platform) — SERVICE
- [mall4cloud-multishop](https://github.com/shenpe/mall4cloud-multishop) — SERVICE
- [mall4cloud-product](https://github.com/shenpe/mall4cloud-product) — SERVICE
- [mall4cloud-user](https://github.com/shenpe/mall4cloud-user) — SERVICE
- [mall4cloud-order](https://github.com/shenpe/mall4cloud-order) — SERVICE
- [mall4cloud-search](https://github.com/shenpe/mall4cloud-search) — SERVICE
- [mall4cloud-payment](https://github.com/shenpe/mall4cloud-payment) — SERVICE
- [mall4cloud-biz](https://github.com/shenpe/mall4cloud-biz) — SERVICE
- [mall4cloud-frontend-multishop](https://github.com/shenpe/mall4cloud-frontend-multishop) — FRONTEND
- [mall4cloud-frontend-uniapp](https://github.com/shenpe/mall4cloud-frontend-uniapp) — FRONTEND
- [mall4cloud-doc](https://github.com/shenpe/mall4cloud-doc) — DOC

## 来源

本仓库由单仓 [https://github.com/shenpe/mall4cloud](https://github.com/shenpe/mall4cloud)（commit `2328bbf8284ec6f5b76ee4e4bf78e8b0a63b20d4`）拆分而来，仅保留本仓库职责范围内的模块/目录；原始项目 README 见 [README.original.md](README.original.md)。
