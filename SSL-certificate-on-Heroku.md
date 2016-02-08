Up on ssl certificate expiration alerts (currently emails to Yuval), the following steps required. 

[link to a shared folder with all required files can be found here](https://drive.google.com/a/noobaa.com/folderview?id=0B7RUVkW8scLBfmRiOVpMOFRPbV9BX2Vac1dnSXZTZ2FqMXlNUm5FRFBmYXE1Tnc1WFFGY0k&usp=sharing)

# Certificate renewal 

1. Login to https://www.ssl.com with credentials that can be found in the shared link above (credentials file)

2. Renew the certificate

3. Submit the original Certificate Signing Request (noobaa.csr file) and fill admin@noobaa.com as the technical contact (currently Eran and Guy will get this validation email) . 
 if a wildcard certificate is required (the current csr file is for www.noobaa.com only), a new Certificate Signing Request is required. read instructions [here](#generate).

4. Validate the request with admin@noobaa.com

5. Support email from ssl.com will be sent to admin@noobaa.com, follow the link in the email and validate the request. 

6. After few minutes admin@noobaa.com will get email with zip that contains the certificate. download it (www_noobaa_com.crt). also download noobaa.key from the shared link above to the same location.

# Heroku update
1. Use heroku CLI, update the certificate

2. Verify current certificate information via the following command:
`heroku certs:info --app noobaa-node`

3. Update the ssl certificate with via following command:
`heroku certs:update www_noobaa_com.crt noobaa.key  --app noobaa-node`

4. Verify that the update via the following command:
`heroku certs:info --app noobaa-node`

Done!


<a name="generate"></a>
**How to generate a new wildcard certificate (*.noobaa.com)**

run the following command (with noobaa.key from the shared link above):

`openssl req -nodes -new -key noobaa.key -out noobaa.csr`

Use the following details:

Common Name: *.noobaa.com

Organization: NooBaa

Organization Unit: IT

Locality: Tel-Aviv

State: Israel

Country: IL

Email: info@noobaa.com
