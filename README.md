# PwnedLabs Writeup: AWS S3 Enumeration Basics

**Platform:** PwnedLabs  
**Difficulty:** Easy  
**Date:** 2026-12-12  
**Flag:** `a49f18145568e4d001414ef1415086b8`

---

### 📖 My Journey & The Failures

To be completely honest, I thought this lab would take me 10 minutes. But the reality was different. I hit multiple walls and made several mistakes before capturing the flag. I’m documenting these failures because they were the most valuable part of my learning process.

**Failure #1: The Anonymous Access Oversight**  
Initially, I ran `aws s3 ls` and got hit with a `NoCredentials` error. I configured the provided `pam-test` credentials and tried again, but I forgot the most basic rule of cloud enumeration: always check for anonymous access first. When I finally used the `--no-sign-request` flag, the bucket's contents were exposed. I realized I wasted time relying only on the provided credentials instead of checking for public misconfigurations.

**Failure #2: The `AccessDenied` Loop**  
I tried to list the `shared/` folder using the `--recursive` flag and kept getting `AccessDenied`. I was stuck for a while, thinking the folder was completely locked down. Later, I realized that S3 bucket policies sometimes only allow top-level listing. The moment I removed `--recursive` and ran a standard `ls`, the `hl_migration_project.zip` file appeared. 

**Failure #3: The Secrets Manager Trap**  
When I extracted hardcoded credentials from `migrate_secrets.ps1`, I thought I had full admin access. But when I tried to run `aws secretsmanager list-secrets` and `aws s3 ls`, I got blocked again. It was a humbling lesson in Least Privilege. The `pam-test` user had permission to read specific files, but not to list all secrets or buckets.

**Failure #4: The Screenshot Blunder (Crucial Lesson)**  
When I took screenshots of my terminal for this writeup, I accidentally left the real `AKIA...` access keys and passwords fully visible. I had to open every image in Paint and manually draw black boxes over the sensitive data. It taught me a massive lesson: **never upload raw credentials to GitHub**, even for a lab. Always redact your screenshots.

---

### 🗺️ The Attack Chain

#### Step 1: Reconnaissance
I started by checking the target website's source code. Using `curl` and `grep`, I extracted the S3 bucket name directly from the static asset URLs.
![Recon and Listing](01-recon.png)

```bash
curl -s http://dev.huge-logistics.com/ | grep -iE 's3|bucket'
aws s3 ls s3://dev.huge-logistics.com/ --no-sign-request
