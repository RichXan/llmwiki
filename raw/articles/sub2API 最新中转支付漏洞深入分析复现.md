---
title: "sub2API 最新中转支付漏洞深入分析复现"
source: "https://mp.weixin.qq.com/s/-vO25xA_04Se5vP6pkbg7Q"
author: "网络安全透视镜"
published: 2026-10-08
created: 2026-11-02
description: "围绕 sub2API v0.2.13 易支付接入的支付回调签名复用问题，文章按源码分析攻击条件、触发链路、影响与站点自查和修复建议。本文为原文剪藏，结论未经独立复现。"
tags:
  - clippings
  - cybersecurity
---

> 原文页面标注发布时间：2026-10-08。以下为网页正文剪藏；格式转换可能不保留原页面样式。

"

三处各自看起来都合理的实现叠在一起，就成了一条零成本的充值通道。

Sub2API 是一站式开源中转服务，让Claude、OpenAI、Gemini、Grok订阅统一接入，支持拼车共享。站长最关心的事情无非两件：**上游成本**和**用户充值是否安全**。

今天这个洞就出在充值链路上：任何一个注册用户，只要发一笔订单，就能在**完全不看一眼付款页面**的情况下，让这笔订单变成「已支付」，账户额度自动到账。

整个过程不需要商户密钥pkey，不需要伪造上游易支付站，不需要任何资金投入。

本文所有结论均基于**sub2api v0.2.13 源码逐行分析 + 本地实测复现**，代码可运行、输出可复现。

📌 本文看点

01

签名复用原理

02

四步复现数据包

03

站长自查与修复

01

OVERVIEW

### 漏洞概述

| 项目 | 内容 |
| --- | --- |
| 漏洞类型 | 支付回调签名伪造（Signature Reuse）→ 业务逻辑计费绕过 |
| 影响组件 | payment/provider/easypay.go |
| 前置条件 | ① 一个普通注册用户（能发起充值下单）② 站点启用了易支付通道 ③ 该实例paymentMode为popup（submit.php 跳转模式） |
| 是否需密钥 | **否**，pkey全程不参与攻击 |
| 后果 | 零成本给自己账户充值任意金额，可无限重复 |

攻击链总览

① 下单时提交恶意 return_url

https://站点/payment/result?...&status=success

&trade_status=TRADE_SUCCESS

↓

② CanonicalizeReturnURL 只校验 scheme/host/path，

query 原样放行

↓

③ buildPaymentReturnURL 追加参数后重编码

→ trade_status 恰好排在 return_url 值内部最末尾

↓

④ popup 模式：createRedirectPayment 把 sign 拼进支付 URL

→ 攻击者浏览器里直接看到自己订单的合法签名

↓

⑤ 伪造回调：return_url 只编码到 status=success 为止，

让 &trade_status=TRADE_SUCCESS 以裸 & 升为顶层参数

↓

⑥ 服务端验签重新排序拼接，字节串与下单时逐字节一致

↓

⑦ toPaid() 入账，额度到账

02

DEFECT A

### 缺陷 A：签名基础串拼接不转义

backend/internal/payment/provider/easypay.go第 580 行：

.

.

.

go

func easyPaySign(params map[string]string, pkey string) string {

keys := make([]string, 0, len(params))

for k, v := range params {

if k == "sign" || k == "sign_type" || v == "" {

continue

}

keys = append(keys, k)

}

sort.Strings(keys)

var buf strings.Builder

for i, k := range keys {

if i > 0 {

_ = buf.WriteByte('&')

}

_, _ = buf.WriteString(k + "=" + params[k])

// ↑ 值不做任何转义

}

_, _ = buf.WriteString(pkey)

hash := md5.Sum([]byte(buf.String()))

return hex.EncodeToString(hash[:])

}

这是标准的易支付（彩虹易支付）签名算法，本身不算错——**问题在于它对参数值里的**&**和**=**完全不转义**。

「任何一个参数的值内部，都可以「藏」另一个参数。」

参数在 map 里只有一份、在签名串里却出现了两份。这意味着一旦trade_status在签名串里越权出现，后面所有 key 的排序位置就全部向右平移了一格。

而验签端（easyPayVerifySign）用的是同一个函数、同一套排序规则——它怎么拼，攻击者只要能让解析出来的参数集合和拼出来的字节串同时对上，签名就通过了。这是整个攻击的**基石**。

03

DEFECT B

### 缺陷 B：return_url 的 query 未净化

backend/internal/service/payment_resume_service.go第 235 行：

.

.

.

go

func CanonicalizeReturnURL(raw string, srcHost string) (string, error) {

parsed, err := url.Parse(raw)

if parsed.Path != paymentResultReturnPath {

// ↑ 只看 path

return "", fmt.Errorf("INVALID_RETURN_URL")

}

if !allowedReturnURLHost(parsed.Host, srcHost) {

// ↑ 只看 host

return "", fmt.Errorf("INVALID_RETURN_URL")

}

return parsed.String(), nil

// ↑ query 原样返回，一个字没动

}

三个观察点：

1

**校验只有三要素**：scheme属于 http/https、path等于/payment/result、host等于本站。

2

**Fragment 被清空，但 RawQuery 完全 untouched**。这正是 Open Redirect 类问题里最常见的疏漏——大家记得防//evil.com，却忘了?a=1同样是被信任的输入。

3

**host 校验形同虚设**。srcHost来自c.Request.Host，攻击者是在站内下单的正常用户，构造一个本站 host 的 return_url 零难度。

关键：重编码让注入参数排到了最后

query := parsed.Query()

query.Set("order_id", ...)　　　// 同名键 → 覆盖

query.Set("out_trade_no", ...)

query.Set("resume_token", ...)

query.Set("status", "success")

parsed.RawQuery = query.Encode()　 // 按字母序重排

实测输出，字母序最靠后的键会落在 return_url 值的末尾：

order_id → out_trade_no → resume_token → status → trade_status

https://site.example.com/payment/result

?order_id=99

&out_trade_no=ORDER123

&resume_token=RESUME_TOKEN_ABC

&status=success

&trade_status=TRADE_SUCCESS　← 排在最末

这个「恰好排最后」不是巧合，而是攻击链成立的关键：攻击者只要在return_url末尾切一刀，就能把&trade_status=...整段从值内部提到顶层，同时让剩余部分的字节完全不变。

04

DEFECT C

### 缺陷 C：popup 模式把签名交给攻击者

CreatePayment 的分支（第 125 行）

mode := e.config["paymentMode"]

if mode == paymentModePopup {

return e.createRedirectPayment(req)

// 服务端不发起任何 API 调用

}

return e.createAPIPayment(ctx, req)

// mapi.php，签名不出服务端

popup 模式

URL 是服务端纯本地拼出来的，sign明文躺在pay_url里，攻击者在自己浏览器就能看到。

mapi/qrcode 模式

签名是发给上游的，不会返回给用户——这就是为什么这个洞只在 popup 模式成立。而 popup 模式恰恰是易支付最常见的接入方式。

05

VERIFY

### 验签端为什么会放行

.

.

.

go

values, err := url.ParseQuery(rawBody)

params := make(map[string]string)

for k := range values {

params[k] = values.Get(k)

}

if !easyPayVerifySign(params, pkey, sign) {

return nil, fmt.Errorf("invalid signature")

}

if params["trade_status"] == tradeStatusSuccess {

status = payment.ProviderStatusSuccess

// ↑ 直接读顶层参数

url.ParseQuery会把return_url里的%26解码回裸&，但此时参数集合已经定型——trade_status 已经是独立的一个顶层 key，而代码完全不知道它原本藏在return_url里面。

签名是怎么对上的

下单时服务端算的签名串（实测）：

money=650.00&name=balance recharge&notify_url=https://site

.example.com/api/v1/payment/webhook/easypay

&out_trade_no=ORDER123&pid=1000

&return_url=https://site.example.com/payment/result?order_id=99

&out_trade_no=ORDER123&resume_token=RESUME_TOKEN_ABC

&status=success&trade_status=TRADE_SUCCESS

&type=alipay<SUPER_SECRET_MERCHANT_KEY>

伪造回调验签时拼出的串：

money=650.00&name=balance recharge&notify_url=https://site

.example.com/api/v1/payment/webhook/easypay

&out_trade_no=ORDER123&pid=1000

&return_url=https://site.example.com/payment/result?order_id=99

&out_trade_no=ORDER123&resume_token=RESUME_TOKEN_ABC

&status=success

&trade_status=TRADE_SUCCESS　← 升为顶层

&type=alipay<SUPER_SECRET_MERCHANT_KEY>

「逐字节完全一致。攻击者抄来的那个 sign，正好等于服务端重算的值。」

06

IMPACT

### 入账：为什么金额校验拦不住

流程进入confirmPayment（payment_fulfillment.go:78）。这里有 provider 匹配校验、pid 快照校验、金额校验——看起来很严，但**恰好全部对本攻击无害**。

| 校验 | 为何拦不住 |
| --- | --- |
| provider 匹配 | 回调打到 /webhook/easypay 本就是 easypay，天然匹配 |
| pid 快照一致 | 攻击者填的就是自己订单的 pid，而 pid 就在他自己的支付 URL 里 |
| 金额一致 | 攻击者填自己订单的应付金额——money=650.00恰好等于订单应付 650 |

金额校验的设计意图是防止少付多充，但本攻击一分钱不少——只是这笔钱从头到尾就没付。随后toPaid把订单置为PAID并发放额度。

💡 注意：攻击者不能凭空捏造超大金额，但可以无限次重复「下单 650 → 伪造回调 → 到账 650」，成本为 0，收益无上限。

07

PoC

### 漏洞复现数据包

关注微信公众号回复：sub2api获取poc，与python脚本

08

IMPACT

### 影响面分析

0 元

攻击成本

无限

可重复次数

| 维度 | 评估 |
| --- | --- |
| 资金损失 | 直接等额：下单多少到账多少，可无限循环 |
| 可批量 | 是。每笔订单独立，可脚本并发刷 |
| 影响他人账户 | **否**。confirmPayment 按 out_trade_no 查自己的订单，无法横向刷他人账号 |
| 上游是否扣款 | 否，攻击者根本不走上游支付 |

隐蔽性评估（防守方视角）

这是本洞最麻烦的地方。攻击成功后的数据库状态与一笔真实成功订单几乎无差别，唯一可查的破绽是payment_trade_no为空。

站长自查

拉出近 30 天所有PAID订单，检查payment_trade_no是否为空、是否与上游易支付站后台流水一一对应。对不上的即为本洞利用。

09

FIX

### 修复建议

更新到官方最新版

![文章配图](https://mmbiz.qpic.cn/sz_mmbiz_png/m3tfzlbEQPqPhJ7FULdwQzAcfQLInEPSTQGS4NibnyI3thicEhO06DBnRWRswVOoGu6jECM1pQ8qR0QqtvTne9m86gSialUVayhDVVHibCia1l74/640?wx_fmt=png&from=appmsg)

∞

SUMMARY

### 小结

这个洞的成因是**三处单独看都合理的实现叠加**，缺一不可。安全设计里最忌讳的正是这种每个组件都通过了它的局部检查，组合起来却失效的情况。

给开发者的三条通用启示

1

**URL 白名单要覆盖 query**，而不只是 scheme/host/path。凡是原样透传的字段，都是注入面。

2

**签名覆盖的字段集合，必须与业务判定使用的字段集合严格一致**。只要两者存在同一段字节、两种解释的缝隙，就可被搬运。

3

**不要把签名当作凭据发给不可信客户端**。popup 模式本质上是把能伪造支付成功的材料主动送到用户手上。

没有一个组件负责端到端地确认：这些参数确实来自可信上游

涉及文件与行号索引：easypay.go:580-599签名拼接不转义、371-405直读顶层 trade_status、138-162签名进 URL、payment_resume_service.go:235-258query 未净化、payment_fulfillment.go:78-117校验链、150-182入账发放。

END

如果你觉得今天这篇有收获，欢迎**点赞、在看、转发**三连，我们下篇见。
