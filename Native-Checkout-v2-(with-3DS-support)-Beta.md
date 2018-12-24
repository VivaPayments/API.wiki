# Native Checkout v2.0 with 3DS support (BETA)

Native Checkout has been updated to provide stronger security for both the cardholder and the Merchant.
Version 2.0 is not backwards compatible as it introduces a new Promise based API.

## Client authentication via the Viva Payments Identity Server
Authentication with the use of `PublicKey` parameter is no longer supported in Native Checkout v2.0.
Instead, authentication is performed wit the use of [**access tokens**](https://www.oauth.com/oauth2-servers/access-tokens/), issued to clients by the Viva Payments Identity Server.
Retrieving an access token with the use of predefined client credentials is a simple procedure that requires an [ HTTP call](https://github.com/VivaPayments/API/blob/master/NativeCheckoutV2/NativeCheckoutV2/NativeCheckoutV2/Controllers/HomeController.cs#L173-L186) to the token endpoint. In order to retrieve the access token in a secure manner and 
avoid exposure of the ClientId and secret, it is highly recommended to use a back channel (a server side call).
When the access token has been successfully retrieved, it has to be set to the Native Checkout `authToken` 
initialization parameter.

## Native Checkout v2.0 Setup
### Prerequisites
- JQuery v1.10 and above

### Decorating your HTML form with data-vp attributes
[Read more](https://github.com/VivaPayments/API/wiki/Native-Checkout#build-your-custom-payment-form)

### Add a reference to VivaPayments.js
Native Checkout's functionality is provided by the VivaPayments.js. Add a reference to your page
by adding the following script tag: 
```
<script type="text/javascript" src="https://www.vivapayments.com/web/checkout/v2/js"></script>
```
It is highly recommended to include the js file to your page, by directly referencing it, and not by
bundling it with the rest of your js source code. That way guarantees, that you will always have the latest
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
`installmentsHandler(maxInstallments)`: A callback function triggered everytime a card supports installments indicating the maximum number of installments that a client may select from. Note, that installments support is limited to credit cards **issued by Greek banks only**.

`baseURL`: the base Viva Payments API host url. Defaults to the production host https://www.vivapayments.com.
Use https://demo.vivapayments.com when integrating for the first time.

`cardHolderAuthOptions`: Options for initiating a card holder authentication session (3DSecure)

`cardHolderAuthOptions.cardHolderAuthPlaceholderId`: the HTML element Id which will act as a placeholder when
rendering the card holder's authentication page. It is highly recommended to use a pop up window as a placeholder with at least **400x400 pixels** size.

`cardHolderAuthOptions.cardHolderAuthInitiated`: a function that will be called when the card holder's authentication page is rendered.

`cardHolderAuthOptions.cardHolderAuthFinished`: a function that will be called when the card holder's authentication session has concluded.

### Request a charge token
By now, you should have a fully working checkout form, which enables you to request a **charge token**. A **charge token**
contains all necessary card holder's information (including the card holder's authentication result from 3D Secure) for completing a payment.
To request a charge token, simply call the `requestToken` method as indicated below:
```
VivaPayments.cards.requestToken({
  installments: 10
}).done(function (responseData) {
  console.log(`Here is the charge token: ${responseData.chargeToken}`);
});
```

Note that the `installments` number parameter should be passed manually since Native Checkout has no awareness of the number of installments selected by the cardholder.

### Complete the payment
By obtaining the charge token you can proceed to creating a new order, necessary to perform
the payment transaction.
Create an order by making a POST request to the [CreateOrder endpoint](https://github.com/VivaPayments/API/wiki/CreateOrder).


Perform the final charge by submitting the order code received from the previous call,
along with the chargeToken stored into your form's data as shown [here](https://github.com/VivaPayments/API/blob/master/NativeCheckoutV2/NativeCheckoutV2/NativeCheckoutV2/Controllers/HomeController.cs#L129-L165).

[Read more](https://github.com/VivaPayments/API/wiki/Native-Checkout#call-the-api-to-securely-process-the-payment)




# 3DSecure via the Viva Payments Acquiring API
Under the hood, Native Checkout uses the Viva Payments Acquiring API to request charge tokens and to perform cardholder authentication with 3DSecure. For native applications, which do not run into a browser, the
same functionality can be achieved by making API calls directly to the Viva Payments Acquiring API endpoints.
A browser though, is necessary for displaying the issuer's authentication window to the user.

Custom integrations must be able to **make HTTP calls directly** to the Viva Payments Acquiring API
from the user's environment. Cardholder's data, such as card number or card's verification value
(CVV) **must not be transmitted to any endpoint** other than those provided by Viva Payments, 
in order to ensure that your implementation does not fall into the PCI-DSS scope.

To retrieve a charge token with your own checkout implementation, simply an HTTP POST request to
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
the charge token and (if the card is 3DSecure enrolled) the HTML code necessary
to perform cardholder's authentication, is returned.

Response parameters
```
{
    chargeToken: "ctok_8HilSiRzf-6SMEWiL2uRC3XwVlA",
    redirectToACSForm: "<html><head></head><body>Hey there! Dont
      forget to render me !</body></html>"
}
```

When the `redirectToACSForm` HTML code is rendered, an **authenticaton session** will initiate the user will be redirected to his/her bank's page to authenticate and allow for the transaction to continue.

If the authentication session concludes, a redirection to the url
defined in `sessionRedirectUrl` parameter will occur, signaling the client
that the session has ended and that the transaction with the user's card can proceed.
The charge to the user's credit card is finally being applied
when the charge token retrieved earlier is submitted.
