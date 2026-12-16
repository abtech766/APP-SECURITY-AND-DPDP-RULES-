🔐 20-Point Application Security Checklist

An Open-Source Security Audit Checklist for Websites, Mobile Apps, APIs and Backend Systems.

About This Project

This project provides a structured 20-point security checklist that developers can use to identify, review, and reduce common security vulnerabilities before deploying an application.

It is designed to work across different programming languages, frameworks, databases, hosting providers, and AI coding tools.

Whether an application is built using Claude, Codex, Gemini, ChatGPT, or traditional development methods, these security checks remain relevant.

Total Security Checks: 20

Security Categories

Category| Security Checks
1. Injection & Input Security| 5
2. Authentication & Access Control| 6
3. Secrets & Tokens| 4
4. Configuration & Hygiene| 5
Total| 20

---

1. Injection & Input Security

Total Checks: 5

1.1 SQL Injection Protection

What is it?

SQL Injection is a vulnerability where untrusted user input can change the meaning of a database query.

What needs to be done?

- Use parameterized queries or prepared statements.
- Never construct SQL queries by directly concatenating user input.
- Validate input on the server.
- Apply least-privilege database permissions.
- Review ORM and raw SQL query implementations.

Purpose: Prevent unauthorized database access, modification, and deletion.

How to verify:

- Review all database query implementations.
- Perform controlled security tests.
- Confirm user input cannot alter query structure.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

1.2 Cross-Site Scripting (XSS) Protection

What is it?

XSS occurs when malicious scripts are injected into a website and executed in another user's browser.

What needs to be done?

- Apply context-aware output encoding.
- Sanitize user-provided HTML when HTML is allowed.
- Avoid unsafe DOM manipulation.
- Implement an appropriate Content Security Policy (CSP).
- Review all user-generated content rendering locations.

Purpose: Protect users from malicious scripts and unauthorized browser-side actions.

How to verify:

- Review frontend rendering logic.
- Test that untrusted content is displayed safely.
- Check CSP configuration.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

1.3 Cross-Site Request Forgery (CSRF) Protection

What is it?

CSRF tricks an authenticated user's browser into performing an action without the user's intended permission.

What needs to be done?

- Implement CSRF tokens for cookie-based authenticated requests where required.
- Configure SameSite, Secure, and HttpOnly cookie attributes appropriately.
- Validate request origins where appropriate.
- Protect sensitive state-changing operations.
- Do not use GET requests for state-changing operations.

Purpose: Prevent unauthorized actions through authenticated browser sessions.

How to verify:

- Review session and cookie configuration.
- Test unauthorized cross-origin state-changing requests.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

1.4 File Upload Validation

What is it?

Unsafe file uploads can introduce malicious files, storage abuse, and unexpected server-side behavior.

What needs to be done?

- Allow only necessary file formats.
- Validate actual file content, not just file extensions.
- Set maximum file-size limits.
- Generate safe server-side filenames.
- Store uploaded files in restricted locations.
- Prevent uploaded files from executing as server-side code.
- Use malware scanning where appropriate.

Purpose: Prevent unsafe uploads and protect application storage and infrastructure.

How to verify:

- Test allowed and disallowed file types.
- Test oversized and malformed files.
- Review upload storage permissions.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

1.5 Server-Side Request Forgery (SSRF) Protection

What is it?

SSRF occurs when an attacker manipulates a server into making requests to unauthorized destinations.

What needs to be done?

- Validate user-controlled URLs.
- Use allowlists for permitted destinations.
- Block access to restricted internal network resources.
- Restrict unnecessary outbound network access.
- Validate DNS resolution and redirect destinations.

Purpose: Prevent unauthorized access to internal services and restricted network resources.

How to verify:

- Review URL-fetching and proxy functionality.
- Test destination restrictions in a controlled environment.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

---

2. Authentication & Access Control

Total Checks: 6

2.1 Broken Object Level Authorization (BOLA) Protection

What is it?

BOLA occurs when users can access another user's private resources by manipulating object identifiers.

What needs to be done?

- Verify resource ownership on the server.
- Check authorization on every protected resource request.
- Never trust user IDs supplied by the client.
- Enforce account and tenant boundaries.
- Apply authorization to read, update, and delete operations.

Purpose: Prevent users from accessing or modifying other users' private data.

How to verify:

- Create two separate test accounts.
- Verify that one account cannot access the other's records.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

2.2 Rate Limiting

What is it?

Rate limiting restricts how many requests a user or client can make within a defined period.

What needs to be done?

- Add rate limits to authentication endpoints.
- Protect OTP and password-reset functionality.
- Apply limits to sensitive APIs.
- Monitor unusual request patterns.
- Configure suitable request limits and error responses.

Purpose: Reduce automated abuse, excessive requests, and service disruption.

How to verify:

- Perform controlled repeated-request tests.
- Confirm that configured limits are enforced.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

2.3 Secure Password Hashing

What is it?

Password hashing securely transforms passwords before they are stored in a database.

What needs to be done?

- Use Argon2id or bcrypt.
- Use unique salts.
- Configure appropriate hashing parameters.
- Never store plaintext passwords.
- Never log passwords.
- Use established authentication providers where appropriate.

Purpose: Protect user passwords if the password database is exposed.

How to verify:

- Review password-storage implementation.
- Confirm stored passwords are not plaintext or reversibly encrypted.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

2.4 Multi-Factor Authentication (MFA)

What is it?

MFA requires more than one authentication factor to verify a user's identity.

What needs to be done?

- Support an appropriate second authentication factor.
- Protect MFA enrollment.
- Secure account recovery.
- Require additional verification for sensitive actions where appropriate.
- Prevent unauthorized MFA changes.

Purpose: Add another layer of protection against unauthorized account access.

How to verify:

- Test MFA enrollment and authentication.
- Test recovery and removal procedures.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

2.5 Server-Side Permission Enforcement

What is it?

Server-side permission enforcement ensures that users can perform only the operations allowed by their roles and permissions.

What needs to be done?

- Implement authorization checks on the backend.
- Follow the principle of least privilege.
- Validate permissions for sensitive operations.
- Protect administrative functionality.
- Never rely only on frontend visibility or hidden buttons.

Purpose: Prevent unauthorized users from performing restricted operations.

How to verify:

- Test accounts with different roles.
- Review backend authorization logic.
- Confirm restricted actions are rejected by the server.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

2.6 Row Level Security (RLS)

What is it?

RLS is a database-level security mechanism that controls which rows a particular user can access or modify.

What needs to be done?

- Enable RLS on tables containing protected data.
- Create appropriate SELECT policies.
- Create appropriate INSERT policies.
- Create appropriate UPDATE policies.
- Create appropriate DELETE policies.
- Ensure policies use trusted user identity.
- Review service-role and privileged database access.

Purpose: Prevent users from reading or modifying records they are not authorized to access.

How to verify:

- Review database RLS configuration.
- Test access using separate user accounts.
- Confirm unauthorized database operations are rejected.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

---

3. Secrets & Tokens

Total Checks: 4

3.1 Secure JWT Secrets

What is it?

JWT secrets or signing keys are used to sign and verify authentication tokens.

What needs to be done?

- Store signing secrets securely.
- Never hardcode secrets in public repositories.
- Use strong randomly generated secrets or appropriate asymmetric keys.
- Verify token signatures and claims.
- Configure token expiration.
- Implement key rotation where appropriate.

Purpose: Prevent token forgery and unauthorized authentication.

How to verify:

- Review JWT implementation.
- Check secret storage.
- Verify signature and expiration validation.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

3.2 Server-Side API Key Protection

What is it?

API keys authenticate applications and services when communicating with external APIs.

What needs to be done?

- Store privileged API keys on the server.
- Use environment variables or a secrets manager.
- Never expose privileged keys in frontend code.
- Never include privileged secrets in Android or iOS builds.
- Apply key restrictions.
- Rotate exposed keys.

Purpose: Prevent unauthorized use of third-party services and API accounts.

Important: Some platforms provide intentionally public client keys. These must still have appropriate permissions and access policies.

How to verify:

- Review source code and production builds.
- Scan repositories for exposed credentials.
- Verify privileged keys are inaccessible to clients.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

3.3 Secure Token Storage

What is it?

Authentication tokens maintain user sessions and provide access to protected resources.

What needs to be done?

For Websites:

- Avoid storing sensitive authentication tokens in Local Storage where safer alternatives exist.
- Use appropriately configured Secure and HttpOnly cookies where suitable.
- Implement session expiration and revocation.

For Android:

- Use Android Keystore-backed secure storage where appropriate.
- Avoid storing sensitive tokens in plaintext preferences or files.

For iOS:

- Use Keychain for sensitive credentials.

For All Platforms:

- Never expose tokens in URLs.
- Protect refresh tokens.
- Implement secure logout and token invalidation.

Purpose: Reduce the risk of authentication token theft and misuse.

How to verify:

- Inspect token-storage implementation.
- Review session expiration.
- Test logout and token revocation.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

3.4 Change Default Credentials

What is it?

Default credentials are predefined usernames, passwords, or access details provided during initial setup.

What needs to be done?

- Change default passwords before production deployment.
- Remove unused demo accounts.
- Disable unnecessary default accounts.
- Secure administrator accounts.
- Review database, server, and service credentials.

Purpose: Prevent unauthorized access through known or unchanged default credentials.

How to verify:

- Review deployment configuration.
- Inspect administrative and service accounts.
- Confirm default credentials are no longer active.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

---

4. Configuration & Hygiene

Total Checks: 5

4.1 Strict CORS Configuration

What is it?

Cross-Origin Resource Sharing (CORS) controls which browser origins can access resources on another origin.

What needs to be done?

- Define trusted origins explicitly.
- Avoid unnecessary wildcard origins.
- Configure allowed HTTP methods.
- Restrict allowed headers.
- Configure credential access carefully.
- Separate development and production CORS settings.

Purpose: Prevent unintended browser-based cross-origin access.

How to verify:

- Review CORS configuration.
- Test trusted and untrusted origins.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

4.2 Webhook Signature Verification

What is it?

Webhooks allow external services to send event notifications to an application.

What needs to be done?

- Verify webhook signatures.
- Store webhook signing secrets securely.
- Use the provider's recommended verification method.
- Validate timestamps where supported.
- Prevent replay attacks.
- Reject invalid requests.

Purpose: Ensure incoming webhook events are authentic and trustworthy.

How to verify:

- Review webhook handlers.
- Test valid and invalid signatures.
- Confirm replay protection where supported.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

4.3 Remove Exposed Source Maps

What is it?

Source maps connect production-generated code to original source code for debugging.

What needs to be done?

- Review production build configuration.
- Disable public source-map publishing where unnecessary.
- Restrict private source maps to authorized monitoring tools.
- Ensure source maps do not expose secrets or sensitive information.

Purpose: Reduce unnecessary exposure of internal source-code structure.

How to verify:

- Inspect production build artifacts.
- Check deployed asset accessibility.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

4.4 Sensitive Data Logging Protection

What is it?

Application logs record system activity, errors, and application events.

What needs to be done?

- Never log passwords or authentication tokens.
- Never log API secrets or private credentials.
- Mask sensitive personal information where necessary.
- Restrict log access.
- Set appropriate log-retention policies.
- Protect logs against unauthorized modification.

Purpose: Prevent sensitive information from leaking through logs and monitoring systems.

How to verify:

- Review application and server logs.
- Inspect error-monitoring configurations.
- Confirm sensitive fields are masked or excluded.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

4.5 Update Vulnerable Dependencies

What is it?

Applications depend on external packages, libraries, frameworks, and software components.

Older versions may contain known security vulnerabilities.

What needs to be done?

- Regularly update dependencies.
- Run dependency vulnerability scans.
- Review package-lock and dependency files.
- Remove unused packages.
- Prioritize critical and high-risk vulnerabilities.
- Monitor security advisories.

Purpose: Reduce exposure to known vulnerabilities in third-party software.

How to verify:

- Run dependency audit tools.
- Review vulnerability reports.
- Confirm that relevant vulnerabilities are fixed or documented.

Status: [ ] PASS [ ] FAIL [ ] PARTIAL [ ] N/A

---

5. Final Security Audit Report

After completing all 20 checks, document the results.

Category| Total| PASS| FAIL| PARTIAL| N/A
Injection & Input Security| 5| | | | 
Authentication & Access Control| 6| | | | 
Secrets & Tokens| 4| | | | 
Configuration & Hygiene| 5| | | | 
TOTAL| 20| | | | 

Project Information

- Project Name:
- GitHub Repository:
- Application Type:
- Programming Language:
- Framework:
- Database:
- Audit Date:
- Auditor:
- Application Version:

Final Audit Status

- [ ] Security Review Completed
- [ ] Critical Issues Resolved
- [ ] High-Risk Issues Resolved
- [ ] Remaining Issues Documented
- [ ] Additional Testing Required
- [ ] Ready for Deployment

Important Rules

1. Do not mark a check as PASS without verifying the actual implementation.
2. Use N/A only when a security check genuinely does not apply.
3. Document every identified vulnerability.
4. Fix critical vulnerabilities before production deployment.
5. Repeat the audit after major application changes.
6. Use authorized testing environments.
7. Never expose real API keys, passwords, or private user data in audit reports.

---

Disclaimer

This checklist is an educational and practical security review resource.

Completing all 20 checks does not guarantee that an application is completely secure.

A comprehensive security assessment may also require penetration testing, architecture review, infrastructure assessment, threat modeling, and specialized security testing.

Open Source. Developer Friendly. Security Focused.

Version: 1.0
