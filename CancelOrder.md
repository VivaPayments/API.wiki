Cancelling a standing Payment Order is is pretty straightforward. You will need your MerchantId, Password and a valid 12 digit Payment Order Code.  

Note that a customer with a valid Payment Order Code can still make a payment using the DIAS channels (e-banking, ATM, Bank branch) even if the order has been cancelled.

## Request Information  

### Parameters   

* **OrderCode** ( _int64_ ): A valid 12 digit Payment Order code.  

### Sample Request
> DELETE `/api/orders/175936509216`

## Response Information
### Sample Response
<pre>{
  "OrderCode": 175936509216,
  "ErrorCode": 0,
  "ErrorText": "Error Message",
  "TimeStamp": "2012-12-24T15:22:23.085251+02:00"
}</pre>