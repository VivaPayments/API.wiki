# Using Native Checkout 

Native Checkout allows you to create a custom payment form, so that your customers never leave your page for making a card payment. This process is fully PCI-DSS compliant, as sensitive card data never reach your server.

__Note__ Native Checkout, only allows you to accept card payments from a customer. You are therefore missing out on the Cash, Pay@Home and VivaWallet alternatives. To give additional payment options to your customers, we recommend using the ‘[Redirect](Redirect-Checkout)’ method instead.

This little tutorial will help you understand how Native Checkout works, and guide you through the process of creating your own forms and making successful card charges.

### Step 1 – Configure your profile for Native Checkout
Sign in to your merchant profile, navigate to _Settings_ > _API Access_ > _General_ and enable __Native/Simple Checkout__. A public key will be assigned to your account, which will be used later on.

### Step 2 - Add a secure source to use with Native Checkout service
Navigate to _Sales_ > _Payment Sources_ and add a new __Website/App source__. Select __Native/Simple Checkout__ for _Integration Method_ and fill in the required fields. Be aware that you can only select the HTTPS protocol for your Native Checkout pages. This means that a valid certificate for your website is required.

__Note__
Always remember to allow a few days before using newly created/modified sources on the production environment. This is because every source has to be approved by our team according to security and compliance standards.

### Step 3 - Build your custom payment form
The following example is a typical payment form that you can easily build with an HTML editor:

```html
<form action="" method="POST" id="payment-form">
	<div class="form-row">
	<label>
		<span>Cardholder Name</span>
		<input type="text" size="20" name=”txtCardHolder” autocomplete="off" data-vp="cardholder"/>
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

“Name” attribute for Input fields representing sensitive card data (__number__, __expiration month__, __expiration year__ and __CVV__) are removed before form submission. This is important because it prevents sensitive information from reaching your server when the form is submitted. By doing this, we ensure that no sensitive cardholder data is processed or stored by the merchant, hence no need for complex PCI compliance implementation from your part.  
If you omit any of the above mentioned fields, the Native Checkout process will NOT complete and you will receive an error. Notice that these fields, have a special ‘data-vp’ attribute. This instructs Viva Payments to securely transmit card data to our servers and return a special single-use token, which you can use for completing the payment.

You can add additional fields for your own use, by omitting the __data-vp__ attribute. The field _orderId_ demonstrates this use in the sample above.

The select field _drpInstallments_ makes use of the Installments functionality that is described later on.

### Step 4 - Add a reference to jQuery in the ```<head>``` section of your site
Native Checkout process makes use of a few very basic jQuery commands and so almost any jQuery version is compatible. It is highly recommended though, to always use the latest stable available version, which maximizes browser and platform compatibility.

```html
<script type="text/javascript" src="/scripts/jQuery/jquery-latest.min.js"></script>
```

__Note__
Avoid referencing directly jQuery from an online third-party source. It is a bad practice, security wise, and may yield complicated and unpredicted problems in the future. It is always best to download the latest stable minified jQuery version and host it in your site.
If you do choose to use an online reference, make sure it is securely hosted (over https not http) or else your client’s browser will fire security alerts.

### Step 5 - Add a reference to the Native Checkout script in the ```<head>``` section of your site
```html
<script type="text/javascript" src="https://www.vivapayments.com/web/checkout/js"></script>
```

### Step 6 - Initialize the process by calling the cards.setup() method once the document is fully loaded (e.g. on $(document).ready())

```html
<script type="text/javascript">
$(document).ready(function (){
       VivaPayments.cards.setup({
        	publicKey: 'ujYKFkdV15qW9xFn0BDIuiqCHnejspL5GLnxr4QK484=',
        	baseURL: 'http://demo.vivapayments.com',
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

__Notes__

Use the public key you get from step 1 to fill in the __publicKey__ property.
Use the __baseURL__ property (optional) to target either demo or production environment. If omitted, production environment is assumed.

Native Checkout fires two events:

•	Token Creation event (your handler is set in property __cardTokenHandler__), which gives you the generated token. The example above, sets the generated token in the hidden field _token_ and then submits the form.

•	Installments check event (optional, your handler is set in property __installmentsHandler__), which fires each time a user types his credit card and a check for supported installments is carried out. Response contains the maximum allowed installments for the user’s card. The example above uses the MaxInstallments property to set the values of a dropdown _drpInstallments_. 

### Step 7 – Add a button to your form that requests a token
The button should not submit the form, but call the requestToken() method instead.  
You can handle the form submission in the __cardTokenHandler__ as shown in Step 6.

```html
<input type="button" id="submit" value="Submit" onclick="VivaPayments.cards.requestToken();" />
```

### Step 8 – Call the API to securely process the payment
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
    <script type="text/javascript" src="http://demo.vivapayments.com/web/checkout/js"></script>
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
    private string _BaseApiUrl = "http://demo.vivapayments.com";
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


You can view/clone the full working sample c# project [here](https://github.com/VivaPayments/API).