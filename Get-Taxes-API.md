## GET {url}/taxes

#### Request Header
```
Content-Type: application/json
```

#### Response Attribute (in JSON)
| Attribute     | Type          | Not Null | Description                  |
| ------------- | ------------- | -------- | ---------------------------- |
| priceSubtotal | integer 32 bits | :heavy_check_mark: | Total of price in taxes array. |
| taxSubtotal   | double   | :heavy_check_mark: | Total of tax in taxes array |
| grandTotal    | double   | :heavy_check_mark: | Result of (priceSubtotal + taxSubtotal) in double |
| taxes | array of tax objects | :heavy_check_mark: | content of tax object are below. Can be empty array. |
##### tax object
| Attribute     | Type               | Not Null | Description                  |
| ------------- | ------------------ | -------- | ---------------------------- |
| name | string (max 254 characters) | :heavy_check_mark: | Name of tax |
| taxCode | integer (between 1 and 3 inclusive) | :heavy_check_mark: | Tax's code<br>1 = food<br>2 = tobacco<br>3 = entertainment |
| type | string (max 254 characters) | :heavy_check_mark: | Available values:<br>- Food & Beverage<br>- Tobacco<br>- Entertainment |
| refundable | boolean (true or false) | :heavy_check_mark: | whether the tax is refundable or not.<br>**true** = refundable<br>**false** = not refundable |
| price | integer (between 1 and 10000000 inclusive) | :heavy_check_mark: | Price |
| tax | double      | :heavy_check_mark: | Tax amount |
| amount | double    | :heavy_check_mark: | Result of (price + tax) in double |

### Example 1 (Sample Case)

#### Request Header
```
Content-Type: application/json
```

#### Response Body
```json
{
    "priceSubtotal": 2150,
    "taxSubtotal": 130.50,
    "grandTotal": 2280.50,
    "taxes": [
        {
            "name": "Lucky Stretch",
            "taxCode": 2,
            "type": "Tobacco",
            "refundable": false,
            "price": 1000,
            "tax": 30.00,
            "amount": 1030.00
        },
        {
            "name": "Big Mac",
            "taxCode": 1,
            "type": "Food & Beverage",
            "refundable": true,
            "price": 1000,
            "tax": 100.00,
            "amount": 1100.00
        },
        {
            "name": "Movie",
            "taxCode": 3,
            "type": "Entertainment",
            "refundable": false,
            "price": 150,
            "tax": 0.50,
            "amount": 150.50
        }
    ]
}
```

### Example 2 (Empty Taxes)

#### Request Header
```
Content-Type: application/json
```

#### Response Body
```json
{
    "priceSubtotal": 0,
    "taxSubtotal": 0.00,
    "grandTotal": 0.00,
    "taxes": []
}
```