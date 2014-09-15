&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; **[Version 2.7.4](wiki/Version-History)** <br />

![Viva](https://www.vivapayments.com/App_Themes/HellasPay/HomeNew/LogoNewViva.png)




Viva provides a simple and easy to use **RESTful API** for integrating with an e-commerce website. The following three steps outline the process required to integrate your e-commerce website with the viva payments gateway:<br /><br />
&nbsp;&nbsp;&nbsp;&nbsp;1. **Creation** of the payment order<br />
&nbsp;&nbsp;&nbsp;&nbsp;2. **Completion** of the payment details<br />
&nbsp;&nbsp;&nbsp;&nbsp;3. **Confirmation** of the transaction<br />
<br />
Lets first get familiarized with the work environments. 
* http://demo.vivapayments.com - The demo work environment can be used for all your development/demonstration requirements. No actual payments are made from this environment. A successful transaction can be simulated (in the demo environment only), with the card number 4111 1111 1111 1111 with any valid date and 111 for the CVV2. All other card numbers will result in a failed transaction. You can create demo accounts from [here](http://demo.vivapayments.com), all that is required is a mobile phone number.

* https://www.vivapayments.com - The live environment is where actual transactions are executed. 

To use any of the API methods simply append the method to the work environment domain you are working in (e.g. http&#58;//demo.vivapayments.com<b>/api/orders</b>).
<BR/>
<BR/>
<BR/>
Now that we know the work environments we can take a closer look at the three steps:
<BR/>
### 1. Creation of the Payment Order
A Payment Order is created every time you want to tell Viva, that you require a certain amount of money from one of your customers. Think of it as a utility bill. You give Viva an order to issue a bill on your behalf. The bill is then sent to your customer and they have to pay a specific amount within a given period of time. Each Payment Order has a unique 12 digit ID also referred to as the Payment Code.
<BR/>
> POST [/api/orders](wiki/CreateOrder) - Create a Payment Order.  
> DELETE [/api/orders/{id}](wiki/CancelOrder) - Cancel an existing Payment Order.  

### 2. Completion of the Payment Details (Redirection)
Upon the creation of the payment order, redirect the customer to the Viva checkout page:<br />
> /web/checkout?ref={OrderCode}<br />

where {OrderCode} is the payment order created in the previous step. Here the customer will see the checkout form where they can enter their name, card number and all other necessary information to complete the transaction.<br />

Use the additional `displaycash=true` parameter, to display the **Cash** and **E-banking/Phone banking** payment options on this page. 

Note: To simulate a successful payment on the demo environment, use the card number 4111 1111 1111 1111 with any valid date and 111 for the CVV2<br />

### 3. Confirmation of the Transaction
Upon completion of the checkout form, the customer is redirected back to your website. The redirection URLs are defined in your vivapayments.com account under the Sources section.

Note that the redirection always happens at the 'Source' level. If you have defined multiple sources on your profile, you need to use the [optional parameter 'SourceCode'](https://github.com/VivaPayments/API/wiki/Optional-Parameters) when creating the order, so that the system selects the appropriate redirection url.

The redirection uses the HTTP GET method and may append the following parameters to the URL:
*  **s** (int64): The Payment Order unique 12 digit ID
*  **t** (uuid): The Transaction ID (may not be returned for some failed transactions)
* **Lang** (string): The language of the destination page in ISO format (i.e. el-GR for Greek, en-US for English etc.)<br /><BR/>

## Authentication

The API uses basic HTTP Authentication over SSL, every request should include a standard Authorization header with the following:


* **Username** : Your unique MerchantId accessible from your profile.  
_Note: For the demo environment, use the MerchantId found in the Security (Ασφάλεια) section of your demo account. You can create unlimited demo accounts at [http://demo.vivapayments.com](http://demo.vivapayments.com)_  

* **Password** : Your transaction password (also known as API Key), is defined in your profile. This is different from the password you use to access your account from the VivaPayments website.  
_Note: For the demo environment, you are required to set a new transaction password in your demo profile_ 

<BR/>
## Other functions supported via the API
> GET [/api/transactions/{id}](wiki/GetTransactions) - Get all details for a specific transaction, or for all transactions of a given date.  
> POST [/api/transactions/{id}](wiki/CreateRecurringTransaction) - Make a recurring payment, or capture an authorised transaction  
> DELETE [/api/transactions/{id}](wiki/CancelTransaction) - Cancel or refund a payment.  

<BR/>

## Example code

Example code for integrating Viva Payments with your e-commerce site can be found [here](https://github.com/VivaPayments/API)

<BR/>

## Help & Support

Feel free to browse our knowledge base or post your questions to our online community for developers [here](https://support.vivapayments.com/hc/en-us)