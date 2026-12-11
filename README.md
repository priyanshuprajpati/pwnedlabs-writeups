# PwnedLabs Writeup: AWS S3 Enumeration Basics

**Platform:** PwnedLabs  
**Difficulty:** Easy  
**Flag:** `a49f18145568e4d001414ef1415086b8`

---

### My Journey & The Failures

I thought this lab would be a quick win, but I hit multiple walls. My biggest mistakes were:
1. **Forgetting Anonymous Access:** I wasted time using credentials before realizing the bucket was publicly accessible via `--no-sign-request`.
2. **The Recursive Flag Trap:** I got an `AccessDenied` error because I used `--recursive`. Taking it off showed me the files.
3. **The Screenshot Blunder:** I accidentally left raw access keys visible in my terminal screenshots and had to manually redact them before uploading. 

---

### The Attack Chain

#### Step 1: Recon & Anonymous Enumeration
I checked the website source, found the S3 bucket name, and listed it anonymously. I found a public ZIP file in the `shared/` folder.

![Recon](1-recon.png)

#### Step 2: Hardcoded Credentials
After extracting the ZIP file, I found a PowerShell script (`migrate_secrets.ps1`). It contained hardcoded AWS credentials for a low-privileged user (`pam-test`). 

![Script](2-script.png)

#### Step 3: Privilege Escalation (pam-test to it-admin)
Using the credentials from the script, I explored the `migration-files/` directory. I found an XML file containing the credentials for an **IT Admin**. I configured these new keys and successfully changed my identity.

![Identity](3-identity.png)

#### Step 4: Flag Capture
With the `it-admin` privileges, the restricted `admin/` folder was finally accessible. I downloaded `flag.txt` and captured the MD5 hash.

![Flag](4-flag.png)

---

### Key Takeaways
*   Always test anonymous access (`--no-sign-request`) first.
*   **Never** upload unredacted screenshots. 
*   Hardcoded credentials in files are a major vulnerability.
