# Glossary

* 物品／Thing：一个物品（包裹）
* 物品编码／ThingCode：每个物品的唯一标识（简称code），可作为条形码扫描
* 取件码／PickupCode：每个物品可绑定零到多个取件码（简称pickup）

# Data Structure

```javascript
// Type: {thing} 
{
    "id":{guid},
    "name":{string},          // 物品名称
    "code":{string},          // 物品编码
    "pickups": [              // 取件码列表
        "user": {profile},    // 用户，可为空
        "pickup": {string},   // 该用户限定的取件码
        "created": {long},    // 创建时间
        "expire": {long},     // 有效期
        "used": {long}        // 被使用时间
    ]
}
```

# APIs

```php
[1] PUT "/thing/{code}/pickup" @returns Response<Thing>
```
* 功能：创建一个取件码
* 权限：要求系统token
* 参数1：user（可选），可指定某用户专用；不指定用户的取件码为默认取件码
* 参数2：format（可选、枚举），指定取件码格式，默认10位纯数字
* 参数3：expire（可选），有效期
* 参数4：invalidate=[none|all|self]，是否删除其他取件码
* 同一个用户（含null）对于特定物品的取件码唯一，多次请求此接口会覆盖老的取件码
 
```php
[2] GET "/thing/{code}" @returns Response<Thing>
``` 
* 功能：根据物品代码，获取该物品的详情（含取件码）
* 权限：系统token可获取全部取件码；用户token仅能获取到该用户自己的


```php
[3] GET "/pickup/{pickup}/things" @returns Response<Thing>
``` 
* 功能：按取件码查询物品（由于收件码会小概率重复，可能会有多个）
* 权限：系统token可获取全部取件码；用户token仅能获取到该用户自己的

