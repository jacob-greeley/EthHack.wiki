

## Task 1

<img width="864" height="543" alt="image" src="https://github.com/user-attachments/assets/2a2d2520-c9c5-4775-9970-8dfea84065a2" />

Here I have setup Burp to intercept a request to the lab URL

## Task 2

### Finding vulnerabilities

Pentesters usually follow the following loop:  map → authenticate → probe inputs → tamper data/IDs → test uploads → review client-side behaviour → chain.

I will be looking through every feature that the website has to offer

### Main page 

<img width="1437" height="665" alt="image" src="https://github.com/user-attachments/assets/73b7f8ab-063c-46b5-af4f-fca0ed80225f" />


The main page before user logon, features 5 different hyperlinks, Customer Login/Login, New Connection/Register,Bill Lookup, Quick Check, Staff Login/Staff

**Customer Login/Login**

Clicking on Customer Login/Login hyper links takes the user to /login, this has two input fields for Username/Password a checkbox for "Remember me" a Login button and a "Forgot your password?" hyperlink

Looking at burpsuite I am able to learn the Server runs on Apache/2.4.67, What the  Cross-Site Request Forgery token is from a GET request, that should not be there. Two links under styles "/css/app.css" and "/css/common.css". Under Scripts section I saw "/js/app.js". I also saw the input fields for username and password, there was nothing else that I found that stuck out.

<img width="562" height="139" alt="image" src="https://github.com/user-attachments/assets/42b95071-7286-465c-8a6b-c857101175c6" />

<img width="392" height="62" alt="image" src="https://github.com/user-attachments/assets/0dd1f134-e307-45ff-b5a5-e0df5ed8d8bd" />

<img width="527" height="105" alt="image" src="https://github.com/user-attachments/assets/f6174037-2088-415d-b325-db2ee3c60f3e" />

<img width="427" height="86" alt="image" src="https://github.com/user-attachments/assets/d07fd216-443b-4201-a580-a68c497fed0d" />

<img width="534" height="138" alt="image" src="https://github.com/user-attachments/assets/8b62d8ff-5d04-4e2c-99c6-eeeca87ddd51" />

<img width="522" height="121" alt="image" src="https://github.com/user-attachments/assets/47348f58-c30d-4fd2-939f-372fdbf6b4e4" />


When attempted a random username and password to see what the response gave I was able to find that it just spits you back to the login screen without a lot of useful information given that I was able to find.

On the /password/reset page after clicking "Forgot your Password?" there is one field to enter a email address and one clickable button to send password reset link, on burpsuite I found "/password/email" for when the user input the email, and clicks send password reset link, it sends the a POST request to "/password/email".

<img width="430" height="95" alt="image" src="https://github.com/user-attachments/assets/422e2965-e59e-4df2-9300-1de57fcffbe3" />

When typing /password/email into the search bar it will send a GET request not a POST, the server should throw a invalid response.

<img width="1440" height="813" alt="image" src="https://github.com/user-attachments/assets/fb9decde-b524-4185-b3e3-d6811f44c4e1" />

I get thrown the error above. This is similar to what I expected, but I though it would say that the page is invalid. Because I used the wrong method, it gave me debug mode response because debug mode is on it showed me the servers code, file paths, and setup. Normally in a production environment debug mode should be off. On the left side it shows the stack trace, where i can see everything that happened before it crashed.

<img width="423" height="95" alt="image" src="https://github.com/user-attachments/assets/4f165993-e9d1-4744-b483-42b548f33534" />

I found the DB_PORT, DB_DATABASE, DB_USERNAME, DB_PASSWORD

<img width="625" height="169" alt="image" src="https://github.com/user-attachments/assets/a0caa390-5a3a-49a7-a55f-a98a079d8441" />

I found /var/www/electra/public this is the web root, the folder the website is served from.

<img width="796" height="65" alt="image" src="https://github.com/user-attachments/assets/b6cc6ec7-4f9e-4003-92a6-3044080d0dd6" />

The website uses Laravel (PHP), which uses Symfony components.

<img width="634" height="45" alt="image" src="https://github.com/user-attachments/assets/ac08bf66-66b7-4cc9-93f2-c1cfbf8d88f3" />

I also found APP_KEY Laravel uses this key to encrypt and sign its cookies

From BurpSuite I did not find anything extra worth noting

I wanted to check out "/css/" to see what it gave

<img width="1101" height="524" alt="image" src="https://github.com/user-attachments/assets/0d0de54d-e75a-4f80-9ad3-4ef54d8c6d1d" />

It took me to a index of /css where i could see app.css, common.css, and style.css I did not find anything valuable by clicking on these.

On Burb i did not find anything useful, but I will probably come back to this later.



**New Connection/Register**

Clicking New Connection/Register takes you to "/register" from here you can see a form with a Name, E-Mail Address, Connection Id, Address, Password, Confirm Password Fields, and a Register button.

<img width="1429" height="752" alt="image" src="https://github.com/user-attachments/assets/968e5e49-f097-4ed9-a073-bd6d0d7e52fd" />

On burp I found the following:

I found the server sets a session cookie called electra_session, which identifies whoever is logged in, so stealing it lets an attacker act as that user.

<img width="533" height="86" alt="image" src="https://github.com/user-attachments/assets/a147f083-e118-49ad-a0d7-2f434c74ee6a" />

I found the page includes a CSRF token in a <meta name="csrf-token"> tag (the same value as the form’s hidden _token), which the app is supposed to check so other websites can’t send requests on a user’s behalf.

<img width="390" height="81" alt="image" src="https://github.com/user-attachments/assets/6698a1b3-dee9-4830-b364-dd16ab8ff960" />

I did not find anything else worth noting.

**Bill Lookup**

Clicking Bill Lookup takes you to /lookup with one form field that states it requires the 10 digit connection ID. 

On Burp i did not find anything worth noting.

After entering a random 10 digit code did not give a lot of information but when i typed 4100237811 the example the website gives it shows a lot of querys for that bill.

<img width="1137" height="650" alt="image" src="https://github.com/user-attachments/assets/28f91398-0f69-480b-9ec2-d989c055936f" />
<img width="341" height="39" alt="image" src="https://github.com/user-attachments/assets/b57aa0d5-4b7f-4db0-bbb4-478a0a68bf9f" />

I did not find anything more on burp.


**Quick Check**

Clicking Quick Check takes you to "/quick/check" where it has one field to enter a 10 digit connection ID for new customers to see if their connection ID is already registered in the system before creating a account.

<img width="1384" height="464" alt="image" src="https://github.com/user-attachments/assets/c91bbc8e-c54a-41e6-b52c-ae841ec523d0" />

On burp I did not find anything new worth noting.

When typing a random 10 digits I got a response back saying it exists in the system

<img width="1239" height="597" alt="image" src="https://github.com/user-attachments/assets/04765b67-e9b0-44bd-8528-00006faf3879" />

On Burp I did not find anything worth noting.

** Staff Login/Staff**

After clicking Staff Login/Staff it takes you to /admin/login It appears to be similar to the regular login form, with E-Mail/Password Boxes and a remember me check box, with a login button and a forgot your password hyperlink as well. The only visible change is the admin login header.

<img width="870" height="329" alt="image" src="https://github.com/user-attachments/assets/522a09b4-0e92-4f88-b488-7d32565345d1" />

From Burp suite I noticed nothing new worth noting.

I tried changing directories from /admin/login to /admin to see what it did, it redirected to /login 

<img width="446" height="141" alt="image" src="https://github.com/user-attachments/assets/cfe592a1-7e93-46a4-a5df-b599fd10329e" />

clicking "Forgot your password" Takes you to the same page /password/reset as normal users.

### As a logged in user

After logging in we are brought to "/home" where we see Bill Lookup, Quick Check, My Dashboard, My Account, and Upload Documents. "/home" is the main dashboard I will talk about the findings later on.

**Bill Lookup**

**Quick Check**

**My Dashboard**

**My Account**

**Upload Documents**

