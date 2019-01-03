# Native Checkout v2.0 with 3DS support (BETA)

Native Checkout has been updated to provide stronger security for both Merchants and cardholders.
Version 2.0 is not backwards compatible as it introduces a new promise-based API.

## Client authentication via the Viva Payments Identity Server
Authentication with the use of `PublicKey` parameter is no longer supported in Native Checkout v2.0.
Instead, authentication is performed with the use of [**access tokens**](https://www.oauth.com/oauth2-servers/access-tokens/), issued by the Viva Payments Identity Server.
Retrieving an access token with the use of predefined client credentials is a simple procedure that requires an [ HTTP call](https://github.com/VivaPayments/API/blob/master/NativeCheckoutV2/NativeCheckoutV2/NativeCheckoutV2/Controllers/HomeController.cs#L173-L186) to the token endpoint. In order to retrieve the access token in a secure manner and 
avoid exposure of the ClientId and secret, it is highly recommended to use a back channel (a server side call).
Once successfully retrieved, the access token must be set to the Native Checkout `authToken` 
initialization parameter.

## Native Checkout v2.0 Setup
### Prerequisites
- JQuery v1.10 and above

### Decorating your HTML form with data-vp attributes
[Read more](https://github.com/VivaPayments/API/wiki/Native-Checkout#build-your-custom-payment-form)

### Add a reference to VivaPayments.js
Native Checkout's functionality is provided by the VivaPayments.js file. Add a reference to your page
using the following script tag: 
```
<script type="text/javascript" src="https://www.vivapayments.com/web/checkout/v2/js"></script>
```
It is highly recommended to directly reference the .js file to your page, as shown above, instead of
bundling it with the rest of your .js source code. This provides a guarantee that you will always have the latest
version of Native Checkout.

### Initialize Native Checkout
Initialize Native Checkout by calling the `setup()` method:
```
VivaPayments.cards.setup({
  authToken:  'your_access_token',
  amount:     1000  
});
```

#### Required Parameters
`authToken`: the access token issued by the Viva Payments Identity Server

`amount`: the amount in the currency's minor unit of measurement (e.g. cents for Euro)

#### Optional Parameters
`installmentsHandler(maxInstallments)`: a callback function triggered everytime a card supports installments. Indicates the maximum number of installments that a client may select. Note that installments support is limited to credit cards **issued by Greek banks only**.

`baseURL`: the base Viva Payments API host url. Defaults to the production host https://www.vivapayments.com.
For your first integration with Native Checkout, please use https://demo.vivapayments.com.

`cardHolderAuthOptions`: options for initiating a card holder authentication session (3DSecure).

`cardHolderAuthOptions.cardHolderAuthPlaceholderId`: the HTML element Id which will act as a placeholder when
rendering the cardholder's authentication page. It is highly recommended to use a pop up window as a placeholder of at least **400x400 pixels** size.

`cardHolderAuthOptions.cardHolderAuthInitiated`: a function that will be called when the cardholder's authentication page is rendered.

`cardHolderAuthOptions.cardHolderAuthFinished`: a function that will be called when the cardholder's authentication session has completed.

### Request a charge token
By now, you should have a fully working checkout form, with support for **charge token** requests. A **charge token**
contains all the necessary cardholder information (including the 3D Secure authentication result) to complete a payment.
To request a charge token, simply call the `requestToken` method as indicated below:
```
VivaPayments.cards.requestToken({
  installments: 10
}).done(function (responseData) {
  console.log(`Here is the charge token: ${responseData.chargeToken}`);
});
```

Note that the `installments` number parameter should be passed manually, since the number of installments selected by the cardholder is not 
available in the context of Native Checkout.

### Complete the payment
After retrieving the charge token you can proceed to the creation of a new order (necessary step to perform
the payment transaction).
Create an order by making a POST request to the [CreateOrder endpoint](https://github.com/VivaPayments/API/wiki/CreateOrder).
The response contains an order code. 

Use the order along with the chargeToken stored into your form's data as shown [here](https://github.com/VivaPayments/API/blob/master/NativeCheckoutV2/NativeCheckoutV2/NativeCheckoutV2/Controllers/HomeController.cs#L129-L165)
to submit the final charge request.

[Read more](https://github.com/VivaPayments/API/wiki/Native-Checkout#call-the-api-to-securely-process-the-payment)




# 3DSecure via the Viva Payments Acquiring API
In the background, Native Checkout uses the Viva Payments Acquiring API to request charge tokens and to perform 3DSecure cardholder authentication. For native applications -not using a browser- the
same functionality can be achieved by making API calls directly to the Viva Payments Acquiring API endpoints.
A browser though, is required for displaying the card issuer's authentication window to the user.

Custom integrations must be able to **make HTTP calls directly** to the Viva Payments Acquiring API
from the user's environment. Cardholder details, such as card numbers or the card's verification value
(CVV) **must not be transmitted to any endpoint** other than those provided by Viva Payments, 
in order to ensure that your implementation remains compliant with PCI-DSS standards.

To retrieve a charge token with your own checkout implementation, simply make an HTTP POST request to
the `chargetoken` endpoint as shown below:

### POST /acquiring/v1/chargetokens
Request parameters
```
{
    Cvc: "111",
    Amount: 1000,
    Number: "4016000000040000012",
    Holdername: "John Doe",
    ExpirationYear: 2030,
    ExpirationMonth: 10,
    SessionRedirectUrl: "my_own_url_endpoint"
}
```

If your request was successful, a JSON response containing
the charge token and the HTML code necessary
to perform cardholder authentication, is returned (assuming the card is 3D Secure enrolled).

Response parameters
```
{
    chargeToken: "ctok_8HilSiRzf-6SMEWiL2uRC3XwVlA",
    redirectToACSForm: "<html><head></head><body>Hey there! Don't
      forget to render me!</body></html>"
}
```

When the `redirectToACSForm` HTML code is rendered, the **authenticaton session** is initiated; the user is redirected to his/her issuing bank's page to authenticate before continuing with the transaction.

After completing the authentication session, the user is redirected to the url defined in the `sessionRedirectUrl` parameter. The redirection signals the end of the authentication session. The final charge to the user's card is applied
when the charge token is submitted.
