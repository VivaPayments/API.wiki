Minimise customer serving times by integrating your cash register or ordering application with your Viva Wallet terminal.

Integration allows an application to initiate transactions on a Viva Wallet terminal and get informed on the result.

# How it works
Viva Wallet terminals can receive requests for initiating transactions from any device connected to the same local wired or wireless IP network.

Communication with the terminal is done through a simple TCP/IP connection, so to implement the integration, basic knowledge of socket programming is required.

Messages exchanged between the application and the terminal take the form of simple strings containing information elements separated by a simple separator character.

# Requirements & limitations
Assuming that the terminal is active on a specific merchant, the following requirements apply:

* Terminal model:

Prolin terminals: Any D200, S800 or S900 terminal with a software version 4.13 or later.
Android terminals: Any A80 or A920 terminal with a software version 1.6.0 or later.

* The merchant account must be configured for ERP/ECR support 

Check the settings menu of the terminal. If ERP/ECR setting is present the account is appropriately configured. If not, get in touch with our customer service to configure the account. 


* The ERP/ECR support must be enabled on the terminal

Navigate to terminal menu called Settings to enable the ERP/ECR setting. Note that the default port where the terminal listens for client requests is 8080. The ERP/ECR support setting allows you to configure another port.
Upon feature enablement the terminal displays the IP address and the port number to the user. Note that we strongly advise to configure the terminal with a static IP address, to make sure that the client application will always be able to connect to the terminal. For this reason, together with the IP address and the port number a warning is displayed if DHCP is enabled.
