## Create Transaction

Make a transaction with your account.

### Request Method

`POST`

### Request Endpoint

```
https://students.trade/api/v1/transactions
```

### Request body

In the request body, provide the following JSON keys with values.

| Key | Type | Description | Required |
|:-|:-|:-|:-|
| receiver_email | string | The receiver's email address | ✔ |
| amount | integer | The amount to be sent in ***cents*** | ✔ |
| title | string | The use for the transaction | ✖ |

### Headers

| Name | Value |
|:-----|:------|
| Authorization | Bearer [<access_token>][Login] |

### Example

##### Request

```bash
curl -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbG..."
  -X POST \
  -d '{"sender_email":"sender@students.trade","receiver_email":"receiver@students.trade", "amount": 5000, "title": "Payed for item foo"}' \
  https://students.trade/api/v1/transactions
```

##### Response

###### Status Code `201`
###### Content-Type `application/json`

```json
{
  "id": 111111111111,
  "sender": "sender@students.trade",
  "receiver": "receiver@students.trade",
  "amount": 5000,
  "title": "Payed for item foo",
  "createdOn": "2020-07-01T21:10:14.000Z"
}
```

##### Other possible responses
 
* `400` Bad Request
* `401` Unauthorized
* `404` Not Found
* `412` Precondition Failed
* `428` Precondition Required
* `500` Internal Server Error

---

## Get All Transactions

Get all past transactions about your account.

### Request Method

`GET`

### Request Endpoint

```
https://students.trade/api/v1/transactions
```

### Headers

| Name | Value |
|:-----|:------|
| Authorization | Bearer [<access_token>][Login] |

### Example

##### Request

```bash
curl -H "Content-Type: application/json" \
  -H "Authorization: Bearer eyJhbG..."
  -X GET \
  https://students.trade/api/v1/transactions
```

##### Response

###### Status Code `200`
###### Content-Type `application/json`

```json
[
  {
    "id": 111111111111,
    "sender": "sender@students.trade",
    "receiver": "receiver@students.trade",
    "amount": 5000,
    "name": "Payed for item foo",
    "createdOn": "2020-07-01T21:10:14.000Z"
  },
  ...
]
```

##### Other possible responses
 
* `401` Unauthorized
* `404` Not Found
* `412` Precondition Failed
* `428` Precondition Required
* `500` Internal Server Error

[Login]: ./Authentication#Login