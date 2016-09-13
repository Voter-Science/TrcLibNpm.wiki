This describes the REST API for talking to the backend server. 
See other pages for details on the concepts. 


The JScript (Node) wrapper for these APIs are at: https://github.com/Voter-Science/TrcLibNpm/blob/master/trc2.ts 

# Common concepts

## Common headers 
TRC is a RESTful API that uses JSON. 
After the initial login call, assume all calls require:
```
Authorization: Bearer <token>
Content-Type: application/json
Accept: application/json
```
Token is obtained from the login call. 

## Table format
TRC works with tabular data. It can accept text/CSV format, but it is strongly advised to use JSON. 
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


# Login 
Calls to read/write to sheets are protected with an Authorization header containing a JSON Web Token (JWT).
Given a sheet, you can get a short “access code” (such as “ABCD1234”) which can be distributed to volunteers to enable them to access a sheet.  
The REST API lets apps convert an access code to a JWT to access a sheet. 

Converts an canvas code into a JWT.  This is a public endpoint and requires no authentication. 
Sample request:

```
POST https://TRC-login.voter-science.com/login/code2
Content-Type: application/json

{
    "Code" : "1234"
}
```


Sample Response:
```
HTTP/1.1 200 OKcache
Cache-Control: no-
Pragma: no-cache
Content-Type: application/json; charset=utf-8
Content-Length: 266

{
    "AuthToken": "eyJ0...",
    "SheetId" : "5939871231",
    "Server": "https://server-1.Voter-Science.com"
}
```

The AuthToken should be passed to all future requests as a Authorization bearer token. 
The sheetId specifies the unique sheet identifier for the target sheet. This is a stable value and can be cached client-side. If a single sheet is shared my many volunteers, then there may be many login codes pointing to the same sheet. 
The Server specifies the server endpoint for accessing the sheet. 




# Reading and writing sheet contents 
TRC is write-dominant. Clients will pull down the sheet contents as a large request, cache it locally, and then submit many incremental updates as information is filled out. 

## Reading 
To download the sheet contents 

```
GET {endpoint}/{sheetid}
accepts: application/json 
```

It's important to include the accept header to retrieve results as JSON. 

## Writing 

```
POST {endpoint}/{sheetId}
```
Body is the contents to post. 
Return result is the new version number (as a string). If other users are simultaneously editing this sheet, the version number may be higher than expected. 

Note that body should be a subset of the sheet. 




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



