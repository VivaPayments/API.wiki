Using a valid Payment Order code, the cardholder is redirected to the secure Viva environment in order to complete the payment.

The redirect URL is the following:

* Demo environment: http://demo.vivapayments.com/web/newtransaction.aspx?ref={OrderCode}  

* Production environment: https://www.vivapayments.com/web/newtransaction.aspx?ref={OrderCode}  

where {OrderCode} is a valid unique Payment Order code for the transaction.

_Note: To simulate a successful payment on the demo environment, use card number 4111 1111 1111 1111 with any date and CVV2_  

Upon completion of the payment process, the user is redirected back to the merchant's website. The redirection URL can be defined from the merchant's profile under the Sources section.

The redirection uses the HTTP GET method and always appends the following parameters in the URL:  

* **s** ( _int64_ ): The Payment Order unique 12 digit ID    

* **Lang** ( _string_ ): The language of the destination page in ISO format (ie `el-GR` for Greek, `en-US` for English etc)  