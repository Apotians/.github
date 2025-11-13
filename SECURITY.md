# Security Policy

## Supported Versions

We take security seriously and appreciate your efforts to responsibly disclose vulnerabilities. The following table shows which versions of our projects currently receive security updates:

| Version | Supported          |
| ------- | ------------------ |
| Latest  | :white_check_mark: |
| < Latest| :x:                |

**Note:** We recommend always using the latest stable version of our software to ensure you have the most recent security patches.

## Reporting a Vulnerability

**Please do not report security vulnerabilities through public GitHub issues.**

If you discover a security vulnerability, please follow these steps:

### 1. Private Disclosure

Report security vulnerabilities privately by:

- **Email**: Send details to [INSERT SECURITY EMAIL]
- **Subject line**: Include "SECURITY" and a brief description
- **GitHub Security Advisories**: Use the "Security" tab on the repository (if available)

### 2. Information to Include

Please provide as much information as possible:

- **Type of vulnerability** (e.g., SQL injection, XSS, authentication bypass)
- **Affected component(s)** (file paths, function names, etc.)
- **Steps to reproduce** the vulnerability
- **Proof of concept** or exploit code (if possible)
- **Impact assessment** - what could an attacker achieve?
- **Suggested fix** (if you have one)
- **Your contact information** for follow-up questions

### 3. What to Expect

After you submit a report:

- **Acknowledgment**: We'll acknowledge receipt within **48 hours**
- **Assessment**: We'll investigate and assess the severity within **5 business days**
- **Updates**: We'll keep you informed of our progress
- **Resolution**: We'll work on a fix and coordinate disclosure timing with you
- **Credit**: We'll credit you in the security advisory (unless you prefer to remain anonymous)

### 4. Disclosure Timeline

We aim for responsible disclosure:

1. **Immediate**: Acknowledge receipt
2. **5 days**: Initial assessment and severity rating
3. **30 days**: Fix development and testing
4. **45 days**: Public disclosure (after patch is released)

If you disagree with our timeline, please let us know and we'll work together to find a reasonable compromise.

## Security Update Process

When a security vulnerability is confirmed:

1. **Develop a fix** in a private repository
2. **Test thoroughly** to ensure the fix works and doesn't break functionality
3. **Prepare security advisory** with details and mitigation steps
4. **Release patched version** as soon as possible
5. **Publish security advisory** after users have time to update
6. **Credit reporters** who responsibly disclosed the issue

## Security Best Practices

For contributors and users:

### For Contributors

- **Review code** for common vulnerabilities (OWASP Top 10)
- **Use secure coding practices**
- **Keep dependencies updated**
- **Don't commit secrets** (API keys, passwords, tokens)
- **Use environment variables** for sensitive configuration
- **Validate all input** from users and external sources
- **Use parameterized queries** to prevent SQL injection
- **Implement proper authentication and authorization**

### For Users

- **Keep software updated** to the latest version
- **Use strong credentials** for authentication
- **Review permissions** before granting access
- **Monitor security advisories** for updates
- **Report suspicious activity** immediately
- **Follow security configuration guides**

## Vulnerability Severity Ratings

We use the following severity levels based on CVSS scores:

| Severity | CVSS Score | Response Time |
|----------|------------|---------------|
| Critical | 9.0-10.0   | 24 hours      |
| High     | 7.0-8.9    | 7 days        |
| Medium   | 4.0-6.9    | 30 days       |
| Low      | 0.1-3.9    | 90 days       |

## Scope

This security policy applies to:

- All repositories under the Apotians organization
- Current and actively maintained versions
- Official releases and distributions

**Out of scope:**
- Vulnerabilities in third-party dependencies (report to upstream)
- Issues in unsupported/deprecated versions
- Social engineering attacks
- Denial of Service (DoS) attacks without demonstrated impact

## Hall of Fame

We recognize and thank security researchers who help keep our projects secure:

<!-- Security researchers will be listed here -->

*Your name could be here! Responsibly disclose vulnerabilities to earn recognition.*

## Contact

For security-related questions or concerns:

- **Security Team**: [INSERT SECURITY EMAIL]
- **General Contact**: [INSERT GENERAL EMAIL]
- **Encrypted Communication**: PGP key available upon request

## Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [CWE/SANS Top 25](https://cwe.mitre.org/top25/)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security)

---

**Thank you for helping keep Apotians projects secure!**
