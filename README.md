**DVWA Brute Force – Hard Security Level**

This repository documents a completed brute-force vulnerability assessment on the Damn Vulnerable Web Application (DVWA) configured at hard security level.
The project was carried out in a controlled lab environment using Kali Linux and Burp Suite Professional, focusing on understanding defensive mechanisms and how attackers adapt when protections are increased.

 **🧠Objective**
To analyze and successfully bypass DVWA’s brute-force protection at the hard security level by observing request behavior, response patterns, and authentication flow under strict controls.
This was not about speed. It was about patience, accuracy, and understanding how systems fail quietly.

**🛠️ Environment & Tools**
__Operating System: Kali Linux (VirtualBox)
__Target Application: Damn Vulnerable Web Application (DVWA)
__Security Level: Hard
__Attack Vector: Brute Force (Web Authentication)
__Primary Tool: Burp Suite Intruder
__Backend: MySQL (as shown in DVWA)
__Browser: Firefox
**🔍 What’s Shown in the Screenshot**
The attached screenshot captures:
Burp Suite Intruder actively running a brute-force attack against DVWA
Multiple payload positions configured for authentication testing
HTTP status code analysis and response length comparison
Identification of a valid login response among failed attempts
DVWA confirming successful authentication with:
**“Welcome to the password protected area admin”**
DVWA security level clearly set to hard
Kali Linux environment running inside Oracle VirtualBox
This confirms successful authentication despite enhanced security controls.

**📈 Key Takeaways**
Hard security does not mean impossible—only deliberate
Response length and status codes remain valuable indicators
Defensive mechanisms can slow attackers, but misconfigurations still leak signals
Tools don’t hack—thinking does
This exercise reinforced the importance of understanding application logic rather than relying on automated attacks alone.

**⚠️ Disclaimer**
This project was conducted strictly for educational purposes in a local lab environment.
No real-world systems were targeted.
Use knowledge responsibly. Curiosity without ethics is just vandalism with Wi-Fi.
