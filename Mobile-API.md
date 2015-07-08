A card payment via Viva Payments' Mobile API consists of the following steps

1. Creation of the Payment Order<br />
2. Card Tokenization<br />
3. Installments check<br />
4. Payment Execution<br />


##Creation of the Payment Order
Every payment execution requires a valid 12-digit OrderCode created beforehand. It is a simple __POST__ API Call where you issue a bill for a specific amount. [More info](https://github.com/VivaPayments/API/wiki/CreateOrder)

To create an Order through the Mobile API you need to POST required info to action

>__POST__ /api/orders


The following parameters are needed:<br />
a. __Authorization__. Passed via Header. The standard authentication header consisting of your MerchantId and Api Key. [More info](https://github.com/VivaPayments/API/wiki#authentication)<br />
b. __Order Parameters__. Passed in Body. You can define _Amount_ and _Sourcecode_ along with all the optional parameters documented in detail [here](https://github.com/VivaPayments/API/wiki/Orders:-Optional-Parameters)<br />
```
{
  "Amount": 100,
  "SourceCode": 'Default'
}
```
A successful Order Creation call results in __a response status 200__ along with an object of the following type
```c#
{
 	public long OrderCode;
 	public int ErrorCode;
 	public string ErrorText;
 	public DateTime TimeStamp;
}
```
If the call is not successful, you will receive a different response status (e.g. 400, 403) along with a full description of the error as a ReasonPhrase.


##Card Tokenization

Card Tokenization is a process where you create a token for the user’s card you will use later on to perform a charge. 
You POST required parameters to action

>__POST__ /api/cards?key={YOUR_PUBLIC_KEY}

The following parameters are needed:<br />
a. __key__. Passed on the resource url. It’s your public key assigned to your account when you enable Native/Simple Checkout service. It can be found at _Settings_ > _Api Access_ > _Native/Simple Checkout_<br />
b. __CardOptions__. Passed in Body. You need to pass CardNumber, CVC, ExpirationDate and CardHolder
```
{
  "Number": '4111111111111111',
  "CVC": 111,
  "ExpirationDate": '2017-06-15',
  "CardHolderName": 'Customer Name'
}
```

__Note__ ExpirationDate is typed as DateTime. To avoid timezone conversions, you can either pass a full UTC DateTime for the first day of the expiration Month/Year, or use the 15th day of the month for safety (as shown in the example above). For example, for a card expiring on June 2017, the following values are all valid: <br />
'2017-06-15',<br />
'2017-06-01T02:00:00.0000000+02:00',<br />
'2017-06-01T00:00:00.0000000Z'

A successful Tokenization call results in __a response status 200__ along with an object of the following type
```c#
{
 	public string Token;
 	public Guid TransactionId;
}
```
If the call is not successful, you will receive a different status response (e.g. 400, 403) along with a full description of the error as a ReasonPhrase.

##Installments Check
If you want to enable Installments for the payment, you need to check for the user's card for installments support.
Installments check is a simple GET operation for the action 

>__GET__ /api/cards/installments?key={YOUR_PUBLIC_KEY}

The following parameters are needed<br />
a. __key__. Passed on the resource url. It’s your public key assigned to your account when you enable Native/Simple Checkout service. It can be found at _Settings_ > _Api Access_ > _Native/Simple Checkout_<br />
b. __CardNumber__. Passed via Header. The actual cardnumber you want to check installments for.

A successful Installments Check call results in __a response 200__ along with an object of the following type
```c#
{
 	public int MaxInstallments;
}
```
If the call is not successful, you will receive a different status response (e.g. 400, 403) along with a full description of the error as a ReasonPhrase.


##Payment Execution
You should have by now created an OrderCode and gotten a token for the user's card. All you need to do now is call Viva Payments' API to execute the transaction.
The call is a simple POST operation to action

>__POST__ /api/Transactions

The following parameters are required:<br />
a. __Authorization__. Passed via Header. The standard authentication header consisting of your MerchantId and Api Key. [More info](https://github.com/VivaPayments/API/wiki#authentication)<br />
b. __Transaction Parameters__. Passed in Body. You can define OrderCode, Token, SourceCode and optionally Installments<br />
```
{
  "OrderCode" : 605372972607,
  "SourceCode": 'Default',
  "Installments": 3,
  "CreditCard" : {
     "Token": 'aIhwc3yNL9TniTqMqvpoyu3fMnAoSbXxgTmawRxODk0U7Z/xHQ8DwBRlg++6x++dqc5SdE4hfCSJUu/Z52l/sJLYoRI8nVrYwPicRNpsoaUzv4hPyyvjnVA/kYBvY/+GKP7idRlYP6ND5YLmR6VMx/e8yzOIE8JsRr5XqXS3nWLoYYONqJn7bf2KLsF0y+/PKUF5lJ5DCJy7icGfbtPnQ/+aI4fJfeuvs5OhgSRszvMoxYsGrLtMEr4PbPNrdHzG6hFW1nbcaCFvtRfQ5FhJfKnMtT5uiWM396DGUF1nigXr4Yx3IdvbCqWCJnLQfh9kao/VNOghobRHL9FyXkeN0O93g7H9+jGJiFfghKkRDkZYXhZMqmSFqnpsOhAmeFL1e1oumywaIQ4bmLl2qSmLm/v/4FuQRz2WaomK3lJSo4yXiopAjKV+Dw=='
  }  
}
```
A successful Payment Execution call results in __a response 200__ along with an object of the following type
```c#
{
 	public string StatusId;
 	public Guid TransactionId;
 	public int RemainingRefunds;
 	public int ErrorCode;
 	public string ErrorText;
 	public DateTime TimeStamp;
}
```
If the call is not successful, you will receive a different status response (e.g. 400, 403) along with a full description of the error as a ReasonPhrase.

__Note__ Response status 200 indicates _only_ a successful call to Viva Payments' API. 
To check the actual outcome of the transaction (whether the user's card was charged or not) you need to check property _ErrorCode_.