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
| sender_email | string | The sender's email address | ✔ |
| receiver_email | string | The receiver's email address | ✔ |
| amount | integer | The amount to be send in ***cents*** | ✔ |
| name | string | The use for the transaction | ✖ |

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
  -d '{"sender_email":"sender@students.trade","receiver_email":"receiver@students.trade", "amount": 5000, "name": "Payed for item foo"}' \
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
  "name": "Payed for item foo",
  "created_on": "Wed Jun 14 2020 20:00:00 GMT+0200 (Central European Summer Time)"
}
```

##### Other possible responses
 
* `401` Unauthorized
* `412` Precondition Failed
* `503` Service Unavailable

---

## Get Transaction

Get information about a past transaction.

### Request Method

`GET`

### Request Endpoint

```
https://students.trade/api/v1/transactions/:transaction_id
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
  https://students.trade/api/v1/transactions/111111111111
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
  "name": "Payed for item foo",
  "created_on": "Wed Jun 14 2020 20:00:00 GMT+0200 (Central European Summer Time)"
}
```

##### Other possible responses
 
* `401` Unauthorized
* `403` Forbidden
* `404` Not Found
* `412` Precondition Failed
* `503` Service Unavailable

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

###### Status Code `201`
###### Content-Type `application/json`

```json
[
  {
    "id": 111111111111,
    "sender": "sender@students.trade",
    "receiver": "receiver@students.trade",
    "amount": 5000,
    "name": "Payed for item foo",
    "created_on": "Wed Jun 14 2020 20:00:00 GMT+0200 (Central European Summer Time)"
  },
  ...
]
```

##### Other possible responses
 
* `401` Unauthorized
* `503` Service Unavailable


[Login]: ./Authentication#Login