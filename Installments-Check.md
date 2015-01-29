Installments Check is an API Call that allows you to obtain info on the maximum installments a card bin supports.
<br />The api calls is a GET operation to action

> __GET__ /api/cards/installments

The following parameters are needed:<br />
a. __Authorization__. Passed via Header. The standard authentication header consisting of your MerchantId and Api Key. [More info](https://github.com/VivaPayments/API/wiki#authentication)<br />
b. __CardNumber__. Passed via Header. The card number you want to check (minimum 6 digits or an error 400 is returned)<br />

__Note:__<br />
You don't need to provide the full number of the card. Installments support are always bin based, so the first 6 to 8 digits of the card are enough.

A successful Installments Check call results in __a response status 200__ along with an object of the following type
```c#
{
	int MaxInstallments;
}
```

__Sample response__

```json
{
	"MaxInstallments": 36
}