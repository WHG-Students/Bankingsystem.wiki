## Login

Obtain an `access_token` from the API, by logging in with a password and email address.

### Request Method

`POST`

### Request Endpoint

```
https://<SERVER_HOST>/api/v1/login
```
### Request body

In the request body, provide the following JSON keys with values.

| Key | Type | Description |
|:-|:-|:-|
| email | string | The user's registered email |
| password | string | The user's registered password |

Do not supply a request body with this method.

### Example

##### Request

```bash
curl -H "Content-Type: application/json" \
  -X POST \
  -d '{"email":"foo@example.org","password":"my_secure_password"}' \
  https://<SERVER_HOST>/api/v1/login
```

##### Response

###### Status Code `200`
###### Content-Type `application/json`

```json
{
  "access_key": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiIxMjM0NTY3ODkwIiwiZW1haWwiOiJmb29AZXhhbXBsZS5vcmciLCJpYXQiOjE1MTYyMzkwMjJ9.mz9eibpa7Exbo4e5GY4FnAOv6DeGAugrOb2GzkQ3vRawX7wE3uSUBkfc2ZrnSmZOaS66NV61CtIwis2yG3cP_fZnG-LdRF2Gn2lli1So7V80JLA3_KjqIDUHi3_CWNlCza-RZCE412wmG-umh_ndeIPafjHwfg5Cs1h-VsbXyIyxrrzF7TC0mIRnbknDEWsEWK4njRNXg-ORmJEUDH8FH3C-FLzoxI7CESxZgyNlvzRp9OnjO1p6SScoSiFyLIrLwxVdg0znwADDEA_h78Oi7K_cNw8EYpfsjBVt3s-ce9mfQfRr2eeoxMkM3xsOI7AfXjvJMGxM5Q0DByOXmX_F-A"
}
```

##### Other possible responses

* `401` Unauthorized
* `429` Too Many Requests
* `503` Service Unavailable
