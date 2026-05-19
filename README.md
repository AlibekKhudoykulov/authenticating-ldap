# 🔐 Enterprise Auth Service (Spring Security & LDAP)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring-boot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=for-the-badge&logo=spring-security&logoColor=white)
![LDAP](https://img.shields.io/badge/LDAP-Active%20Directory-0078D4?style=for-the-badge&logo=microsoft-active-directory&logoColor=white)

---

## 🎯 Project Value (Why it matters)
In large organization environments, managing separate credentials for every internal tool (Jira, Git, HR systems) is a massive security risk. This project solves that via **LDAP (Centralized Directory)**:

*   **⚡️ Single Point of Truth:** Revoking an employee's access in the central LDAP server instantly blocks their access across all connected applications.
*   **👥 Role-Based Access Control (RBAC):** Automatically maps corporate directory groups (e.g., `Developers`, `Managers`) into application-level permissions (`ROLE_DEVELOPER`).

---

## 🛠 Tech Stack & Architecture
*   **☕️ Backend:** Java 17+ & Spring Boot 3.x
*   **🛡 Security:** Spring Security 6.x
*   **🗄 Protocol:** LDAP (Lightweight Directory Access Protocol)
*   **🧪 Local Testing:** UnboundID Embedded LDAP (In-memory server for hassle-free running)

---

## 🔄 Authentication Flow
1. 👤 **User** submits their credentials via the login form.
2. 🕵️‍♂️ **Spring Security** intercepts the request and delegates it to the LDAP provider.
3. 🌳 **LDAP Server** searches the hierarchical directory tree (`uid={username},ou=people`) and securely matches the hashed password.
4. 🗝 **On Success**, Spring fetches user groups (`ou=groups`) and maps them dynamically as authorities.
