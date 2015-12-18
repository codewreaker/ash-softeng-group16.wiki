The Login/Sign Up page is a very important page to the project as it is the first view every user sees before they are allowed entry into the system.

![login_page](https://www.dropbox.com/s/5i9fpamjiag9c4n/Screenshot%202015-12-18%2018.27.35.png?dl=0)

If the user is new and does not have any credentials, he can quickly signup by clicking the signup button. Which leads him to a signup page.

https://www.dropbox.com/s/f0yy9eedrwfr0c3/Screenshot%202015-12-18%2019.10.33.png?dl=0

The inputs for the credentials page are as follows.
Email
Password
Full Name
Personnel Type [Doctor,Admin,Nurse,Staff]
Contact

The login page is connected to the database through the **login.js** controller. The login controller talks to the database through the login.php file which also communicates with the auth.php file.

The auth.php class is a very secure of php login styles. This file handles some attacks like
* Session Hijacking
* Session Fixation
* Rainbow Tables

a user's password is saved into the database by first hashing the password with sha and a salt. These salts are randomly generated based on the session. Once a user log's in the salt is used to encrypt the sha'd password and compare the credentials before access is allowed.

Once a user signs-up an email is sent the author's of the code to inform a new user.
