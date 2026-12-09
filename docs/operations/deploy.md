# fork 的部署流程

## 1. 迁移数据库(middleware目录下执行)

```bash
docker compose run --rm saleor-api python3 manage.py migrate
```

## 2. 超级管理员

超级管理员由 deploy-compose 的 `saleor_eos` 角色按 Keycloak 超级管理员的邮箱建成 Saleor superuser（见 [5. 初始化](#5-初始化)），
不手工创建。开发环境密码为 `admin`，生产没有本地密码，只能经 Keycloak 登录。

## 3. 启动

```bash
docker compose up
```

- Dashboard：http://localhost:9000/ ，经 Keycloak 登录（开发环境也可用超级管理员邮箱 / `admin` 登录）
- API：http://localhost:8000/graphql/

> **生产环境**：
>
> - 所有 `docker compose` 命令都加 `-f docker-compose.yml -f docker-compose.prod.yml`（如
>   `docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d`），不加载开发专用的
>   `docker-compose.override.yml`。

## 4. 配置支付

结账走 Transactions API，需要一个有 `HANDLE_PAYMENTS` 权限的 App 处理支付 webhook。本地用
`dummy-payment-app`（随 `docker compose up` 启动，所有支付直接返回成功）。旧 Payments API 的 Dummy
插件已由 [`saleor-settings/settings_fork.py`](../../saleor-settings/settings_fork.py) 去掉，不用处理。

服务启动后安装并启用它，权限（`HANDLE_PAYMENTS`）取自它的 manifest：

```bash
docker compose exec -T saleor-api python3 manage.py install_app --activate --quiet http://dummy-payment-app.local:3000/api/manifest
```

> **生产环境**：
>
> - 不装 dummy-payment-app（生产不加载 `docker-compose.override.yml`，它不会启动），改装真实支付 App。
> - 必须带上 `docker-compose.prod.yml`：它加载 `settings_fork.py` 去掉旧 Dummy 插件，漏掉的话旧 Dummy
>   会在每个渠道默认启用，顾客不付钱就能下单并标记为已支付。

## 5. 初始化

EOS 需要的 Saleor 配置不在本仓库里做：deploy-compose 的 `saleor_eos` 角色用它的 `zaigu.eos` 模块（Saleor GraphQL API，以及
GraphQL 做不到的部分用 Saleor ORM）声明，每次执行都收敛到声明状态。生产由 deploy-compose 的 `site.yml` 执行；开发环境由
eos 的 dev-env（`stack.py up`）在 Keycloak、Saleor 和 Odoo 都就绪后对 deploy-compose 的 `inventory/dev` 执行同一套角色。它声明：

- 超级管理员：Keycloak 超级管理员邮箱的 Saleor superuser；
- `Ansible provisioning` App（`MANAGE_PLUGINS`、`MANAGE_PRODUCT_TYPES_AND_ATTRIBUTES`、`MANAGE_PRODUCTS`），令牌声明在
  deploy-compose 里，用来声明下面的商品类型、分类和插件；
- 不需要配送的商品类型 `Non Shippable` 和 `Service`，结账时不要求收货地址和配送方式；
- EOS 服务的分类 `Services` 和套餐的分类 `ServicePackages`（slug `services`、`servicepackages`），EOS 新建时分别归入两者，其余陈列
  信息由 Saleor 维护；两者的 id 写进 EOS 的 `EOS_SALEOR_CATEGORYSERVICE` 和 `EOS_SALEOR_CATEGORYSERVICEPACKAGE`；
- OpenID Connect 插件，见 [配置 OpenID Connect 插件](oidc-setup.md)；
- EOS App 和它的订单 webhook，见 [EOS 接入](eos-setup.md)，令牌写进 EOS 的 `EOS_SALEOR_APPTOKEN`；
- 开发环境的 Storefront App，令牌写进 storefront 的 `SALEOR_APP_TOKEN`。storefront 只在本地开发中作为 eweb 商城的参考运行，不部署。
  不需要配送的结账不收地址，storefront 用渠道的默认国家生成账单地址，而 `channel.defaultCountry` 只对 App 和员工可见；没有这个令牌，
  这类订单会报“无法为此订单确定账单国家”。

App 令牌是声明的（开发为固定值，生产在 deploy-compose 的 Vault），不是 Saleor 生成的，所以重复执行不会换令牌。

> **生产环境**：生产开启了出站 IP 过滤（`HTTP_IP_FILTER_ENABLED`），Saleor 不能访问内网地址，所以 deploy-compose 把
> `saleor_eos_keycloak_public_url` 和 `saleor_eos_keycloak_url_for_saleor` 都设为 Keycloak 对外地址，订单 webhook 指向 EOS 的公网地址。

## 6. 对外提供 API（生产）

eweb 的商城是静态页面：构建时从这里读商品目录，访客的浏览器再直接调用它查库存和购物车，所以 API 对公网开放在
`https://commerce.zaigu.com`。匿名请求只能读已发布的商品、渠道里的价格和库存、做结账；写操作、订单、顾客和后台数据都要员工或
App 的令牌。`docker-compose.prod.yml` 为此：

- 关掉 Saleor 默认开着的 `DEBUG`（否则出错时把调用栈返回给客户端），关掉 GraphQL Playground；
- 把 `PUBLIC_URL` 设为这个地址，商品图片和缩略图的链接都指向它；
- API 的 8000 端口只绑定服务器本机，公网请求只能经过 caddy。

caddy 仓库的 `srv_commerce` 在 `zaigu_network` 上为 `commerce.zaigu.com` 终止 TLS，只对公网开放这些路径，其余一律 404：

- `/graphql/`：反代到 `saleor-api:8000`；
- `/thumbnail/*`：反代到 `saleor-api:8000`，它生成缩略图后重定向到 `/media/`；
- `/.well-known/jwks.json`：反代到 `saleor-api:8000`，Saleor 的公钥，外部的支付 App 用它校验 webhook 签名；
- `/media/*`：由 caddy 直接读媒体目录 `/mnt/data/saleor`（只读挂进 caddy 容器；`DEBUG` 关掉后 Saleor 不再提供这些文件）。

暂不限流：Saleor 只限制单个查询的成本（50000），不限请求频率；流量起来后在 caddy 里按客户端 IP 限流（需要带
`caddy-ratelimit` 模块的构建）。

租户的商城用自己的域名时，把它加进 `ALLOWED_CLIENT_HOSTS`（账户邮件里允许跳转回的域名）。跨域不做限制
（`ALLOWED_GRAPHQL_ORIGINS` 保持 `*`）：API 本就公开，登录态放在请求头的令牌里而不是 cookie，限制来源挡不住任何人。
