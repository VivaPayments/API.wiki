Minimise customer serving times by integrating your cash register or ordering application with your Viva Wallet terminal.

Integration allows an application to initiate transactions on a Viva Wallet terminal and get informed on the result.

# How it works
Viva Wallet terminals can receive requests for initiating transactions from any device connected to the same local wired or wireless IP network.

Communication with the terminal is done through a simple TCP/IP connection, so to implement the integration, basic knowledge of socket programming is required.

Messages exchanged between the application and the terminal take the form of simple strings containing information elements separated by a simple separator character.

# Requirements & limitations
Assuming that the terminal is active on a specific merchant, the following requirements apply:

* Terminal models supported - Any D200, S800 or S900 Prolin terminal with a software version 4.13 or later. Any A80 or A920 Android terminal with a software version 1.6.0 or later.

* The merchant account must be configured for ERP/ECR support - Check the settings menu of the terminal. If ERP/ECR setting is present the account is appropriately configured. If not, get in touch with our customer service to configure the account. 

* The ERP/ECR support must be enabled on the terminal - Navigate to terminal menu called Settings to enable the ERP/ECR setting. Note that the default port where the terminal listens for client requests is 8080. The ERP/ECR support setting allows you to configure another port.

When the gets enabled the terminal displays on screen the IP address and the listening port number. We strongly advise to configure the terminal with a static IP address, to ensure that the client application will always be able to connect to the terminal. To avoid situations like this, upon feature enabling the terminal displays a warning if the address is configured via DHCP.

# Transaction flow

![](https://www.vivawallet.com/wp-content/uploads/2019/02/image2019-2-1_13-28-44.png)

# Messages

Transactions are initiated with a _txRequest_ message. The terminal responds with a _txReady_ to indicate readiness for card presentment.

The result of card presentment process is returned to the application with a _txResponse_ message.

Overall the following messages are available.

* A _txSaleRequest_ originating from the application to initiate a request for a new Sale transaction
* A _txCancelRequest_ originating from the application to initiate a request for a Cancel transaction
* A _txReady_ originating from the terminal to indicate that the terminal is ready for card presentment.
* A _txSaleResponse_ originating from the terminal to return the result of a sale transaction.
* A _txCancelResponse_ originating from the terminal to return the result of a cancel transaction.

