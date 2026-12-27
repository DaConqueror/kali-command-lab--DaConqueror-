Submission: Operation Compass
- Full Name: Daniella Bernadette N. Aspe
- GitHub username: DaConqueror
- Environment used (Real Kali VM or Practice Terminal): Practice Terminal
- Gateway IP: 192.168.56.1
- scanme.nmap.org IP: 45.33.32.156
- Open ports found: 22/tcp (ssh - OpenSSH 6.6.1p1), 80/tcp (http - Apache httpd 2.4.7), 9929/tcp (nping-echo), 31337/tcp (tcpwrapped)
- Decoded flag: FLAG{Kali_Linux_Master}
- Decoded bonus message: You can reset, refocus, readjust, and restart as many times as you need to keep moving forward

FINAL_REPORT.txt
=== OPERATION COMPASS FINAL REPORT ===
Analyst host: kali
Lab IP: 192.168.56.10 
Gateway: 192.168.56.1
Target: scanme.nmap.org
Target IP: 45.33.32.156
--- Open ports ---
22/tcp open ssh OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
80/tcp open http Apache httpd 2.4.7 ((Ubuntu))
9929/tcp open nping-echo Nping echo
31337/tcp open tcpwrapped
--- HTTP headers ---
HTTP/1.1 200 OK
Date: Sun, 27 Dec 2026 09:02:00 GMT
Server: Apache/2.4.7 (Ubuntu)
Accept-Ranges: bytes
Vary: Accept-Encoding
--- Packets captured ---
0
--- Decoded flag ---
FLAG{Kali_Linux_Master}
=== END ===

FINAL_REPORT_CLIENT.txt
=== OPERATION COMPASS FINAL REPORT ===
Analyst host: kali
Lab IP: x.x.x.x 
Gateway: x.x.x.x
Target: scanme.nmap.org
Target IP: x.x.x.x
--- Open ports ---
22/tcp open ssh OpenSSH 6.6.1p1 Ubuntu 2ubuntu2.13 (Ubuntu Linux; protocol 2.0)
80/tcp open http Apache httpd 2.4.7 ((Ubuntu))
9929/tcp open nping-echo Nping echo
31337/tcp open tcpwrapped
--- HTTP headers ---
HTTP/1.1 200 OK
Date: Sun, 27 Dec 2026 09:02:00 GMT
Server: Apache/2.4.7 (Ubuntu)
Accept-Ranges: bytes
Vary: Accept-Encoding
--- Packets captured ---
0
--- Decoded flag ---
FLAG{Kali_Linux_Master}
=== END ===


- Honor statement: I typed every command myself and used only the authorized targets.
