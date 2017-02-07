http://phonehome.noobaa.com:3300 is currently using oauth authentication, but using gcloud services. 

You can find the settings under https://console.cloud.google.com/apis/credentials/?project=noobaa-prod

The code itself requires profile and email information and verifies that the domain is noobaa.com. 

Next steps:

1. Move to SSL
2. Test for vulnerabilities and that all pages are protected. 

The code requires .env with two variables OAUTH_CLIENT_ID and OAUTH_CLIENT_SECRET. Values taken from the google cloud credentials page (link above).

