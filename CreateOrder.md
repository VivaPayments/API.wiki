Every payment in the Viva platform, requires the existence of a valid **Payment Order**. A Payment Order is represented by a unique 12 digit number.  On the production environment, calls are only accepted from a predefined single IP addresses (or a list of IP addresses also referred to as _Sources_). Sources can be defined from the merchant profile section of the website.  

Parameters:

* **MerchantId** ( _guid_ ): Your unique merchant ID accessible from your profile.  
_Note: For the demo environment, use the MerchantId 0B586B1C-84AE-4259-8C93-DCDCB0266B86_  

* **Password** ( _string_ ): Your transaction password, defined in your profile. This is different from the password you use to access your account from the Hellas Pay website.  
_Note: For the demo environment, use the Password %^&YHNmju_  

* **Amount** ( _int64_ ): The amount requested in cents (amount in euros x 100).   
_Note: If you want to create a payment for 100,37 €, you need to pass the value 10037_  

Several **[Optional Parameters](https://github.com/Hellas-Pay/API-Examples/wiki/Payment-Order-optional-parameters)** are also supported.  

Method Output:  

* **OrderCode** ( _long_ ): The _OrderCode_ is your unique Payment Order ID. This is now all that is required by Viva in order for the payment to be completed.  

* **ErrorCode** ( _int_ ): If the call is not successful, an error code is generated. For successful calls the value `0` is returned.  

* **ErrorText** ( _string_ ): If the _ErrorCode_ is not 0, a descriptive error message is returned.  

* **TimeStamp** ( _datetime_ ): The server date and time that the Payment Order creation was completed.  


## Request Information  
### Parameters  
**Tags** -  
**Email** -  
**Phone** -  
**FullName** -  
**PaymentTimeOut** -  
**RequestLang** -  
**MaxGracePeriod** -  
**MaxInstallments** -  
**AllowRecurring** -  
**AllowTaxCard** -  
**IsPreAuth** -  
**ServiceId** -  
**Amount** -  
**SourceCode** -  
**ResellerSourceCode** -  
**MerchantTrns** -  
**CustomerTrns** -  
**MerchantId** -  
**ResellerId** -  
**Password** -  
**ActionUser** -  
### Sample Request
<pre>{
  "Tags": [
    "sample string 1",
    "sample string 2",
    "sample string 3"
  ],
  "Email": "sample string 1",
  "Phone": "sample string 2",
  "FullName": "sample string 4",
  "PaymentTimeOut": 5,
  "RequestLang": "sample string 6",
  "MaxGracePeriod": 7,
  "MaxInstallments": 8,
  "AllowRecurring": true,
  "AllowTaxCard": true,
  "IsPreAuth": true,
  "ServiceId": 12,
  "Amount": 13,
  "SourceCode": "sample string 14",
  "ResellerSourceCode": "sample string 15",
  "MerchantTrns": "sample string 16",
  "CustomerTrns": "sample string 17",
  "MerchantId": "5a0ca17d-5dfa-46ae-ae39-6f8f8cb5eede",
  "ResellerId": "29f799de-3f33-447e-b680-b9469b27c473",
  "Password": "sample string 19",
  "ActionUser": "sample string 20"
}</pre>
## Response Information
### Sample Response
<pre>{
  "OrderCode": 175936509216,
  "ErrorCode": 1,
  "ErrorText": "sample string 2",
  "TimeStamp": "2012-12-24T15:23:21.6871106+02:00"
}</pre>