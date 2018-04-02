Shopify is a very popular ecommerce platform, widely used by merchants worldwide.<br />
If you own a store in Shopify, the following guide will help you add Viva Wallet option on checkout.

### Prerequisites
Please send an email to merchants@vivawallet.com, stating that you want to add Viva Wallet as a payment option on your Shopify store. The following details will be needed
- Shopify store name
- Shopify store url
- Details about your Viva Wallet merchant account (VAT or Phone)
- Environment ('Demo' if you wish to test your demo store / 'Production' if you want to add it to your actual live store)

You will be given back a **MerchantId** and a **StoreToken**. Please keep these details, as they will be needed for the integration below.

### Adding Viva Wallet to Shopify
Once you have been given your store token, follow these steps to complete the integration:

1. Log in to your store with administrative rights
2. From the main menu select _Settings_ > _Payments_
3. Remove any other payment gateway that handle card payments. Shopify does not allow multiple card payment providers (you may leave Paypal on if you wish)
4. In your current browser window, enter the following url and hit Enter:
http://www.shopify.com/admin/authorize_gateway/1041324
5. In the new page, click on "_Add payment gateway_"
6. In the Viva Wallet details section, add your **MerchantId** and **StoreToken** you have been given.
7. If you are using a demo store/demo account, click on "Use test mode", otherwise leave it unchecked.

The shopify integration is complete. You may immediately begin receiving payments through Viva Wallet!

### Notes
 - You will see a new Source, with sourcecode **Shopify** on your Viva Wallet account. Please do not delete/modify it, <u>as this may break your Shopify integration</u>.
 - This integration guide uses your API Key, under the hood. In case you want to modify it, please <u>let us know, immediately, that you did</u>. The API Key can be found on Menu > Settings > API Access, of your Viva Wallet account.
 - You need to <u>set the currency of your Shopify store to **EUR**, **GBP** or **RON**</u>, no other currencies are currently supported. You can set it in Settings > General > Currency, in your Shopify administration panel. 