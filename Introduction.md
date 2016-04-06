Welcome to the SandboxHelp wiki!


As part of the Marketing Cloud integration with SiteCatalyst a new flag to identify this kind of users is being implemented. These users have a login attribute that identifies them as Marketing Cloud Only accounts. The requirements for handling MCO users are the following:
 
•	Use adobe id as the login name, which means the account username is an email address.
•	Can only login through the Marketing Cloud site. Native product login pages must prevent MCO users from login in
•	Password reset dialogs and tools need to be disabled for MCO users, instructing them to use instead the Marketing Cloud Password reseting facilities.





To Grant Analytics Solution to the new added Marketing Cloud User

1.	Admin User log into Adobe Enterprise Dashboard  (https://aedash.adobe.com)
2.	Click Users menu in the left nav, it will show list of all users included you new invited one.
3.	Click into this user.
4.	In the Products and Permissions, click the dropdown button and click the Analytics product. 
5.	Click Save.
6.	Back to Marketing Cloud interface. 
7.	Click Analytics -> Admin -> User Management -> Edit Users
8.	You will see your Analytics account is created automatically.  (Note that its password is unknown because MCO user is prevent to log in through Native Login Page).
9.	Click link of Login Name to enter into detail page.
10.	In the field of Current Password, input your (Admin User) password, if you don’t know, please contact us to reset for you.
11.	In the filed of Access, select “All Report Access” and click Add button to grant all report suites to this new user.
12.	Click save button to make it effect. Note you will success message in the top of page “Login Successfully saved”

Verify the new user’s access

1.	Login https://marketing.adobe.com with the new user’s Adobe ID
2.	You should see the Analytics menu present in the left nav, click this menu into Analytics pages.
3.	In the top-right corner, you may see “No Report Suite”, click Show All to load all of report suite.



