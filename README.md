# 🔐 API Security Risk Analysis

## 📌 Project Overview
This project focuses on analyzing security vulnerabilities in a sample public API.  
The goal is to identify common API security risks and provide recommendations to improve security.

---

## 🎯 Objectives
- Identify insecure API endpoints  
- Analyze authentication and authorization issues  
- Detect missing rate limiting and input validation  
- Explain risks in simple and understandable language  

---

## 🛠️ Tools Used
- Postman  
- Browser Developer Tools  
- JSONPlaceholder (Sample Public API)  
- MS Word / PDF  

---

## 🔍 Methodology
- Sent API requests using Postman  
- Observed responses and status codes  
- Tested authentication and access control  
- Checked for input validation issues  
- Analyzed rate limiting behavior  

---

## 🚨 Key Findings

### 1. No Authentication
- API allows access without login  
- Risk: Unauthorized data access  

---

### 2. Broken Access Control
- Users can access other users' data by changing ID  
- Risk: Privacy violation  

---

### 3. No Rate Limiting
- Unlimited requests allowed  
- Risk: Server overload (DoS attack)  

---

### 4. No Input Validation
- API accepts invalid input  
- Risk: Injection attacks  

---

## 📊 Risk Summary

| Issue | Risk Level | Impact |
|------|-----------|--------|
| No Authentication | High | Data Leakage |
| Broken Access Control | High | Unauthorized Access |
| No Rate Limiting | Medium | Server Overload |
| No Input Validation | Medium | Security Vulnerabilities |

---

## ✅ Recommendations
- Implement authentication (JWT, API keys)  
- Apply proper access control  
- Enable rate limiting  
- Validate and sanitize user inputs  
- Use HTTPS for secure communication  

---

## 📄 Report
👉 [Download Full Report](API_Security_Risk_Report.pdf)

---

## 📚 Conclusion
API security is critical in protecting user data and preventing cyber attacks.  
Proper implementation of security measures can significantly reduce risks.

---

## 👨‍💻 Author
**Ajith Reddy**  
Cybersecurity Internship Project  
March 2026
