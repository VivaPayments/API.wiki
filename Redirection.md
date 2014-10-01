Using a valid Payment Order code, the cardholder is redirected to the secure Viva environment in order to complete the payment.

The redirect URL is the following:

* Demo environment: http://demo.vivapayments.com/web/checkout?ref={OrderCode}  

* Production environment: https://www.vivapayments.com/web/checkout?ref={OrderCode}  

where {OrderCode} is a valid unique Payment Order code for the transaction.

_Note: To simulate a successful payment on the demo environment, use card number 4111 1111 1111 1111 with any date and CVV2_  

Upon completion of the payment process, the user is redirected back to the merchant's website. The redirection URL can be defined from the merchant's profile under the Sources section.

The redirection uses the HTTP GET method and always appends the following parameters in the URL:  

* **s** ( _int64_ ): The Payment Order unique 12 digit ID    

* **Lang** ( _string_ ): The language of the destination page in ISO format (ie `el-GR` for Greek, `en-US` for English etc)  

_Note: The redirect to your success/failure url should only be handled as a hint of whether a transaction is successful or not.
It is highly recommended that you verify the transaction status (especially if your success url is called) by using the [GetTransactions](https://github.com/VivaPayments/API/wiki/GetTransactions) method of the API_
