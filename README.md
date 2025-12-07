# Path-traversal-challenge-writeup-from-pwnCollege
# 🔐 Web Security – Pwn College  
## 🗂 Path Traversal Challenge Write-up

This repository contains documentation and explanations for the **Path Traversal** challenge from **Pwn College (Web Security module)**.  
All detailed notes and screenshots are available in the linked Notion page below.

---

## 🔗 Full Write-up (Notion)

👉 **[Path Traversal Challenge – Notion Page](https://www.notion.so/WEB-secuity-pwn-college-2c1b66e397c9806495d0f264b943d813?source=copy_link)**

---

## 📄 Contents

- Introduction to Path Traversal  
- How the Challenge Works  
- Vulnerability Overview  
- Attack Strategy  
- Payloads Used  
- Steps to Exploit  
- Flags / Outputs  
- Lessons Learned  

> (*The full breakdown, code, and details are on the linked Notion page.*)

---

## 🧪 Challenge Summary

This challenge focuses on exploiting **insecure file path handling** in a web server in order to:

- Access restricted files  
- Bypass directory constraints  
- Understand how web servers sanitize (or fail to sanitize) paths  

Typical patterns explored include:

- `../` directory climbing  
- URL-encoded traversal payloads  
- Overlong encodings and bypasses  
- Limitations of sandboxed or jailed environments  

---

## 📘 Example Topics Covered

- What is Path Traversal?  
- Why sanitization fails  
- Common web server misconfigurations  
- Practical exploitation techniques  
- Defense strategies in real-world applications  

---

## 🧰 Tools & Techniques Used

- Browser developer tools  
- curl / wget  
- URL encoding/decoding  
- Linux file system structure  
- Web proxy tools (optional)  

---

## 📬 Feedback / Contact

Feel free to open an issue or provide suggestions for improvements.
