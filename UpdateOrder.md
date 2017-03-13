This API call enables you to update certain information of a standing Payment Order.
<br />
# Request Information  

>PATCH /api/orders/**{OrderCode}**

**OrderCode** ( _int64_ ): A valid 12 digit Payment Order code.  


### Body Parameters   
(_At least one of the following parameters should be present in the request body_)
* **Amount** ( _int64_ ): The new amount of the Order in cents
* **IsCanceled** ( _bool_ ): Changes the canceled state of the Order
* **DisablePaidState** ( _bool_ ): Allows the Order to accept multiple payments (true) or not (false)
* **ExpirationDate** ( _date_ ): Alters the Expiration Date of the Order




### Sample Request
> PATCH `/api/orders/175936509216`

```json
{
    "Amount": 3900,
    "IsCanceled": 0,
    "ExpirationDate": "2017-12-01 03:00:00+2:00"
}
```

## Response Information
A valid request will result in an empty response with http status code 200. All required validation checks are carried out and reflected in the status code of the response (e.g. status code 404 for non existent OrderCode)