# 跨站接口协议草案（命题一）

> 所有接口均为 HTTPS（本地开发用 HTTP），请求头携带 `X-Site-Id` 与 `X-Signature`。

## 1. 电商站 → 广告平台：浏览行为上报

```
POST /api/events/browse
{
  "userId": "u_10001",
  "siteId": "ecommerce",
  "productId": "p_2001",
  "tags": ["数码", "耳机"],
  "timestamp": 1765700000000,
  "eventId": "e_xxx"
}
```

`eventId` 用于幂等去重。

## 2. 电商站 → 广告平台：广告创建提交审核

```
POST /api/ads
{
  "advertiserId": "a_3001",
  "materialUrl": "...",
  "targetTags": ["数码"],
  "budget": 1000.00
}
```

## 3. 媒体站 → 广告平台：按用户请求广告

```
GET /api/ads/serve?userId=u_10001&siteId=media-news&slot=sidebar
```

返回匹配用户兴趣的广告素材与 `impressionId`。

## 4. 媒体站 → 广告平台：曝光/点击回传

```
POST /api/events/track
{
  "impressionId": "i_xxx",
  "type": "CLICK",
  "userId": "u_10001",
  "siteId": "media-news",
  "timestamp": 1765700005000
}
```

## 5. 广告平台：结算查询

```
GET /api/settlements?siteId=media-news&date=2026-12-14
```

> 具体字段与鉴权方式在技术栈确定后细化。
