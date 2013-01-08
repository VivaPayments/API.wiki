![Viva](https://www.vivapayments.com/App_Themes/HellasPay/HomeNew/LogoNewViva.png)

Viva provides a simple and easy to use RESTful API for integrating with an e-commerce website. To work with it, it is important to familiarize yourself with two fundamental terms:
<BR/><BR/>
- The **Payment Order**: A Payment Order is created everytime you want to tell Viva, that you require a certain amount of money from one of your customers. Think of it as a utility bill. You give Viva an order to issue a bill on your behalf. The bill is then sent to your customer and they have to pay a specific amount within a given period of time. Each Payment Order has a unique 12digit ID also refered to as the Payment Code.
<BR/><BR/>
> POST [/api/orders](wiki/CreateOrder) - Create a Payment Order.  
> DELETE [/api/orders/{id}](wiki/CancelOrder) - Cancel an existing Payment Order.  

<BR/>

- The **Payment**: Once a Payment Order is created, your customers can use the Payment Code and complete the payment. Every Payment is a Transaction, however not all Transactions are Payments. For example, a full or partial Refund is also a Transaction. 
<BR/><BR/>
> GET [/api/transactions](wiki/GetTransactions) - Get all details for a specific transaction.  
> POST [/api/transactions/{id}](wiki/CreateRecurringTransaction) - Make a recurring transaction.  
> DELETE [/api/transactions/{id}](wiki/CancelTransaction) - Cancel or refund a payment.  

<BR/>

**Demo **environment: http://demo.vivapayments.com/web<BR/>
**Production **environment: https://www.vivapayments.com/web

<BR/>
***

## Required Steps for making a payment

Only two very simple steps are required in order to integrate Viva with your e-shop: 


* Step 1: [Create a Payment Order](wiki/CreateOrder)

* Step 2: [Redirect the user to the secure payment page](https://github.com/VivaPayments/API/wiki/Redirection)  