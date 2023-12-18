# API Key login
You can contact info@voter-science.com to get an API key. 
This enables services to directly interface with voter-science APIs, on behalf of that service. 

# OAuth2 login 

TRC supports an OAuth2 web-based login ( https://tools.ietf.org/html/rfc6749#section-4.2.1 ). 
This is ideal for on-behalf-of a user access. 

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

You will receive a json reponse back:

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


# Creating a transfer token 
Suppose you're logged in for a web client and want to pass off control directly to a mobile client - without requiring the user to log in again on the mobile client. 
You can get a short lived "transfer token" that the mobile client can use to redeem for a normal JWT. 

The authenticated client (such as the web page) first makes a call to get a transfer token:
```
POST {endpoint}/me/login/transfer
Authorization: Bearer [access_token]
```

Result: 
```
{"access_token":"XXXX”}
```

This will return a short lived token, 'xxxx', that can then be passed to the mobile client. 
The mobile client can then call the 'gettoken' endpoint above and use this as a code parameter, 

`POST {endpoint}/web/login/gettoken`

With a body:

| parameter | value |
| --- | --- |
| grant_type | must be 'transfer'  |
| code | the 'xxxx' code from the '/me/login/transfer/' endpoint |
| client_id | the client Id identifying the mobile client |
