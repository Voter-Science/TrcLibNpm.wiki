TRC supports an OAuth2 web-based login ( https://tools.ietf.org/html/rfc6749#section-4.2.1 ) 

Where:
| value | Meaning |
| --- | --- |
| endpoint | the hostname of the TRC login server | 
| clientId | a unique identifier for your app, obtained from the trc admin | 
| clientSecret  | a secret for your app, obtained from the trc admin |
| redirectUri | a uri back to you application |


1. **Starting the login flow** Your application should direct to this URI in the browser:

`GET {endpoint}/web/login?client_id={clientId}&response_type=code&redirect_uri={redirectUri}`

2. **Handling the redirect uri** On successful login, the browser will be redirected back to {redirectUri} and passed a 'code' or 'error' on the query parameters
If 'error' is set, then login failed. 
From your redirect Uri, call the token exchange endpoint:

`POST {endpoint}/web/login/gettoken`

With a body:

| parameter | value |
| --- | --- |
| grant_type | must be 'authorization_code'  |
| code | the code passed to your redirect uri |
| redirect_uri | the same redirect uri you passed to the initial login call | 
| client_id | the same client Id you passed to the initial login call |
| client_secret | the secret corresponding to your client_id 

You will receive a json reponsse back:

| parameter| value |
| --- | --- |
| access_token | the access token to enable future calls | 

Pass the access_token as the 'authorization bearer [access_token]'  on all future calls. 


3. **Validating the token** 
Once you have a token, you can make an API call to this endpoint to get the user information. 

```
GET {endpoint}/me
Authorization: Bearer [access_token]
```
