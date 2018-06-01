A number of optional parameters to the Payment Order creation are also supported. These are:

* **IsPreAuth** ( _boolean_ ): A value of `true` will perform a _PreAuth_ transaction. This will hold the selected amount as unavailable (without the customer being charged) for a period of time. Default value is `false`.  
_Note: PreAuth transactions done with a debit card or credit card, hold the balance as unavailable either until the merchant clears the transaction, or the hold "falls off." In the case of debit cards, authorization holds can fall off the account (thus rendering the balance available again) anywhere from 1–5 days after the transaction date depending on the bank's policy; in the case of credit cards, holds may last as long as 30 days, depending on the issuing bank._  

* **ServiceId** ( _int32_ ): If you wish to create a Payment Order without redirecting the customer to the payment page, use this parameter with value `4`.  The system will automatically send your customer an e-mail notification. This is equivalent to the Payment Notification option from the merchant environment.

* **RequestLang** ( _string_ ): The language (in ISO format) that the payment form is displayed. This parameter is also included in the target URL the application uses to redirect the user after the successful/unsuccessful completion of a payment.  
_Note: If no parameter is passed, the system assumes `el-GR`. The payment form is currently displayed in the English language for all values other than `el-GR`._  

* **FullName** ( _string_ ): The cardholder's full name, in order to be filled in on the payment form.  

* **Email** ( _string_ ): The cardholder's e-mail address, in order to be filled in on the payment form.  

* **Phone** ( _string_ ): The cardholder's telephone number, in order to be filled in on the payment form.  

* **MaxInstallments** ( _int_ ): The maximum number of installments that the cardholder can choose for this transaction. If this parameter is omitted, the cardholder will not see an option for selecting number of installments.  
_Note: Acceptable values `1` to `36`_  

* **MerchantTrns** ( _string_ ):	This can either be an ID or a short description that helps you uniquely identify the transaction. For example, this can be your customer order reference number. 
_Note: The maximum length of this parameter is limited to 50 characters_  

* **CustomerTrns** ( _string_ ): This optional parameter adds a friendly description to the payment order that you want to display to the cardholder on the payment form. It can either be your customer order code or a short description of items/services purchased.  
_Note: The maximum length of this parameter is limited to 255 characters_  

* **SourceCode** ( _string_ ): Sources can be created and managed from the merchant's profile. A source is used for grouping and filtering transactions (ie a merchant may have more than one websites, or different product categories).  
_Note 1_: SourceCode is case-sensitive.

* **PaymentTimeOut** ( _int32_ ): By default, the life span of every Payment Order is `300` seconds (5 minutes). This is the time given to the cardholder to complete an online payment. If the cardholder does not complete the payment within the given time frame, the Payment Order is automatically cancelled. By using this parameter, you can define a different life span for your Payment Order.  
_Note 1_: Value is in seconds and can be either smaller or greater than 300 secs.  
_Note 2_: Use value `65535` if you want your Payment Order to never expire.

* **ExpirationDate** ( _datetime_ ): Same as `PaymentTimeOut` but expressed in absolute datetime in ISO 8601 format. Note that if set, `ExpirationDate` overrides the `PaymentTimeOut` option.

* **AllowRecurring** ( _boolean_ ): If this parameter is passed with value `true`, the payment form asks the cardholder to optionally accept recurring payments from the merchant. Default value is `false`.   
_Note_: Cardholder's consent is required in order to be able to perform Recurring Payments. AllowsRecurring also works.

* **Tags** ( _string array_ ): You can add several tags to a transaction that will help in grouping and filtering from your merchant profile.

* **ActionUser** ( _string_ ): The username that initiated this action, used optionally for your own logging purposes.  

* **DisableIVR** ( _boolean_ ): If this parameter is passed with value `true`, the customer will not have the option to pay over the phone (IVR).

* **DisableCash** ( _boolean_ ): If this parameter is passed with value `true`, the customer will not have the option to pay in cash at a Viva Spot, and the checkout page will not display the Cash and E-Banking/Phone banking options. Default value is `false`.   
_Note_: Even if this option is set and the E-Banking/Phone banking options will not be diplayed, the customer will still be able to make a payment from these channels if they know how to use the Viva Payments Order Code from their e-banking environment. In order for the Cash tab to be available, the `PaymentTimeOut` option should also be at least one hour.

* **DisableCard** ( _boolean_ ): If this parameter is passed with value `true`, the customer will not have the option to pay by (credit, debit or prepaid) card, and the checkout page will not display the Card payment option. Default value is `false`.   

* **DisablePayAtHome** ( _boolean_ ): If this parameter is passed with value `true`, the customer will not have the option to pay using the Pay@Home service.    
_Note_: In order for the Pay@Home tab to be available the `PaymentTimeOut` option should also be at least two working days.

* **DisableWallet** ( _boolean_ ): If this parameter is passed with value `true`, the customer will not have the option to pay using his Viva Wallet. Default value is `false`.

* **DisableExactAmount** ( _boolean_ ): If this parameter is passed with value `true`, the Order can accept any amount, irrespective of the RequestAmount option. It will also allow multiple payments to be performed for the same Payment Order.