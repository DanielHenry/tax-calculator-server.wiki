## POST {url}/api/taxes

#### Request Header
```
Content-Type: application/json
```

#### Request Parameter (in JSON)
| Parameter | Type          | Required           | Description     |
| --------- | ------------- | ------------------ | --------------- |
| name      | string (max 254 characters) | :heavy_check_mark: | Name of tax |
| taxCode  | integer (between 1 and 3 inclusive) | :heavy_check_mark: | Tax's code<br>1 = food<br>2 = tobacco<br>3 = entertainment |
| price     | integer (between 1 and 10000000 inclusive) | :heavy_check_mark: | Price |

#### Response Attribute (in JSON)
| Attribute     | Type          | Not Null | Description                  |
| ------------- | ------------- | -------- | ---------------------------- |
| msg  | string (max 254 characters) | :heavy_check_mark: | Result message<br>Example: Success create a tax! |

### Example

#### Request Header
```
Content-Type: application/json
```

#### Request Body
```json
{
    "name": "Big Mac",
    "taxCode": 1,
    "price": 1000
}
```

#### Response Body
```json
{
    "msg": "Success create a tax!"
}
```