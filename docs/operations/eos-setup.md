# EOS 接入

k8s-gitops 的 `apps/saleor/integrate.py` 声明 EOS App 和它的订单 webhook，见 [部署流程](deploy.md#3-初始化)。

## EOS App

权限：`MANAGE_ORDERS`、`MANAGE_PRODUCTS`、`MANAGE_USERS`、`MANAGE_STAFF`、`MANAGE_CHECKOUTS`、`MANAGE_CHANNELS`。
`MANAGE_STAFF` 让 EOS 找到在商城购物的员工账户（如超级管理员）；Saleor 只对它显示员工。令牌预先生成，
见[部署流程](deploy.md#3-初始化)。

## 订单 webhook

名为 `EOS order sync`，订阅异步事件 `ORDER_PAID`，属于 EOS App。

| 参数 | 含义 |
|---|---|
| `target_url` | `EOS_ORDER_WEBHOOK_URL`：Saleor 访问 EOS 的地址。`dev` 和 `test` 是集群内的 `http://eos.eos:8080/api/webhooks/saleor/order`，在 `dev` 里它指向本机运行的 EOS |
| `subscription_query` | EOS 收到的 payload 契约：k8s-gitops 的 [`apps/saleor/eos-order-payload.graphql`](../../../k8s-gitops/apps/saleor/eos-order-payload.graphql) |

不设 `secretKey`：Saleor 用自己的私钥给每个 payload 签 JWS（`Saleor-Signature` 头），EOS 用 Saleor 在
`/.well-known/jwks.json` 公布的公钥校验。
