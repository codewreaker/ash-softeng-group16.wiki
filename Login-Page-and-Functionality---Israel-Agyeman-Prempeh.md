The Login/Sign Up page is a very important page to the project as it is the first view every user sees before they are allowed entry into the system.
![login screen task master](http://cs.ashesi.edu.gh/~csashesi/class2016/prophet-agyeman-prempeh/software_engineering/ash-softeng-group16/src/img/Screenshot%202015-12-18%2018.27.35.png)

If the user is new and does not have any credentials, he can quickly signup by clicking the signup button. Which leads him to a signup page.

![Sign Up Page Taskmaster](http://cs.ashesi.edu.gh/~csashesi/class2016/prophet-agyeman-prempeh/software_engineering/ash-softeng-group16/src/img/Screenshot%202015-12-18%2019.10.33.png)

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


This a section code used in the implementation
`
    //This function creates a user with the security features implemented
    
    public function createUser($email, $password,$fullname,$role,$contact,$is_admin = 0)
    {			
	//Generate users salt
	$user_salt = $this->randomString();
			
	//Salt and Hash the password
	$password = $user_salt.$password;
	$password = $this->hashData($password);
			
	//Create verification code
	$code = $this->randomString();
    

        
	//Commit values to database here.
	$str= "INSERT into se_user set email='$email',password='$password',fullname='$fullname',role='$role',contact='$contact',user_salt='$user_salt',is_verified=1,is_active=1,is_admin='$is_admin',verification_code='$code'";
        
    $created = $this->query($str);
	if($created != false){
		return true;
	}
			
	return false;
    }


The Login function which logs a user in

 // This function is used to log a user in
    public function login($email, $password)
{
    $str = "SELECT * FROM se_user WHERE email='$email'";
	//Select users row from database base on $email
    $this->query($str);
	$selection = $this->fetch();
    //print_r($selection);
	//Salt and hash password for checking
	$password = $selection['user_salt'].$password;
	$password = $this->hashData($password);
   
   
   $match = "";
   $db_pword = (string) $selection['password'];
   $db_email = (string) $selection['email'];
	//Check email and password hash match database row
    if($password==$db_pword && $email == $db_email){
        $match = true;
    }else{
        $match = false;
    }`