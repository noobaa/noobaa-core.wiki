http://phonehome.noobaa.com:3300 is currently using oauth authentication, but using gcloud services. 

Choose any google cloud project, go to credentials. Click on Create credentials -> oauth client id. 

** Don't forget **

copy the client id and secret to .env under phonhome frontend source folder.
OAUTH_CLIENT_ID=xxx 
OAUTH_CLIENT_SECRET= YYY
 

Still in Google Cloud,  Restrictions -> Authorized JavaScript origins, add the following URLs

http://phonehome.noobaa.com:3300
http://127.0.0.1:1234
http://localhost:3300
http://localhost:1234
http://127.0.0.1:3300

Under Restrictions -> Authorized redirect URIs

http://phonehome.noobaa.com:3300/oauthCallback
http://127.0.0.1:1234/oauthCallback
http://localhost:3300/oauthCallback
http://localhost:1234/oauthCallback
http://127.0.0.1:3300/oauthCallback



The code itself requires profile and email information and verifies that the domain is noobaa.com. 

Next steps:

1. Move to SSL
2. Test for vulnerabilities and that all pages are protected. 

The code requires .env with two variables OAUTH_CLIENT_ID and OAUTH_CLIENT_SECRET. Values taken from the google cloud credentials page (link above).

