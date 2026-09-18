# EasyPanel / Kangle 通用 API 对接指南

> 本文档面向**任何需要对接 EasyPanel/Kangle 的系统**，不依赖 LumeIDC 的数据模型、计费流程或代码结构。
>
> 源码核对基准：`netcccyun/easypanel` 仓库 `main` 分支，核对日期：2026-09-18。
>
> 重要：该仓库是 EasyPanel 源码实现，不是一份稳定版本化的公开 API 标准。接入生产环境前，应记录实际面板源码提交、EasyPanel/Kangle 版本和部署配置，并用目标环境做回归测试。

## 1. 文档范围

本文只讨论通用对接需要的内容：

- WHM API 入口和请求参数
- 通信安全码签名
- JSON/XML 响应格式
- 虚拟主机创建、查询、编辑、停用、恢复、删除
- 站点密码修改和登录
- 产品/PID 与自由配置模式
- 资源字段、状态字段和单位
- 跨系统适配、幂等、重试和测试

以下内容不属于 EasyPanel 通用协议，应由调用方自行定义：

- 用户注册、订单、支付和计费
- 商品销售价格、利润和库存
- 调用方自己的服务 ID、客户 ID 和状态机
- 续费策略、到期策略和欠费策略
- 密码加密存储和权限审计
- 前端页面、权限角色和后台工作流

## 2. 版本与兼容性

### 2.1 必须记录的版本信息

接入时至少记录：

| 项目 | 示例 | 说明 |
| --- | --- | --- |
| EasyPanel 源码 | `netcccyun/easypanel` + commit SHA | 不要只记录 `main` |
| EasyPanel 版本 | 面板页面或源码中的版本号 | 可能影响字段和 action |
| Kangle 版本 | 例如 `3.6.0` | 只作为兼容性信息，不等同 API 版本 |
| PHP 版本 | 实际运行版本 | 影响源码兼容性和扩展 |
| 部署方式 | 直接部署、反向代理、多节点 | 影响路径和请求方法 |
| API 地址 | `http://host:3312` | 调用方保存的基地址 |

仓库最近提交信息包含“兼容 kangle 3.6.0”的修复描述，但这只能说明该提交包含相关兼容工作，不能推导出所有接口都保证兼容 Kangle 3.6.0，也不能推导出兼容所有 Kangle 3.x 版本。

### 2.2 协议版本边界

响应中的 XML 属性：

```xml
whm_version="1.0"
```

只能视为当前 XML 输出中的字面属性，不能直接解释为完整 EasyPanel API 的协议版本、Kangle 版本或公开标准版本。

## 3. API 入口

### 3.1 WHM API

通用 WHM 入口为：

```text
{base_url}/api/index.php
```

请求参数至少包括：

```text
c=whm
a={action}
r={random_value}
s={signature}
```

需要 JSON 时追加：

```text
json=1
```

也可以使用：

```text
fmt=json
```

上游入口使用 `$_REQUEST` 读取参数，因此具体项目可能通过 GET query 或 POST 表单提交。仓库内置 `WhmClient` 默认使用 POST；其他客户端也可能使用 GET。不要把某一种 HTTP 方法写成整个 EasyPanel/Kangle 协议的硬性要求，应以实际调用方和部署环境测试结果为准。

### 3.2 `da.php` 路径入口

仓库中还存在基于路径片段选择 action 的入口：

```text
{base_url}/api/da.php/{action}
```

其可见源码逻辑是：

1. 读取 `REQUEST_URI`。
2. 取最后一个 `/` 后面的片段。
3. 删除 query string。
4. 去掉片段开头的 `/`。
5. 只允许 `[A-Za-z0-9_]+`。
6. 非法 action 直接输出：

```text
invalid action
```

通过校验后，它会把 action 写入 `$_REQUEST['a']`，再进入框架。

`api/index.php` 和 `api/da.php` 的认证、路由和响应行为不能简单视为完全相同：`index.php` 明确包含 `r/a/s` 鉴权；`da.php` 的可见入口代码没有直接出现同样的鉴权调用，是否由后续框架或部署层补充，需要在目标版本中继续核对。

### 3.3 API 不是两个 PHP 文件的独立程序

入口依赖 EasyPanel/Kangle 自己的运行时和控制器，例如：

```text
framework/runtime.php
api/control/
framework/api/
framework/lib/
```

不能只复制 `api/index.php` 和一个控制器文件，就假设可以脱离面板源码运行。

## 4. 通信安全码签名

### 4.1 签名算法

仓库 `api/index.php` 的认证逻辑读取：

```php
$r = ep_request('r');
$a = ep_request('a');
$s = ep_request('s');
```

然后读取面板通信安全码：

```php
$skey = daocall('setting', 'get', array('skey'));
```

签名原文为字符串拼接：

```text
source = a + skey + r
signature = lowercase_hex(MD5(source))
```

这里的 `+` 表示字符串拼接，不是数值加法，也不是 HMAC。

示例伪代码：

```text
r = random_string_or_number()
a = "info"
s = md5_hex(a + skey + r)
request = {
  c: "whm",
  a: a,
  r: r,
  s: s,
  json: 1
}
```

### 4.2 签名注意事项

- `a`、`skey`、`r` 的拼接顺序不能改变。
- 不要在字符串两侧添加空格、换行或引号。
- `s` 使用小写十六进制 MD5 文本。
- `r` 在不同客户端中可以是随机整数或随机字符串，但必须与签名原文中的值完全一致。
- 其他语言实现时要确认字符串编码和 MD5 输入字节一致。
- 当前算法不是 HMAC，不要使用 `HMAC-MD5` 替代。
- 服务端时间、防重放、密钥轮换等能力不能仅凭当前入口源码片段断言已经实现。

### 4.3 认证失败

当 `r`、`a`、`s` 任一为空，或签名校验失败时，上游返回状态 `403`。

JSON 形式通常为：

```json
{
  "result": 403,
  "msg": "权限错误,请检查通信安全码是否正确"
}
```

调用方应把认证失败与以下问题区分开：

- 面板地址错误
- 网络超时
- 反向代理返回 HTML
- action 不存在
- 业务参数无效
- 站点不存在

## 5. 响应格式

### 5.1 JSON 响应

当 `json=1` 或 `fmt=json` 时，上游通过 JSON 返回：

```json
{
  "result": 200
}
```

数组返回值会被合并到 JSON 顶层。例如：

```json
{
  "result": 200,
  "used": 128
}
```

错误或提示文本通常为：

```json
{
  "result": 500,
  "msg": "..."
}
```

调用方不要假设所有成功响应都有 `msg`、`data` 或固定的嵌套层级；应按 action 解析具体字段。

### 5.2 XML 响应

不要求 JSON 时，入口可以返回 XML：

```xml
<?xml version="1.0" encoding="utf-8"?>
<info_result whm_version="1.0">
  <result status="200">
  </result>
</info_result>
```

可确认的结构：

- `Content-Type: text/xml; charset=utf-8`
- 根节点由 action 名和 `result` 共同生成
- 根节点包含 `whm_version="1.0"`
- `<result>` 使用 `status` 属性保存状态码
- 数组字段会生成 XML 元素
- XML 文本和属性经过转义

JSON 与 XML 的错误信息不完全对称：当前可见实现中，JSON 的标量错误文本会写入 `msg`；XML 输出主要处理数组返回值，标量错误文本可能不会出现在 XML body 中。因此跨语言客户端优先使用 JSON，并对 XML 做独立测试。

### 5.3 解析建议

建议调用方统一转换为内部响应结构：

```text
ApiResponse {
  result: integer
  message: optional string
  fields: map<string, any>
  raw_body: string
}
```

解析规则：

1. 先检查 HTTP 是否完成连接。
2. 根据请求格式解析 JSON 或 XML。
3. 读取 `result` 或 XML 的 `result@status`。
4. `200` 才进入 action 成功解析。
5. 其他状态保留原始 `msg`、原始 body 和 action 名。
6. 不要把解析失败误判为业务失败；应区分“协议/格式错误”和“上游业务拒绝”。

## 6. 主要 WHM Action

以下 action 来自仓库 `api/control/whm.ctl.php`。参数和行为可能随版本变化，生产接入应在目标版本复核。

### 6.1 `info`

用途：测试连接并读取面板信息。

请求：

```text
c=whm
a=info
r=...
s=...
json=1
```

成功时会附带：

```json
{
  "result": 200,
  "easypanel_version": "..."
}
```

部分旧版或 Kangle-only 环境可能没有 `easypanel_version`，因此调用方应以 `result=200` 和可解析响应作为连通成功依据。

### 6.2 `add_vh`

用途：创建虚拟主机，或在 `edit=1` 时修改已有虚拟主机。

创建的最小参数：

```text
c=whm
a=add_vh
r=...
s=...
name={site_name}
passwd={password}
init=1
json=1
```

如果使用面板产品：

```text
product_id={product_id}
```

如果使用自由配置：可以传入站点模板、PHP/IIS 模块、网页空间、数据库空间、域名数、FTP 和连接限制等字段，具体字段以目标版本 `vhost.addVhost()` 实现为准。

源码明确行为：

- `name` 为空时返回 `500`。
- 新建路径会执行站点名校验。
- 站点名校验允许小写字母、数字和下划线，长度为 2–16；`root` 和 `mysql` 为保留名。
- `product_id` 或 `product_name` 存在时，会从面板本地产品读取产品字段。
- 没有产品 ID 时进入自由配置分支。
- 新建路径会设置 `init=1` 并写入 `passwd`。
- `month` 会影响上游 `expire_time2`；`month=0` 表示不限期。

成功响应通常只有：

```json
{
  "result": 200
}
```

### 6.3 `add_vh&edit=1`

用途：修改已有站点的配置或切换产品。

典型参数：

```text
c=whm
a=add_vh
r=...
s=...
edit=1
name={site_name}
product_id={target_product_id}
json=1
```

或自由配置：

```text
edit=1
name={site_name}
web_quota={...}
db_quota={...}
...
```

源码明确行为：

- `edit=1` 时不再写入新密码。
- `uid` 会被读取并传给底层产品逻辑；某些实现或版本可能要求它。
- 带 `product_id` 时，上游读取面板本地产品并复制产品字段。
- 不带 `product_id` 时，按自由配置处理。
- “省略 `uid` 也能成功”属于特定版本/实测结论，不应写成所有 EasyPanel/Kangle 版本的保证。

### 6.4 `getVh`

用途：按站点名查询站点详情。

请求：

```text
c=whm
a=getVh
r=...
s=...
name={site_name}
json=1
```

成功响应会把站点字段合并到顶层，例如：

```json
{
  "result": 200,
  "name": "u25",
  "status": 0,
  "web_quota": 1024,
  "db_quota": 512,
  "db_name": "...",
  "module": "php",
  "templete": "easypanel",
  "subtemplete": "php81",
  "expire_time2": 0,
  "create_time": 1710000000
}
```

密码字段规则：

- 默认会移除 `passwd`。
- 传入 `showpasswd=1` 时可以保留该字段，但它是密码哈希，不是明文密码。
- 调用方不应把 `passwd` 当作用户可登录的明文密码。

站点不存在时通常返回 `result=500`，但可能没有详细 `msg`。

### 6.5 `getDbUsed`

用途：查询站点数据库已用空间。

请求：

```text
c=whm
a=getDbUsed
r=...
s=...
name={site_name}
json=1
```

成功响应：

```json
{
  "result": 200,
  "used": 128
}
```

`used` 的单位和精度应以目标面板实现为准；不要仅凭一个版本样本硬编码为字节或 MB，调用方应在目标环境确认。

### 6.6 `update_vh`

用途：修改站点状态。

请求：

```text
c=whm
a=update_vh
r=...
s=...
name={site_name}
status={status}
json=1
```

当前源码通过 `changeStatus()` 更新站点 `status` 字段并触发配置变更通知。

常见调用约定：

```text
status=0  # 恢复/启用
status=1  # 关闭/停用
```

不要把 `0/1` 直接当作所有版本的完整状态枚举。源码其他业务路径还可能使用 `3`、`9` 等状态值。

### 6.7 `change_password`

用途：修改站点登录密码。

请求：

```text
c=whm
a=change_password
r=...
s=...
name={site_name}
passwd={new_password}
json=1
```

成功：

```json
{
  "result": 200
}
```

该 action 最终调用 `vhost.updatePassword()`，更新站点账号密码哈希。它不是数据库密码重置接口，也不应被描述为“同步修改站点、FTP 和数据库密码”。数据库密码需要调用方按目标面板能力单独处理。

### 6.8 `del_vh`

用途：删除站点。

请求：

```text
c=whm
a=del_vh
r=...
s=...
name={site_name}
json=1
```

当前源码会删除站点记录、站点信息、相关数据库和底层虚拟主机数据，具体删除范围受面板配置（例如是否保留数据）影响。

这是破坏性操作。调用方必须：

- 记录用户确认或管理员审批
- 发送前再次确认站点名
- 防止把服务 ID、客户 ID 误当成站点名
- 记录请求和结果，但不得记录明文密码
- 对超时和结果未知场景执行查询核对，不要盲目重复删除

### 6.9 `listVh`、`list_vhost` 和 `is_name`

仓库还提供若干查询 action：

- `listVh`：返回站点列表，默认隐藏密码字段。
- `list_vhost`：返回站点名列表，成功字段为 `vh`，内容是 JSON 编码的名称数组。
- `is_name`：检查站点名是否存在，存在返回 `200`，不存在返回 `500`。

这些 action 的分页、排序和字段集合不能仅凭 action 名称推断，按目标源码和实测响应处理。

## 7. 站点和产品模型

### 7.1 站点名

站点名不是任意字符串。当前源码校验：

```regex
^[0-9a-z_]{2,16}$
```

并保留：

```text
mysql
root
```

跨系统映射建议：

```text
external_service_id -> 稳定、合法、可回查的 site_name
```

不要直接把 UUID、邮箱、域名或带大写字母的外部 ID 作为站点名。

### 7.2 产品 ID

EasyPanel 产品是面板本地产品，不一定等同于调用方商品。**产品 ID 可以获取**，但获取方式分为后台页面和 WHM API 两类：

#### 后台“网站管理 → 产品列表”

仓库的后台控制器 `admin/control/vhostproduct.ctl.php` 通过 `pageListProduct()` 查询产品列表，页面模板 `admin/view/default/vhostproduct/pageListProduct.html` 直接展示：

```text
row.id
row.product_name
row.web_quota
row.db_quota
row.max_connect
row.domain
row.module / row.templete / row.subtemplete
row.ftp
row.speed_limit
```

该页面需要管理员会话，常见入口为：

```text
/admin/?c=vhostproduct&a=pageListProduct
```

#### WHM API 获取产品

WHM 控制器没有一个名为 `list_products` 的标准化商品目录 action，但当前源码提供两个可用于读取产品的迁移辅助 action：

```text
migrate_list_product
migrate_product
```

调用方式仍然是：

```text
GET_OR_POST {base_url}/api/index.php
  ?c=whm
  &a=migrate_list_product
  &r=...
  &s=...
  &json=1
```

`migrate_list_product` 的实现会读取面板产品列表，将产品数组 JSON 序列化后 Base64 编码，并放入：

```json
{
  "result": 200,
  "products": "<base64(json(products))>"
}
```

`migrate_product` 接收：

```text
id={product_id}
```

成功时返回：

```json
{
  "result": 200,
  "product": "<base64(json(product))>"
}
```

因此，外部系统可以通过 `migrate_list_product` 获取产品 ID，再用 `migrate_product` 读取单个产品详情；但要注意：

- 返回值是迁移格式，不是稳定、规范化的商品目录格式。
- 调用方需要 Base64 解码，再解析 JSON。
- 产品字段集合和单位应以目标面板版本为准。
- 空产品列表可能返回 `result=204`。
- 不同 EasyPanel 面板之间的 `product_id` 不保证可迁移。
- 调用方自己的套餐 ID、销售价格和上游 `product_id` 应分开存储。

### 7.3 自由配置模式

常见字段包括：

```text
templete
subtemplete
module
web_quota
db_quota
db_type
subdir_flag
subdir
max_subdir
domain
ftp
ftp_connect
ftp_usl
ftp_dsl
max_connect
max_worker
speed_limit
flow_limit
log_handle
cdn
```

注意：字段白名单必须由调用方自己维护，不能把任意用户输入全量转发到上游。尤其不要允许用户覆盖：

```text
a
c
r
s
json
init
edit
```

上游源码存在以下特殊行为：

- `cdn=1` 会覆盖模板为 `html`，清零网页/数据库配额，清空 `module`，并将 `max_worker` 设为 `0`。
- 自由配置分支会对 `speed_limit` 做单位转换后保存；调用方必须确认输入单位和面板展示单位。
- `domain`、`web_quota`、`db_quota`、FTP 连接相关字段等按整数处理。
- `templete` 是源码中的实际字段拼写，不要擅自改成 `template`。

## 8. 登录和密码

### 8.1 普通登录

用户面板入口：

```text
{base_url}/vhost/index.php
```

登录表单页：

```text
{base_url}/vhost/index.php?c=session&a=loginForm
```

登录处理入口：

```text
{base_url}/vhost/index.php?c=session&a=login
```

上游登录控制器使用 POST，字段为：

```text
username={site_name}
passwd={plain_password}
```

成功后注册 `vhost` 角色并跳转到用户面板首页；失败时显示“账号密码错误”。

### 8.2 验证码

如果面板开启 `vhost_login_img`，登录还需要：

```text
imgnumber={captcha_value}
```

跨系统自动登录不能默认假设“只提交账号密码就一定成功”。建议调用方：

- 默认打开 `loginForm` 让用户手动输入验证码；或
- 先检测验证码配置，再决定是否显示自动登录按钮；或
- 在得到明确授权且符合安全要求的情况下实现验证码流程。

### 8.3 密码存储

- `passwd` 在面板数据库中按哈希形式保存。
- `getVh` 默认不返回该字段。
- `showpasswd=1` 也不代表能获得明文密码。
- 调用方必须自己安全保存创建/重置时的明文密码，或每次通过 `change_password` 生成并同步新密码。
- 不要将明文密码写入日志、订单描述、快照或普通数据库字段。

## 9. 生命周期和幂等

EasyPanel 本身提供站点操作，但不会替调用方设计完整订单状态机。建议外部系统维护：

```text
provisioning
active
suspended
terminating
terminated
manual_review
```

### 9.1 创建幂等

推荐为每次创建保存：

```text
external_request_id
site_name
product_id 或 config_snapshot
password_version
last_action
last_result
```

创建重试策略：

1. 生成稳定合法的 `site_name`。
2. 调用 `add_vh`。
3. 超时或连接断开时，不要立即再次创建。
4. 先调用 `getVh(name=site_name)` 查询是否已经创建。
5. 如果站点存在，核对产品/配额/状态；必要时使用 `change_password` 重新同步密码。
6. 如果站点不存在，再按退避策略重试。
7. 把“已创建但调用方未收到响应”视为结果未知，不要简单当成失败。

### 9.2 编辑幂等

修改配置时：

- 使用 `add_vh` + `edit=1`。
- 变更前记录旧配置和目标配置。
- 成功后重新调用 `getVh` 验证关键字段。
- 超时时先查询，不要盲目重复编辑。
- 如果目标产品 ID 来自另一台面板，先阻止请求。

### 9.3 删除幂等

删除是破坏性操作。超时后先查询：

- `getVh` 返回站点存在：删除结果未知或未完成，可人工/按策略重试。
- `getVh` 返回不存在：可以把本地状态收敛为已删除，但应保留原始删除请求记录。
- `getVh` 返回网络/鉴权错误：不能据此判定站点已删除。

## 10. 错误分类与重试

建议按以下层次分类：

| 类别 | 示例 | 默认处理 |
| --- | --- | --- |
| 配置错误 | 地址为空、安全码为空 | 不重试，提示修复配置 |
| 鉴权错误 | `403` | 不盲目重试，检查安全码/签名 |
| 网络错误 | DNS、连接拒绝、超时 | 查询核对后退避重试 |
| 格式错误 | 返回 HTML、JSON/XML 解析失败 | 记录原文摘要，检查代理和版本 |
| 业务错误 | `500`、站点名重复、产品不存在 | 按 action 处理，不一定重试 |
| 结果未知 | 请求超时但上游可能已执行 | 先查询资源，再决定动作 |
| 破坏性失败 | 删除超时、部分删除 | 人工复核或按查询结果收敛 |

不要把所有 `500` 都转成“站点不存在”。在不同 action 中，`500` 也可能表示：

- 参数被拒绝
- 产品不存在
- 站点重名
- 数据库服务不可用
- 底层 Kangle 调用失败

## 11. 语言无关的最小客户端

### 11.1 生成签名

```text
function sign(action, skey, randomValue):
    source = action + skey + randomValue
    return lowercaseHex(md5(utf8(source)))
```

### 11.2 调用 JSON API

```text
function call(baseUrl, skey, action, params):
    r = randomValue()
    query = {
        "c": "whm",
        "a": action,
        "r": r,
        "s": sign(action, skey, r),
        "json": "1"
    }
    query.merge(params)

    response = HTTP_REQUEST(
        method = GET_OR_POST_AS_SUPPORTED_BY_CLIENT,
        url = baseUrl + "/api/index.php",
        query_or_form = query,
        timeout = configured_timeout
    )

    parsed = parse_json(response.body)
    if parsed.result != 200:
        raise UpstreamBusinessError(parsed.result, parsed.msg, response.body)
    return parsed
```

### 11.3 推荐内部封装

调用方最好封装为：

```text
EasyPanelClient
  - test_connection()
  - create_site()
  - get_site()
  - update_site()
  - set_status()
  - change_password()
  - delete_site()
  - get_database_usage()
```

不要让业务层直接拼接 `a/r/s` 或散落处理 `result=500`。

## 12. 安全要求

- 全程优先使用 HTTPS 或受控内网链路。
- 通信安全码视为高敏感凭据，不写日志、不返回前端。
- 对站点名、产品 ID、配置字段做类型和范围校验。
- 配置项使用白名单，不允许用户覆盖签名和协议控制参数。
- 对创建、编辑、改密、删除记录审计日志，但不记录明文密码。
- 删除前要求二次确认或内部授权。
- 对自动登录功能考虑验证码、CSRF、Cookie、跨域和新窗口策略。
- 不要把上游密码哈希当成可以登录的密码。
- 不要把 MD5 拼接签名描述为现代通用安全方案；如需更高安全等级，应在受控网络、额外网关或上游源码层增加保护。

## 13. 联调清单

### 13.1 基础连通

- [ ] 记录目标 EasyPanel/Kangle 版本和源码 commit。
- [ ] 确认 API 基地址和 `/api/index.php` 路径。
- [ ] 确认通信安全码。
- [ ] 使用 `a=info` 验证签名和返回格式。
- [ ] 同时测试 JSON 和 XML（如果调用方需要 XML）。
- [ ] 确认实际 HTTP 方法、反向代理和超时设置。

### 13.2 站点生命周期

- [ ] 创建一个测试站点。
- [ ] 使用 `getVh` 验证站点字段。
- [ ] 测试 `update_vh status=1`。
- [ ] 测试 `update_vh status=0`。
- [ ] 测试 `change_password` 并重新登录。
- [ ] 测试数据库使用量查询。
- [ ] 测试 `add_vh edit=1` 修改配额或产品。
- [ ] 测试删除和删除后的查询。
- [ ] 验证超时后的结果未知流程。

### 13.3 异常和安全

- [ ] 空 `r/a/s` 返回 `403`。
- [ ] 错误 `s` 返回 `403`。
- [ ] 错误 action 的行为符合目标版本。
- [ ] 非法站点名被拒绝。
- [ ] 不存在的产品 ID 被拒绝。
- [ ] CDN 参数覆盖行为符合预期。
- [ ] 开启验证码后自动登录不会被误判为成功。
- [ ] 明文密码不会出现在日志和普通响应记录中。

## 14. 参考源码位置

以 `netcccyun/easypanel` 仓库为例，优先核对：

```text
api/index.php
api/da.php
api/control/whm.ctl.php
framework/api/vhost.api.php
framework/dao/vhost.dao.php
framework/lib/whm.lib.php
vhost/index.php
vhost/control/session.ctl.php
admin/control/vhost.ctl.php
```

如果目标系统不是该仓库或不是同一 commit，必须重新核对 action、参数、字段单位和错误行为，不能直接复制本文档中的所有结论。
