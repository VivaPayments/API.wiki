Payment Sources allow you to group your sales into meaningful groups. 
They can be managed through Web Self Care environment, by logging in with your merchant profile ( _Accept Payments_ > _Payment Sources_ ). <br />

In order to add a source through the API you can use the AddSource method.

##Request Information

> POST /api/Sources

<br />
* ** Authentication** : Standard API Authentication is used. [_More info_]([API Authentication][https://github.com/VivaPayments/API/wiki/API-Authentication](API authentication)

<br/>
__Parameters__
* __Name__ ( string ): A meaningful name that will help you identify the source in Web Self Care environment
* __SourceCode__ ( string ): A unique code that is exchanged between your application and the API
* __Domain__ ( string ): The primary domain of your site. You should __NOT__ enter protocol information (http/https) or paths. For example `www.domain.com` is a valid value for this property. `http://www.domain.gr` or `www.domain.com/site` are not.
* __IsSecure__ ( boolean ): A value of true indicates that your site's protocol is https. 
* __PathFail__ ( string ): The relative path url your client will end up to, after a failed transaction
* __PathSuccess__ ( string ): The relative path url your client will end up to, after a successful transaction

##Response Information

Response http status, as usual, indicates the successful source creation or not (status 200 = OK).

__NOTE:__ Approval rules hold for this API call too. A source with a new domain will require approval (1-2 days). Any source that uses a domain already approved will be automatically approved.

##Sample Request

```json
{
   "Name": "Site 1",
   "Domain": "www.domain.com",
   "IsSecure": true,
   "PathFail": "site/failure.aspx",
   "PathSuccess": "site/success.aspx",
   "SourceCode": "site1"
}
```

The above call will result in a a source with the following success/fail urls:
https://www.domain.com/site/failure.aspx
https://www.domain.com/site/success.aspx