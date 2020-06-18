## Withdraw Amount

Withdraw a specific amount of money from your account.

### Request Method

`POST`

### Request Endpoint

```
https://students.trade/api/v1/withdrawals
```

### Request body

In the request body, provide the following JSON keys with values.

| Key | Type | Description | Required |
|:-|:-|:-|:-|
| amount | integer | The amount to be send in ***cents*** | ✔ |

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
  -d '{"amount": 5000}' \
  https://students.trade/api/v1/withdrawals
```

##### Response

###### Status Code `201`
###### Content-Type `application/json`

```json
{
  "id": 111111111111,
  "amount": 5000,
  "created_on": "Wed Jun 14 2020 20:00:00 GMT+0200 (Central European Summer Time)"
}
```

##### Other possible responses
 
* `401` Unauthorized
* `412` Precondition Failed
* `503` Service Unavailable

---
## Get All Withdrawals

Get Withdrawal history of your account.

### Request Method

`GET`

### Request Endpoint

```
https://students.trade/api/v1/withdrawals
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
  https://students.trade/api/v1/withdrawals
```

##### Response

###### Status Code `201`
###### Content-Type `application/json`

```json
[
  {
    "id": 111111111111,
    "amount": 5000,
    "created_on": "Wed Jun 14 2020 20:00:00 GMT+0200 (Central European Summer Time)"
  },
  ...
]
```

##### Other possible responses
 
* `401` Unauthorized
* `503` Service Unavailable

[Login]: ./Authentication#Login