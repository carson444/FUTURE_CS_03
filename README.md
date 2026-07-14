# API Security Risk Assessment – Task 3

**Client:** Futures Intern  
**Author:** OGBONE Irédon Ammal 
**Role:** Cybersecurity Intern  
**Date:** July 14, 2026    
**Reference:** API-SEC-2026-001  

---

## Project Overview

This repository contains the deliverable for **Task 3** of my cybersecurity internship at Futures Intern. The objective was to conduct a professional security risk assessment on REST APIs, identify vulnerabilities, and provide actionable remediation strategies aligned with the OWASP API Security Top 10.

**Tools Used:** Postman, Google Chrome DevTools, Curl  
**Target APIs:** JSONPlaceholder, DummyJSON  

---

## Key Findings Summary

| Vulnerability | Severity | Business Impact |
| :--- | :--- | :--- |
| Broken Object Level Authorization (BOLA) | 🔴 Critical | Data breach (GDPR), loss of customer trust |
| Exposure of JWT Tokens in Plaintext | 🔴 High | Account takeover, identity theft |
| Absence of Rate Limiting | 🟠 Medium | Brute-force attacks, DoS vulnerability |
| SQL Injection (Protection) | 🟢 Secure | No vulnerability found (good practice confirmed) |

---

## Report

### 1. Executive Summary

As part of my internship mission at **Futures Intern**, I conducted an in-depth security audit on standard REST API infrastructures. The objective was to identify critical vulnerabilities prior to any potential production deployment.

**Overall Assessment:** 4 findings were identified, including **2 High Severity** issues and **1 Critical** issue.

| Indicator | Status |
| :--- | :--- |
| Global Risk Score | ⚠️ High |
| Critical Risks (CVSS 9.0+) | 1 |
| High Risks (CVSS 7.0 - 8.9) | 2 |
| Best Practice / Vigilance Points | 1 |
| Priority Remediations | 3 |

**Strategic Recommendation:** Immediate patches are required for **Broken Object Level Authorization (BOLA)** and **Session Management (JWT)**. The absence of rate limiting exposes the platform to brute-force attacks. If left unaddressed, these flaws could lead to massive data breaches (GDPR implications) and widespread account takeovers.

---

### 2. Scope and Methodology

**Testing Scope:**
- Public REST API (JSONPlaceholder): Authorization and input validation tests.
- Authentication API (DummyJSON): Token and session management tests.
- Front-end analysis (DevTools): Network traffic inspection.

**Methodology:**
This audit aligns with the **OWASP API Security Top 10** (2023) guidelines, covering the following categories:
- API1:2023 – Broken Object Level Authorization (BOLA)
- API4:2023 – Unrestricted Resource Consumption (Rate Limiting)
- API3:2023 – Broken Object Property Level (Injection/Exposure)
- API7:2023 – Server Side Request Forgery (basic verification)

**Tools Used:**
- Postman (v11): For crafting and sending HTTP requests.
- Google Chrome DevTools (F12): For network analysis and inspecting client-side traffic.
- Terminal / curl: For basic load testing.

---

### 3. Detailed Risk Analysis (Technical & Business)

#### 3.1. Broken Object Level Authorization (BOLA) – OWASP API1:2023

- **Endpoint:** `GET /users/{id}`
- **Technical Severity:** High (CVSS 7.5)
- **Proof of Concept (PoC):**
  - Request 1: `GET https://jsonplaceholder.typicode.com/users/1` → Returns data for user 1.
  - Request 2: `GET https://jsonplaceholder.typicode.com/users/2` → Returns data for user 2 (with zero access control checks).
- **Business Impact:** A malicious actor or competitor can enumerate sequential user IDs and harvest sensitive customer data (names, emails, phone numbers). Consequence: Potential GDPR fines of up to 4% of annual global turnover, alongside severe reputational damage and loss of customer trust.
- **Technical Remediation:** The server must never trust the client-supplied ID. It should extract the user ID from the validated JWT (session token). If the URL ID does not match the token ID (and the user is not an admin), respond with a `403 Forbidden`.

---

#### 3.2. Exposure of JWT Tokens in Plaintext – OWASP API7:2023

- **Endpoint:** `POST /auth/login`
- **Technical Severity:** High (CVSS 7.4)
- **Proof of Concept (PoC):** A `POST` request to `https://dummyjson.com/auth/login` (with valid credentials) returns a JSON response containing a `"token"` field (e.g., `"eyJhbGciOi..."`). This token is fully visible in the HTTP response body, browser DevTools, and potentially proxy logs.
- **Business Impact:** The JWT acts as a digital "passport" or session key. If intercepted (via insecure public Wi-Fi, a man-in-the-middle attack, or a client-side XSS vulnerability), an attacker can use this token to completely impersonate the user without ever knowing their password.
- **Technical Remediation:**
  - Reduce the token's lifespan to 15 minutes to limit the window of opportunity.
  - Implement Refresh Tokens stored in HttpOnly and Secure cookies to renew sessions without exposing the primary access token in the response body.

---

#### 3.3. Absence of Rate Limiting – OWASP API4:2023

- **Endpoint:** `POST /posts` (and similar endpoints)
- **Technical Severity:** Medium (CVSS 5.3)
- **Proof of Concept (PoC):** 10 consecutive HTTP requests were sent to the endpoint within 3 seconds. The API returned a `200 OK` status for every single request, with no `429 Too Many Requests` response indicating throttling.
- **Business Impact:** Without rate limiting, there is no lockout mechanism. Attackers can perform brute-force attacks (testing millions of password combinations) on the `/login` endpoint using automated tools. This also exposes the infrastructure to Denial of Service (DoS) risks.
- **Technical Remediation:** Implement a rate-limiting middleware (e.g., `express-rate-limit` for Node.js, or similar for Spring Boot/Python).

---

#### 3.4. Resilience to SQL Injections (Positive Finding)

- **Endpoint:** `GET /posts?userId=1' OR '1'='1`
- **Severity:** None (Secure)
- **Observation:** The SQL injection payload returned an empty JSON array `[]` without leaking any database errors or sensitive system information. This suggests the use of parameterized queries or a secure ORM (Object Relational Mapping) layer.
- **Recommendation:** Maintain this best practice across all endpoints interacting with the database. Continue using Prepared Statements to ensure this vector remains closed.

---

### 4. Remediation Roadmap

| Priority | Action Item | Target Team | Timeline |
| :--- | :--- | :--- | :--- |
| Critical | Fix BOLA by validating the user ID against the server-side JWT token. | Backend Team | D+1 |
| Critical | Secure JWT management (shorten lifespan & implement HttpOnly Refresh Tokens). | Backend / Security Team | D+2 |
| High | Deploy Rate Limiting on all sensitive endpoints (especially authentication). | DevOps / Backend Team | D+3 |
| Best Practice | Conduct monthly automated security scans and provide developer security training. | Management | Ongoing |

---

### 5. Conclusion

Futures Intern, while the API demonstrates solid protection against SQL injection, the BOLA and JWT Exposure flaws represent a major risk to data integrity and user privacy.

**These two critical points must be patched before any production launch.**

All evidence, including screenshots and Postman collections, is attached to this report and available in the associated GitHub repository.

---

### 6. Repository Structure

---

### 7. Artifacts / Evidence

- **Screenshots:** Located in the `/screenshots` folder.
- **Postman Collection:** Exported as JSON (`/postman-collection.json`) for full reproducibility of all test cases.

---

**Delivered by:** OGBONE Irédon Ammal  
**Contact:**  www.linkedin.com/in/ammal-iredon-ogbone-6254233b5
