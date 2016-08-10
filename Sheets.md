TRC revolves around 'Sheets'

# Core concepts
## Contents
A sheet is a rectangular table of data, like a CSV. Column 0 is the primary key and has a well-known name of "RecId". 

You can GET the sheets contents. GET accepts certain options:
* a [[filter expression|expressions]] to extract a subset of rows
* a 'select' clause to select certain columns 
* a version number to pull from a given version. 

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


## Columns 
A sheet has metadata about the columns. 
The most important column is the primary key, which has a well-known name of "RecId" and is column 0.

This includes things like:
* an internal name (ie, 'api name', 'slug'). The name is short and limited to alphanumeric characters.  For example, "support". 
* A display name. This can be longer and even a full question. For example, "Do you support Bob for city council?"
* A column Type 
* IsReadOnly? 
* PossibleValues? - for questions, this can be a set of possible values. Editors can use this to render the column as a combo box. If possible values is not specified, the question would be rendered as a text box. 

## Deltas
Sheets are strongly versioned and have a linear, well-ordered, monotonically increasing, version number. Each POST becomes a discrete increments to the version count. 

Deltas are strongly analogous to a centralized source control system. They have a version control number, are append-only, and provide a complete history.  If you change a single cell many times, each change has a delta. 

You can GET the list of deltas to a sheet. This can give you the full version history and see how cells have changed. 
The delta provides:
* the username that made the change
* the application and plugin used to make a change. For example, "TrcWeb" (the main application), "TrcWeb.Map" (the map plugin running in the TrcWeb host), "TrcMobile.Android" (the android version of the mobile application)
* timestamp, and GPS 
* contents of change



## Children 

A sheet can have child sheets. A child sheet is a subset of the parent sheet where that subset is defined either as:

1. A [[filter expression|expressions]] - When the parent is updated, the filter can be reapplied to change which rows are included in the child sheet. 
2. A static list of RecIds. 

