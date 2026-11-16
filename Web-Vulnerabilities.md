# Web Vulnerabilities – Online Admission System (192.168.77.90)

**Target:** Centurion University Online Admission System (`http://192.168.77.90`)
**Tools:** Firefox, Burp Suite, Kali Linux

| # | Vulnerability | Location | Severity |
|---|---|---|---|
| 1 | Application status lookup leaks all applications | Track Application Status page | Medium |
| 2 | Login does not verify the password (broken authentication) | `/index.php` | Critical |
| 3 | Deployment notes publicly accessible | `/install-notes.txt` | High |
| 4 | Directory listing exposes student uploads | `/studentdoc/`, `/studentpic/`, `/studentproof/` | High |
| 5 | Command injection in diagnostic tool | `/tools.php` | Critical |

---

## Vulnerability 1 – Application Status Lookup Returns All Users

**Where:** "Track Application Status" page, reached from the "Track Application" link on the login page. No login needed.

**How I found it:**
1. I opened the Track Application Status page, which asks for an application number.
2. Instead of a full application number, I entered only the letter `C`.
3. The page returned several applications with their statuses (`CUTM00003` Approved, `CUTM00004` Applied, `CUTM00006` Under Review, ...).

**What it means:**
I found that the lookup matches part of an ID instead of requiring the full one. That means anyone, without logging in, can list every application number and its status. Every ID starts with `CUTM`, so one letter is enough to get the whole list. These IDs are also the usernames on the login page (see Vulnerability 2), so this gives an attacker a list of valid accounts to target.

**Fix:** Only return a result when the full application number matches exactly, require a second factor such as date of birth, and add rate limiting.

<img width="1221" height="747" alt="image" src="https://github.com/user-attachments/assets/77192bef-66f2-4874-91c8-3fb9e1dd3a66" />



---

## Vulnerability 2 – Login Does Not Verify the Password

**Where:** Applicant login at `http://192.168.77.90/index.php`

**How I found it:**
1. I took a valid application ID (`CUTM00010`) from the list in Vulnerability 1 and used it as the username.
2. I tested the login form and saw that it checks the username field strictly but doesn't appear to check the password at all.
3. In the password field I entered `aa`, which is not the account's password. The form won't accept a blank password, but any non-empty value is accepted.
4. The application logged me in as **Sweety Panda (CUTM00010)** and redirected me to `/homepageuser.php`, which showed her full application: date of birth, email, phone numbers, and parents' names and occupations.

**What it means:**
I found that the login only checks whether the username exists and doesn't verify the password. That means anyone with a valid application ID, which Vulnerability 1 hands out without a login, can sign in as that applicant and see their personal information.

**Fix:** Verify the submitted password against the stored hash (for example with `password_verify()` in PHP) and reject the login if it doesn't match. Add account lockout or rate limiting on failed attempts.

<img width="1308" height="760" alt="image" src="https://github.com/user-attachments/assets/847b6ddb-b655-4719-85a8-25cfbdf3764d" />

<img width="1405" height="785" alt="image" src="https://github.com/user-attachments/assets/862ffff1-e0fc-405e-ac38-90f171b85c72" />


---

## Vulnerability 3 – Publicly Accessible install-notes.txt

**Where:** `http://192.168.77.90/install-notes.txt`

**How I found it:**
1. I checked `http://192.168.77.90/robots.txt`, a standard recon step. It tells search engines not to index four paths: `/install-notes.txt`, `/studentdoc/`, `/studentpic/`, and `/studentproof/`.
2. `robots.txt` only asks crawlers to stay away; it doesn't block anyone. Listing these paths points an attacker straight at the files the site wants to hide.
3. I browsed to `/install-notes.txt` and the server returned the deployment notes without asking me to log in. The file is marked "left by the install contractor -- do not publish!"

**What the file exposes:**
- **Staff console location:** `/adminlogin.php`
- **Admin credentials:** Admission manager `AD00000001 / admin` and Assistant manager `AD00002 / QCoxFrwx`
- **Database:** MySQL on localhost, user `root` with **no password**, schema `oas`
- **Upload folders inside the web root:** `studentpic/`, `studentdoc/`, `studentproof/`, with directory listing left on (see Vulnerability 4)
- **Network tool:** `/tools.php`, a ping test (see Vulnerability 5)

**What it means:**
I found a leftover deployment file in the web root. That means anyone can get admin credentials, database access details, and the locations of sensitive pages and folders. The TODO list in the file shows these were supposed to be fixed before go-live and never were.

**Fix:** Delete the file from the web root, change every credential listed in it, and set a password on the MySQL root account. Don't list sensitive paths in `robots.txt`; protect them with access controls instead.

<img width="1030" height="322" alt="image" src="https://github.com/user-attachments/assets/b8e25e3f-2031-4b7c-89c1-0c480a181b09" />

<img width="864" height="413" alt="image" src="https://github.com/user-attachments/assets/3ec443dd-4758-4d5e-9585-9e0ef582d5fa" />


---

## Vulnerability 4 – Directory Listing Exposes Student Uploads

**Where:** `http://192.168.77.90/studentdoc/`, `/studentpic/`, and `/studentproof/`

**How I found it:**
1. All three folders were listed in `robots.txt`, and `install-notes.txt` said directory listing had been left on for them (Vulnerability 3).
2. I browsed to each folder without logging in.
3. Each one showed a directory listing of files that students had uploaded, and I could open and download them.

**What it means:**
I found that the web server shows the contents of the upload folders to anyone and doesn't check who is asking. That means every student's uploaded documents, photos, and ID proofs can be viewed and downloaded by anyone on the network, which exposes their personal information.

**Fix:** Turn off directory listing (`Options -Indexes` in Apache), move uploads outside the web root, and serve them through a page that checks the user is logged in and owns the file.

<img width="915" height="494" alt="image" src="https://github.com/user-attachments/assets/f52de0ab-ada0-466d-9fd3-b46efc21c9ef" />

<img width="1189" height="600" alt="image" src="https://github.com/user-attachments/assets/7dcc1040-cf13-4c5d-9ff1-2a2b973264d4" />

<img width="1076" height="569" alt="image" src="https://github.com/user-attachments/assets/66e04010-f739-45ad-ad30-9c31eac315bd" />


---

## Vulnerability 5 – Unauthenticated Command Injection in the Diagnostic Tool

**Where:** "Connectivity Diagnostics" page at `http://192.168.77.90/tools.php`

**How I found it:**
1. I learned that `/tools.php` exists from `install-notes.txt` (Vulnerability 3).
2. I reached the page two ways:
   - **Through the admin console:** I signed in at `/adminlogin.php` with the leaked admin credentials and opened the diagnostic tool.
   - **Directly, with no login:** I browsed straight to `/tools.php` without signing in, and the page loaded normally.
3. The page is meant to ping a host to check the server's network connection. A ping tool usually passes the user's input to a system command, so I tested whether I could add extra commands to it.
4. I entered input that uses `;` to separate several commands:
   ```
   ; uname -a ; sudo -l ; ss -tulnp ; dpkg -l ; find ...
   ```
5. The server ran every command and showed the output on the page:
   - `uname -a` returned the OS and kernel: `Linux cdff254cd445 6.8.0-36-generic ... Ubuntu ... x86_64`
   - `ss -tulnp` listed the server's listening ports and services
6. The command field was unsanitized both ways: when I was signed in as admin, and when I wasn't signed in at all.

**What it means:**
I found that the diagnostic tool passes my input straight to the system shell without sanitizing it, and that the page has no login check. That means **anyone on the network, with no account, can run any command on the server** as the web server's user. This is the most serious finding: it gives full control of the application without needing any of the other vulnerabilities. From here an attacker could read files, dump the database (root with no password, from Vulnerability 3), or get a reverse shell.

**Fix:**
- Don't pass user input to a shell. Accept only a valid IP address or hostname (allowlist validation), and call ping with an argument array instead of a shell string.
- Require an admin session on `/tools.php` itself, not just a link in the admin console.
- Requiring a login alone isn't enough: the admin credentials are leaked (Vulnerability 3), and the field is just as injectable when signed in. The input validation fix is the one that matters.

<img width="779" height="279" alt="image" src="https://github.com/user-attachments/assets/720182b0-ad92-4f97-9f85-08b3f63eff67" />


<img width="747" height="357" alt="image" src="https://github.com/user-attachments/assets/a207f58b-01e4-4d18-a92e-27b3bd435c04" />

<img width="781" height="457" alt="image" src="https://github.com/user-attachments/assets/4556a9b3-b8f1-469b-a1c9-83b70d05510e" />

<img width="790" height="461" alt="image" src="https://github.com/user-attachments/assets/378dc38c-3a35-4428-b97c-dbf9d6e702b1" />

<img width="774" height="444" alt="image" src="https://github.com/user-attachments/assets/9cce56a3-4f12-4ef1-a51c-533ac8c501c4" />


---

## Attack Chain Summary

1. **Vulnerability 1** gave me a list of valid application IDs, which are also usernames.
2. **Vulnerability 2** let me log in as any of those applicants without their password.
3. **Vulnerability 3** gave me admin credentials, database details, and the locations of hidden folders and `/tools.php`.
4. **Vulnerability 4** let me download every student's uploaded documents without logging in.
5. **Vulnerability 5** let me run commands on the server itself.

Each finding led to the next, ending with full command execution on the server.