GetWalletInfo gives info about a merchant's wallets, including their available and current balances.


## Request Information

> GET /api/Wallets

<br />
__Authentication__: Standard API Authentication is used. [__More info__](API-Authentication)

## Response Information

Response is an array of Wallets, with the following properties

* __WalletId__ ( long ): The WalletId assigned to the wallet
* __IsPrimary__ ( bool ): Indicates whether the wallet is the primary one
* __Amount__ ( decimal ): The balance of the wallet
* __Available__ ( decimal ): The available balance of the wallet
* __FriendlyName__ ( string ): The friendly name assigned
* __CurrencyCode__ ( int ): The 3 digit ISO formatted Currency Code corresponding to the wallet's currency

## Sample Request

> GET /api/Wallets

## Sample Response

```json
[
  {
    "WalletId": 285944672607,
    "IsPrimary": true,
    "Amount": 249590.2,
    "Available": 200100.0,
    "FriendlyName": "Primary",
    "CurrencyCode": "978"
  },
  {
    "WalletId": 839786772604,
    "IsPrimary": false,
    "Amount": 153700.5,
    "Available": 109180.0,
    "FriendlyName": "Misthodosies",
    "CurrencyCode": "978"
  }
]
```