# Bluemoon-Vulnerable-Machine
# BlueMoon: 2021 — System Hacking & Defense Report

## Executive Summary
Provide a brief overview of the engagement against target **BlueMoon: 2021** (`192.168.56.102`), summarizing the attack path from unauthenticated enumeration to full `root` compromise (`Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`) and the key defensive controls required.

---

## Methodology Overview
1. **Reconnaissance & Service Enumeration** (host discovery, port/service scanning)
2. **Web & FTP Enumeration** (hidden resources, QR code decoding, credential retrieval)
3. **Gaining Access** (SSH brute-force attack and capturing `user1.txt`)
4. **Lateral Movement / Privilege Escalation to `jerry`** (`sudo` misconfiguration and command injection, capturing `user2.txt`)
5. **Privilege Escalation to `root`** (Docker group abuse and host filesystem mount, capturing `root.txt`)
6. **Defense & Remediation** (root causes and actionable hardening measures)

---

## Phase 1: Reconnaissance & Service Enumeration
Explain how you identified the target IP (`192.168.56.102`) on the VirtualBox Host-Only network and scanned for open ports and running services (`vsftpd 3.0.3` on port 21, `OpenSSH 7.9p1` on port 22, and `Apache httpd 2.4.38` on port 80). Explain why identifying service versions matters before launching targeted checks.

![Service Scan](screenshots/01-nmap-scan.png)

* **Finding Analysis:** Detail what each open port indicates and how port 80 and port 21 became immediate leads for further enumeration.

---

## Phase 2: Web & FTP Enumeration

### Hidden Web Directory & QR Code Discovery
Explain how inspecting the HTTP response/page on `192.168.56.102` led to `/hidden_text` and the hidden dot-file `.QR_C0d3.png`. Describe how you downloaded `.QR_C0d3.png` and decoded it to obtain the `userftp` credentials.

![Hidden Text and QR Code](screenshots/02-hidden-text-qr.png)

* **Finding Analysis:** Explain why hidden dot-files and credentials embedded in images expose internal services even when not linked directly on the main landing page.

### FTP File Enumeration
Explain how you authenticated to `vsftpd` on port 21 as `userftp`, listed the directory contents (`information.txt` and `p_lists.txt`), transferred both files to Kali, and read them to discover the `robin` account and candidate password list.

![FTP Login and Files](screenshots/03-ftp-files.png)

* **Finding Analysis:** Explain how `information.txt` narrowed down the target SSH username (`robin`) while `p_lists.txt` provided a targeted wordlist instead of guessing blindly.

---

## Phase 3: Gaining Access (`robin` & `user1.txt`)
Explain why SSH (port 22) was a logical next target for user `robin` and how you used `hydra` with `p_lists.txt` to recover the password `k4rv3ndh4nh4ck3r`. Then explain logging in via SSH and reading `user1.txt` (`Fl4g{u5er1r34ch3d5ucc355fully}`).

![Hydra SSH and user1.txt](screenshots/04-ssh-user1.png)

* **Finding Analysis:** Explain what gaining an interactive shell as `robin` enables for local post-exploitation (checking user permissions, files, and `sudo` rules).

---

## Phase 4: Lateral Movement to `jerry` (`user2.txt`)
Explain how checking `id` and `sudo -l` as `robin` revealed `(jerry) NOPASSWD: /home/robin/project/feedback.sh`. Describe inspecting `feedback.sh` to spot unquoted command execution (`$feedback 2>/dev/null`), running it via `sudo -u jerry`, passing `/bin/bash` to gain a `jerry` shell, and retrieving `user2.txt` (`Fl4g{Y0ur34ch3du53r25uc355ful1y}`).

![Sudo PrivEsc to jerry and user2.txt](screenshots/05-jerry-user2.png)

* **Finding Analysis:** Explain why executing unquoted user input inside a script permitted under `NOPASSWD` sudo allows arbitrary command execution in the target user's context (`jerry`).

---

## Phase 5: Privilege Escalation to `root` (`root.txt`)
Explain how checking `id` as `jerry` revealed membership in the `docker` group (`114(docker)`), and how `docker images` confirmed the local `alpine:latest` image. Detail launching the container with `-v /:/mnt` and `chroot /mnt /bin/bash` to gain `root` privileges on the host and read `/root/root.txt` (`Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`).

![Docker Escalation and root.txt](screenshots/06-root-flag.png)

* **Finding Analysis:** Explain why Docker group access effectively equals root on the host when containers can bind-mount `/` and run privileged or host-level commands.

---

## Phase 6: Defense Strategies & Remediation
* **Remove Sensitive Artifacts & Harden FTP:** Do not store hidden credential-bearing files on public/internal web servers; disable cleartext FTP where unnecessary or enforce SFTP/TLS, strong credentials, and IP restrictions.
* **Strengthen SSH Authentication & Brute-Force Protection:** Require strong passwords or SSH keys (`PasswordAuthentication no`) and deploy rate-limiting / intrusion prevention such as `fail2ban` on port 22.
* **Eliminate Unsafe Script Execution & Over-Permissive `sudo`:** Avoid passing raw or unquoted user input to command execution in shell scripts, validate inputs strictly, and avoid `NOPASSWD` sudo rules on scripts that accept command strings.
* **Restrict `docker` Group Access:** Do not grant `docker` group membership to standard or untrusted users; enforce least privilege, audit group memberships (`getent group docker`), and restrict host filesystem mounts.
