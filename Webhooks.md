## Intro

Viva Payments now supports Webhooks, a simple and powerful solution that allows you to receive notifications each time a specific event takes place. The following two events are currently available (more to be added soon):

-Create Transaction

-Cancel/Refund Transaction

You can now be programmatically notified each time a transaction is created or refunded, which is even more useful for offline payment methods (cash, DIAS payments etc).
To receive Webhook notifications, all you need to do is create a publicly available url resource that can receive (via POST) objects of type **Message**<**TransactionEventData**>. 

**Message** has the following documented properties

* **EventData** ( _TransactionEventData_ ): the actual notification, described below
* **EventTypeId** ( _int_ ): the type of the event that triggered the notification. Possible values 1796(Transaction Created), 1797(Transaction cancelled)
* **Created** ( _datetime_ ): the date and time the notification was initially created


**TransactionEventData** has the following documented properties 

* **Amount** ( _decimal_ ): the signed amount of the transaction. Represents the total funds paid by the customer and includes _TotalFee_
* **CardNumber** ( _string_ ): the card number used (applicable for card related transaction types)
* **CardTypeId** ( _byte_ ): Possible values 0(Visa), 1(Mastercard), 2(Diners), 3(Amex), 4(Invalid), 5(Uknown), 6(Maestro), 7(Discover), 8(JCB)
* **CompanyName** ( _string_ ): the company name of the Merchant
* **CurrencyCode** ( _string_ ): the currency of the transaction in ISO 4217 numeric format (“978” for Euro)
* **CurrentInstallment** ( _byte_ ): the current installment ordinal (use in relation with TotalInstallments parameter)
* **CustomerTrns** ( _string_ ): the CustomerTrns property as set during the creation of the Order
* **Email** ( _string_ ): customer email
* **FullName** ( _string_ ): customer Fullname
* **InsDate** ( _datetime_ ): the date and time the transaction took place
* **MerchantId** ( _uuid_ ): the MerchantId of the Merchant
* **MerchantTrns** ( _string_ ): the MerchantTrns property as set during the creation of the Order
* **OrderCode** ( _long_ ): the OrderCode of the transaction
* **ParentId** ( _uuid_ ): the parent TransactionId (if any) of the current transaction
* **ResellerCompanyName** ( _string_ ): the name of the Reseller (if any) that received the payment
* **ResellerId** ( _uuid_ ): the ResellerId of the Reseller (if any) that received the payment
* **ResellerSourceAddress** ( _string_ ): the address of the source of the Reseller (if any) that received the payment
* **ResellerSourceCode** ( _string_ ): the SourceCode of the source of the Reseller (if any) that received the payment
* **SourceCode** ( _string_ ): the SourceCode of the Merchant used for the transaction
* **StatusId** ( _string_ ): the status of the transaction
* **TargetPersonId** ( _uuid_ ): the target logged-in user of the transaction (e.g. for wallet payments, this is the wallet owner id)
* **TotalCommission** ( _decimal_ ): the signed total commission of the transaction
* **TotalFee** ( _decimal_ ): the signed fees that apply to the transaction (e.g. if paid through reseller network)
* **TotalInstallments** ( _byte_ ): the total installments of the transaction
* **TransactionId** ( _uuid_ ): the TransactionId of the transaction
* **TransactionTypeId** ( _int_ ): the type of the transaction. Possible values explained below

### Sample json objects
#### Create Transaction (EventTypeId: 1796)


```json
{
  "EventData":{
	"Amount": 100.50,
	"CardNumber": "411111XXXXXX1111",
	"CardTypeId": 0,
	"ClientId": "90a7114f-3a7a-466b-8a45-000111222555",
	"CompanyName": "Viva Ηλεκτρονικές Υπηρεσίες",
	"CurrencyCode": 978,
	"CurrentInstallment": 0,
	"CustomerTrns": "Customer description",
	"Email": "customer@viva.gr",
	"FullName": "Customer FullName",
	"InsDate": "2014-06-18T14:20:30.45+03:00",
	"MerchantId": "90a7114f-3a7a-466b-8a45-000111222666",
	"MerchantTrns": "Merchant Reference",
	"OrderCode": 776027772607,
	"ParentId": "90a7114f-3a7a-466b-8a45-000111222777",
	"ResellerCompanyName": "Παπασωτηρίου",
	"ResellerId": "90a7114f-3a7a-466b-8a45-000111222888",
	"ResellerSourceAddress": "Πανεπιστημίου 37 και Κοραή, Αθήνα",
 	"ResellerSourceCode": "2233",
	"ResellerSourceName": "Πανεπιστημίου",
	"SourceCode": "Default",
	"StatusId": "F",
	"TotalCommission": 2.71,
	"TotalFee": 0.50,
	"TotalInstallments": 0,
	"TransactionId": "90a7114f-3a7a-466b-8a45-000111222888",
	"TransactionTypeId": 5
  },
  "EventTypeId": 1796,
  "Created": "2014-06-18T14:20:30.45+03:00"
}
```

**_Note_**: Property TransactionTypeId can have one of the following values

| TypeId | Description |
| ------------ | ----------------------------- |
| 0 | Capture from Preauth |
| 5 | Charge Card |
| 6 | Charge Card w. Installments |
| 9 | Wallet Charge |
| 15 | Dias Payment |
| 16 | Cash Payment  |

**_Note_**: For a transaction of type 6 (Charge Card w. Installments) you will only receive a notification for the initial charge, concerning the total amount. You will not receive any notification for the subsequent installments (type 5) at any time. 
#### Cancel/Refund Transaction (EventTypeId: 1797)

```json 
{
  "EventData":{
	"Amount": -100.50,
	"CardNumber": "411111XXXXXX1111",
	"CardTypeId": 0,
	"ClientId": "90a7114f-3a7a-466b-8a45-000111222555",
	"CompanyName": "Viva Ηλεκτρονικές Υπηρεσίες",
	"CurrencyCode": 978,
	"CurrentInstallment": 0,
	"CustomerTrns": "Customer description",
	"Email": "customer@viva.gr",
	"FullName": "Customer FullName",
	"InsDate": "2014-06-18T14:20:30.45+03:00",
	"MerchantId": "90a7114f-3a7a-466b-8a45-000111222666",
	"MerchantTrns": "Merchant Reference",
	"OrderCode": 776027772607,
	"ParentId": "90a7114f-3a7a-466b-8a45-000111222777",
	"ResellerCompanyName": "Παπασωτηρίου",
	"ResellerId": "90a7114f-3a7a-466b-8a45-000111222888",
	"ResellerSourceAddress": "Πανεπιστημίου 37 και Κοραή, Αθήνα",
 	"ResellerSourceCode": "2233",
	"ResellerSourceName": "Πανεπιστημίου",
	"SourceCode": "Default",
	"StatusId": "F",
	"TotalCommission": -2.71,
	"TotalFee": -0.50,
	"TotalInstallments": 0,
	"TransactionId": "90a7114f-3a7a-466b-8a45-000111222888",
	"TransactionTypeId": 7
  },
  "EventTypeId": 1797,
  "Created": "2014-06-18T14:20:30.45+03:00"
}
```


**_Note_**: Property TransactionTypeId can have one of the following values

| TypeId | Description |
| ------------ | ----------------------------- |
| 4 | Refund Card Transaction |
| 7 | Void Card Transaction |
| 11 | Wallet Refund Transaction |
| 13 | Refund Card Transaction from Claim |
| 16 | Void Cash |

### Retry policy

Viva Payments will assume you have successfully received a Webhook notification if you respond with http status 200 to the above POST calls. In any other case (e.g. http status 404,401,500) a retry mechanism will start and run once per hour until a status 200 is received or the max retries threshold is reached (72 retries / 3 days).

 
## Webhook-Url-Verification

In order to use a new Webhook url, Viva Payments needs to verify that the given url is available for immediate use.
Each time you enter a new Webhook url via the SelfCare environment, you need to verify it (by clicking on the “verify” link next to URL input textbox). This action will start the process of a simple GET http call to your url. Your page should print a json response of the following format
```json
{
  "Key":"B3248222FDCD1885AEAFE51CCC1B5607F00903F6"
}
```

To receive the Webhook Authorization Code, all you need to do is call (via GET) the following api action 
```
/api/messages/config/token
```
with standard API authentication headers (Please refer to [Api Wiki](https://github.com/VivaPayments/API/wiki#authentication) and [Code Samples]( https://github.com/VivaPayments/API) for details on Api Authentication). This call will give you the above requested key which you can print to page as is.
You can always disable a webhook (without deleting it), to temporarily stop receiving notifications.

**_Note_**: In case you need to setup IP restriction, webhooks are sent from the following IPs:

Production:<br>
* 13.80.70.181
* 13.80.71.223
* 13.79.28.70

Demo:<br>
* 94.70.170.65
* 94.70.174.36
* 94.70.255.73
* 94.70.248.18
* 62.38.158.36
* 194.219.230.78
* 83.235.24.226

Detailed usage of webhooks is demonstrated in the [__samples__](https://github.com/VivaPayments/API/tree/master/Webhooks) section