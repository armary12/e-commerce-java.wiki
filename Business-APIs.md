## Summary business APIs

<center>

| Method | Url | Description | Sample Request/Response Body | Status |
|-----|---|---|:---:|:---:|
| GET | /api/v1/product?search={query}  | Get all products | [click](#Get-all-products) | DONE|
| GET | /api/v1/product/{productId}  | Get product by id | [click](#Get-product-by-id) | DONE |
| POST | /api/v1/basket  | Create basket | [click](#Create-basket) | DONE |
| GET | /api/v1/basket/{userId}  | Get basket by user id | [click](#Get-basket-by-user-id) | DONE |
| GET | /api/v1/user/{userId}  | Get user by user id | [click](#Get-user-by-user-id) | DONE |
| POST | /api/v1/order/confirm  | Create order | [click](#Create-order) | DONE |
| GET | /api/v1/order/transaction   | Get order summary| - | IN PROGRESS |
| GET | /api/v1/promotion/{promotionCode} | Get promotion detail| - | IN PROGRESS |
| PUT | /api/v1/basket/{userId} | Update basket | - | IN PROGRESS |

</center>

***

### Get all products
_GET /api/v1/product?search={query}_
<details>
  <summary>Response body</summary>

```json
{
    "message": "success",
    "data": [
        {
            "id": 1,
            "name": "Adidas Yeezy Boost 350 V2 Beluga 2.0(AH2203)",
            "description": "สวมใส่สะบาย",
            "price": 39900,
            "discountPercent": 28,
            "netPrice": 28728,
            "promotionEndDate": "2022-10-10",
            "isDeliveryDiscount": 0,
            "productModelName": "Beluga",
            "primaryImage": "test1",
            "secondaryImages": [
                "test"
            ],
            "brandName": "ADIDAS",
            "shopName": "Sneaker shop",
            "status": "ACTIVE",
            "sizes": [
                "36",
                "37",
                "38"
            ],
            "score": 0,
            "reviewerCount": 0,
            "shopProvince": "ระยอง"
        },
        {
            "id": 2,
            "name": "Adidas NMD R1 Pimeknit Core Black",
            "description": "นุ่มลื่น เป็นมิตร",
            "price": 15000,
            "discountPercent": 34,
            "netPrice": 9900,
            "promotionEndDate": "2022-10-10",
            "isDeliveryDiscount": 0,
            "productModelName": "Pimeknit Core",
            "primaryImage": "test1",
            "secondaryImages": [
                "test"
            ],
            "brandName": "ADIDAS",
            "shopName": "Sneaker shop",
            "status": "ACTIVE",
            "sizes": [
                "36",
                "37",
                "40"
            ],
            "score": 0,
            "reviewerCount": 0,
            "shopProvince": "ระยอง"
        },
        {
            "id": 3,
            "name": "Adidas NMD R1 PK Japan Triple Black",
            "description": "สวมใส่สะบาย",
            "price": 15000,
            "discountPercent": 14,
            "netPrice": 12900,
            "promotionEndDate": "2022-10-10",
            "isDeliveryDiscount": 0,
            "productModelName": "PK Japan Triple",
            "primaryImage": "test1",
            "secondaryImages": [
                "test"
            ],
            "brandName": "ADIDAS",
            "shopName": "Sneaker shop",
            "status": "ACTIVE",
            "sizes": [
                "38",
                "39",
                "40"
            ],
            "score": 0,
            "reviewerCount": 0,
            "shopProvince": "ระยอง"
        },
        {
            "id": 4,
            "name": "POCA SHOE NMD Sneakers Fashion รองเท้า ลำลอง ผ้าใบ",
            "description": "สวมใส่สะบาย",
            "price": 1900,
            "discountPercent": 79,
            "netPrice": 399,
            "promotionEndDate": "2022-10-10",
            "isDeliveryDiscount": 1,
            "productModelName": "Sneakers Fashion",
            "primaryImage": "test1",
            "secondaryImages": [
                "test"
            ],
            "brandName": "POCA",
            "shopName": "สุภาพุรุษ จาก Poca Shoes",
            "status": "ACTIVE",
            "sizes": [
                "36",
                "37",
                "38"
            ],
            "score": 4,
            "reviewerCount": 2,
            "shopProvince": "สมุทรปราการ"
        },
        {
            "id": 5,
            "name": "Adidas NMD R1 Color Core Black/Icey Blue",
            "description": "สวมใส่สะบาย",
            "price": 12000,
            "discountPercent": 33,
            "netPrice": 8040,
            "promotionEndDate": "2022-10-10",
            "isDeliveryDiscount": 0,
            "productModelName": "Color Core Black/Icey",
            "primaryImage": "test1",
            "secondaryImages": [
                "test"
            ],
            "brandName": "ADIDAS",
            "shopName": "Sneaker shop",
            "status": "ACTIVE",
            "sizes": [
                "36",
                "37",
                "38"
            ],
            "score": 0,
            "reviewerCount": 0,
            "shopProvince": "ระยอง"
        }
    ]
}
```
</details>

***
### Get product by id
_GET /api/v1/product/{productId}_
<details>
  <summary>Response body</summary>

```json
{
    "message": "success",
    "data": {
        "id": 1,
        "name": "Adidas Yeezy Boost 350 V2 Beluga 2.0(AH2203)",
        "description": "สวมใส่สะบาย",
        "price": 39900,
        "discountPercent": 28,
        "netPrice": 28728,
        "promotionEndDate": "2022-10-10",
        "isDeliveryDiscount": 0,
        "productModelName": "Beluga",
        "primaryImage": "test1",
        "secondaryImages": [
            "test"
        ],
        "brandName": "ADIDAS",
        "shopName": "Sneaker shop",
        "status": "ACTIVE",
        "sizes": [
            "36",
            "37",
            "38"
        ],
        "score": 0,
        "reviewerCount": 0,
        "shopProvince": "ระยอง"
    }
}
```
</details>

***

### Create basket
_POST /api/v1/basket_
<details>
  <summary>Request body</summary>

```json
{
    "userId": 1,
    "basketItems": [
        {
            "productId": 2,
            "productName": "testName",
            "productImg": "testImage",
            "productSize": "36",
            "shopName": "testShop",
            "productPrice": 30,
            "discountPercent": 10,
            "netPrice": 27,
            "productQuantity": 1
        }
    ]
}
```
</details>

<details>
  <summary>Response body</summary>

```json
{
    "message": "success",
    "data": {
        "id": 3,
        "basketItems": [
            {
                "productId": 2,
                "productName": "testName",
                "productImg": "testImage",
                "productSize": "36",
                "shopName": "testShop",
                "productPrice": 30,
                "netPrice": 27,
                "discountPercent": 10,
                "productQuantity": 1
            }
        ],
        "userId": 1,
        "totalPrice": 27,
        "totalQuantity": 1,
        "createdDate": "2022-02-27T15:50:44.405+00:00",
        "updatedDate": null
    }
}
```
</details>

***

### Get basket by user id
_GET /api/v1/basket/{userId}_

<details>
  <summary>Response body</summary>

```json
{
    "message": "success",
    "data": {
        "id": 3,
        "userId": 1,
        "basketItems": [
            {
                "productId": 2,
                "productName": "testName",
                "productImg": "testImage",
                "productSize": "36",
                "shopName": null,
                "productPrice": 30,
                "netPrice": 27,
                "discountPercent": 10,
                "productQuantity": 1
            }
        ],
        "totalPrice": 27,
        "totalQuantity": 1
    }
}
```
</details>

***

### Get user by user id	
_GET /api/v1/user/{userId}_

<details>
  <summary>Response body</summary>

```json
{
    "message": "success",
    "data": {
        "id": 1,
        "firstName": "Chonlatid",
        "lastName": "Jitbute",
        "gender": "MALE",
        "address": "16 Charoemprakiet Rama 9 45 yak 2 Nongbon Pravet Bangkok",
        "postalCode": "10250",
        "vatAddress": "16 Charoemprakiet Rama 9 45 yak 2 Nongbon Pravet Bangkok",
        "vatPostalCode": "10250",
        "phone": "0987654321",
        "email": "chonlaird.jit@gmail.com",
        "newsSubscription": 1,
        "status": "ACTIVE"
    }
}
```
</details>

***

### Create order
_POST /api/v1/order/confirm_

<details>
  <summary>Request body</summary>

```json
{
    "netPrice": 1000,
    "deliveryPrice": 10,
    "totalItemPrice": 1000,
    "totalItemQuantity": 1,
    "userId": 1,
    "paymentDetail": {
        "cardType": "CREDIT",
        "cardNumber": "229123123",
        "cardHolderName": "Chonlatid Jitbute",
        "expiredDate": "2023-01-01",
        "ccv": "222"
    },
    "deliveryAddress": "",
    "deliveryLat": "13.0000",
    "deliveryLng": "100.3333",
    "shopLat": "13.0000",
    "shopLng": "100.3333",
    "promotionDetail": {
        "discountType": "PRODUCT",
        "discountAmount": 10,
        "promotionId": 1
    },
    "shippingDetail": {
        "shippingService": "DHL",
        "shippingCost": "10"
    },
    "orderItems": [
        {
            "price": 1000,
            "quantity": 1,
            "totalPrice": 1000,
            "productId": 1
        }
    ]
}
```
</details>


<details>
  <summary>Response body</summary>

```json
{
    "message": "success",
    "data": {
        "id": 4,
        "netPrice": 1000,
        "deliveryPrice": 10,
        "totalItemPrice": 1000,
        "totalItemQuantity": 1,
        "userId": 1,
        "deliveryAddress": "",
        "orderStatus": "SUCCESS",
        "paymentDetail": {
            "id": 5,
            "cardHolderName": "Chonlatid Jitbute",
            "expiredDate": "2023-01-01",
            "ccv": "222",
            "cardType": "CREDIT",
            "cardNumber": "229123123"
        },
        "shippingDetail": {
            "id": 7,
            "shippingCost": "10",
            "shippingService": "DHL"
        },
        "promotionDetail": {
            "id": 6,
            "discountAmount": 10,
            "discountType": "PRODUCT",
            "promotionId": 1
        },
        "createdDate": "2022-02-27T15:54:52.923+00:00",
        "orderTransactionItems": [
            {
                "id": 1,
                "price": 1000,
                "quantity": 1,
                "totalPrice": 1000,
                "productId": 1,
                "createdDate": "2022-02-27T15:54:52.923+00:00",
                "orderTransaction": null
            }
        ]
    }
}