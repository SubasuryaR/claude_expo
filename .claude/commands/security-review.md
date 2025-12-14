---
description: Review code for security vulnerabilities
pattern: !`git ls-files`
---

Please perform a comprehensive security review of the codebase, checking for:

1. **Authentication & Authorization Issues**
   - Insecure authentication mechanisms
   - Missing authorization checks
   - Session management vulnerabilities

2. **Input Validation**
   - SQL injection vulnerabilities
   - XSS (Cross-Site Scripting) vulnerabilities
   - Command injection
   - Path traversal issues

3. **Data Protection**
   - Exposed secrets, API keys, or credentials
   - Insecure data storage
   - Missing encryption for sensitive data

4. **API Security**
   - Missing rate limiting
   - Insecure API endpoints
   - CORS misconfigurations

5. **Dependencies**
   - Known vulnerabilities in packages
   - Outdated dependencies

6. **Configuration Issues**
   - Debug mode enabled in production
   - Insecure default configurations
   - Exposed sensitive information

Provide specific findings with file locations and recommendations for fixes.
