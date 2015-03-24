#Integrating "Pay with Viva Wallet"
Viva Wallet provides your users with a streamlined, mobile-ready payment experience that is constantly improving. It allows you to integrate in as little as a single line of client-side code. As new features are released, we’ll automatically roll them out to your existing integration, so that you’ll always be using our latest technology without needing to change a thing.<br />
<br />
## STEP 1: DISPLAYING THE ‘PAY WITH VIVA WALLET’ BUTTON

Adding the following `<script>` tag inside your `<form>`, instantly renders our ‘Pay with Viva Wallet’ button.  

![image](https://cloud.githubusercontent.com/assets/2462587/6775811/6878b810-d13f-11e4-8e8f-6ae28b44aabb.png)

When a user clicks the button and completes payment, we will submit your form with a __vivaWalletToken__ along with any other `<input>` tags in your form.

```html

<script src="https://code.jquery.com/jquery-1.11.2.min.js"></script>
<script src="https://demo.vivapayments.com/web/checkout/js"></script>
<form id="myform" action="/checkout " method="post">
<button type="button"
data-vp-publickey="ujYKFkdV15qW9xFn0BDIuiqCHnejspL5GLnxr4QK484="
data-vp-amount="1000"
data-vp-description="My product">
</button>
</form>

```

The code above __does not create charges__ – it only creates a token. The token has to be used for making the actual charge on your server.<br />
<br />
	
### Received Parameters
These parameters will be submitted to your form’s action endpoint, along with any other `<input>` fields in the form once the process is complete.

<table>
<tr><td>Parameter</td><td>Description</td>
<tr><td>vivaWalletToken	</td><td>The value of the token you have to use in order to charge your customer.</td>
</tr>
</table>
	
### Configuration Options
__Required__

<table>
<tr><td>Option</td><td>Description</td>
<tr><td>data-vp-publickey</td><td>Your (demo or live) public key, available in your merchant profile. Please note that this is your publishable key, not the ‘API key’ you use for making server side calls to the Viva Payments API.</td></tr>
<tr><td>data-vp-amount</td><td>The amount in you wish to charge. Note that the amount here is entered in cents (ie to charge your customer 20,00 Euros you should enter the value “2000”)</td>
</table>	

__Highly recommended__
<table>
<tr><td>Option</td><td>Description</td>
<tr><td>data-vp-description</td><td>A friendly description for your customer to see.</td></tr>
<tr><td>data-vp-merchantref</td><td>This is a reference ID that will later help you easily identify the payment. It can be your purchase order code or something similar.</td></tr>
<tr><td>data-vp-culture</td><td>The culture/language in which the interface is displayed to the user. Default value ‘el-GR’ for Greek. Also available ‘en-US’ for US English.</td></tr>
</table>	
	
__Optional__
<table>
<tr><td>Option</td><td>Description</td>
<tr><td>data-vp-customersurname</td><td>Your customer’s surname. If provided, it will be already filled in where appropriate.</td></tr>
<tr><td>data-vp-customerfirstname</td><td>Your customer’s first name. If provided, it will be already filled in where appropriate.</td></tr>
<tr><td>data-vp-customeremail</td><td>Your customer’s e-mail address. If provided, it will be already filled in where appropriate.</td></tr>
<tr><td>data-vp-currency</td><td>Only available to merchants that support multiple currencies	The currency of the amount (3 digit ISO code). The default is 978 (for EUR).</td></tr>
</table>
	 
<br />
A typical ‘Pay with Viva Wallet’ pop-up window is displayed below:<br /><br /> 
![image](https://cloud.githubusercontent.com/assets/2462587/6775838/a58ea5ac-d13f-11e4-8af0-8786840c0ffa.png)

## STEP 2: MAKING THE CHARGE
Having the token on your server, you can now proceed with actually charging your customer. This can be achieved by making a single API call to ‘/api/transactions/simple’ as described in the C# example below.<br />
Note that `a token can only be used once`. Making a subsequent charge requires a new token.

```c#
public class TransactionResult
{
    public int ErrorCode { get; set; }
    public string ErrorText { get; set; }
    public decimal Amount { get; set; }
    public Guid TransactionId { get; set; }
}

public async Task<TransactionResult> ChargeAsync(string merchantId,
    string apiKey, string vivaWalletToken)
{
    var cl = new RestClient("http://demo.vivapayments.com/api/") {
        Authenticator = new HttpBasicAuthenticator(merchantId, apiKey)
    };
    var request = new RestRequest("transactions", Method.POST) {
        RequestFormat = DataFormat.Json
    };

    request.AddParameter("PaymentToken", vivaWalletToken);

    var response = await cl.ExecuteTaskAsync<TransactionResult>(request);

    return response.ResponseStatus == ResponseStatus.Completed &&
        response.StatusCode == System.Net.HttpStatusCode.OK ? response.Data : null;
}


```

That was it! If the call above succeeds, without throwing an error, your customer was successfully charged.<br />


## Other functions supported via the API
No matter what your platform may be or which integration method you choose, you may need to perform some additional operations concerning transactions. Examples for such operations are Verifying the successful execution of a payment, Cancellation of an Order or Transaction etc.<br />
Viva Payments offers some API calls to assist you with these operations:<br />
> GET [/api/transactions/{id}](wiki/GetTransactions) - Get all details for a specific transaction, or for all transactions of a given date.  
> DELETE [/api/Orders/{id}](wiki/CancelOrder) - Cancel a previously created order.  
> POST [/api/transactions/{id}](wiki/CreateRecurringTransaction) - Make a recurring payment, or capture an authorised transaction  
> DELETE [/api/transactions/{id}](wiki/CancelTransaction) - Cancel or refund a payment.

## Webhooks
Viva Payments also supports Webhooks, a simple and powerful solution that allows you to receive notifications each time a specific event takes place.<br />
You can find more about Viva Payments’ Webhooks [here](Webhooks)