Each change to a sheet is recorded as a discrete delta. 
Sheets are strongly versioned and have a linear, well-ordered, monotonically increasing, version number. Each POST becomes a discrete increments to the version count.

Deltas are strongly analogous to a centralized source control system. They have a version control number, are append-only, and provide a complete history. If you change a single cell many times, each change has a delta.


A delta includes:

| What | Determined by: | Details |
| --- | --- | --- |
|  A version number | assigned by the server | This is the version number of the sheet when the delta is submitted |
| Username that made the change.  | from the http request's authorization header | | 
| The application and plugin used to make a change. | from the http request's authorization header | For example, "TrcWeb" (the main application), "TrcWeb.Map" (the map plugin running in the TrcWeb host), "TrcMobile.Android" (the android version of the mobile application)   | 
| UTC timestamp  | assigned by server | This is when the delta was uploaded to the server.  |
| Client's IP Address | from http request | |
| GPS coordinates | Provided by the client.  | Optional. Not present if client does not have GPS enabled | 
| contents of change | Provided by the client. | (see below) | 

### Contents
The contents in a delta is a rectangle of data that gets PATCHed to the main sheet. A blank cell means "no change". The sentinel value '---' means clear a cell.  

You can POST a delta to the sheet to update it.  The POST can be any subset of the sheet but it must include a RecId column in it so that TRC knows which rows are being modified. 

```
RecId, Name, Score, Tag
r1, Bob, 100, ab
r2, Ed, 150, cd
```

GET  can pull the whole sheet. 

To update just Ed's score to 155, you can POST:
```
RecId, Score
r2,155
```

To add 5 to all scores
```
RecId, Score
r2, 155, 
r1, 105
```

### Offline Usage
The Delta's timestamp tells you when the delta was received by the server. But if the device was offline, the actual edits could have been made earlier. The contents can include "client-side" timestamp and geo locations. These are specified by the special column names `XLastModified`, `XLat`, and `XLong`. 
Timestamps are in UTC and iso format. 

### Normalized ordering of timestamps 
Deltas are literally "upload packets". But because the delta version and the actual client timestamp can be different, it's strongly encouraged to use a 'normalized view' based on XLastModified for any analysis of actual user activity.   Whereas analyzing the raw deltas can help determine when things are uploaded and possibly look for fraud. 

For example, walker #1 may use a tablet offline and make 100 contacts on Tuesday, and then upload the results on Friday. In this case, all the contacts may get batched into a single http request (delta) where:
- the timestamp is Friday
- the geo location is the location where they uploaded (ie, perhaps the walker's house) 
- the contents are a data sheet with 100 rows, and columns for RecId, Questions, XLastModified, XLat, XLong.   The X* columns can be used to see the walkpath of the user. 

Walker #2 maybe online, and just go out on Wednesday and hit 50 contact.  Since the device is online, each contact might be uploaded as an individual delta. 

So:
- On Monday, the sheet is at Version 1. 
- On Wednesday, as Walker #2 is using it live, 50 individual deltas (each containing 1 contact) are uploaded and the sheet is now at version 51. 
- On Friday, Walker #1 uploads their offline data. It was batched and so gets uploaded as single delta containing 100 contacts. This is version 52. 

On Thursday, the sheet is at version 51 and we'd see 50 contacts for Mon-Wed (all from Walker #1). 
But if we go back on Friday and check that same time window, now the sheet is at Version 52, and we'd see 150 contacts for Mon-Wed. 




