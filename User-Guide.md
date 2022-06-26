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
$ meteor npm run start
```
The first time running the application will add default users: 

```
$ meteor npm run start

> meteor-application-template-react@ start /Users/hanyeji/Desktop/github/UHBadger/app
> meteor --no-release-check --exclude-archs web.browser.legacy,web.cordova --settings ../config/settings.development.json
```

## Application functionality
### Landing Page
  If you are new user, you can click register button to sign up as new user.  If not, click Login button to login in your account.
![image](https://user-images.githubusercontent.com/54688836/175831810-16483a49-0f25-4fad-aadb-46dc17e956ea.png)
### _Client Side_
### SignUp Page
  You need enter you firstName, lastName, Email and Password(strong).
![image](https://user-images.githubusercontent.com/54688836/175793642-61e4d6c7-cf8e-4184-9b92-20424b4efff4.png)
### Spending Page 
 You can see all spending and you can add, edit, and delete spending. it calculate total for each category and show percent of each category in doughnut chart. 
![image](https://user-images.githubusercontent.com/54688836/175831620-273e761b-9ced-4500-802e-3c5a84eb2408.png)
![image](https://user-images.githubusercontent.com/54688836/175793681-808dd012-3e21-4283-a9bb-c8b05c5f1cff.png)
![image](https://user-images.githubusercontent.com/54688836/175793692-a909a21b-48fd-4d4f-aa25-a2f40447d573.png)
![image](https://user-images.githubusercontent.com/54688836/175831648-164080d9-77fe-4bb4-b01c-5c77915cd350.png)
### Planning Page
 you can see all plannings. Also you can add, edit and delete planning. It also who total for each category and show percent of each category in pie chart after you click the link(View Activities, and Spend Analyzer).
![image](https://user-images.githubusercontent.com/54688836/175793722-f66f3df2-ce9d-42f7-a10e-13ed52683169.png)
![image](https://user-images.githubusercontent.com/54688836/175831713-d8db24be-e474-46f2-adfe-af145578cfd2.png)
![image](https://user-images.githubusercontent.com/54688836/175793738-419b23b8-b5df-4f84-a326-eaa87b0f3f28.png)
![image](https://user-images.githubusercontent.com/54688836/175793753-1a9abb5b-b43e-4233-8fe8-32d78b523dfe.png)
![image](https://user-images.githubusercontent.com/54688836/175793741-0edb2226-3bb2-481e-b93a-ce167e57d88b.png)
![image](https://user-images.githubusercontent.com/54688836/175793786-bc4a9a56-02c6-4722-b1b0-4b7b283ea2da.png)
### Manage User Account
you can change your information and send delete your account request to admin.
![image](https://user-images.githubusercontent.com/54688836/175793793-3a78eac4-89d6-4a8d-8ab9-65cace9b655d.png)
![image](https://user-images.githubusercontent.com/54688836/175793808-4d62ac2c-9138-40d6-a898-cb7469c4e6ad.png)
### Policy Page 
![image](https://user-images.githubusercontent.com/54688836/175793817-e7da744a-b008-4a09-902a-7b5d415bf7d1.png)
### _Admin Side_
### Delete Account Page
Admin only can delete user who send deletion request. 
![image](https://user-images.githubusercontent.com/54688836/175793838-0b5309a9-580d-4fda-a69a-4bcb9ecd2330.png)
![image](https://user-images.githubusercontent.com/54688836/175793844-ba98774a-0ebb-4ec6-a840-bdce761a740e.png)
### Policy Page 
![image](https://user-images.githubusercontent.com/54688836/175793864-747f3392-531e-4855-93b9-b0d1b674313f.png)

## Security notes, caveats and disclaimers
 For protecting users sensitive information, we do not store unnecessary information such as social security number. We allow User to Delete their account if they do not use our application. 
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











