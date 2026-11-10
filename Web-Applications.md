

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

Clicking on Customer Login/Login hyper links takes the user to /login, this has two input fields for E-Mail and Password, a checkbox for "Remember me" a Login button and a "Forgot your password?" hyperlink

Looking at burp suite I am able to learn the Server runs on Apache/2.4.67, What the  Cross-Site Request Forgery token is from a GET request. Two links under styles "/css/app.css" and "/css/common.css". Under Scripts section I saw "/js/app.js". I also saw the input fields for username and password, there was nothing else that I found that stuck out.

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

I get thrown the error above. This is similar to what I expected, but I though it would say that the page is invalid. Because I used the wrong method, it gave me debug mode response because debug mode is on it showed me the servers code, file paths, and setup. Normally in a production environment debug mode should be off. Any Error would trigger debug page. On the left side it shows the stack trace, where i can see everything that happened before it crashed. 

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

It took me to a index of /css where i could see app.css, common.css, and style.css I did not find anything valuable by clicking on these. This could mean other higher value folders are also accessible.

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

I found the following inputs

input="_token"

<img width="388" height="82" alt="image" src="https://github.com/user-attachments/assets/198fc37f-6298-4685-bcba-60e876b3d694" />

input="name"

<img width="356" height="169" alt="image" src="https://github.com/user-attachments/assets/9128e4b7-9ebc-4fb2-a293-240c11a23f56" />

input="email"

<img width="407" height="181" alt="image" src="https://github.com/user-attachments/assets/5b0994f9-ff17-4a88-8985-a79315965d67" />

input="customerId"

<img width="392" height="232" alt="image" src="https://github.com/user-attachments/assets/9da3ef3b-6299-4c3f-a197-fd21bb57f75f" />

input="address"

<img width="381" height="185" alt="image" src="https://github.com/user-attachments/assets/17f35488-731c-4294-b014-b26937db8627" />

input="password"

<img width="391" height="175" alt="image" src="https://github.com/user-attachments/assets/ea725c31-be80-446e-8716-11e4bcb0f4ad" />

input="password-confirm"

<img width="417" height="263" alt="image" src="https://github.com/user-attachments/assets/70b3bbc0-f322-4f9e-b107-ed0c5b17355d" />

input="submit"

<img width="373" height="87" alt="image" src="https://github.com/user-attachments/assets/be3ab5f1-0aae-4175-a2f3-da4a8b76d321" />

**Bill Lookup**

Clicking Bill Lookup takes you to /lookup with one form field that states it requires the 10 digit connection ID. 

On Burp i did not find anything worth noting.

After entering a random 10 digit code did not give a lot of information but when i typed 4100237811 the example the website gives it shows the billing statements for that bill. This means anyone can view any customers bills just by knowing a connection ID

<img width="1137" height="650" alt="image" src="https://github.com/user-attachments/assets/28f91398-0f69-480b-9ec2-d989c055936f" />
<img width="341" height="39" alt="image" src="https://github.com/user-attachments/assets/b57aa0d5-4b7f-4db0-bbb4-478a0a68bf9f" />

It echos the users input which could allow for XSS/SQLi

I did not find anything more on burp.


**Quick Check**

Clicking Quick Check takes you to "/quick/check" where it has one field to enter a 10 digit connection ID for new customers to see if their connection ID is already registered in the system before creating a account.

<img width="1384" height="464" alt="image" src="https://github.com/user-attachments/assets/c91bbc8e-c54a-41e6-b52c-ae841ec523d0" />

On burp I did not find anything new worth noting.

When typing a random 10 digits I got a response back saying it exists in the system

<img width="1239" height="597" alt="image" src="https://github.com/user-attachments/assets/04765b67-e9b0-44bd-8528-00006faf3879" />

I tried other random numbers, they did not exist so I think I just guessed a correct one.

On Burp I did not find anything worth noting.

input="connection"

<img width="359" height="174" alt="image" src="https://github.com/user-attachments/assets/4dd812cd-1f07-4874-81c5-cd6be90bef26" />


** Staff Login/Staff**

After clicking Staff Login/Staff it takes you to /admin/login It appears to be similar to the regular login form, with E-Mail/Password Boxes and a remember me check box, with a login button and a forgot your password hyperlink as well. The only visible change is the admin login header.

<img width="870" height="329" alt="image" src="https://github.com/user-attachments/assets/522a09b4-0e92-4f88-b488-7d32565345d1" />

From Burp suite I noticed nothing new worth noting.

I tried changing directories from /admin/login to /admin to see what it did, it redirected to /login 

<img width="446" height="141" alt="image" src="https://github.com/user-attachments/assets/cfe592a1-7e93-46a4-a5df-b599fd10329e" />

clicking "Forgot your password" Takes you to the same page /password/reset as normal users.

input="_token"

<img width="386" height="89" alt="image" src="https://github.com/user-attachments/assets/ffdd9fb0-4854-4cfd-af9a-91ee238672a0" />

input="email"

<img width="379" height="185" alt="image" src="https://github.com/user-attachments/assets/6ba5d605-a380-438d-8fba-4f515fdd3c51" />

input="password"

<img width="365" height="165" alt="image" src="https://github.com/user-attachments/assets/9320ee17-8ab8-4f1a-a8e7-c0a33e567a52" />

input="remember"

<img width="366" height="156" alt="image" src="https://github.com/user-attachments/assets/777a1187-01ff-4eb4-9793-5013652b5d31" />


### As a logged in user

After logging in we are brought to "/home" where we see Bill Lookup, Quick Check, My Dashboard, My Account, and Upload Documents. "/home" is the main dashboard I will talk about the findings later on.

**Bill Lookup**

Takes you to "/lookup", like before nothing new

**Quick Check**

Takes you to "/quick/check", like before nothing new

**My Dashboard**

This has a lot of new things, clicking My Dashboard takes you to "/home" where you can see user details, a hyperlink to edit account details, upoad documents, and statement lookup. There is also a way to pay of pending Bill Amount, but the current amount is $0 and you can select the method, Credit Card, Debit Card, and Net Banking, you can also see previously issued bills. and at the bottom there is a button to download bills based of of month and year from January 2015 to December 2029.

<img width="1437" height="769" alt="image" src="https://github.com/user-attachments/assets/9ccd0a70-3889-4529-a971-af8c6a439035" />

<img width="1227" height="802" alt="image" src="https://github.com/user-attachments/assets/ec41057f-5c97-48d6-8e68-c6eec766d8a2" />

From Burp, I noticed the Download bills button takes the user that clocks it to /home/pdf

/home/pdf takes month and year as parameters.

<img width="595" height="173" alt="image" src="https://github.com/user-attachments/assets/87cef801-93e2-445e-ba55-fa5a49342771" />

<img width="556" height="187" alt="image" src="https://github.com/user-attachments/assets/f82c3318-48b8-4cd6-9642-78f245d7d659" />


for "/home":

input="_token"

<img width="373" height="117" alt="image" src="https://github.com/user-attachments/assets/98881f1c-f5db-4419-bbfd-3ea6b6fd2878" />

input="radios"

<img width="715" height="267" alt="image" src="https://github.com/user-attachments/assets/4e469042-5284-4c5f-bd12-a6e79f60b664" />


<img width="466" height="108" alt="image" src="https://github.com/user-attachments/assets/66188e38-0a8f-4990-81ea-9763b3e6ffcf" />
There was nothing else worth noting from Burp at this time.

Going to /home/pdf as a GET request crashes similar to /password/email and shows relatively the same information

<img width="1403" height="751" alt="image" src="https://github.com/user-attachments/assets/49920c25-3f8f-42d2-a21b-3fbee17765f2" />



Clicking the "Edit account details" hyperlink takes the user to "/home/profile" Where there are four fields, Full Name, E-mail Address, Billing Address, and New Password, which can be left blank if the user does not want to change the password. and then a save changes button.

<img width="1439" height="612" alt="image" src="https://github.com/user-attachments/assets/65f788f6-5869-4cda-8faf-8f50a9ee7586" />


From Burp, I noticed the form goes to /home/profile/update

<img width="433" height="78" alt="image" src="https://github.com/user-attachments/assets/35421f29-ab21-4900-af50-25aacf9caf98" />

and that changes are applied immediately and there is no confirmation step required.

After clicking the Save Changes button, it sends a GET request that looks like the following

<img width="541" height="326" alt="image" src="https://github.com/user-attachments/assets/42124a1d-e92a-4d36-ab01-931f254f6471" />

I found that saving My Account sends a GET request to /home/profile/update with every field in the URL, which means private data like passwords ends up in browser history and server logs. The request includes id=1, my user ID taken from a hidden form field, which means the server lets the browser choose which account gets changed. IT also has no CSRF _token, which means another website could trigger this change for a logged-in user.


going to /home/profile/update from the search bars, just sets a empty GET request so nothing appears to update

<img width="518" height="176" alt="image" src="https://github.com/user-attachments/assets/c1b0d05f-6c9c-4ce4-90c0-5641e9f98aff" />


Clicking the Upload documents hyperlink takes the user to /home/upload, where the user can upload a JPG / PNG max 5 MB document for proof of payment and the user can upload a profile photo. The page also states at the bottom "uploaded documents are stored under http://192.168.77.80/uploads and are scanned by the eLECTRA malware filter overnight". These are just words and do not prove anything. There are also two browser buttons, to pick a file, and a Upload Document button and a Upload Photo button.

<img width="1436" height="777" alt="image" src="https://github.com/user-attachments/assets/4d196590-8bcb-47b8-90eb-1467a358539e" />

From burp, I saw that the Upload document button goes to /home/upload and then stored in "/uploads"

<img width="404" height="216" alt="image" src="https://github.com/user-attachments/assets/929f92d8-60e4-4716-b9d9-8f5fccd3dcc7" />

input="file"

<img width="512" height="197" alt="image" src="https://github.com/user-attachments/assets/8bc1d40c-b10c-43ee-b63b-066186e34d14" />

input="file
<img width="522" height="205" alt="image" src="https://github.com/user-attachments/assets/f09f9c67-80c1-4630-8d0d-ab6dff38e221" />



for the Upload photo button it takes the user to /home/upload/avatar

<img width="388" height="95" alt="image" src="https://github.com/user-attachments/assets/1dba5dc5-4083-463c-a049-0aa1c5174f93" />

going to /uploads it shows the index of /uploads, similiar to "/css". Anyone can access this with no login and can view every customers uploaded documents.

<img width="871" height="337" alt="image" src="https://github.com/user-attachments/assets/5b7c7744-392d-45ce-aed7-11e13de249f0" />

Going to /home/upload/avatar Crashes because it expects a POST request not GET

<img width="1389" height="745" alt="image" src="https://github.com/user-attachments/assets/ce3706d5-7db9-4ef2-b174-6eca9c4b4a1e" />

Clicking the "Statement lookup hyperlink takes the user to /lookup, like when not logged in, nothing new

<img width="1374" height="511" alt="image" src="https://github.com/user-attachments/assets/dd5cbceb-8118-4205-849e-23aa72b1de7d" />

Clicking the Pay Now button takes the user to /home/pay but then redirects to "/admin" this is strange.

<img width="1069" height="455" alt="image" src="https://github.com/user-attachments/assets/1e712553-7532-47f8-93df-6f25143b8572" />



**My Account**

Takes the user to /home/profile, same as before.

**Upload Documents**

Takes the user to /home/upload, same as before.
