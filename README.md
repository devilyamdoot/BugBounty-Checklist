# Bug Bounty Hunting Checklist

A practical checklist that I follow while testing web applications
in Bugcrowd and other VDP programs.

---

## 🔍 Recon
- Subdomain enumeration (Subfinder, Amass)
- Directory brute force (Dirsearch)
- Nuclei scans
- WAF detection

## 🎯 High Value Bug Targets
- IDOR in order/profile APIs
- XSS in search/comments/feedback forms
- Authentication bypass
- CSRF on critical actions
- HTTP security misconfigurations

## 🧪 Testing Tools
- Burp Suite
- Nmap
- SQLMap
- Subfinder
- Nuclei

## 📝 Reporting Format (Follow Always)
**Title:**  
**Endpoint:**  
**Severity:**  
**Steps to Reproduce:**  
**Evidence (Screenshots + Burp logs):**  
**Impact:**  
**Recommendation:**

---

> Legal: Authorized scope only. No illegal testing.

