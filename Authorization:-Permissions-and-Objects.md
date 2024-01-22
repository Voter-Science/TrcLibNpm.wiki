Voter-science Authorization model is an [ACL Pattern](https://en.wikipedia.org/wiki/Access-control_list) for permissions checks. There are 2 key concepts here: 
- Users  - Voter-science identifies users by their email. The email is case insensitive, but not normalized. `JohnSmith@contoso.com`  (without a period) and `John.Smith@contoso.com` (with a period) are 2 different users. 
- Objects - such as Sheets, SheetLists, Queries, Reports, and Surveys.

Voter-Science then maintains a permission matrix of which users can access which objects. 
 
If you created the object, you gain permission by default. 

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
This will send a courtesy mail to the new user and include the invite message. The user will also see this object now listed on the https://canvas.voter-science.com/ homepage. 










