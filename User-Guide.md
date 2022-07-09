## Installation

First, [install Meteor](https://www.meteor.com/developers/install).

Second, download [UHBadger](https://github.com/UHBadger/UHBadger), and request permission to gain access to UHBadger. 

Third, cd into the app/ directory and install required libraries: meteor:

```
$ meteor npm install
```

## Running the Application

After installation, you can run the application by typing:

```
$ meteor npm run start:
```
The first time running the application will add default users: 

```
$ meteor npm run start:

> meteor-application-template-react@ start /Users/choi/Desktop/github/UHBadger/app
> meteor --no-release-check --exclude-archs web.browser.legacy,web.cordova --settings ../config/settings.development.json
```

## Application functionality

### Landing Page
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_landing.png" width="80%" height="70%"><br />
  The landing page contains information about the most basic features that users can utilize on our website. If you are a new user, you can register a new account by clicking the signup button. Otherwise, click the Login button to log in to your account. The signup button is not visible when the user has signed in.<br /><br />

### SignUp Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_signup.png" width="80%" height="70%"><br />
  A sign-up page allows users to create a new account using their firstName, lastName, Email and Password(strong).<br /><br />

### Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_spending.png" width="80%" height="60%"><br />
 You can see all the spendings linked to the active account and you can add, edit, and delete them. The page calculates the total for each category of spending and shows the percent of each category in a doughnut chart.<br />

### Add Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_addSpending.png" width="80%" height="60%"><br />
You can add a new spending for the active count by adding a Title, Amount, Date, Category, and Description.<br />

### Edit Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_editSpending.png" width="80%" height="60%"><br />
You can edit a spending by changing the Title, Amount, Date, Category, or Description.<br /> 

### Delete Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_deleteSpending.png" width="80%" height="60%"><br /><br />
You can delete a spending for the active account by clicking on the Delete button and clicking on the ok button that appears on the notification pop-up making sure you want to delete the spending.<br />


### Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_planning.png" width="80%" height="60%"><br />
 you can see all plannings and can add, edit, and delete them. It also shows total for each category and show percent of each category in pie chart after you click the link(View Activities, and Spend Analyzer).<br />

### Add Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_addPlanning.png" width="80%" height="60%"><br />
You can add a planning by putting a Title, Budget, Start time, End time, and Description.<br />

### Edit Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_editPlanning.png" width="80%" height="60%"><br />
You can edit a planning by changing the Title, Budget, Start time, End time, or Description.<br />

### Delete Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_deletePlanning.png" width="80%" height="60%"><br />
You can delete a planning for the active account by clicking on the Delete button and clicking on the ok button that appears on the notification pop-up making sure you want to delete the planning.<br />

### Planning Analysis Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_analysis.png" width="80%" height="60%"><br /><br />
You can view a more in-depth analysis for a planning and see the pie chart showing the total expenditures for each category.<br />

### Manage User Account:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_account.png" width="80%" height="60%"><br />
you can change your information and send a delete account request to an admin.<br /><br />

### Edit User Account:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_editAccount.png" width="80%" height="60%"><br />
You can change the First Name and Last Name linked to your account.<br />

### Delete User Account:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_deleteAccount.png" width="80%" height="60%"><br />
You can request an admin to delete your account by clicking on the Delete Account button and clicking the ok button when the notification pop up appears making sure you want to delete the account.<br />

### Policy Page 
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_policy.png" width="80%" height="60%"><br />
You can view the the About for the website as well as the Key Features and Data Security for it.<br />

## _Admin Side_
### Delete Account Page
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_admin.png" width="80%" height="60%"><br />
Admin can only delete user accounts who send the deletion request.<br /><br /> 
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_admin2.png" width="80%" height="60%"><br />

## Security notes, caveats and disclaimers
 For protecting users sensitive information, we do not store unnecessary data such as social security number. We allow users to delete their account if they do not want to use our application. 
 The developers are not responsible for any actions that may occur from the use of this application.

## License
MIT License

Copyright (c) 2022

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.











