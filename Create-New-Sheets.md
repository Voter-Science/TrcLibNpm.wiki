This page shows the API for creating new sheets. 

| details | link | 
| --- | --- |
| Create new sheets via the browser |  https://start.voter-science.com. | 
| Download the mobile app | https://canvas.voter-science.com/fwd/mobile  | 
| For more information about the sheets API | https://github.com/Voter-Science/TrcLibNpm/wiki/Sheets |


## Authorization
You can authorize per-user with a oauth `Bearer` scheme. See https://github.com/Voter-Science/TrcLibNpm/wiki/Authentication for details. In this case, the current user has permissions to the new sheet. 

Or you can use a service principle with a 'Key' scheme.  In this case, you must provide the 'user' property in the body to point to an email for who to get permission. 

## API call to create sheet  
The API will create a new sheet (called "Provisioning"). This is a potentially long-running operation since provisioning can include running through a geocoding cache, doing data mashups from other data sources, and handle large file sizes. 
The API will initiate the request and return a 202 with location header.  The caller should poll the 202 until it gets either a 200 (Success) or 40x (failure). 

On success:

* The api will provide a `SheetId` which can be used with other APIs. 
* The sheet will be visible in the mobile app and at https://canvas.voter-science.com
* The sheet can be directly accessed at https://canvas.voter-science.com/plugin/{sheetId}/begin
* The service will also fire webhooks for canvassing updates.  

## Schema and Questions
The payload can include the data inline as well as a list of questions. 

The contents are specified inline. It's important to use the column names below to match the schema. See https://github.com/Voter-Science/TrcLibNpm/wiki/REST-API#standard-column-names for more details on the schema. 

* For "Party", 1 = strong GOP, 2 = Soft GOP, 3= independent, 4 = soft Democrat, 5 = hard democrat. 
* Sheets must have a "ResultOfContact" question to work in the mobile app. 



## Sample Request 
Here is a sample request. This is using a a demo key that's restricted to 500 rows.  Contact info@voter-science.com to get a key with larger limit.  


```
POST https://trc-login.voter-science.com/sheets2
Authorization: Key 0C7824FC-BB96-4DDF-AE7C-38178F6C29DD
Content-type: application/json

{
    "SheetName" : "My Test Sheet", // public name of sheet
    "OnChangeWebhook" : "http://requestbin.net/r/18t51pr1", // invoked on each change
    "User" : "test@contoso.com", // user to get permission to the new sheet. 
    "InlineData" : {
        "Questions" : [
            {
                // Required for mobile. Default values are provided. 
                "Name" : "ResultOfContact"
            },
            {
                "Name" : "Q1", // API name for the question. Restrict to [A-Z0-9]+. 
                "DisplayName" : "Question 1",
                "PossibleValues" : [ "Yes", "No", "Maybe"]
            }          
            // Can add more questions here. 

            // For extra read-only columns (beyond the standard schema), describe here. 
            {
                "Name" : "ExtraData", // API name, must match Data record below
                "IsReadOnly" : true
            }   
        ],
        // Data is conceptually a CSV file, and is encoded inline in Row-major order. 
        "Data": {
            "RecId" : [ "R1", "R2", "R3"],
            "FirstName" : [ "John", "Mary", "Fred"],
            "LastName" : ["Smith", "Smith", "Flintstone"],
            "Gender" : ["m", "f", "m"],
            "Address" : [ "100 124th pl NE", "100 124th pl NE", "50 main street"],
            "City" : ["Woodinville", "Woodinville", "Woodinville"],
            "Zip" : ["98072", "98072", "98072" ],
            "Party" : ["1", "2", "5"],
            "State" : ["WA", "WA", "WA"],
            "ExtraData": ["red", "green", "blue"]
        }
    },

    // If set, automatically sets the topology to pre-split the sheet by the given columnn name. 
    // "AutoCreateChildrenForColumnName" : "columnName",

   // Optional, can provide a webhook that will be fired when provisioning is complete. 
   // This will POST and have a 'SheetId' property in the body. 
   //  "OnCompleteWebhook" : "https://contoso.com/Mysite" 
}
```


## response 
This will eventually return a 200 and an object with a sheet Id. That sheet Id can be used in future API calls. 

```
{
    "SheetId" : "xxxxxxx"
}
```


## Webhook for receiving changes

On each update from canvassing, this will POST to the OnChangeWebhook with the given payload for each change:

```
{
  "RecId": "R1",
  "Answers": {
    "Q1": "Yes"
  },
  "XUser": "test@contoso.com", // User that made the change
  "XLastModified": "2020-02-12T07:52:54.2947999Z"
}
```

There can be a several minute delay from when the end user makes an update in the canvassing app until when the webhook is fired. Posting is reliable delivery dispatched via a background queue. 
 