Voter-science uses an [ACL Pattern](https://en.wikipedia.org/wiki/Access-control_list) for permissions checks. 
- Users are identified by their email. 
- Objects (such as Sheets, SheetLists, and Surveys) have a list of users who can access them. 


If you have permission to an object, you can invite others to the same level of permission as you have. 

```
POST https://trc-login.voter-science.com/permissions/{sheetid}
Authorization: ......
Content-type: application/json
{
   // Email of user receiving permissions
   "NewUser" : "john@contoso.com", 

   // message to include in email. 
   InviteMessage  : "Try out this sheet"   
}
```

Users can also see the list of objects they have permissions to. This is also listed on the https://canvas.voter-science.com/ homepage. 










