## Task 1: Lab Access & Burp Setup

<img width="864" height="543" alt="image" src="https://github.com/user-attachments/assets/2a2d2520-c9c5-4775-9970-8dfea84065a2" />

Here I have set up Burp to intercept a request to the lab URL.

## Task 2: Map the Application

### Methodology

Pentesters usually follow this loop: map → authenticate → probe inputs → tamper data/IDs → test uploads → review client-side behaviour → chain.

I will be looking through every feature that the website has to offer.

---

## Part 1: Anonymous (Not Logged In)

### Main Page

<img width="1437" height="665" alt="image" src="https://github.com/user-attachments/assets/73b7f8ab-063c-46b5-af4f-fca0ed80225f" />

Before logging in, the main page has 5 hyperlinks: Customer Login/Login, New Connection/Register, Bill Lookup, Quick Check, and Staff Login/Staff.

### Customer Login (`/login`)

Clicking Customer Login/Login takes the user to `/login`. The page has two input fields (E-Mail and Password), a "Remember Me" checkbox, a Login button, and a "Forgot your password?" hyperlink.

In Burp, the response shows the server runs Apache/2.4.67 (Debian). The page includes a CSRF `_token`, two stylesheets (`/css/app.css` and `/css/common.css`), and one script (`/js/app.js`). The form fields are `email` and `password`. Nothing else stood out.

<img width="562" height="139" alt="image" src="https://github.com/user-attachments/assets/42b95071-7286-465c-8a6b-c857101175c6" />

<img width="392" height="62" alt="image" src="https://github.com/user-attachments/assets/0dd1f134-e307-45ff-b5a5-e0df5ed8d8bd" />

<img width="527" height="105" alt="image" src="https://github.com/user-attachments/assets/f6174037-2088-415d-b325-db2ee3c60f3e" />

<img width="427" height="86" alt="image" src="https://github.com/user-attachments/assets/d07fd216-443b-4201-a580-a68c497fed0d" />

<img width="534" height="138" alt="image" src="https://github.com/user-attachments/assets/8b62d8ff-5d04-4e2c-99c6-eeeca87ddd51" />

<img width="522" height="121" alt="image" src="https://github.com/user-attachments/assets/47348f58-c30d-4fd2-939f-372fdbf6b4e4" />


When I attempted a random email and password, it just sent me back to the login screen without giving any useful information.

In Burp, the `/login` response sets the `electra_session` cookie without the `HttpOnly`, `Secure`, or `SameSite` flags. This means JavaScript (XSS) can steal it, it travels unencrypted, and other websites can make the browser send it.

<img width="712" height="258" alt="image" src="https://github.com/user-attachments/assets/468167c1-4044-4c91-8407-a0bed04820c4" />

**Inputs:** `_token`, `email`, `password`, `remember`

<img width="503" height="104" alt="image" src="https://github.com/user-attachments/assets/63231535-dcab-4549-83ff-ab0250501038" />

<img width="516" height="125" alt="image" src="https://github.com/user-attachments/assets/cfa3b94a-07d2-4f9c-af61-9d58d5a5de8d" />

<img width="604" height="88" alt="image" src="https://github.com/user-attachments/assets/74f48ba2-4e83-4f0f-b97e-01b26db9e037" />

<img width="468" height="119" alt="image" src="https://github.com/user-attachments/assets/fbdbb4ed-cfa4-4f30-89b4-5543aa0280cb" />

### Password Reset (`/password/reset` → `/password/email`)

Clicking "Forgot your password?" takes the user to `/password/reset`. The page has one field to enter an email address and a "Send Password Reset Link" button. In Burp, I found that when the user enters their email and clicks the button, the browser sends a POST request to `/password/email`.

<img width="430" height="95" alt="image" src="https://github.com/user-attachments/assets/422e2965-e59e-4df2-9300-1de57fcffbe3" />

**Inputs:** `_token`, `email`

<img width="527" height="93" alt="image" src="https://github.com/user-attachments/assets/8d9ba3de-71a2-4791-a9c8-6e93b6bbb47c" />

<img width="552" height="114" alt="image" src="https://github.com/user-attachments/assets/39dfb192-d7af-44de-a790-b18f87cffd9c" />

### Debug Mode Information Leak (GET `/password/email`)

Typing `/password/email` into the address bar sends a GET request instead of a POST, so the server should return an error.

<img width="1440" height="813" alt="image" src="https://github.com/user-attachments/assets/fb9decde-b524-4185-b3e3-d6811f44c4e1" />

I got the error above. This is similar to what I expected, but I thought it would just say the page is invalid. Because debug mode is on, the error page showed me the server's code, file paths, and setup. In a production environment, debug mode should be off. Any error triggers this debug page, not just the wrong method. On the left side is the stack trace, which shows everything that happened before the crash.

<img width="423" height="95" alt="image" src="https://github.com/user-attachments/assets/4f165993-e9d1-4744-b483-42b548f33534" />

I found the `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD`.

<img width="625" height="169" alt="image" src="https://github.com/user-attachments/assets/a0caa390-5a3a-49a7-a55f-a98a079d8441" />

I found `/var/www/electra/public`. This is the web root, the folder the website is served from.

<img width="796" height="65" alt="image" src="https://github.com/user-attachments/assets/b6cc6ec7-4f9e-4003-92a6-3044080d0dd6" />

The website uses Laravel (PHP), which uses Symfony components.

<img width="634" height="45" alt="image" src="https://github.com/user-attachments/assets/ac08bf66-66b7-4cc9-93f2-c1cfbf8d88f3" />

I also found the `APP_KEY`. Laravel uses this key to encrypt and sign its cookies.

In Burp, I did not find anything extra worth noting.

### Directory Listing (`/css/`)

I wanted to check out `/css/` to see what it gave.

<img width="1101" height="524" alt="image" src="https://github.com/user-attachments/assets/0d0de54d-e75a-4f80-9ad3-4ef54d8c6d1d" />

It showed an "Index of /css" page listing `app.css`, `common.css`, and `style.css`. I did not find anything valuable in these files, but directory listing being enabled could mean other higher-value folders are also browsable.

In Burp, I did not find anything useful, but I will probably come back to this later.

### New Connection/Register (`/register`)

Clicking New Connection/Register takes the user to `/register`. The form has Name, E-Mail Address, Connection Id, Address, Password, and Confirm Password fields, and a Register button.

<img width="1429" height="752" alt="image" src="https://github.com/user-attachments/assets/968e5e49-f097-4ed9-a073-bd6d0d7e52fd" />

In Burp, I found the following:

I found the server sets a session cookie called `electra_session`, which identifies whoever is logged in, so stealing it lets an attacker act as that user.

<img width="533" height="86" alt="image" src="https://github.com/user-attachments/assets/a147f083-e118-49ad-a0d7-2f434c74ee6a" />

I found the page includes a CSRF token in a `<meta name="csrf-token">` tag (the same value as the form's hidden `_token`), which the app is supposed to check so other websites can't send requests on a user's behalf.

<img width="390" height="81" alt="image" src="https://github.com/user-attachments/assets/6698a1b3-dee9-4830-b364-dd16ab8ff960" />

I did not find anything else worth noting.

**Inputs:** `_token`, `name`, `email`, `customerId`, `address`, `password`, `password_confirmation`

<img width="388" height="82" alt="image" src="https://github.com/user-attachments/assets/198fc37f-6298-4685-bcba-60e876b3d694" />

<img width="356" height="169" alt="image" src="https://github.com/user-attachments/assets/9128e4b7-9ebc-4fb2-a293-240c11a23f56" />

<img width="407" height="181" alt="image" src="https://github.com/user-attachments/assets/5b0994f9-ff17-4a88-8985-a79315965d67" />

<img width="392" height="232" alt="image" src="https://github.com/user-attachments/assets/9da3ef3b-6299-4c3f-a197-fd21bb57f75f" />

<img width="381" height="185" alt="image" src="https://github.com/user-attachments/assets/17f35488-731c-4294-b014-b26937db8627" />

<img width="391" height="175" alt="image" src="https://github.com/user-attachments/assets/ea725c31-be80-446e-8716-11e4bcb0f4ad" />

<img width="417" height="263" alt="image" src="https://github.com/user-attachments/assets/70b3bbc0-f322-4f9e-b107-ed0c5b17355d" />

### Bill Lookup (`/lookup`)

Clicking Bill Lookup takes the user to `/lookup`, which has one form field that requires a 10-digit connection ID.

Entering a random 10-digit code did not give much information, but when I typed `4100237811` (the example the website gives), it showed the billing statements for that connection. This means anyone can view any customer's bills just by knowing a connection ID.

<img width="1137" height="650" alt="image" src="https://github.com/user-attachments/assets/28f91398-0f69-480b-9ec2-d989c055936f" />
<img width="341" height="39" alt="image" src="https://github.com/user-attachments/assets/b57aa0d5-4b7f-4db0-bbb4-478a0a68bf9f" />

The page echoes the user's input back, which could allow for XSS/SQLi.

In Burp, I did not find anything more worth noting.

**Inputs:** `_token`, `connection`

<img width="492" height="108" alt="image" src="https://github.com/user-attachments/assets/f7458d78-6a5e-4918-b536-10181df985dd" />

<img width="522" height="133" alt="image" src="https://github.com/user-attachments/assets/5d531ed8-21c2-4fa3-8a85-e964b46ec116" />

### Quick Check (`/quick/check`)

Clicking Quick Check takes the user to `/quick/check`, which has one field to enter a 10-digit connection ID. It lets new customers see whether their connection ID is already registered before creating an account.

<img width="1384" height="464" alt="image" src="https://github.com/user-attachments/assets/c91bbc8e-c54a-41e6-b52c-ae841ec523d0" />

When I typed a random 10-digit number, I got a response saying it exists in the system.

<img width="1239" height="597" alt="image" src="https://github.com/user-attachments/assets/04765b67-e9b0-44bd-8528-00006faf3879" />

I tried other random numbers and they did not exist, so I think I just guessed a correct one.

In Burp, I did not find anything worth noting.

**Inputs:** `connection`

<img width="359" height="174" alt="image" src="https://github.com/user-attachments/assets/4dd812cd-1f07-4874-81c5-cd6be90bef26" />

### Staff Login (`/admin/login`)

Clicking Staff Login/Staff takes the user to `/admin/login`. It looks like the regular login form, with E-Mail and Password boxes, a "Remember Me" checkbox, a Login button, and a "Forgot your password?" hyperlink. The only visible difference is the admin login header.

<img width="870" height="329" alt="image" src="https://github.com/user-attachments/assets/522a09b4-0e92-4f88-b488-7d32565345d1" />

In Burp, I noticed nothing new worth noting.

I tried changing the path from `/admin/login` to `/admin` to see what it did. It redirected to `/login`.

<img width="446" height="141" alt="image" src="https://github.com/user-attachments/assets/cfe592a1-7e93-46a4-a5df-b599fd10329e" />

Clicking "Forgot your password?" takes the user to the same `/password/reset` page as normal users.

**Inputs:** `_token`, `email`, `password`, `remember`

<img width="386" height="89" alt="image" src="https://github.com/user-attachments/assets/ffdd9fb0-4854-4cfd-af9a-91ee238672a0" />

<img width="379" height="185" alt="image" src="https://github.com/user-attachments/assets/6ba5d605-a380-438d-8fba-4f515fdd3c51" />

<img width="365" height="165" alt="image" src="https://github.com/user-attachments/assets/9320ee17-8ab8-4f1a-a8e7-c0a33e567a52" />

<img width="366" height="156" alt="image" src="https://github.com/user-attachments/assets/777a1187-01ff-4eb4-9793-5013652b5d31" />

---

## Part 2: Logged In as a Customer

After logging in, the user is brought to `/home`. The navigation bar shows Bill Lookup, Quick Check, My Dashboard, My Account, and Upload Documents.

- **Bill Lookup:** takes the user to `/lookup`, same as before. Nothing new.
- **Quick Check:** takes the user to `/quick/check`, same as before. Nothing new.
- **My Account:** takes the user to `/home/profile` (covered below).
- **Upload Documents:** takes the user to `/home/upload` (covered below).

### My Dashboard (`/home`)

Clicking My Dashboard takes the user to `/home`, where they can see their user details, a hyperlink to edit account details, upload documents, and statement lookup. There is also a way to pay off the pending bill amount (currently $0) using Credit Card, Debit Card, or Net Banking. The user can also see previously issued bills. At the bottom there is a button to download bills based on month and year, from January 2015 to December 2029.

<img width="1437" height="769" alt="image" src="https://github.com/user-attachments/assets/9ccd0a70-3889-4529-a971-af8c6a439035" />

<img width="1227" height="802" alt="image" src="https://github.com/user-attachments/assets/ec41057f-5c97-48d6-8e68-c6eec766d8a2" />

**Inputs (`/home` payment form):** `_token`, `radios`

<img width="373" height="117" alt="image" src="https://github.com/user-attachments/assets/98881f1c-f5db-4419-bbfd-3ea6b6fd2878" />

<img width="715" height="267" alt="image" src="https://github.com/user-attachments/assets/4e469042-5284-4c5f-bd12-a6e79f60b664" />

#### Download Bills (`/home/pdf`)

In Burp, I noticed the Download Bills button sends the user who clicks it to `/home/pdf`.

<img width="466" height="108" alt="image" src="https://github.com/user-attachments/assets/66188e38-0a8f-4990-81ea-9763b3e6ffcf" />

**Inputs:** `month`, `year`

<img width="595" height="173" alt="image" src="https://github.com/user-attachments/assets/87cef801-93e2-445e-ba55-fa5a49342771" />

<img width="556" height="187" alt="image" src="https://github.com/user-attachments/assets/f82c3318-48b8-4cd6-9642-78f245d7d659" />

There was nothing else worth noting in Burp at this time.

Going to `/home/pdf` with a GET request crashes, similar to `/password/email`, and shows roughly the same debug information.

<img width="1403" height="751" alt="image" src="https://github.com/user-attachments/assets/49920c25-3f8f-42d2-a21b-3fbee17765f2" />

#### Pay Now (`/home/pay`)

Clicking the Pay Now button takes the user to `/home/pay`, which redirects to `/admin`, which then redirects to `/login`. A customer button sending the user toward the staff area is strange.

<img width="1069" height="455" alt="image" src="https://github.com/user-attachments/assets/1e712553-7532-47f8-93df-6f25143b8572" />

I found the Pay Now button is a plain link (`<a href="/home/pay">`), not a form submit, which means the selected payment method (`radios` = 1/2/3) is never sent to the server. Payment is either unfinished or broken, and it redirects the customer toward `/admin`.

<img width="589" height="229" alt="image" src="https://github.com/user-attachments/assets/9c6b5ca6-7b1d-4c78-ac5d-40bca319d921" />

<img width="631" height="275" alt="image" src="https://github.com/user-attachments/assets/848f0690-ffc7-4645-9fda-3b14844e1c3e" />

#### Statement Lookup

Clicking the "Statement lookup" hyperlink takes the user to `/lookup`, the same as when not logged in. Nothing new.

<img width="1374" height="511" alt="image" src="https://github.com/user-attachments/assets/dd5cbceb-8118-4205-849e-23aa72b1de7d" />

### Edit Account Details (`/home/profile` → `/home/profile/update`)

Clicking the "Edit account details" hyperlink takes the user to `/home/profile`. There are four fields (Full Name, E-Mail Address, Billing Address, and New Password, which can be left blank to keep the current password) and a Save Changes button.

<img width="1439" height="612" alt="image" src="https://github.com/user-attachments/assets/65f788f6-5869-4cda-8faf-8f50a9ee7586" />

In Burp, I noticed the form submits to `/home/profile/update`, and changes are applied immediately with no confirmation step.

<img width="433" height="78" alt="image" src="https://github.com/user-attachments/assets/35421f29-ab21-4900-af50-25aacf9caf98" />

After clicking Save Changes, the browser sends a GET request that looks like this:

<img width="541" height="326" alt="image" src="https://github.com/user-attachments/assets/42124a1d-e92a-4d36-ab01-931f254f6471" />

**Inputs:** `id`, `name`, `email`, `address`, `password`

I found that saving My Account sends a GET request to `/home/profile/update` with every field in the URL, which means private data like passwords ends up in browser history and server logs. The request includes `id=1`, my user ID taken from a hidden form field, which means the server lets the browser choose which account gets changed. It also has no CSRF `_token`, which means another website could trigger this change for a logged-in user.

Going to `/home/profile/update` from the address bar sends an empty GET request, so nothing appears to update.

<img width="518" height="176" alt="image" src="https://github.com/user-attachments/assets/c1b0d05f-6c9c-4ce4-90c0-5641e9f98aff" />

### Upload Documents (`/home/upload` and `/home/upload/avatar`)

Clicking the Upload Documents hyperlink takes the user to `/home/upload`, where they can upload a JPG/PNG document (max 5 MB) as proof of payment, and upload a profile photo. The page states at the bottom: "uploaded documents are stored under http://192.168.77.80/uploads and are scanned by the eLECTRA malware filter overnight." These are just words and do not prove anything. There are two file-picker buttons, an Upload Document button, and an Upload Photo button.

<img width="1436" height="777" alt="image" src="https://github.com/user-attachments/assets/4d196590-8bcb-47b8-90eb-1467a358539e" />

In Burp, I saw that the Upload Document button sends the file to `/home/upload`, and the file is then stored in `/uploads`.

<img width="404" height="216" alt="image" src="https://github.com/user-attachments/assets/929f92d8-60e4-4716-b9d9-8f5fccd3dcc7" />

**Inputs (`/home/upload`):** `file`

<img width="512" height="197" alt="image" src="https://github.com/user-attachments/assets/8bc1d40c-b10c-43ee-b63b-066186e34d14" />

The Upload Photo button sends the file to `/home/upload/avatar`.

<img width="388" height="95" alt="image" src="https://github.com/user-attachments/assets/1dba5dc5-4083-463c-a049-0aa1c5174f93" />

**Inputs (`/home/upload/avatar`):** `avatar`

<img width="471" height="238" alt="image" src="https://github.com/user-attachments/assets/b92211f3-eec7-4f1c-a996-d75a29e9e2d2" />

Going to `/home/upload/avatar` in the address bar crashes because it expects a POST request, not a GET.

<img width="1389" height="745" alt="image" src="https://github.com/user-attachments/assets/ce3706d5-7db9-4ef2-b174-6eca9c4b4a1e" />

### Directory Listing (`/uploads/`)

Going to `/uploads` shows an "Index of /uploads" page, similar to `/css/`. Anyone can access this with no login and view every customer's uploaded documents.

<img width="871" height="337" alt="image" src="https://github.com/user-attachments/assets/5b7c7744-392d-45ce-aed7-11e13de249f0" />

### Endpoint Map

| Endpoint | Method | Who | Inputs | Notes |
|---|---|---|---|---|
| `/login` | GET (page) / POST (submit) | Anyone | `_token`, `email`, `password`, `remember` | Sets `electra_session` without `HttpOnly`/`Secure`/`SameSite` |
| `/password/reset` | GET | Anyone | None | Page with the reset form |
| `/password/email` | POST | Anyone | `_token`, `email` | GET crashes into the debug page (leaks `.env`) |
| `/register` | GET (page) / POST (submit) | Anyone | `_token`, `name`, `email`, `customerId`, `address`, `password`, `password_confirmation` | Anyone can create a customer account.|
| `/lookup` | GET | Anyone | `_token`, `connection` | Shows any customer's bills; echoes input (XSS/SQLi candidate) |
| `/quick/check` | GET | Anyone | `connection` | Answers whether a connection ID exists |
| `/admin/login` | GET (page) / POST (submit) | Anyone | `_token`, `email`, `password`, `remember` | Staff login |
| `/admin` | GET | Staff | Not yet accessed | Redirects to `/login` without staff access |
| `/home` | GET | Customer | None (the `radios` payment choice is never submitted) | Customer dashboard |
| `/home/pay` | GET | Customer | None | Reached through a plain link; redirects to `/admin` → `/login` |
| `/home/pdf` | POST | Customer | `month`, `year` | GET crashes into the debug page |
| `/home/profile` | GET | Customer | None | Edit account page |
| `/home/profile/update` | GET | Customer | `id`, `name`, `email`, `address`, `password` | Write over GET; `id` from hidden field (IDOR); no CSRF token |
| `/home/upload` | GET (page) / POST (submit) | Customer | `file` | Document upload, stored in `/uploads/` |
| `/home/upload/avatar` | POST | Customer | `avatar` | Photo upload; GET crashes into the debug page |
| `/uploads/` | GET | Anyone | None | Directory listing of customer uploads |
| `/css/` | GET | Anyone | None | Directory listing |

### Role Matrix

- **Anonymous:** `/login`, `/password/reset`, `/password/email`, `/register`, `/lookup`, `/quick/check`, `/admin/login`, `/uploads/`, `/css/`
- **Customer:** everything anonymous can reach, plus `/home`, `/home/pay`, `/home/pdf`, `/home/profile`, `/home/profile/update`, `/home/upload`, `/home/upload/avatar`
- **Staff:** not yet accessed (`/admin` redirects to `/login` without staff access)

### Findings Summary

- **Debug mode enabled:** Any error shows a full Laravel debug page with the stack trace, source code, file paths, and the `.env` file (database credentials and `APP_KEY`). Attackers get the database login and the key used to encrypt and sign cookies, without logging in.
- **Directory listing enabled:** `/uploads/` and `/css/` show "Index of" pages. Anyone can browse every customer's uploaded documents without logging in, and can see exactly where uploaded files are stored.
- **Session cookie missing security flags:** `electra_session` is set without `HttpOnly`, `Secure`, or `SameSite`. JavaScript (XSS) can steal it, it travels unencrypted over HTTP, and other websites can make the browser send it.
- **Profile update is insecure:** `/home/profile/update` saves changes over GET, so passwords end up in URLs, browser history and logs. It takes the account `id` from a hidden field (possible IDOR) and has no CSRF token.
- **Bill Lookup exposes customer data:** `/lookup` shows any customer's billing history to anyone who enters a valid connection ID, with no login required.
- **Bill Lookup echoes user input:** The connection ID is printed back on the page, making it a candidate for XSS and SQL injection testing.
- **Server version disclosure:** The `Server` header reveals `Apache/2.4.67 (Debian)`, which helps attackers match known vulnerabilities.
- **Broken payment flow:** Pay Now is a plain link to `/home/pay` that never sends the selected payment method, and it redirects the customer to `/admin` → `/login`.

## Task 3: Recon / Information Disclosure

I will look for /robots.txt, /install-notes.txt, and /nonexistent-page, If I did not already look at /uploads/ I would look there

### `/robots.txt`

When going to `/robot.txt` I am met with the following:

<img width="713" height="239" alt="image" src="https://github.com/user-attachments/assets/8f9e0244-c9d4-4b98-a3f6-385e664d2a33" />

a /robots.txt is for web crawlers and search bots, the first line `User-agent: *` means all bots, then the disallow tells the bot what it strictly can not access.

### `backup`

<img width="872" height="439" alt="image" src="https://github.com/user-attachments/assets/665e80e4-29cb-46a3-a0c0-d88ba3279097" />

`/backup` could not be found.

### `install-notes.txt`

<img width="712" height="400" alt="image" src="https://github.com/user-attachments/assets/f119aeeb-2f27-42ae-84f2-1b2f4cd37051" />

Going to `/install-notes.txt` reveals two admin accounts with passwords, the MariaDB username and password, and notes.

### `nonexistent-page`

<img width="866" height="380" alt="image" src="https://github.com/user-attachments/assets/267374dc-8aa5-4910-9019-45f084fc59f4" />

shows that the page could not be found.

## Task 4 (SQLi login bypass)

Putting a single quote in the E-mail field and anything in the password gives a syntax error

Typing  ' OR '1'='1'# and anything for the password successfully bypassess the SQL

<img width="869" height="282" alt="image" src="https://github.com/user-attachments/assets/916afe9d-b1d2-4650-889c-b6e6b995064b" />

<img width="867" height="481" alt="image" src="https://github.com/user-attachments/assets/a6f38dfc-429d-420d-87d1-4886ef1b5cb2" />

<img width="861" height="478" alt="image" src="https://github.com/user-attachments/assets/c08487b5-3e85-420a-887c-c66d311ded8f" />


Logging in as Admin

<img width="870" height="303" alt="image" src="https://github.com/user-attachments/assets/845a90df-f372-4953-ba8e-9bf3548bdd80" />

<img width="849" height="414" alt="image" src="https://github.com/user-attachments/assets/3fcdc321-9292-46d3-bb30-a1003584fe96" />


**Note**

<img width="734" height="428" alt="image" src="https://github.com/user-attachments/assets/063b967a-ba8a-4a00-9738-538774f4f56c" />

I will do a more in depth look at the admin accounts but I wanted to check out the Network Diagnostics page and it looks like I can type any command there with no validation.


## Task 5 (sqlmap: Automating Discovery)

<img width="888" height="388" alt="image" src="https://github.com/user-attachments/assets/91c5e70d-e73e-4ab3-9950-2116826d3cdf" />

sqlmap confirmed the `connection` parameter on `/lookup` is injectable with four techniques (boolean blind, error-based, time-based blind, and a 7-column UNION query) against a MariaDB back end. The UNION column count matches the 7 columns in the original query.


<img width="875" height="415" alt="image" src="https://github.com/user-attachments/assets/cd1a1c41-61cc-4256-9ced-0c20139058cb" />

Enumerating databases (`--dbs`) returned `electra` (the application’s database) and `information_schema` (MySQL’s built-in catalogue). sqlmap reused the stored injection point from the first run.

<img width="904" height="419" alt="image" src="https://github.com/user-attachments/assets/a91ce5a4-73f8-4d31-b16e-d656fa778c1c" />


The `electra` database has 4 tables: `admins`, `bills`, `password_resets`, and `users`. `admins` and `users` hold login credentials, and `password_resets` may hold reset tokens that could allow account takeover.

<img width="876" height="312" alt="image" src="https://github.com/user-attachments/assets/2ca48480-25c0-4be9-8b3c-f85fef8c9b4c" />

sqlmap dumped all 15 rows of `electra.users` (`id`, `email`, `password`, `remember_token`) through the `/lookup` UNION injection. The passwords are unsalted MD5 hashes; sqlmap’s built-in dictionary cracked 14 of 15 instantly. Only `billing@ssd186.example` (id 13) resisted.


<img width="872" height="322" alt="image" src="https://github.com/user-attachments/assets/b59f1049-fa7c-4c20-9f4e-abf65e085ada" />


Using only the Boolean-blind technique against /quick/check, sqlmap extracted both rows of electra.admins. Both staff passwords (admin123, trustno1) cracked instantly and match the credentials leaked in install-notes.txt. trustno1 is also reused by a customer account.

## Task 6 (Upload Filter Bypass) 

<img width="584" height="185" alt="image" src="https://github.com/user-attachments/assets/47d5bd24-0f9c-4a85-bc0b-c091bfe43cff" />

<img width="790" height="150" alt="image" src="https://github.com/user-attachments/assets/42563d34-5a44-4a19-ab4c-2fac1ecba917" />

The photo upload blocks `.php `(blacklist) but accepts `.phtml`, which the server still executes as PHP. Uploading `shell.phtml` and requesting `/uploads/shell.phtml?cmd=id `returned `uid=33(www-data)`, confirming remote code execution as the web server user.

## Task 7 (crack hashes)

<img width="637" height="245" alt="image" src="https://github.com/user-attachments/assets/930bd739-7dbd-440e-9c0b-1267c20c415c" />

<img width="410" height="250" alt="image" src="https://github.com/user-attachments/assets/38b68ad2-f065-4e6e-a795-3a4da3dcbc9c" />

I copied the hashes from the dump to a hashes.txt

<img width="649" height="261" alt="image" src="https://github.com/user-attachments/assets/08c4c6b4-4cd2-4141-8fcf-898bb55720a6" />


14 of 15 MD5 hashes cracked instantly with `rockyou.txt.` One (`billing@ssd186.example`) resisted the dictionary and rule-based attacks, suggesting a longer or non-dictionary password.

<img width="595" height="377" alt="image" src="https://github.com/user-attachments/assets/b3a014fa-ae3d-465d-9f97-321debd1de6f" />

The final hash resisted a plain dictionary attack but fell to rule-based mutation (`--rules=Jumbo`), cracking to `school2026` — a dictionary word plus the year. All 15 user hashes were ultimately recovered.

## Task 8 (IDOR: Account Manipulation)

<img width="655" height="448" alt="image" src="https://github.com/user-attachments/assets/713efe49-a2d3-471d-9fc3-3f12954d5411" />

I first changed `id` to 3 and the `address` to IDOR-TEST-Jacob, it gave a duplicate entry error.

<img width="635" height="461" alt="image" src="https://github.com/user-attachments/assets/88820c10-a5de-45df-acac-552db7dc9996" />

<img width="874" height="314" alt="image" src="https://github.com/user-attachments/assets/c80ff96f-6677-44c1-9f39-1a1466478c1e" />

Logged in as customer id 1, I sent `/home/profile/update?id=3&...` and the server executed `UPDATE users ... WHERE id=3`, editing another customer’s account. Confirmed by logging in as the victim and seeing the tampered name and address. Root cause: the record id comes from a client-supplied field instead of the session.


