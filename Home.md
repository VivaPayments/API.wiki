![Viva](https://landing.vivawallet.com/hs-fs/hubfs/Viva%20Wallet-july-2018-1.png)
# Welcome to the Viva Wallet API and eCommerce Integrations

Start accepting payments instantly with easy to use checkout pages, plugins for the most popular eCommerce platforms and tools for custom integrations such as APIs and protocols.

Below you'll find steps on how your business can start accepting payments with Viva Wallet.
<br>

[![alt text](http://i67.tinypic.com/2hq71vq.jpg "Viva Wallet Sign up form")](https://app.vivawallet.com/register) 

Not sure yet? [Open a Demo Merchant Account](https://demo.vivapayments.com/en-us/signup) instead.

### There are multiple ways to accept payments with Viva Wallet

Accept payments online:

| Method|How|Requires|
| :------------- |:-------------| :-----|
| Website or Blog | Integrate the [Simple](https://github.com/VivaPayments/API/wiki#simple-checkout) or [Redirect](https://github.com/VivaPayments/API/wiki#redirect-checkout) checkout forms or a [payment button](https://support.vivawallet.com/hc/en-us/articles/200832082-I-have-a-website-blog-which-I-want-to-use-for-selling-my-products-Can-I-accept-payments-without-writing-code-) | Ability to edit website HTML |
| eCommerce Store      | Install [a shopping cart plugin](https://github.com/VivaPayments/API/wiki#ecommerce-store) for Shopify, Wordpress, Zen Cart, Magento and more.      |   Ability to install plugin|
| Mobile App | Integrate your iOS or Android app with our [Mobile API](https://github.com/VivaPayments/API/wiki#mobile-checkout--api) | Programming Experience |
| Payment Notification | Send [payment notifications (email invoices)](https://github.com/VivaPayments/API/wiki#payment-notifications) to request payments |    Web browser |
| Virtual Terminal | Key in payments from your browser with [Virtual Terminal](https://github.com/VivaPayments/API/wiki#virtual-terminal) and get paid fast. |    Web browser |
| Custom Integration | Integrate with our [API](https://github.com/VivaPayments/API/wiki#other-functions-supported-via-the-api) or [Native Checkout](https://github.com/VivaPayments/API/wiki#native-checkout) form | Programming Experience |


## Website or Blog

Adding Viva Wallet to your website only requires basic HTML editing abilities. If you have access to your website’s HTML code, then you can receive payments with Viva Wallet. These options can also be used for donations of variable amounts.

### Simple Checkout

![Viva](https://www.vivawallet.com/wp-content/uploads/2018/07/Simple_Checkout.png)

The [__Simple Checkout__](/VivaPayments/API/wiki/Simple-Checkout) is the simplest way to add payments to your website. A payment button on your page opens a payment overlay. Once payment has been received by the user, they can close the overlay and return to the page.<br />

[Create a payment flow with Simple Checkout](/VivaPayments/API/wiki/Simple-Checkout)

### Redirect Checkout

![Viva](https://www.vivawallet.com/wp-content/uploads/2018/07/redirect.png)

The [__Redirect Checkout__](Redirect-Checkout) is very similar to Simple Checkout, but instead of opening an overlay on your website, the user is directed to a special payment page hosted by Viva Wallet. Once the user completes purchase, they are redirected back to a success page of your choice. It involves minimum technical effort from your side and offers the widest variety of payment options. <br />

[Create a payment flow with Redirect Checkout](https://github.com/VivaPayments/API/wiki/Redirect-Checkout).

### Payment button - available only in GR
If you own a website or blog, you can integrate Viva Wallet without writing any code, simply by creating and adding a ["Pay Now" button](https://support.vivawallet.com/hc/en-us/articles/200832082-I-have-a-website-blog-which-I-want-to-use-for-selling-my-products-Can-I-accept-payments-without-writing-code-).

To create your own buttons you need to sign in to your account and follow the path:

`Accept Payments / Payment Buttons / New Button`

Then you may enter the information requested in order to automatically create the HTML code for your "Pay Now" button and embed it into your site.

## eCommerce Store
Plugins can be installed in popular shopping cart services to enable payments. Once you install a plugin, payments will be enabled in your checkout flow.

![Viva](http://www.vivawallet.com/wp-content/uploads/2019/02/Screenshot-2019-02-05-at-15.27.05.png)

We support plugins for many popular shopping cart systems:

<a href="https://github.com/VivaPayments/API/tree/master/Plugins/cscart/cscart-vivawallet">CScart</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/cscart/cscart4-vivawallet">CScart 4</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/drupal/commerce_vivawallet-7.x-1.0/commerce_vivawallet">Drupal Commerce</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/drupal/uc_vivawallet">Drupal UberCart</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/drupal/uc3_vivawallet/uc_vivawallet">Drupal UberCart 3</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/hikashop/plg_viva_hikashop">HikaShop</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/joomla/joomdonation_eshop/os_viva">Joomdonation EShop</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/joomla/joomshopping_viva">JoomShopping</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/k2store/k2store-viva-payment">K2Store</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/magento/magvivawallet">Magento 1</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/magento/magento2_vivawallet/Ced/VivaPayments">Magento 2.1 - 2.2</a>,
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/magento/magento23_vivawallet/Ced/VivaPayments">Magento 2.3</a>,  
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/opencart/OpenCart%201.4">OpenCart 1.4</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/opencart/OpenCart%201.5">OpenCart 1.5</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/opencart/OpenCart%202.0%20-%202.1%20-%202.2">OpenCart 2 / 2.3</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/oscommerce/vivawallet">osCommerce 2</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/prestashop/vivawallet">PrestaShop</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/tomatocart/vivawallet">TomatoCart</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/virtuemart/vm1_vivawallet">VirtueMart 1</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/virtuemart/vm2_plugin_vivawallet">VirtueMart 2</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/virtuemart/vm3_plugin_vivawallet">VirtueMart 3</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/wordpress/WP%20e-Commerce%20vivawallet">WordPress WP e-Commerce</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/wordpress/vivawallet-for-jigoshop">WordPress Jigoshop</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/wordpress/vivawallet-for-woocommerce">WordPress WooCommerce</a>, 
<a href="https://github.com/VivaPayments/API/tree/master/Plugins/zencart/vivawallet">Zen Cart</a>, 
<a href="https://github.com/VivaPayments/API/wiki/Shopify-Integration">Shopify</a>.


[Install a plugin](https://github.com/VivaPayments/API/wiki/Integration-with-eCommerce-platforms)

## Payment Notifications
Payment Notifications enable you to request payment for a specific amount from a customer of yours. Here's how it works:

Create a Payment Notification with the amount, the recipient's (payee's) email and a description.

![Viva](http://www.vivawallet.com/wp-content/uploads/2019/02/Screenshot-2019-02-05-at-15.25.00.png)

1. The user receives the payment notification in their email inbox
2. Clicking to pay brings them to a Viva Wallet payment page.
3. After they complete the payment, that's it! -- you're both notified.

[Create a Payment Notification](https://support.vivawallet.com/hc/en-us/articles/200831662-How-do-payment-notifications-work-)

## Virtual Terminal

![Viva](http://www.vivawallet.com/wp-content/uploads/2019/02/Screenshot-2019-02-05-at-15.07.07.png)

It’s as easy as you expect—enter your customer’s credit or debit card information, click Charge, and that’s it. You get your funds as fast as the next business day.

Your customers can receive a digital receipt every time they pay. 

[Learn more about Viva Wallet Virtual Terminal](https://support.vivawallet.com/hc/en-us/articles/201251172-What-is-the-Virtual-Terminal-WEB-POS-)

## Custom Integration
### Native Checkout

![Viva](https://www.vivawallet.com/wp-content/uploads/2018/07/Native.png)

You can use [__Native Checkout__](Native-Checkout) to power custom products and enable them with the ability to receive payments. Its advantage is that the customer never leaves your website/checkout flow as well as your branding. Using Native Checkout requires programming experience, but anyone with previous exposure to API integration, should find it easy to use.<br />

[Get started with Native Checkout](Native-Checkout)<br />

### Mobile Checkout / API

It is a typical scenario for a mobile app to offer a checkout form with payment options. If this is the case with your app, Viva Wallet offers a powerful set of API Calls that can help you build a payment form easily and securely.

The core idea is that you never get your hands on the sensitive card data of your customer. A simple and intuitive process of card tokenization allows you to perform payments without having to store sensitive data in your systems. You then use the generated token to execute the transaction.

[Get started with Mobile Checkout / API](Mobile-API).

### Viva Wallet API
#### Configuration and API Base URLs for Demo and Live Environments
Lets first get familiarized with the work environments. 

##### Demo Environment
* https://demo.vivapayments.com - The demo work environment can be used for all your development/demonstration requirements. No actual payments are made from this environment. 
* A successful transaction can be simulated (in the demo environment only), with the **demo card number** `4111 1111 1111 1111` with any **future expiration date** and `111` for the **CVV2**. All other card numbers will result in a failed transaction. You can create demo accounts from [here](http://demo.vivapayments.com), all that is required is a mobile phone number. 
* Minimum transaction amount is <strong>0.30 EUR</strong>


##### Live Environment (Production)
* https://www.vivapayments.com - The live environment is where actual transactions are executed. <br />
* Minimum transaction amount is <strong>0.30 EUR</strong>

#### API Authentication

To successfully authenticate Viva Wallet API calls please refer to [__this guide__](https://github.com/VivaPayments/API/wiki/API-Authentication)

#### Other functions supported via the API
No matter what your platform may be or which integration method you choose, you may need to perform some additional operations concerning transactions. Examples for such operations are Verifying the successful execution of a payment, Cancellation of an Order or Transaction etc.<br />
Viva Wallet offers some API calls to assist you with these operations:<br />
> GET [/api/transactions/{id}](wiki/GetTransactions) - Get all details for a specific transaction, or for all transactions of a given date.  
> DELETE [/api/orders/{id}](wiki/CancelOrder) - Cancel a previously created order.  
> POST [/api/transactions/{id}](wiki/CreateRecurringTransaction) - Make a recurring payment, or capture an authorised transaction  
> DELETE [/api/transactions/{id}](wiki/CancelTransaction) - Cancel or refund a payment.  

## Code Samples

Example code for integrating Viva Wallet with your e-commerce site can be found [__here__](https://github.com/VivaPayments/API)


## Help & Support

Feel free to post your questions to our online community for developers [__here__](/VivaPayments/API/issues)