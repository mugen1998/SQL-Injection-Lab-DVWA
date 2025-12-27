# SQL Injection Lab – DVWA

## 📌 Overview
This lab demonstrates how **SQL Injection** vulnerabilities can be exploited when user input is not properly handled. The lab was conducted using **Damn Vulnerable Web Application (DVWA)** at a low security level to safely practice real-world attack techniques in a controlled environment.

The purpose of this lab was to understand how attackers can bypass authentication, explore database structures, and extract sensitive information.

---

## 🎯 Objectives
- Understand how SQL Injection works  
- Bypass authentication using SQL Injection  
- Enumerate database information  
- Extract sensitive user data  
- Learn the importance of secure coding practices  

---

## 🧪 Lab Environment
- **Target Application:** Damn Vulnerable Web Application (DVWA)  
- **Security Level:** Low  
- **Attacker Machine:** Kali Linux  
- **Database:** MySQL  
- **Web Server:** Apache  

---

## 🛠 Tools Used
- Firefox Web Browser  
- Damn Vulnerable Web Application (DVWA)  
- Kali Linux  
- GitHub (for documentation)  

---

## 🚨 Vulnerable Component
The vulnerability exists in the **User ID input field**, where user input is directly inserted into SQL queries without validation, sanitization, or prepared statements.

---

## 🔍 Step-by-Step Lab Process

### Step 1: Identifying the Vulnerable Input
The User ID input field was tested and confirmed to interact directly with the database, making it vulnerable to SQL Injection.

📸 *Screenshot: DVWA SQL Injection page showing normal input and response.*

---

### Step 2: Authentication Bypass
A basic SQL Injection payload was used to bypass authentication by forcing the SQL condition to always return true.

📸 *Screenshot: Successful authentication bypass using SQL Injection.*

---

### Step 3: Database Version Enumeration
A `UNION SELECT` query was used to retrieve the MySQL database version.

📸 *Screenshot: Output displaying the database version.*

---

### Step 4: Database Name Identification
Another SQL Injection query was used to identify the active database name used by the application.

📸 *Screenshot: Output showing the database name.*

---

### Step 5: Table Enumeration
System tables were queried to list all tables inside the DVWA database.

📸 *Screenshot: List of database tables retrieved.*

---

### Step 6: Column Enumeration
Column names from the `users` table were retrieved to understand the structure of stored data.

📸 *Screenshot: Users table column names displayed.*

---

### Step 7: Extracting User Credentials
Usernames and password hashes were extracted from the database. Passwords were stored using **MD5**, which is weak and insecure.

📸 *Screenshot: Usernames and hashed passwords displayed.*

---

## 📊 Findings
- User input is not validated or sanitized  
- SQL queries are built dynamically using user input  
- Sensitive data can be accessed without authentication  
- Weak password hashing increases security risk  
- Low security configurations are easily exploitable  

---

## 🌍 Security Impact
In real-world applications, SQL Injection can lead to:
- Data breaches  
- Credential theft  
- Full database compromise  
- Regulatory and compliance violations  

---

## 🛡 Mitigation Techniques
- Use prepared statements or parameterized queries  
- Validate and sanitize all user input  
- Apply least-privilege database access  
- Store passwords using strong hashing algorithms such as bcrypt or Argon2  

---

## ✅ Conclusion
This lab demonstrated how SQL Injection can completely compromise an application when secure coding practices are not followed. It reinforced the importance of proper input handling and database security.

---

## ⚠️ Disclaimer
This lab was conducted strictly for **educational purposes** in a controlled environment. No real systems were harmed.
