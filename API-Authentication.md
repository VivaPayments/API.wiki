The API uses basic HTTP Authentication over SSL, so every request should include a standard Authorization header with the following:

* **Username** : Your unique MerchantId accessible from your profile.  
It can be found in the web self care environment by following _Settings_ > _API Access_<br />
_Note_: You can create unlimited demo accounts at [http://demo.vivapayments.com](http://demo.vivapayments.com)  

* **Password** : Your transaction password (also known as __API Key__), is defined in your profile. This is different from the password you use to access your account from the VivaPayments website.  
It can be found in the web self care environment by following _Settings_ > _API Access_<br />
_Note_: For the demo environment, you are required to set a new transaction password in your demo profile

You can view working examples for passing the Authorization header in the [__samples__](../../)