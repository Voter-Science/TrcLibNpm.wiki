A sheetlist is a collection of sheets. 
This is useful for common reporting. A sheetlist reporting can be a long-running background task and so can scale to 100s of sheets.  

Key abilities are:
- a list of sheets  
- statics on the sheets, such as number of doors hit 
- a full CSV download of all answer results. 

## UI support 
To create a new sheetlist in the UI, use this plugin:
 https://canvas.voter-science.com/plugin/_/NewSheetList

## APIs 

### Get properties 
`GET /sheetlist/{sheetListId}/info`



### Add a sheet to a sheetlist 

### Remove a sheet 

### Download CSV of answers. 

Call /info to get the "reports" section. This will list multiple reports, each with a download handle:

`"SecretDownloadHandle": "{handle}"`

You can download the raw CSV via: 

`GET /fetch/{handle}`




### Refresh stats 
To forcefully refresh a sheetlist report:

`POST /sheetlist/{sheetListId}/refresh`

This can be a long running operation, so you should get a  20x back. 
