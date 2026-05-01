# Windows-Privilege-Escalation-Notes
Windows Privilege Escalation is the process of gaining higher-level permissions (typically Administrator or SYSTEM) from a lower-privileged account. It is a critical phase in penetration testing and red team operations, enabling deeper system access, persistence, and lateral movement.
⚙️ Key Concepts
1. Privilege Levels in Windows
Standard User → Limited access
Administrator → Elevated privileges
NT AUTHORITY\SYSTEM → Highest level of control
2. Enumeration (Most Important Phase)

Effective privilege escalation depends on thorough enumeration.

Common enumeration areas:

System information (systeminfo)
User privileges (whoami /priv)
Running processes & services
Installed applications
Scheduled tasks
Network configuration
Registry keys
File & folder permissions

🔧 Tools:

WinPEAS
PowerUp
Seatbelt
Windows Exploit Suggester
🚨 Common Privilege Escalation Vectors
🔹 1. Misconfigured Services
Weak service permissions (modifiable binaries)
Unquoted service paths
Writable service executables
🔹 2. Weak File/Folder Permissions
Writable directories in PATH
Sensitive files accessible to low-privileged users
🔹 3. Credential Exposure
Stored credentials in:
Registry
Config files
Scripts
Memory-based extraction (LSASS dumping)
🔹 4. Scheduled Tasks
Tasks running with higher privileges
Writable task scripts/binaries
🔹 5. Token Impersonation
Exploiting privileges like:
SeImpersonatePrivilege
SeAssignPrimaryTokenPrivilege

Tools:

Juicy Potato
Rogue Potato
PrintSpoofer
🔹 6. DLL Hijacking
Placing malicious DLLs in writable directories
Exploiting application search order
🔹 7. Registry Exploits
Autorun keys
Weak registry permissions
🔹 8. AlwaysInstallElevated
Misconfiguration allowing MSI execution as SYSTEM
🔹 9. Kernel Exploits
Exploiting vulnerable Windows kernel versions
Requires matching exploit to OS build
🧠 Attack Methodology
Initial Access
Enumeration (Manual + Automated)
Identify Misconfigurations
Exploit Vector Selection
Privilege Escalation Execution
Maintain Access (Optional)
🛡️ Defensive Measures
Principle of Least Privilege (PoLP)
Regular patching and updates
Secure service configurations
Restrict file & registry permissions
Disable AlwaysInstallElevated
Credential protection (LSA Protection, Credential Guard)
Monitor suspicious privilege escalation behavior
📊 Real-World Relevance

Privilege escalation is commonly used in:

Penetration testing engagements
Red teaming exercises
Post-exploitation scenarios
Advanced Persistent Threat (APT) simulations
🧪 Labs & Practice

Completed hands-on labs from:

TryHackMe
🎯 Key Takeaways
Enumeration is 80% of success
Misconfigurations are more common than exploits
Automation tools help, but manual analysis is critical
Understanding Windows internals is essential
📁 Suggested Repo Structure
windows-privilege-escalation/
│
├── notes.md
├── enumeration/
├── exploits/
├── tools/
└── lab-walkthroughs/
