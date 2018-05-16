Shopify is a leading multichannel commerce platform. Merchants can use Shopify to sell on the web, social media, and in-person.

If you own a Shopify store, the following guide will help you integrate it with Viva Payments in order to process, Visa, Mastercard, Maestro, American Express*, Diners* and Viva Wallet payments.

_*only available for GR merchants_

### Prerequisites
Please send the following email to request a **MerchantId** and a **StoreToken** from Viva Payments: 
****
**To:** merchants@vivawallet.com <br/>
**Subject:** [Shopify] MerchantID and StoreToken Request <br/>
**Body:** Hello Viva, I would like to process payments with Viva Payments on my Shopify store. <br/><br/>
Shopify Store Details:
* Shopify store name: **YOUR SHOPIFY STORE NAME**
* Shopify store url: **http://YourShopifyStoreURL** <br/><br/>

Viva Payments Account Details:
* Merchant Account: **YOUR REGISTRATION OR VAT OR PHONE NUMBER**
* Environment: **('Demo' to test your demo store / 'Production' to integrate your actual live store)**

Thanks in advance
****

You will be given back a **MerchantId** and a **StoreToken**. Please keep these details, as they will be needed for the integration below.

### Adding Viva Payments to Shopify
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
 - You will see a new Source, with sourcecode **Shopify** on your Viva Payments Account. Please do not delete/modify it, <u>as this may break your Shopify integration</u>.
 - This integration guide uses your API Key, under the hood. In case you want to modify it, please <u>let us know, immediately, that you did</u>. The API Key can be found on Menu > Settings > API Access, of your Viva Payments Account.
 - You need to <u>set the currency of your Shopify store to **EUR**, **GBP** or **RON**</u>, no other currencies are currently supported. You can set it in Settings > General > Currency, in your Shopify administration panel. 