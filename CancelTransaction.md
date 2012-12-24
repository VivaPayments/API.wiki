## Request Information  
### Parameters  
**TimeOut** -  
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
`/api/transactions/101f4704-8464-42cc-ba9a-5399d142b9b8?merchantId=5a0ca17d-5dfa-46ae-ae39-6f8f8cb5eede&password=foo&amount=100`
## Response Information
### Sample Response
<pre>{
  "TransactionId": "101f4704-8464-42cc-ba9a-5399d142b9b8",
  "StatusId": "sample string 1",
  "ResponseData": "sample string 2",
  "ErrorCode": 3,
  "ErrorText": "sample string 4",
  "TimeStamp": "2012-12-24T16:29:00.2339259+02:00"
}</pre>