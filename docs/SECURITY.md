# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability within Master Control Center, please send an email to security@themedexperiencesusa.com. All security vulnerabilities will be promptly addressed.

Please do not open public issues for security vulnerabilities.

## Secure API Key Management

### Development Environment

1. **Never commit API keys** to version control
2. Use `.env` files for local development
3. Keep `.env` in `.gitignore`
4. Use `.env.example` as a template

### Production Environment

1. **Use environment variables** in your hosting platform
2. Store keys in a secrets manager (AWS Secrets Manager, Azure Key Vault, etc.)
3. Rotate keys regularly (90-day cycle recommended)
4. Use different keys for each environment

### Key Permissions

- Grant minimal required permissions to each API key
- Use separate keys for read-only vs. write operations
- Implement key-specific rate limits when possible
- Revoke unused keys immediately

## API Security Best Practices

### Authentication

All API integrations use secure authentication:

- **VSCode Void**: Bearer token authentication
- **Antigravity IDE**: API key header authentication  
- **AnythingLLM**: Bearer token authentication

### HTTPS/TLS

- All API communications use HTTPS/TLS encryption
- Validate SSL certificates in production
- Never disable certificate verification

### Rate Limiting

Default rate limits are configured in `config/api-integrations.json`:

```json
{
  "settings": {
    "rateLimit": {
      "maxRequests": 100,
      "windowMs": 60000
    }
  }
}
```

Adjust based on your API plan limits.

### Request Validation

- Validate all input data before sending to APIs
- Sanitize user inputs to prevent injection attacks
- Implement request timeouts to prevent hanging connections

## Monitoring and Auditing

### Logging

- Log all API requests (excluding sensitive data)
- Monitor for unusual patterns or failed authentications
- Set up alerts for suspicious activity

### Access Control

- Limit who has access to production API keys
- Use role-based access control (RBAC) where possible
- Maintain an audit trail of key usage

## Incident Response

If you suspect a key has been compromised:

1. **Immediately revoke** the compromised key
2. **Generate a new key** with different credentials
3. **Review logs** for unauthorized access
4. **Update all systems** using the old key
5. **Notify affected parties** if data was accessed

## Dependencies

Keep all dependencies up to date:

```bash
# Check for vulnerabilities
npm audit
# or
pip-audit

# Update dependencies
npm update
# or
pip install --upgrade -r requirements.txt
```

## Secure Coding Practices

- Never log API keys or sensitive data
- Use parameterized queries for database operations
- Implement proper error handling (don't expose internal details)
- Validate and sanitize all user inputs
- Keep dependencies updated and patched

## Compliance

Ensure your API usage complies with:

- Each service's Terms of Service
- Data protection regulations (GDPR, CCPA, etc.)
- Industry-specific security standards
- Your organization's security policies

## Security Checklist

- [ ] API keys stored in `.env` file (not committed)
- [ ] `.env` file listed in `.gitignore`
- [ ] Different keys for development and production
- [ ] HTTPS used for all API communications
- [ ] Rate limiting configured appropriately
- [ ] Error handling doesn't expose sensitive information
- [ ] Logging excludes API keys and secrets
- [ ] Dependencies regularly updated
- [ ] Security monitoring in place
- [ ] Incident response plan documented

## Resources

- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [API Security Best Practices](https://github.com/OWASP/API-Security)
- [Secret Management Best Practices](https://www.cloudbees.com/blog/secret-management-best-practices)

---

Last Updated: 2026-03-10
