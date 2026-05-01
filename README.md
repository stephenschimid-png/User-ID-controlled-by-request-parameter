# 🔐 User ID Controlled by Request Parameter (IDOR)

## 📌 Lab Overview
This lab demonstrates an **Insecure Direct Object Reference (IDOR)** vulnerability where a user account can be accessed by modifying a request parameter.

The application uses a user-controlled `id` parameter to fetch account data without proper authorization checks.

---

## 🎯 Objective
Access another user's account (Carlos) and retrieve his API key.

---

## 🧠 Vulnerability Explanation

The application relies on a request parameter (`id`) to identify users. However, it does not verify whether the authenticated user is authorized to access the requested resource.

This leads to an **IDOR vulnerability**, where attackers can modify the `id` value to access other users' sensitive data.

---

## ⚙️ Tools Used
- Burp Suite (Proxy & Repeater)
- Web Browser (Firefox / Chrome)

---

## 🚀 Exploitation Steps

### 1. Login as a Normal User
- Login using the credentials:
  - **Username:** wiener
  - **Password:** peter

---

### 2. Intercept Request in Burp Suite
- Turn ON Burp Proxy
- Navigate to "My Account"
- Capture the request

Example:

GET /my-account?id=wiener HTTP/1.1
Host: target
Cookie: session=...


---

### 3. Send Request to Repeater
- Right-click → **Send to Repeater**

---

### 4. Modify the `id` Parameter
- Change:

id=wiener

➡️ to:

id=carlos


---

### 5. Forward the Request
- Send the modified request
- Observe response

---

### 6. Retrieve Sensitive Data
- The response contains **Carlos' API Key**
- This confirms unauthorized access

---

## 📸 Proof of Concept

![Exploit Screenshot](Screenshot_2026-05-01_03-06-06.png)

---

## 🛡️ Impact
- Unauthorized access to user accounts
- Exposure of sensitive data (API keys, personal info)
- Potential account takeover

---

## 🔒 Mitigation

To prevent this vulnerability:

- Implement **access control checks** on the server side
- Ensure users can only access their own data
- Avoid trusting user-controlled parameters
- Use indirect references (e.g., session-based user IDs)

---

## 📚 Key Takeaways

- Never trust client-side input
- Always enforce authorization on the backend
- IDOR is simple but extremely dangerous

---

## 👨‍💻 Author
- STEPHEN OKINDO

---

## 🔗 Lab Source
PortSwigger Web Security Academy
