Cancelling a standing Payment Order is is pretty straightforward. You will need your MerchantId, Password and a valid 12 digit Payment Order Code.  

Note that a customer with a valid Payment Order Code can still make a payment using the DIAS channels (e-banking, ATM, Bank branch) even if the order has been cancelled.

## Request Information  
### Parameters  

* **MerchantId** ( _guid_ ): Your unique merchant ID accessible from your profile.  
_Note: For the demo environment, use the MerchantId 0B586B1C-84AE-4259-8C93-DCDCB0266B86_  

* **Password** ( _string_ ): Your transaction password, defined in your profile. This is different from the password you use to access your account from the Viva website.  
_Note: For the demo environment, use the Password %^&YHNmju_  

* **OrderCode** ( _long_ ): A valid 12 digit Payment Order code.  

### Sample Request
`/api/orders/175936509216?merchantId=5a0ca17d-5dfa-46ae-ae39-6f8f8cb5eede&password=foo`

## Response Information
### Sample Response
<pre>{
  "OrderCode": 175936509216,
  "ErrorCode": 0,
  "ErrorText": "Error Message",
  "TimeStamp": "2012-12-24T15:22:23.085251+02:00"
}</pre>