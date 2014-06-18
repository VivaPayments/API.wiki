### www.vivapayments.com not responding after using PHP code (Viva Payment CreateOrder method)

In case that the following conditions hold:
* **1**. PHP sample code provided in GitHub Documentation is used.
* **2**. You can not use the available credentials with the API successfully, as https://www.vivapayments.com is not responding,

then it is highly possible that the problem is the OpenSSL server version that is used for the call (old version of curl Open SSL lib on server).

The earlier OpenSSL version required is 1.0.1. This version supports TLS v1.2 for API use (this is in order to correctly perform ssl handshake with Viva Payments).

This issue is only present in case https is used (thus demo environment is not affected).

In order to verify the existence of this issue, the following procedure is followed.

Enter the following code before CURL Options call. 
curl_setopt($session, CURLOPT_SSL_VERIFYPEER, false); 

This line will bypass ssl verification and is not recommended for live environment, but it will verify that the problem is on OpenSSLΑυτό το line θα κάνει bypass το ssl verification και δε συνίσταται για περιβάλλον παραγωγής. Θα επιβεβαιώσει όμως ότι το πρόβλημα είναι στο OpenSSL.

If after the above addition the call is successful, that means you have to upgrade OpenSSL version.

NOTE! The above addition is proposed exclusively for issue verification purposes and is by no means recommended for live environment as it consists a security risk for the client.

