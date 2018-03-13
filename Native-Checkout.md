## Your branding, our security.


Create a custom payment form with Native Checkout, so that your customers never leave your page in their checkout flow. This implementation fully limits your PCI-DSS scope, since sensitive data, such as card details, never reach your server.

Read the step-by-step guide below to build your first Native Checkout flow.

## Prerequisites 
The Native Checkout Flow only works over HTTPS. Before starting, make sure your website has an active and valid SSL certificate.


***


### Obtain Public Key and Enable Native Checkout from your Merchant Account
0. [Sign up for a merchant account (it's free and instant)](https://members.vivawallet.com/en-us/signup) if you don't already have one.
1. Sign in to your merchant account.
2. Navigate to _**Settings -> API Access**_. 
3. Tick the _**Enable Native/Pay with Viva Wallet Checkout**_ checkbox to generate your Public Key



![dashboard_api_access_screenshot](http://i67.tinypic.com/25s4rja.png)


***


### Create a Payment Source to Use with your Native Checkout Flow

1. Navigate to _**Accept Payments -> Payment Sources**_ and 
2. Click to _**Create a New Website/App**_


![create_payment_source](http://i63.tinypic.com/2hekcya.jpg)


3. Select the _**Native/Pay with Viva Wallet Checkout**_ radio button
4. Choose the _**Wallet**_ to which you'd like the payments completed in this Native Checkout Flow to be transferred. 
5. Fill in the **Domain Name** where your Native Checkout Flow will live, without the protocol. i.e. use domain.com, not http://domain.com
6. Give your Payment Source a name so you can recognize it in your reports.



![create_payment_source2](http://i68.tinypic.com/293dro5.jpg)



> You can edit the linked Wallet to a Payment Source later. 

>Creating or modifying a Payment Source will change its status to pending, requiring approval from our team, in order to ensure the Payment Source meets our Security and Compliance standards.

Having trouble getting your Payment Source approved? [Read more.](https://support.vivawallet.com/hc/en-us/articles/200782842-Can-I-integrate-the-Viva-API-to-multiple-e-shops-that-belong-to-the-same-company-) 


***


## Build your custom payment form
The following example is a typical payment form that you can easily build with an HTML editor:

```html
<form action="" method="POST" id="payment-form">
	<div class="form-row">
	<label>
		<span>Cardholder Name</span>
		<input type="text" size="20" name="txtCardHolder" autocomplete="off" data-vp="cardholder"/>
	</label>
	</div>

	<div class="form-row">
	<label>
		<span>Card Number</span>
		<input type="text" size="20" name="txtCardNumber" autocomplete="off" data-vp="cardnumber"/>
	</label>
	</div>

	<div class="form-row">
	<label>
		<span>CVV</span>
		<input type="text" name="txtCVV" size="4" autocomplete="off" data-vp="cvv"/>
	</label>
	</div>

	<div class="form-row">
	<label>
		<span>Expiration (MM/YYYY)</span>
		<input type="text" size="2" name="txtMonth" autocomplete="off" data-vp="month"/>
	</label>
	<span> / </span>
	<input type="text" size="4" name="txtYear" autocomplete="off" data-vp="year"/>
	</div>

	<div class="form-row">
		<label>
			<span>Installments</span>
			<select id="drpInstallments" name="drpInstallments" style="display:none"></select>
		</label>
	</div>

	<input type="hidden" name="OrderId" value="146228" /> <!--Custom Field-->
	<input type="hidden" id="hidToken" name="hidToken" /> <!--Hidden Field to hold the Generated Token-->
	<input type="button" id="submit" value="Submit Payment" />
</form>
```

### Input Fields

The ```name``` attribute of the HTML element is used to remove all the sensitive card details (__number__, __expiration month__, __expiration year__ and __CVV__) before the submission of the form, limiting your PCI Scope.

By doing this, we ensure that no sensitive cardholder data is processed or stored by the merchant, removing completely the need for complex PCI-DSS Compliance implementation on your part.  

If you omit any of the above mentioned fields, the Native Checkout process will NOT complete and you will receive an error. 

The ```data-vp``` attribute instructs Viva Payments to encrypt and securely transmit card data to our servers and return a special single-use token, which you can use for completing the payment.

Make sure to omit the __data-vp__ attribute for your custom fields. The field _orderId_ in the example above demonstrates this use.

The select field _drpInstallments_ makes use of the Installments functionality that is described later on.

### Include jQuery in the ```<head>``` section of your website

```html
<script type="text/javascript" src="/scripts/jQuery/jquery-latest.min.js"></script>
```

> It is highly recommended to always use the latest stable available version of jQuery, which maximizes browser and platform compatibility.


> Avoid referencing directly jQuery from an online third-party source. It is a bad practice, security wise, and may yield complicated and unpredicted problems in the future. It is always best to download the latest stable minified jQuery version and host it in your site.

> If you do choose to use an online reference, make sure it is securely hosted (over https not http) or else your client’s browser will fire security alerts.

### Include the Native Checkout script in the ```<head>``` section of your website
```html
<script type="text/javascript" src="https://www.vivapayments.com/web/checkout/js"></script>
```

### Initialize the process by calling the cards.setup() method once the document is fully loaded (e.g. on $(document).ready())

```html
<script type="text/javascript">
$(document).ready(function (){
       VivaPayments.cards.setup({
        	publicKey: 'ujYKFkdV15qW9xFn0BDIuiqCHnejspL5GLnxr4QK484=',
        	baseURL: 'https://demo.vivapayments.com',
        	cardTokenHandler: function (response) {
            		if (!response.Error) {
            			$('#hidToken').val(response.Token);
            			$('#payment-form').submit();
            		}
            		else
            			alert(response.Error);
        	},
        	installmentsHandler: function (response) {
            		if (!response.Error) {
            	       		if (response.MaxInstallments == 0)
            	       			return;
            	       		$('#drpInstallments').show();
            	       		for(i=1; i<=response.MaxInstallments; i++){
            	       			$('#drpInstallments').append($("<option>").val(i).text(i));
            	       		}
            		}
            		else
            			alert(response.Error);
        	}
       });
});
</script>
```

Use the [Public Key you got here](https://github.com/VivaPayments/API/wiki/Native-Checkout/_edit#obtain-public-key--enable-native-checkout-from-your-merchant-account) and set it as __publicKey__ property in your HTML.
Use the __baseURL__ property (optional) to target either demo or production environment. If omitted, production environment is assumed.

Native Checkout fires two events:

•	Token Creation event (your handler is set in property __cardTokenHandler__), which gives you the generated token. The example above, sets the generated token in the hidden field _token_ and then submits the form.

•	Installments check event (optional, your handler is set in property __installmentsHandler__), which fires each time a user types his credit card and a check for supported installments is carried out. Response contains the maximum allowed installments for the user’s card. The example above uses the MaxInstallments property to set the values of a dropdown _drpInstallments_. 

### Add a button to your form that requests a token
The button should not submit the form, but call the requestToken() method instead.  
You can handle the form submission in the __cardTokenHandler__ as shown in Step 6.

```html
<input type="button" id="submit" value="Submit" onclick="VivaPayments.cards.requestToken();" />
```

### Call the API to securely process the payment
By now, you should have received the form server side, with the generated token along with all the additional clear text fields you added to the form. All you need to do now is call Viva Payments’ API to create an Order and charge the card by passing the token, amount and a secure approved source (created in step 2). If you choose to enable installments, you can pass the user selected installments count to the charge card. A guide and samples are available in section #2 (Server Side).

### Full Sample

The server-side part of your checkout page, should receive the above fields and post to Viva Payments’s API the encrypted data as follows (example in asp.net c# webforms)

```html
<%@ Page Language="C#" AutoEventWireup="true" CodeFile="Default.aspx.cs" Inherits="_Default" EnableEventValidation="false"%>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
    <title></title>
    <script type="text/javascript" src="Scripts/jquery-1.7.1.min.js"></script>
    <script type="text/javascript" src="https://demo.vivapayments.com/web/checkout/js"></script>
</head>
<body>
    <form id="paymentform" runat="server">
        CardHolder's name:
        <asp:TextBox ID="txtCardHolder" runat="server" data-vp="cardholder" Text="test"></asp:TextBox><br />
        CardNumber:
        <asp:TextBox ID="txtCardNumber" runat="server" data-vp="cardnumber" MaxLength="16"></asp:TextBox><br />
        <div id="divInstallments" style="display:none">
            Installments: <asp:DropDownList ID="drpInstallments" runat="server"></asp:DropDownList>
        </div>
        CVV:
        <asp:TextBox ID="txtCVV" runat="server" data-vp="cvv"></asp:TextBox><br />
        Expiration Month:
        <asp:TextBox ID="txtExpMonth" runat="server" data-vp="month"></asp:TextBox><br />
        Expiration Year:
        <asp:TextBox ID="txtExpYear" runat="server" data-vp="year"></asp:TextBox><br />
        <asp:HiddenField ID="hidToken" runat="server" />
        <asp:Button ID="btnSubmit" runat="server" text="Submit" OnClientClick="VivaPayments.cards.requestToken();return false;" />
    </form>
    <script type="text/javascript">
        $(document).ready(function () {
            if ($('#paymentform').length)
                VivaPayments.cards.setup({
                    publicKey: 'u3a1fcKsxynRZwY8zb++1utUYr1vjdGW6okiEX0pJBc=',
                    baseURL: 'http://demo.vivapayments.com/',
                    cardTokenHandler: function (response) {
                        if (!response.Error) {
                            $('#hidToken').val(response.Token);
                            $('#paymentform').submit();
                        }
                        else
                            alert(response.Error);
                    },
                    installmentsHandler: function (response) {
                        if (!response.Error) {
                            if (response.MaxInstallments == 0) {
                                $('#drpInstallments').empty();
                                $('#divInstallments').hide();
                                return;
                            }
                        
                            $('#divInstallments').show();
                            for (i = 1; i <= response.MaxInstallments; i++) {
                                $('#drpInstallments').append($("<option>").val(i).text(i));
                            }
                        }
                        else
                            alert(response.Error);
                    }
                });
        });
    </script>

</body>
</html>
```

```c#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;
using System.Web.UI;
using System.Web.UI.WebControls;
using RestSharp;

public partial class _Default : System.Web.UI.Page 
{
    private Guid _MerchantId = new Guid("90DDA476-CF7C-4CFD-A9CB-23DFE11F131E");
    private string _ApiKey = "XXXXXX";
    private string _BaseApiUrl = "https://demo.vivapayments.com";
    private string _PaymentsUrl = "/api/transactions";
    private string _PaymentsCreateOrderUrl = "/api/orders";

    protected void Page_Load(object sender, EventArgs e)
    {
        if (Request.HttpMethod == "POST") {

            var _orderCode = CreateOrder(10000);    //CALL TO CREATE AN ORDER. IF AN ORDER CODE ALREADY EXISTS FROM A PREVIOUS STEP, USE THAT ONE INSTEAD

            var cl = new RestClient(_BaseApiUrl);
            cl.Authenticator = new HttpBasicAuthenticator(
                                    _MerchantId.ToString(),
                                    _ApiKey);

            var req = new RestRequest(_PaymentsUrl, Method.POST);
            req.RequestFormat = DataFormat.Json;
            req.AddBody(new {
                OrderCode = _orderCode,
                SourceCode = "Default",             //MAKE SURE THIS IS A SOURCE OF TYPE NATIVE/SIMPLE 
                CreditCard = new {
                    Token = hidToken.Value.ToString()
                }
            });
            
            paymentform.Visible = false;

            var res = cl.Execute<TransactionResult>(req);
            if (res.Data != null && res.Data.ErrorCode == 0 && res.Data.StatusId == "F") {
                Response.Write(String.Format(
                    "Transaction was successful. TransactionId is {0}",
                    res.Data.TransactionId));
            }
            else{
                Response.Write(String.Format(
                    "Transaction failed. Error code was {0}",
                    res.Data.ErrorCode));
            }
            
        }
    }

    private long CreateOrder(long amount)
    {
        var cl = new RestClient(_BaseApiUrl);
        cl.Authenticator = new HttpBasicAuthenticator(
                                _MerchantId.ToString(), 
                                _ApiKey);

        var req = new RestRequest(_PaymentsCreateOrderUrl, Method.POST);

        req.AddObject(new {
            Amount = 100,    // Amount is in cents
            SourceCode = "Default"
        });
                
        var res = cl.Execute<OrderResult>(req);

        if (res.Data != null && res.Data.ErrorCode == 0) {
            return res.Data.OrderCode;
        }
        else
            return 0;
    }

    public class OrderResult
    {
        public long OrderCode { get; set; }
        public int ErrorCode { get; set; }
        public string ErrorText { get; set; }
        public DateTime TimeStamp { get; set; }

    }

    public class TransactionResult
    {
        public string StatusId { get; set; }
        public Guid TransactionId { get; set; }
        public int ErrorCode { get; set; }
        public string ErrorText { get; set; }
        public DateTime TimeStamp { get; set; }
    }

}
```

The above sample receives the token along with all the clear text fields posted by the form.
An order is created and a call to charge the card (given the token) takes place.
The __StatusId__ returned from the charge call is documented in the __GetTransactions__ section of the Wiki (https://github.com/VivaPayments/API/wiki/GetTransactions)

__Note__ If you have created the OrderCode in a previous step of your checkout process, you can skip the __[CreateOrder](https://github.com/VivaPayments/API/wiki/Orders:-CreateOrder)__ call.


You can view/clone the full working sample C# project [here](https://github.com/VivaPayments/API).


***


## Miscellaneous

### Security

The payments facilitated by our infrastructure are transmitted and processed using client-side encryption at all communications. Additionally we use [PCI-PTS](https://www.pcisecuritystandards.org/assessors_and_solutions/pin_transaction_devices) & [FIPS 140-2 level 3](https://csrc.nist.gov/Projects/Cryptographic-Module-Validation-Program/Validated-Modules) certified payment hardware security modules (HSMs), to perform key, card & PIN related cryptographic operations for the processing & storage of the cardholder data.

### Tokenization - PCI-DSS Level 1 Compliant

Card data is encrypted on the browser using industry best practices for protecting the user, relying on session isolation and TLS v1.2 cryptography - which in turn ensures unique keys per session with proof from replay attacks & man-in-the-middle attacks in the communications. The card tokenization process involves encryption of cardholder data under HSM-encrypted keys and association with unique-index reference to the card and authenticated API for the decryption

### 3-D Secure

If you wish to implement 3-D Secure support for Native Checkout Flow or just know more about the protocol please read our introduction and implementation guide.

### Browser support

The SDK uses XMLHttpRequest and CORS which is supported by all modern browsers.

The current SDK has been tested successfully with:

* Firefox 35+
* Chrome 31+
* Chrome for Android 41+
* Opera 27+
* Safari 6.1+ (incl. iPhone 4S with iOS 6)
* IE 10+ (incl. Windows Phone)
It probably works just fine on much older versions of Chrome, Firefox and Opera even though we have not tested that.

If you have issues with an environment or need specific support for a browser, please just open an issue and we will have a look.