## Request Information  
### Parameters  
**TimeOut** -  
**Installments** -  
**TaxCardNumber** -  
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
`/api/transactions/252b950e-27f2-4300-ada1-4dedd7c17904`
<pre>{
  "TimeOut": 2,
  "Installments": 5,
  "TaxCardNumber": "sample string 7",
  "ServiceId": 8,
  "Amount": 9,
  "SourceCode": "sample string 10",
  "ResellerSourceCode": "sample string 11",
  "MerchantTrns": "sample string 12",
  "CustomerTrns": "sample string 13",
  "MerchantId": "b1038eee-735d-49c8-b196-8b165afd1c54",
  "ResellerId": "0ba60359-44e7-4f85-9215-1684e635cdee",
  "Password": "sample string 15",
  "ActionUser": "sample string 16"
}</pre>
## Response Information
### Sample Response
<pre>{
  "TransactionId": "bd5390a9-5870-4d8d-abea-7f5a94f9cecc",
  "StatusId": "sample string 1",
  "ResponseData": "sample string 2",
  "ErrorCode": 3,
  "ErrorText": "sample string 4",
  "TimeStamp": "2012-12-24T15:23:38.5157933+02:00"
}</pre>