# GitExposer: Complete Chain Scanner

A highly automated, multi-threaded reconnaissance and vulnerability assessment tool built for penetration testers and bug bounty hunters. This script chains together subdomain enumeration, URL collection, live host detection, and sensitive path scanning into a single, seamless pipeline.

## 🚀 Key Features
* **Automated Recon Pipeline:** Integrates `subfinder`, `waybackurls`, `gau`, and `httpx` to discover and validate massive lists of subdomains and URLs automatically.
* **Comprehensive Path Scanning:** Aggressively scans live hosts for exposed `.git` directories, `.env` files, SQL backups, config files, SSH keys, and API endpoints.
* **Deep Secret Extraction:** Parses discovered files using regex patterns to extract and flag exposed AWS keys, GitHub tokens, JWTs, database URIs, and passwords.
* **Smart Performance:** Utilizes batch processing, connection pooling, and multi-threading (up to 100 concurrent threads) for rapid execution across large attack surfaces.
* **Rich Reporting:** Automatically generates detailed, timestamped reports in TXT, CSV, and JSON formats, complete with severity scoring (Critical to Info).

## 🛠️ Prerequisites
Ensure Python 3 is installed along with the required libraries:
\`\`\`bash
pip install requests urllib3
\`\`\`
**Recommended CLI Tools:** For maximum performance, ensure the following Go-based tools are installed and in your system's PATH: `subfinder`, `waybackurls`, `gau`, and `httpx`. (The script will fall back to manual Python checks if they are missing).

## 💻 Usage
Run the script interactively from your terminal. It will prompt you for the target domain and authorization confirmation.
\`\`\`bash
python3 Git-Exposure.py
\`\`\`

## ⚠️ Disclaimer
**For Educational and Authorized Testing Purposes Only.**
This tool is designed strictly for security professionals, researchers, and bug bounty hunters to identify vulnerabilities in systems they own or have explicit, written permission to test. The author is not responsible for any misuse, damage, or illegal activity caused by this tool.
