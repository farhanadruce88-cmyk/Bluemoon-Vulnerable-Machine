# BlueMoon: 2021 — System Hacking & Defense Report

## Executive Summary
This report documents the end-to-end exploitation and remediation analysis of the **BlueMoon: 2021** virtual machine (`192.168.56.102`). Starting from network discovery and hidden web/FTP enumeration, the attack chain progressed to initial shell access as `robin` (`user1.txt`), lateral movement to `jerry` via command injection in a `sudo`-permitted script (`user2.txt`), and full `root` compromise via `docker` group host-mount privilege escalation (`root.txt`).

---

## Methodology Overview
1. **Reconnaissance & Service Enumeration** — Identify active hosts and open network services on the target machine.
2. **Web & FTP Enumeration** — Discover hidden web artifacts, decode embedded credentials, and inspect accessible FTP files.
3. **Gaining Access** — Leverage gathered credentials/wordlists to obtain an initial shell as `robin` and capture `user1.txt`.
4. **Lateral Movement to `jerry`** — Audit local privileges and script execution to pivot to `jerry` and capture `user2.txt`.
5. **Privilege Escalation to `root`** — Abuse `docker` group permissions to mount the host filesystem and retrieve `root.txt`.
6. **Defense & Remediation** — Map each vulnerability to practical defensive controls and system hardening measures.

---

## Phase 1: Reconnaissance & Service Enumeration
To begin the assessment, I performed network discovery from Kali Linux to locate active hosts in the lab environment before running targeted service enumeration against **BlueMoon: 2021** (`192.168.56.102`). Service fingerprinting identified FTP (`vsftpd 3.0.3` on port 21), SSH (`OpenSSH 7.9p1` on port 22), and HTTP (`Apache httpd 2.4.38` on port 80), establishing clear entry points for web, file-transfer, and authentication testing.

![Host Discovery Scan](<screenshots/Screenshot 2026-12-05 154945.png/Screenshot 2026-12-05 164139.png>)

- **Finding Analysis:** Having an HTTP service on port 80 alongside an FTP service on port 21 and SSH on port 22 suggested checking for web-exposed hints or credentials first, followed by testing any discovered service accounts.

---

## Phase 2: Web & FTP Enumeration

### Hidden Web Directory & QR Code Discovery
While enumerating the web application on `192.168.56.102`, I found `/hidden_text` and uncovered a hidden dot-file image at `http://192.168.56.102/.QR_C0d3.png`. Viewing and decoding `.QR_C0d3.png` revealed the FTP username (`userftp`) used to access the FTP service on port 21.

![Hidden QR Code in Browser](<screenshots/Screenshot 2026-12-05 174541.png>)

- **Finding Analysis:** Relying on obscurity—such as hidden dot-files (`.*`) and QR codes containing access details—does not protect sensitive information once discovered during enumeration.

### FTP File Enumeration
Using the `userftp` credentials obtained from the QR code, I connected to the FTP service on `192.168.56.102` and inspected the available files (`information.txt` and `p_lists.txt`). Reading these files identified `robin` as a system user and provided a targeted password list (`p_lists.txt`) for subsequent authentication testing.

- **Finding Analysis:** Finding both a valid username (`robin`) and a candidate password list turned credential testing from blind guessing into a focused attack against SSH.

---

## Phase 3: Gaining Access (`robin` & `user1.txt`)
With `robin` identified as a user and `p_lists.txt` available from FTP, I ran `hydra` against the SSH service on port 22 to recover `robin`'s password (`k4rv3ndh4nh4ck3r`). Logging in over SSH as `robin` provided an interactive shell on BlueMoon, allowing me to read `user1.txt` (`Fl4g{u5er1r34ch3d5ucc355fully}`) and inspect `/home/robin/project/feedback.sh`.

![user1.txt and feedback.sh Inspection](<screenshots/Screenshot 2026-12-05 171126.png>)

- **Finding Analysis:** Obtaining a shell as `robin` shifted the engagement from external enumeration to local privilege and configuration analysis, exposing `feedback.sh` inside `project/`.

---

## Phase 4: Lateral Movement to `jerry` (`user2.txt`)
Checking `sudo -l` as `robin` showed permission to run `/home/robin/project/feedback.sh` as `jerry` without a password (`(jerry) NOPASSWD`). Inspecting `feedback.sh` revealed that user input from the feedback prompt was executed directly as a command (`$feedback 2>/dev/null`). By running the script as `jerry` and entering `/bin/bash` at the feedback prompt, I injected a shell command that spawned a `jerry` session (`uid=1002(jerry)`), allowing me to read `user2.txt` (`Fl4g{Y0ur34ch3du53r25uc355ful1y}`).

![Command Injection via feedback.sh](<screenshots/Screenshot 2026-12-05 171638.png>)

![Lateral Movement to jerry and user2.txt](<screenshots/Screenshot 2026-12-05 172652.png>)

- **Finding Analysis:** Evaluating unquoted user input as a shell command inside a script allowed via `NOPASSWD` sudo enables arbitrary code execution under the target user's identity (`jerry`).

---

## Phase 5: Privilege Escalation to `root` (`root.txt`)
Enumerating `jerry`'s group memberships (`id`) showed membership in the `docker` group (`114(docker)`), and `docker images` confirmed that `alpine:latest` was present locally. Because `docker` group access grants control equivalent to `root` on the host, I launched an `alpine` container mounting the host root filesystem at `/mnt` (`-v /:/mnt`) and used `chroot /mnt /bin/bash` to operate as `root` (`uid=0(root)`) on the host and read `/root/root.txt` (`Fl4g{r00t-H4ckTh3P14n3t0nc34g41n}`).

![Local Alpine Docker Image](<screenshots/Screenshot 2026-12-05 172816.png>)

![Docker Escalation and root.txt](<screenshots/Screenshot 2026-12-05 173645.png>)

- **Finding Analysis:** Any user in the `docker` group can mount sensitive host directories—such as `/`—into a container and read or modify privileged host files as `root`.

---

## Phase 6: Defense Strategies & Remediation
- **Remove Exposed Artifacts & Harden FTP:** Do not host hidden credential-bearing files or QR codes in web directories, disable cleartext FTP where not needed or enforce SFTP/FTPS, and restrict service access to trusted networks.
- **Enforce Strong SSH Security:** Require strong passwords or SSH key authentication (`PasswordAuthentication no`) and deploy brute-force mitigation such as `fail2ban` on port 22.
- **Fix Script Command Injection & `sudo` Rules:** Never execute raw or unquoted user input as a command in shell scripts, validate inputs strictly, and avoid `NOPASSWD` sudo rules on scripts that accept command strings.
- **Restrict `docker` Group Membership:** Treat `docker` group access as `root`-equivalent, remove non-administrative users from the `docker` group, and enforce container policies restricting host filesystem mounts.
