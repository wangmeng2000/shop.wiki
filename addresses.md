# addresses api
## 查询所有收货地址
```
GET /api/v1/addresses
```
参数：
```
无
```
响应：
```
{
    "code":0,
    "messages":"success",
    "data":[
    {
            "id":1,
            "customer_id":"",
            "type": "",
            " mobile_number":"18740356446",
            "detailed_address":"XXX",
            "is_default":"",
            "created_at": "",
            "updated_at": ""
    }
 ]
}
```

***
##查询单个收货地址
```
GET /api/v1/addresses/:id
```
参数：
```
id: address id
```
响应：
```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "customer_id": "",
        "type": "",
        "mobile_number": "18740356446",
        "created_at": "",
        "updated_at": ""
    }
}
```

***
## 创建地址
```
POST /api/v1/addressess
```
参数：
```
{
    "type": "address",
    "customer_id":"",
    "mobile_number": "18112345678",
    "detailed_address":"XXX",
}
```
响应：
```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "customer_id": "",
        "type": "",
        "mobile_number": "18740356446",
        "created_at": "",
        "updated_at": ""
    }
}
```

***
## 修改地址
```
PUT /api/v1/addresses/:id
```
参数：
```
{
    "type": "address",
    "mobile_number": "18740356446",
}
```
响应：
```
{
    "code": 0,
    "message": "success",
    "data": {
        "id": 1,
        "customer_id": "",
        "type": "",
        "mobile_number": "18740356446",
        "created_at": "",
        "updated_at": ""
    }
}
```

***
## 删除地址
```
DELETE /api/v1/addresses/:id
```
参数：
```
id: address id
```
响应：
```
{
    "code": 0,
    "message": "success"
}
```

***
