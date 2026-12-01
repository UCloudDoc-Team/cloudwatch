

# 回调接口

## 定义

回调是一种告警通知方式，当监控系统检测到满足触发条件的告警事件时，会通过用户配置的回调URL向用户系统发送告警信息。
 回调由云监控主动发起，通常使用 **HTTP/HTTPS POST** 请求，将告警事件的详细信息（如告警名称、触发时间、资源信息、当前指标值等）以结构化数据（如 JSON）推送到用户的接收端。

## 条件

1. **提供可公网访问的回调地址**
   - 云监控会通过公网访问用户配置的回调 URL，必须保证该地址能被外部正常访问。
2. **支持指定的协议与方法**
   - 回调请求通常使用 `HTTP` 或 `HTTPS` 协议。
   - 云监控默认使用 **POST** 方法推送数据，用户的接收服务需要支持并正确解析请求体。
3. **配置回调类型、接口地址与自定义请求头**
   - 在[通知模板](/cloudwatch/use/guide/notifytemplate.md)的通知规则中勾选「回调类型」并配置接口地址，地址域名须与所选类型匹配。
   - 「自定义 Webhook」类型可为每个地址配置 HTTP 请求头（如 `Authorization`、`X-Api-Key`），回调请求会真实携带。

## 自定义请求头

「自定义 Webhook」类型支持为每个回调地址配置自定义请求头，用于下游认证或网关路由，解决「接收方需要认证才能接收告警」的场景。

- 仅「自定义 Webhook」支持；钉钉 / 飞书 / Lark / 企业微信 / Teams 由平台约定鉴权方式，不支持自定义请求头。
- 每个地址最多可配置 10 个请求头，取值合计不超过 4 KB。名称不可重复，且最多 64 个字符，仅支持英文字母、数字、下划线（`_`）及连字符（`-`）；取值仅支持可见 ASCII 字符，**不支持中文**。
- `Host`、`Content-Length`、`Connection`、`Transfer-Encoding`、`Upgrade`、`TE` 等协议头禁止设置。
- 请求头**不会出现在回调报文体中**，仅作为 HTTP 请求头发送，请求报文体固定为 JSON。

配置方式与完整限制见[通知模板 / 自定义请求头配置说明](/cloudwatch/use/guide/notifytemplate.md#自定义请求头配置说明)。

## JSON Body Example

#### 告警

``` json
{
    SessionID: "xxxxxxxxxxxxxxxxxxxxxxx",
    Region: " cn-north",
    Zone: " cn-north-03",
    ResourceType: "uhost",
    ResourceId: "uhost-xxxx",
    MetricName: "MemUsage",
    AlarmTime: 1458733318,
    value: 12,
    ValueUnit: %,
    RecoveryTime : 0，
    Duration: 123 ,
    StrategyId: 383125466474888,
    content："【UCloud】告警:北京二 2023-08-05 11:30:04 uhost(ID:uhost-xxxx-0.0.0.0-)连接数(330.00个)<6000个(优刻得公司)",
    Level："P2",
    Labels: { env: "prod", team: "payment" },
    Annotations: { runbook_url: "https://wiki.example.com/runbook/cpu-high" }
}
```

#### 恢复

``` json
{
    SessionID: "xxxxxxxxxxxxxxxxxxxxxxx",
    Region: " cn-north",
    Zone: " cn-north-03",
    ResourceType: "uhost",
    ResourceId: "uhost-xxxx",
    MetricName: "MemUsage",
    AlarmTime: 0,
    value: 12,
    ValueUnit: %,
    RecoveryTime : 1458733318，
    Duration: 123,
    StrategyId:383125466474888,
    content："【UCloud】告警恢复:北京二 2023-08-05 11:30:04 uhost(ID:uhost-xxxx-0.0.0.0-)连接数(330.00个)<6000个(优刻得公司)",
    Level："P2",
    Labels: { env: "prod", team: "payment" },
    Annotations: { runbook_url: "https://wiki.example.com/runbook/cpu-high" }
}
```

#### 字段解释

| 字段名       | 解释说明               |
| ------------ | ---------------------- |
| SessionID    | 该会话的唯一标识符     |
| Region       | 地域                   |
| Zone         | 可用区                 |
| ResourceType | 资源类型               |
| ResourceId   | 资源ID                 |
| MetricName   | 指标名称               |
| AlarmTime    | 告警触发时间           |
| value        | 当前告警值             |
| ValueUnit    | 单位                   |
| RecoveryTime | 告警恢复时间 ，若恢复时间不为0，则代表该条推送为恢复告警          |
| Duration     | 告警持续时长，单位：秒 |
| StrategyId   | 告警策略ID             |
| content      | 告警内容               |
| Level        | 告警等级               |
| Labels       | 告警策略中的自定义标签，用于告警分类与下游路由；键值均为字符串；**未配置时不出现该字段** |
| Annotations  | 告警策略中的自定义注解，用于存放长文本描述或 Runbook 链接；键值均为字符串；**未配置时不出现该字段** |

**Response**

我们这边需要收到这样的response， 表明用户成功接收推送信息，否则会再重试2次：

``` json
{
    SessionID: "xxxxxxxxxxxxxxxxxxxxxxx",
    RetCode: 0
}
```

