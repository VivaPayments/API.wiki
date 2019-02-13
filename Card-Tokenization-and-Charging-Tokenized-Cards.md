## Intro

Tokenization is the process Viva Wallet uses to collect sensitive card details directly from your customers in a secure manner. A token representing this information is returned to your server to use. This ensures that no sensitive card data touches your server, and allows your integration to operate in a PCI-compliant way.

Make sure you read [Recurring payments](https://github.com/VivaPayments/API/wiki/CreateRecurringTransaction). Using a previous transaction is, in most cases, superior to saving a card due to the extra work involved.

This guide requires the use of Viva Payments Identity Server credentials which are provided on an ad-hoc basis and upon request. Ask your account manager for more information.

## High level flow overview
![](http://www.vivawallet.com/wp-content/uploads/2019/02/Tokenizing-and-Charging-a-Tokenized-Card.png)


### Notes
Some calls involved in the above flows will have to use Bearer Token Authentication, whereas some others use Basic Authentication. [Read more about API Authentication](https://github.com/VivaPayments/API/wiki/API-Authentication#identity-server-authentication).

## Step by step guide


### Get charge token using card details

IMPORTANT: You need to perform this call from the customer's browser, in order to limit your PCI scope and avoid sensitive data passing through your servers.

| Environment | Endpoint                                             |
|-------------|------------------------------------------------------|
| Demo        | https://demo-api.vivapayments.com/acquiring/v1/cards/chargetokens |
| Production  | https://api.vivapayments.com/acquiring/v1/cards/chargetokens      |

POST https://demo-api.vivapayments.com/acquiring/v1/cards/chargetokens

#### Request
    {
      "cvc": "111",
      "expirationMonth": 1,
      "expirationYear": 2018,
      "holderName": "Card Holder",
      "number": "4111111111111111"
    }

#### Response
    {
      "chargeToken": "ctok_Zxng0anBhUGMRang_xrfUw2"
    }

| Property | Description                                             |
|-------------|------------------------------------------------------|
| chargeToken        | This is a random, unique string that can be used in place of card in order to initiate a transaction. It has a short expiration period and once it is used it is disposed. Disposed tokens are not reused.|

| HTTP Status | Message                                              | Explanation |
|----------|------------------------------------------------------|-------------|
| 200 (OK) | |Successfully create a token that can be used to initiate a transaction |
| 400 (Bad Request) | Null or whitespace Cvc | Null or whitespace Cvc |
| 400 (Bad Request) | Invalid length for Cvc | Must be 3 or 4 characters |
| 400 (Bad Request) | Invalid ExpirationMonth | Month [1 - 12] |
| 400 (Bad Request) | Invalid ExpirationYear | Year [1 - 9999] |
| 400 (Bad Request) | Invalid card Expiration Date | Past date |
| 400 (Bad Request) | Invalid CardNumber | The card cardNumber field is not a valid card number or it is not supported |

### Get card token using the charge token

You should save the card token for future usage.

GET https://demo-api.vivapayments.com/acquiring/v1/cards/tokens?chargeToken={chargeToken}

#### Response

    {
         "token": "05FB1A1EBF41440FDF88A359C46645B6D1EE3EF5"
    }

| Property | Description                                             |
|-------------|------------------------------------------------------|
| token      | This is a random, unique string that represents a card's details. It is unique per card and can be traded for a chargeToken.|

### Get charge token using card token

GET https://demo-api.vivapayments.com/acquiring/v1/cards/chargetokens?token={cardtoken}

#### Response
    {
      "chargeToken": "ctok_Zxng0anBhUGMRang_xrfUw2"
    }

### Create an Order

Please read [CreateOrder](https://github.com/VivaPayments/API/wiki/CreateOrder) for more information.

### Execute the payment

You should have by now an OrderCode and a Charge Token for the your customers card. To complete the payment, call Viva Payments' API to execute the transaction. 

POST https://demo.vivapayments.com/api/transactions

#### Request
    {
      "OrderCode" : OrderCode,
      "SourceCode": 'Default',
      "CreditCard" : {
         "Token": 'Token'
      }  
    }

#### Response
A successful Payment Execution call results in a response 200 along with an object of the following type

    {
     	string StatusId;
     	Guid TransactionId;
     	int RemainingRefunds;
     	int ErrorCode;
     	string ErrorText;
     	DateTime TimeStamp;
    }

If the call is not successful, you will receive a different status response (e.g. 400, 403) along with a full description of the error as a ReasonPhrase.

Response status 200 indicates only a successful call to Viva Wallet API. To check the actual outcome of the transaction (whether the customer's card was charged or not) you need to check property ErrorCode.

## Migrating your Recurring Payments implementation to Card Tokenization implementation

You can use our [Get Transactions API](https://github.com/VivaPayments/API/wiki/GetTransactions) for getting card tokens, which you can trade for charge tokens and follow the above flows.
