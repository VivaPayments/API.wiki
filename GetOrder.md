In order to retrieve information about a specific order, you can use the GetOrder API method.

## Request Information

> GET /api/Orders/{OrderCode}

<br />
__Authentication__: Standard API Authentication is used. [__More info__](API-Authentication)

<br/>
__Parameters__
* __OrderCode__ ( long ): The OrderCode you wish to retrieve information for

## Response Information

__Properties__
* __OrderCode__ ( long ): The OrderCode you asked information for
* __SourceCode__ ( string ): The Sourcecode that is related to this Order
* __Tags__ ( string[] ): An array containing all related tags 
* __RequestLang__ ( string ): The ISO formatted Request language
* __MerchantTrns__ ( string ): The related MerchantTrns
* __CustomerTrns__ ( string ): The related CustomerTrns
* __RequestAmount__ ( decimal ): The Request Amount of the Order
* __ExpirationDate__ ( datetime ): The exact date and time the Order expires at
* __StateId__ ( byte ): The state of the order. Possible values are  0 (Pending), 1 (Expired), 2 (Canceled), 3 (Paid)

## Sample Request

> GET /api/Orders/395812172609

## Sample Response

```json
{
  "OrderCode": 395812172609,
  "SourceCode": "Default",
  "Tags": [],
  "RequestLang": "el-GR",
  "MerchantTrns": null,
  "CustomerTrns": null,
  "RequestAmount": 100,
  "ExpirationDate": "2015-07-08T00:13:03.243",
  "StateId": 3
}
```