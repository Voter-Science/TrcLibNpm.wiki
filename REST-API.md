This describes the REST API for talking to the backend server. 
See other pages for details on the concepts. 


The JScript (Node) wrapper for these APIs are at: https://github.com/Voter-Science/TrcLibNpm/blob/master/trc2.ts 

# Common concepts

## Login 
See [[Authentication]] for the login flow and getting the auth token. 

## Common headers 
TRC is a RESTful API that uses JSON. 
After the initial login call, assume all calls require:
```
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json
```
Token is obtained from the login call. 

## "Data Rectangles"
TRC works with tabular data (data rectangles). It can accept text/CSV format, but it is strongly advised to use JSON. 
TRC's uses a column-major JSON representation where all values are strings. 

So this CSV format:
```
RecId,Age,Name
R1,10, Bob
R2,15, Fred
```
Would be represented as JSON like this:
```
{
  "RecId" : [ "R1", "R2" ],
  "Age" : [ "10", "15"],
  "Name" : [ "Bob", "Fred" ]
}
```
Column-major is a more compact wire format than row-major. 

## Standard Column Names
TRC uses certain well-known column names

Field Name | Type | Description
----|------|----
RecId | string | The primary key. 
FirstName | string  | A person's first name
LastName| string | A person's last name
Gender | string | a person's gender 
Birthday | string | person's birthday 
Address | string |  street address
City | string | 
Zip | string |
State | string |
Lat | double | geocoding of address
Long | double | 
Party | int | a 1...5 party Id score. 
PrecinctName | string | the name of the precinct 
XLat | double| client location when submitting data
XLong | double| 
XLastModified  | date | Client timestamp when submitting data. 

The most important column is RecId. This is Case sensitive, no spaces, and should always be column 0 in any data rectangles. If you've imported TRC from an exterior source, this can be the external ID. 

The 'X' columns are system columns and can be used to help with the offline experience. See [[Deltas]] for more details.



# Reading and writing sheet contents 
TRC is write-dominant. Clients will pull down the sheet contents as a large request, cache it locally, and then submit many incremental updates as information is filled out. See [[Sheets]] for more details on the semantics of sheets. 

## Reading 
To download the sheet contents 

```
GET {endpoint}/sheets/{sheetid}
accepts: application/json 
```

It's important to include the accept header to retrieve results as JSON. 
The GET endpoint can also accept a filter or select expression to request certain columns.  See [[Expressions]] for expression grammar. 

```
GET {endpoint}/sheets/{sheetId}?filter=<filter expression>&select=Column1,Column2
``` 

## Writing 

```
POST {endpoint}/sheets/{sheetId}
```
Body is the contents to post as a data rectangle. Column 0 should be "RecId". 

Return result is the new version number (as a string). If other users are simultaneously editing this sheet, the version number may be higher than expected. In that case, clients can call the history APIs to fetch changes from other users. 

Note that body should be a subset of the sheet to update. 

So posting this body will update RecId R1's score to 100. 
```
{ "RecId" : ["R1"], "Score" : [ "100"] }
```

And this will update both the Score and age columns:
```
{ "RecId" : ["R1"], "Score" : [ "100"],  "Age" : ["11"] }
```



# Getting sheet information 
To get key metadata information about a sheet such as its name, version number, columns, etc. 

```
GET {endpoint}/sheets/{sheetId}/info
```

Field Name | Type | Description
----|------|----
Name | string | name of this sheet
ParentName | string  | name of the parent sheet
LatestVersion | int | strongly-ordered version number
CountRecords | int | number of rows in this sheet
Columns | ColumnInfo[] | array describing columns

ColumnInfo is:

Field Name | Type | Description
----|------|----
Name | string | Required. API name of this column. This is case insensitive and alphanumeric. 
DisplayName | string  | Optional. short friendly display name for this column. This can include any characters. 
Description | string | Optional. more detailed description of this column. 
IsReadOnly | Boolean | Required. For the editors. 
PossibleValues | string[] | Optional. If set, then editors should restrict input values to those specified in this array. 
Type | ColumnType |  Required. Type of data in this column 

Where ColumnType is an enum of the following values:
* Text - the default
* Email - 
* Phone - 
* Integer - 
* Boolean - 
* Percent - 

# History 

You can pull up all changes (see [[Deltas]]):
```
GET {endpoint}/sheets/{sheetId}/deltas
GET {endpoint}/sheets/{sheetId}/deltas?start=XX&end=XXX&continuationToken=XXX
```
There can be 1000s of deltas and this may pagination through. 



You can pull up individual changes by version number

```
GET {endpoint}/sheets/{sheetId}/history/{version}
```
Where 'version' is the version returned by the POST that made the commit. 

This will return the data rectangle of the change (corresponding to the body of the post). 

Clients can use this endpoint to pick up changes from  other clients in realtime and apply them to their local copy. 


# Sharing 

Share out a specific sheet with a new user. 
```
POST {endpoint}/sheets/{sheetId}/share?email=value
```

The user will immediately have permission to the sheet and it will show in their sheet list.

This will return a ShareSheetResult that includes a secret 'share code'. This code can then be used to grant access:
```
    public class ShareSheetResult
    {
        public string Code { get; set; }
        public string Email { get; set; }
    }
```
However, since the specified user already had permission, this code can be ignored. 
Sharing a sheet with a user will add both users to each other's friend's list. 

# User Info 

Get information about the currently logged in user
```
GET {endpoint}/me 
```


TRC records associations between users. 

```
GET {endpoint}/me/friends?expand=true
```

Returns a FriendResult:
```
    public class FriendResult
    {
        public UserDetails[] FriendDetails { get; set; }
    }

    public class UserDetails
    {
        // TRC's native user identity
        // This is the only guaranteed non-null field. Commonly starts with "TU_"
        public string Id { get; set; }

        // Primary email for the user. 
        // Gauranteed non-null
        public string Email { get; set; }

        // Optional User name.  commonly null if not provided. 
        public string Name { get; set; }
    }  
```