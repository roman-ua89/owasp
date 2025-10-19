Resources: 
[1](https://www.cloudflare.com/ru-ru/learning/security/threats/owasp-top-10/)
[2](https://startx.team/blog/statyi/owasp-top-10-samye-opasnye-uyazvimosti)


# OWASP TOP 10

### Broken Access Control

Access control enforces policy such that users cannot act outside of their intended permissions. Failures typically lead to unauthorized information disclosure, modification, or destruction of all data or performing a business function outside the user's limits. Common access control vulnerabilities include:

* Violation of the principle of least privilege or deny by default, where access should only be granted for particular capabilities, roles, or users, but is available to anyone.

* Bypassing access control checks by modifying the URL (parameter tampering or force browsing), internal application state, or the HTML page, or by using an attack tool modifying API requests.

* Permitting viewing or editing someone else's account, by providing its unique identifier (insecure direct object references)

* Accessing API with missing access controls for POST, PUT and DELETE.

* Elevation of privilege. Acting as a user without being logged in or acting as an admin when logged in as a user.

* Metadata manipulation, such as replaying or tampering with a JSON Web Token (JWT) access control token, or a cookie or hidden field manipulated to elevate privileges or abusing JWT invalidation.

* CORS misconfiguration allows API access from unauthorized/untrusted origins.

* Force browsing to authenticated pages as an unauthenticated user or to privileged pages as a standard user.

#### How to Prevent

* Access control is only effective in trusted server-side code or server-less API, where the attacker cannot modify the access control check or metadata.

* Except for public resources, deny by default.

* Implement access control mechanisms once and re-use them throughout the application, including minimizing Cross-Origin Resource Sharing (CORS) usage.

* Model access controls should enforce record ownership rather than accepting that the user can create, read, update, or delete any record.

* Unique application business limit requirements should be enforced by domain models.

* Disable web server directory listing and ensure file metadata (e.g., .git) and backup files are not present within web roots.

* Log access control failures, alert admins when appropriate (e.g., repeated failures).

* Rate limit API and controller access to minimize the harm from automated attack tooling.

### Cryptographic Failures

If web applications do not protect sensitive data such as financial information and passwords using encryption, attackers can gain access to that data and sell or utilize it for nefarious purposes. They can also steal sensitive information by using an on-path attack.

The risk of data exposure can be minimized by encrypting all sensitive data, authenticating all transmissions, and disabling the caching* of any sensitive information. Additionally, web application developers should take care to ensure that they are not unnecessarily storing any sensitive data.

#### How to Prevent

* Classify data processed, stored, or transmitted by an application. Identify which data is sensitive according to privacy laws, regulatory requirements, or business needs.

* Don't store sensitive data unnecessarily. Discard it as soon as possible or use PCI DSS compliant tokenization or even truncation. Data that is not retained cannot be stolen.

* Make sure to encrypt all sensitive data at rest.

* Ensure up-to-date and strong standard algorithms, protocols, and keys are in place; use proper key management.

* Encrypt all data in transit with secure protocols such as TLS with forward secrecy (FS) ciphers, cipher prioritization by the server, and secure parameters. Enforce encryption using directives like HTTP Strict Transport Security (HSTS).

* Disable caching for response that contain sensitive data.

* Apply required security controls as per the data classification.

* Do not use legacy protocols such as FTP and SMTP for transporting sensitive data.

* Store passwords using strong adaptive and salted hashing functions with a work factor (delay factor), such as Argon2, scrypt, bcrypt or PBKDF2.

### Injection

Injection attacks happen when untrusted data is sent to a code interpreter through a form input or some other data submission to a web application. For example, an attacker could enter SQL database code into a form that expects a plaintext username. If that form input is not properly secured, this would result in that SQL code being executed. This is known as an SQL injection attack.

The Injection category also includes cross-site scripting (XSS) attacks, previously their own category in the 2017 report. Mitigation strategies for cross-site scripting include escaping untrusted HTTP requests, as well as using modern web development frameworks like ReactJS and Ruby on Rails, which provide some built-in cross-site scripting protection.

In general, Injection attacks can be prevented by validating and/or sanitizing user-submitted data. (Validation means rejecting suspicious-looking data, while sanitization refers to cleaning up the suspicious-looking parts of the data.) In addition, a database admin can set controls to minimize the amount of information an injection attack can expose.

### Insecure Design

Insecure Design includes a range of weaknesses that can be emdedded in the architecture of an application. It focuses on the design of an application, not its implementation. 
Think of it like this: you can build a house with strong locks on the doors (good implementation), but if the overall design of the house has huge, easily accessible windows on the ground floor, it's still insecure (bad design).

Key Characteristics of Insecure Design:

* Missing or Ineffective Security Controls: The application lacks necessary security mechanisms, or the existing ones are poorly implemented or insufficient.
* Insufficient Security Architecture: The overall architecture of the application doesn't prioritize security. This could include things like:
  * Lack of proper separation of concerns.
  * Poorly defined security boundaries.
* Missing Business Risk Assessment: Not understanding the potential impact of security breaches on the business. What data is most critical? What services are most important?
* Lack of Secure Development Lifecycle (SDLC): Security considerations are not integrated into every phase of the software development process (design, development, testing, deployment, maintenance).
* Default-Deny Approach Not Used: Instead of explicitly allowing access, the system should deny everything by default and only allow access to what is specifically permitted.
* Weak or Missing Authentication/Authorization: As with Broken Access Control, problems with authentication and authorization often stem from design flaws.
* Insufficient Data Validation: Not properly validating data entering the system can lead to vulnerabilities like injection attacks. This is related to implementation, but the lack of a comprehensive validation strategy is a design issue.
* Error Handling Problems: Poorly designed error handling can expose sensitive information to attackers.
* Lack of Auditing and Logging: Without proper logging, it's difficult to detect and respond to attacks. A comprehensive logging strategy is a design consideration.

<i>Scenario 1</i>: Mobile App with No Threat Modeling
* Insecure Design: The mobile app transmits sensitive data (usernames, passwords) over unencrypted HTTP. There's no threat model to identify the risk of man-in-the-middle attacks on public Wi-Fi networks.
* Consequence: Attackers intercept user credentials and gain access to accounts.

<i>Scenario 2</i>: Web Application with Insufficient Data Validation
* Insecure Design: The web application doesn't validate user input before using it in database queries.
* Consequence: Attackers inject SQL code into the input fields, allowing them to read, modify, or delete data in the database.

### Security Misconfiguration

The application might be vulnerable if the application is:

* Missing appropriate security hardening across any part of the application stack or improperly configured permissions on cloud services.

* Unnecessary features are enabled or installed (e.g., unnecessary ports, services, pages, accounts, or privileges).

* Default accounts and their passwords are still enabled and unchanged.

* Error handling reveals stack traces or other overly informative error messages to users.

* For upgraded systems, the latest security features are disabled or not configured securely.

* The security settings in the application servers, application frameworks (e.g., Struts, Spring, ASP.NET), libraries, databases, etc., are not set to secure values.

* The server does not send security headers or directives, or they are not set to secure values.

* The software is out of date or vulnerable

### Vulnerable and Outdated Components

Many modern web developers use components such as libraries and frameworks in their web applications. These components are pieces of software that help developers avoid redundant work and provide needed functionality; common example include front-end frameworks like React and smaller libraries that used to add share icons or A/B testing. Some attackers look for vulnerabilities in these components which they can then use to orchestrate attacks. Some of the more popular components are used on hundreds of thousands of websites; an attacker finding a security hole in one of these components could leave hundreds of thousands of sites vulnerable to exploit.

To minimize the risk of running components with known vulnerabilities, developers should remove unused components from their projects, as well as ensure that they are receiving components from a trusted source that are up to date.

### Identification and Authentication Failures

Vulnerabilities in authentication (login) systems can give attackers access to user accounts and even the ability to compromise an entire system using an admin account. For example, an attacker can take a list containing thousands of known username/password combinations obtained during a data breach and use a script to try all those combinations on a login system to see if there are any that work.

Some strategies to mitigate authentication vulnerabilities are requiring two-factor authentication (2FA) as well as limiting or delaying repeated login attempts using rate limiting.

Confirmation of the user's identity, authentication, and session management is critical to protect against authentication-related attacks. There may be authentication weaknesses if the application:

* Permits automated attacks such as credential stuffing, where the attacker has a list of valid usernames and passwords.

* Permits brute force or other automated attacks.

* Permits default, weak, or well-known passwords, such as "Password1" or "admin/admin".

* Uses weak or ineffective credential recovery and forgot-password processes, such as "knowledge-based answers," which cannot be made safe.

* Uses plain text, encrypted, or weakly hashed passwords data stores (see A02:2021-Cryptographic Failures).

* Has missing or ineffective multi-factor authentication.

* Exposes session identifier in the URL.

* Reuse session identifier after successful login.

* Does not correctly invalidate Session IDs. User sessions or authentication tokens (mainly single sign-on (SSO) tokens) aren't properly invalidated during logout or a period of inactivity.

### Software and Data Integrity Failures

Many applications today rely on third-party plugins and other external sources for their functionality, and they do not always make sure that updates and data from those sources have not been tampered with and originate from an expected location. For instance, an application that automatically accepts updates from an outside source could be vulnerable to an attacker uploading their own malicious updates, which would then be distributed to all installations of that application. This category also includes insecure deserialization exploits: these attacks are the result of deserializing data from untrusted sources, and they can result in serious consequences like DDoS attacks and remote code execution attacks.

To help ensure data and updates have not had their integrity violated, application developers should use digital signatures to verify updates, check their software supply chains, and ensure that continuous integration/continuous deployment (CI/CD) pipelines have strong access control and are configured correctly.

### Security Logging and Monitoring Failures

Many web applications are not taking enough steps to detect data breaches. The average discovery time for a breach is around 200 days after it has happened. This gives attackers a lot of time to cause damage before there is any response. OWASP recommends that web developers should implement logging and monitoring as well as incident response plans to ensure that they are made aware of attacks on their applications.
* The application cannot detect, escalate, or alert for active attacks in real-time or near real-time.

* You are vulnerable to information leakage by making logging and alerting events visible to a user or an attacker

### Server-Side Request Forgery

Server-Side Request Forgery (SSRF) is an attack in which someone sends a URL request to a server that causes the server to fetch an unexpected resource, even if that resource is otherwise protected. An attacker might, for example, send a request for `www.example.com/super-secret-data`, even though web users are not supposed to be able to navigate to that location, and get access to super secret data from the server's response.

There are a number of possible mitigations for SSRF attacks, and one of the most important is to validate all URLs coming from clients. Invalid URLs should not result in a direct, raw response from the server.


