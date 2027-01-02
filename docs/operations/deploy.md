# fork 的部署流程

Saleor 由 [k8s-gitops](../../../k8s-gitops) 部署到各集群，用官方镜像，清单在它的 `apps/saleor/`，各环境的差异在 `clusters/<环境>/saleor/`。本文的文件名都指那里的。

## 1. 访问地址（集群 `dev`）

- Dashboard：http://localhost:8000/dashboard/ ，用[超级管理员](../../../keycloak/docs/operations/deploy.md#4-超级管理员)经 Keycloak 登录
- API：http://localhost:8000/graphql/

## 2. 配置支付

结账走 Transactions API，需要一个有 `HANDLE_PAYMENTS` 权限的 App 处理支付 webhook。`dev` 里用模拟的支付应用
（`clusters/dev/saleor/dummy-payments.py`），一律直接返回扣款成功，由 `install-dummy-payments.py` 在每次启动时装好。旧 Payments API 的 Dummy
插件在每个渠道默认启用，顾客不付钱就能下单，所以各环境都用 `apps/saleor/settings_fork.py` 去掉。

> **生产环境**：没有模拟的支付应用，要接入真实的支付 App；接入之前，商城的结账停在付款这一步。

## 3. 初始化

EOS 和 Keycloak 需要的 Saleor 配置由 `apps/saleor/integrate.py` 用 Saleor ORM 声明，每次启动、提供服务之前执行，不在后台改。它声明：

- 超级管理员：Keycloak 超级管理员邮箱的 Saleor superuser，没有密码；
- 不需要配送的商品类型 `Non Shippable` 和 `Service`，结账时不要求收货地址和配送方式；
- EOS 服务的分类 `Services` 和套餐的分类 `ServicePackages`（slug `services`、`servicepackages`），EOS 新建时分别归入两者，其余陈列
  信息由 Saleor 维护；两者的 ID 固定，EOS 靠它认；
- OpenID Connect 插件，见 [配置 OpenID Connect 插件](oidc-setup.md)；
- EOS App 和它的订单 webhook，见 [EOS 接入](eos-setup.md)。

App 的令牌预先生成，写在 k8s-gitops 里 Saleor 和 EOS 各自的 `secrets.sops.yaml`；本机运行的 EOS 用 `scripts/dev-secrets.sh` 取得。

> **生产环境**：生产开启了出站 IP 过滤（`HTTP_IP_FILTER_ENABLED`），Saleor 不能访问内网地址，所以对 Keycloak 和 EOS 都用公网地址。
> `dev` 和 `test` 关掉了它，用集群内的地址；`dev` 里的 `eos.eos` 指向本机运行的 EOS。

## 4. 对外提供 API（生产）

eweb 的商城是静态页面：构建时从这里读商品目录，访客的浏览器再直接调用它查库存和购物车，所以 API 对公网开放在
`https://commerce.zaigu.com`。匿名请求只能读已发布的商品、渠道里的价格和库存、做结账；写操作、订单、顾客和后台数据都要员工或
App 的令牌。为此：

- 关掉 Saleor 默认开着的 `DEBUG`（否则出错时把调用栈返回给客户端），关掉 GraphQL Playground；
- 把 `PUBLIC_URL` 设为这个地址，商品图片和缩略图的链接都指向它。

集群的 Gateway 为 `commerce.zaigu.com` 终止 TLS，只放行 `apps/saleor/route.yaml` 列出的路径：GraphQL API、缩略图、图片和 `/.well-known/jwks.json`
（Saleor 的公钥，外部的支付 App 用它校验 webhook 签名）。图片由同一个 Pod 里的 nginx 直接读，`DEBUG` 关掉后 Saleor 不提供这些文件。

暂不限流：Saleor 只限制单个查询的成本（50000），不限请求频率；流量起来后在入口按客户端 IP 限流。

账户邮件里的链接只能跳转回 `www.zaigu.com` 和各租户的 `<租户>.app.zaigu.com`（`ALLOWED_CLIENT_HOSTS`），新租户不用改。跨域不做限制
（`ALLOWED_GRAPHQL_ORIGINS` 保持 `*`）：API 本就公开，登录态放在请求头的令牌里而不是 cookie，限制来源挡不住任何人。
