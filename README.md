# white-arrow-vapt-automation-cli
Cross-platform CLI that automates VAPT testing across Web, Mobile, API, and Network/Infrastructure using open-source tools menu-driven, with auto-generated HTML/PDF/Word reports.

**White Arrow Cybersecurity - Automation for VAPT
**
A menu-driven, cross-platform CLI that automates VAPT testing across four categories:

Category	What it covers
🌐 Web Application	ffuf, feroxbuster, gobuster, nikto, sqlmap, dalfox, whatweb, wafw00f
📱 Mobile Application	apkleaks, apkid, mobsfscan
🔌 API	arjun, schemathesis, kiterunner
🖧 Network / Infrastructure	subfinder, httpx, cewl, nmap, rustscan, masscan, nuclei, netexec, searchsploit
No flags to memorize — pick a category, pick tools, enter a target, get a report
Auto-installs missing tools (apt/dnf/pacman/brew/choco/go/cargo/pip)
Outputs: raw .txt logs per tool + merged JSON, HTML, PDF, DOCX reports
Works identically on Windows, Linux, macOS
Includes a Tool Reference catalog for 45+ advanced/manual tools (Metasploit, BloodHound, cloud auditors, mobile instrumentation, etc.) that don't fit a one-click scan
