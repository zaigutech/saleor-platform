# 配置 OpenID Connect 插件

让 Saleor 认 Keycloak（realm `eos`）签发的 token，并让[超级管理员](../../../keycloak/docs/operations/deploy.md#4-超级管理员)经 Keycloak 登录 Dashboard。Keycloak 的 client 由 k8s-gitops
的 `apps/keycloak/realm.yaml` 声明，插件由它的 `apps/saleor/integrate.py` 声明，之后 Dashboard 登录页出现“Continue with SSO”。

| 参数 | 含义 |
|---|---|
| `client_id` | Keycloak 里的 client，固定 `saleor-dashboard`。插件不发 PKCE，所以不和要求 PKCE 的 `storefront` 共用 client；校验 storefront 送来的 token 不看 `client_id` |
| `client_secret` | `saleor-dashboard` client 的 secret，预先生成，写在 k8s-gitops 里 Keycloak 和 Saleor 各自的 `secrets.sops.yaml` |
| `oauth_authorization_url` | 浏览器跳转的 Keycloak 登录地址，基于 `KEYCLOAK_PUBLIC_URL` |
| `oauth_token_url` | Saleor API 用登录回来的 code 换 token 的地址，从集群里访问，基于 `KEYCLOAK_URL`；下面两个 URL 同样 |
| `json_web_key_set_url` | Keycloak 公钥地址，Saleor 用它校验 token 签名 |
| `user_info_url` | Keycloak userinfo 地址，Saleor 用它取用户信息 |
| `use_oauth_scope_permissions` | `true`：Dashboard 会话的 staff 身份和后台权限只来自 Keycloak 授予的 `saleor:staff`、`saleor:<权限>` scope。关掉时插件把所有经 SSO 登录的用户当作非 staff，超级管理员也进不了 Dashboard |
| `oauth_logout_url` | 留空 |
| `audience` | `saleor`。插件只在 Keycloak token 的 `aud` 含它时才按 `saleor:*` scope 认 staff；Keycloak 的 `saleor:staff` scope 把它加进 `aud` |

插件的 URL 校验不接受单段主机名，所以集群内的地址带命名空间：`http://keycloak.keycloak:8080`。

超级管理员首次经 Keycloak 登录时，Saleor 按邮箱认领 `integrate.py` 建的同邮箱超级管理员，把它绑定到 Keycloak 用户。`saleor:*` scope 也在 `realm.yaml` 里，挂在 `saleor-dashboard` client（可选，Dashboard
登录时请求）和 eweb 的 `eweb` client（默认，eweb 后台的仪表盘用它的 token 直接读 Saleor）上，只授予持有 realm 角色
`saleor-admin` 的用户，即超级管理员；其他 Keycloak 用户经 SSO 登录只会得到无后台权限的普通账号。
插件按 scope 和 `aud` 认 staff，不看 token 来自哪个 client；storefront 和其他用户的 token 不带 `saleor:*` scope，`aud`
也没有 `saleor`，不会被当作 staff。

> **生产环境**：两个 Keycloak 地址的设置见 [部署流程](deploy.md#3-初始化)。
