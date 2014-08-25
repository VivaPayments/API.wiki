### www.vivapayments.com not responding after using PHP code (Viva Payment CreateOrder method)

In case that the following conditions hold:

1. PHP sample code provided in GitHub Documentation is used.
2. You can not use the available credentials with the API successfully, as https://www.vivapayments.com is not responding,

then it is highly possible that the problem is the OpenSSL server version that is used for the call (old version of curl OpenSSL lib on server).

The earlier OpenSSL version required is __1.0.1__. 

In order to force the use of tls v1 version, you can add the following line before the curl execution line:
```php
curl_setopt($session, CURLOPT_SSL_CIPHER_LIST,'TLSv1');
```
This issue is only present in case https is used (thus demo environment is not affected).

__Verification__

In order to verify the existence of this issue, the following procedure is followed.

Enter the following code before CURL Options call. 
```php
curl_setopt($session, CURLOPT_SSL_VERIFYPEER, false); 
```

This line will bypass ssl verification and is not recommended for live environment, but it will verify that the problem is on OpenSSL. 

If after the above addition the call is successful, that means you have to upgrade the OpenSSL lib.

__NOTE!__ The above addition is proposed exclusively for issue verification purposes and is by no means recommended for live environment as it consists a security risk for the client.
