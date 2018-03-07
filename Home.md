&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **[Version 2.9.4](wiki/Version-History)** <br />

![Viva](https://www.vivapayments.com/Content/img/logo.svg)

If you have an ecommerce website or a mobile app you can integrate with Viva Payments' **RESTful API** easily through the following available services<br />

1. Website Checkout<br />
&nbsp;&nbsp;&nbsp;a. Redirect Checkout<br />
&nbsp;&nbsp;&nbsp;b. Native Checkout<br />
&nbsp;&nbsp;&nbsp;c. Pay with Viva Wallet<br />
2. Mobile Checkout<br />

Lets first get familiarized with the work environments. 
* http://demo.vivapayments.com - The demo work environment can be used for all your development/demonstration requirements. No actual payments are made from this environment. A successful transaction can be simulated (in the demo environment only), with the card number 4111 1111 1111 1111 with any valid date and 111 for the CVV2. All other card numbers will result in a failed transaction. You can create demo accounts from [here](http://demo.vivapayments.com), all that is required is a mobile phone number. <i>Minimum transaction amount is <strong>0.30 EUR</strong></i>

* https://www.vivapayments.com - The live environment is where actual transactions are executed. <br />


## Website Checkout

Your checkout process most probably involves a step where the customer needs to pay you. You can choose to either redirect the customer to pay in the Viva Payments secure environment or pay in your website without ever leaving your checkout flow. Both methods offer unique features; choosing the right one merely depends on your needs.

a. The [__Redirect Checkout__](Redirect-Checkout) service is the most powerful integration method. It involves minimum technical effort from your side and offers the widest variety of payment options. Every new feature Viva Payments will ever release will foremost be available in the Redirect Checkout.<br />
[__More Info__](Redirect-Checkout).

b. [__Native Checkout__](Native-Checkout), on the other hand, offers a diminished set of payment options to the customer. Card payment is always included so that could be enough to suit your needs. There is a serious advantage over Redirect checkout: the customer never leaves your website/checkout flow. That can be a determining factor for your choice.<br />
[__More Info__](Native-Checkout)<br />

c. [__Pay with Viva Wallet__](/VivaPayments/API/wiki/Pay-with-Viva-Wallet) is another possible integration method. Similarly to Native checkout, the client never leaves your website, but integration is much simpler. A simple tag displays a button that opens a modal window with the whole payment process. Client can login and pay with card or Viva Wallet. Integration consists only of a simple two step process.<br />
[__More Info__](/VivaPayments/API/wiki/Pay-with-Viva-Wallet)

d. For integration with popular e-commerce platforms, click [__here__](https://github.com/VivaPayments/API/wiki/Integration-with-eCommerce-platforms)

## Mobile Checkout

It is a typical scenario for a mobile app to offer a checkout form with payment options. If this is the case with your app, Viva Payments offers a powerful set of API Calls that can help you build a payment form easily and securely. <br />
The core idea is that you never get your hands on the sensitive card data of your customer. A simple and intuitive process of card tokenization allows you to perform payments without having to store sensitive data in your systems. You then use the generated token to execute the transaction.<br />
[__More Info__](Mobile-API).

## Other functions supported via the API
No matter what your platform may be or which integration method you choose, you may need to perform some additional operations concerning transactions. Examples for such operations are Verifying the successful execution of a payment, Cancellation of an Order or Transaction etc.<br />
Viva Payments offers some API calls to assist you with these operations:<br />
> GET [/api/transactions/{id}](wiki/GetTransactions) - Get all details for a specific transaction, or for all transactions of a given date.  
> DELETE [/api/orders/{id}](wiki/CancelOrder) - Cancel a previously created order.  
> POST [/api/transactions/{id}](wiki/CreateRecurringTransaction) - Make a recurring payment, or capture an authorised transaction  
> DELETE [/api/transactions/{id}](wiki/CancelTransaction) - Cancel or refund a payment.  

## Authentication

To successfully authenticate Viva Payments' API calls please refer to [__this guide__](https://github.com/VivaPayments/API/wiki/API-Authentication)


## Example code

Example code for integrating Viva Payments with your e-commerce site can be found [__here__](https://github.com/VivaPayments/API)


## Help & Support

Feel free to post your questions to our online community for developers [__here__](/VivaPayments/API/issues)