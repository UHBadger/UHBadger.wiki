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
  The landing page contains information about the most basic features that users can utilize on our website. If you are a new user, you can register as a new user by clicking the signup button. Otherwise, click Login button to log in to your account. The signup button is not visible when the user has signed in.<br /><br />

### SignUp Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_signup.png" width="80%" height="70%"><br />
  A sign-up page allows users to create a new account using their firstName, lastName, Email and Password(strong).<br /><br />

### Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_spending.png" width="80%" height="60%"><br />
 You can see all spending and you can add, edit, and delete spending. it calculates the total for each category and shows the percent of each category in a doughnut chart.<br />

### Add Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_addSpending.png" width="80%" height="60%"><br />

### Edit Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_editSpending.png" width="80%" height="60%"><br />

### Delete Spending Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_deleteSpending.png" width="80%" height="60%"><br /><br />


### Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_planning.png" width="80%" height="60%"><br />
 you can see all plannings. Also you can add, edit and delete planning. It also who total for each category and show percent of each category in pie chart after you click the link(View Activities, and Spend Analyzer).<br />

### Add Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_addPlanning.png" width="80%" height="60%"><br />

### Edit Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_editPlanning.png" width="80%" height="60%"><br />

### Delete Planning Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_deletePlanning.png" width="80%" height="60%"><br />

### Planning Analysis Page:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_analysis.png" width="80%" height="60%"><br /><br />

### Manage User Account:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_account.png" width="80%" height="60%"><br />
you can change your information and send delete your account request to admin.<br /><br />

### Edit User Account:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_editAccount.png" width="80%" height="60%"><br />

### Delete User Account:
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_deleteAccount.png" width="80%" height="60%"><br />

### Policy Page 
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_policy.png" width="80%" height="60%"><br />

## _Admin Side_
### Delete Account Page
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_admin.png" width="80%" height="60%"><br />
Admin only can delete user who send deletion request. 
<img src="https://github.com/UHBadger/UHBadger/blob/main/doc/UHBadger_admin2.png" width="80%" height="60%"><br />

## Security notes, caveats and disclaimers
 For protecting users sensitive information, we do not store unnecessary data such as social security number. We allow users to delete their account if they do not use our application. 
 The developers is not responsible for any actions that may occur from the use of this application.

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











