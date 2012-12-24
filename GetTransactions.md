## Request Information  
### Parameters  
**Date** -  
**OrderCode** -  
**MerchantId** -  
**ResellerId** -  
**Password** -  
**ActionUser** -  
### Sample Request
`/api/transactions/?ordercode=175936509216&merchantId=5a0ca17d-5dfa-46ae-ae39-6f8f8cb5eede&password=foo`
## Response Information
### Sample Response
<pre>{
  "Transactions": [
    {
      "TransactionId": "b1a3067c-321b-4ec6-bc9d-1778aef2a19d",
      "MerchantId": "21192b18-78cc-4643-b8ae-e796318dbb38",
      "StatusId": "sample string 3",
      "ParentId": "ce5de8be-bed6-494c-8988-f07841221ba8",
      "Fee": 4.0,
      "Amount": 5.0,
      "Commission": 6.0,
      "MerchantTrns": "sample string 7",
      "CreatedBy": "sample string 8",
      "ClearanceDate": "2012-12-24T15:21:44.3243753+02:00",
      "InsDate": "2012-12-24T15:21:44.3243753+02:00",
      "Payment": {
        "ChannelId": "cdbc3eb0-7f51-49dc-b447-a6e38b68a438",
        "RecurringSupport": true,
        "GracePeriod": 3,
        "Installments": 4,
        "Email": "sample string 5",
        "FullName": "sample string 6",
        "SourceCode": "sample string 7",
        "Order": {
          "OrderCode": 175936509216,
          "ChannelId": "93b1a083-2594-4383-a0e2-7d391b746237",
          "SourceCode": "sample string 3",
          "Tags": [
            "sample string 1",
            "sample string 2",
            "sample string 3"
          ]
        }
      },
      "CreditCard": {
        "CardHolderName": "sample string 1",
        "Number": "sample string 2",
        "Token": "sample string 3",
        "CardType": {
          "CardTypeId": 1,
          "Name": "sample string 2"
        }
      },
      "TransactionType": {
        "TransactionTypeId": 1,
        "Name": "sample string 2"
      }
    }
  ],
  "ErrorCode": 1,
  "ErrorText": "sample string 2",
  "TimeStamp": "2012-12-24T15:21:44.3263755+02:00"
}</pre>