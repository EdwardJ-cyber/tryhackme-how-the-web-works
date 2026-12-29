Notes and cheat sheet covering DNS, HTTP requests/status codes, browser DevTools inspection, and the web request lifecycle from TryHackMe's Pre-Security path.
# 🌐 How the Web Works — HTTP, DNS & Web Request Lifecycle Notes

> **Path:** [TryHackMe Pre-Security](https://tryhackme.com)  
> **Modules Covered:** DNS in Detail, HTTP in Detail, How Websites Work, & Putting It All Together  
> **Focus:** Request/response anatomy, HTTP methods & status codes, browser DevTools inspection, and end-to-end web infrastructure.

---

## 📌 Overview
Understanding how web applications communicate under the hood is critical for identifying vulnerabilities (like insecure parameters, exposed source code, or weak authentication) and analyzing suspicious web traffic. This repository documents the core web mechanics and browser inspection techniques I practiced in the **How the Web Works** module.

---

## 🔄 End-to-End Web Request Lifecycle ("Putting It All Together")

When a user enters a URL into a browser, several infrastructure layers process the request before a page loads:

1. **DNS Resolution:** The browser checks local cache, then queries DNS servers (Recursive → Root → TLD → Authoritative) to translate the human-readable domain name (e.g., `example.com`) into an IP address.
2. **TCP Handshake & TLS:** The browser establishes a connection with the server's IP address (and negotiates encryption if using HTTPS).
3. **Web Application Firewall (WAF) & Load Balancer:** Incoming traffic is inspected for malicious patterns (like SQL injection or XSS) and distributed across backend servers to prevent overload.
4. **Web Server & Database:** The web server processes the HTTP request, queries the database if dynamic data is needed, and returns an HTML/CSS/JS response.

---

## 📡 HTTP in Detail

### Common HTTP Methods

| Method | Purpose | Security Relevance |
| :--- | :--- | :--- |
| **`GET`** | Retrieve data from a server (parameters appear in the URL) | Sensitive data in URLs can leak via browser history or server logs |
| **`POST`** | Submit data to a server (parameters sent in the request body) | Common target for input validation testing and authentication attacks |
| **`PUT`** | Update or replace an existing resource on the server | Misconfigured permissions can allow unauthorized file uploads |
| **`DELETE`** | Remove a specified resource from the server | Requires strict access control to prevent unauthorized deletion |

### Key HTTP Status Codes
* **`200 OK`:** Request succeeded and the server returned the expected resource.
* **`301 / 302` (Redirects):** Resource moved permanently (`301`) or temporarily (`302`) to another URL.
* **`401 Unauthorized` / `403 Forbidden`:** Authentication is missing (`401`) or the user lacks permission to access a restricted resource (`403`)—useful when enumerating hidden directories.
* **`404 Not Found`:** The requested endpoint does not exist on the server.
* **`500 Internal Server Error`:** The server encountered an unexpected error—often an indicator during security testing that malformed input broke backend logic.

---

## 🔍 Practical Skills & Browser DevTools (`F12`)

During the hands-on labs, I practiced inspecting and interacting with web components directly through browser Developer Tools:

* **Inspecting Page Source (`Elements` / `Inspector`):** Viewing raw HTML and inline JavaScript to spot hardcoded comments, hidden form fields, or client-side validation logic.
* **Monitoring Traffic (`Network` Tab):** Capturing live HTTP `GET` and `POST` requests, inspecting request/response headers (such as `User-Agent`, `Cookie`, and `Server`), and viewing status codes in real time.
* **Understanding Client-Side vs. Server-Side Logic:** Testing how modifying client-side HTML/JS in the browser affects display behavior, reinforcing why security checks must always be enforced on the server side.

---

## 💡 My Key Takeaways
1. **Never trust client-side controls:** Anything rendered in HTML or JavaScript can be viewed or altered by the user via DevTools—input validation and authorization must happen on the backend.
2. **Headers reveal valuable context:** HTTP response headers often expose web server software versions, caching policies, and session cookie flags (`HttpOnly`, `Secure`).
3. **Status codes guide enumeration:** Recognizing the difference between a `404` (doesn't exist) and a `403` (exists, access denied) is foundational for web reconnaissance.
*Screenshots from my TryHackMe web inspection labs (room flags redacted to follow platform rules).*

