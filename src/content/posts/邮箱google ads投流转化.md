---
title: 邮箱 Google Ads 投流转化
description: 通过 gclid 替换邮箱，识别客户是自然流还是 Google Ads 来的，以及来自哪个广告系列。
publishedAt: 2026-11-17
updatedAt: 2026-12-10
category: 技术
tags:
  - Google Ads
  - 投流
draft: false
---

Customer 通过 Google Ads 进入的时候，Url 会带有 `gclid` 标签。

此时可以通过获取 `gclid` 的 param 参数来制作 JS 脚本，通过 Cookies / localStorage 持久化识别返客，有效期靠 `expires` 或者 `MaxAge` 来维持。

if 识别到 param 参数，就让脚本把 info@ 邮箱替换为如 quotes@ 邮箱。

这样可以识别客户是从 自然流 / 投流来的。

同时也可以通过配置 Google Ads，在：

**管理（Admin） → 账户设置（Account settings） → 跟踪（Tracking） → 最终到达网址后缀（Final URL suffix）**

添加：

```text
campaign_id={campaignid}&ad_id={creative}
```

来获取广告系列以及广告 ID，来进一步识别 customer 是从哪个广告系列来的（针对多广告投流单网址时）。

> 备注：但是客户如果 Deny all cookies 就没办法了。
