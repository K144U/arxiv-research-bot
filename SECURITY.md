# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |

## Reporting a Vulnerability

We take the security of arXiv Research Bot seriously. If you discover a security vulnerability, please follow these steps:

### Do NOT

- Open a public GitHub issue for security vulnerabilities
- Disclose the vulnerability publicly before it's fixed

### Do

1. **Email the maintainers** with details of the vulnerability
2. **Include**:
   - Description of the vulnerability
   - Steps to reproduce
   - Potential impact
   - Suggested fix (if any)

### What to Expect

- **Acknowledgment**: Within 48 hours
- **Status update**: Within 7 days
- **Resolution timeline**: Depends on severity

## Security Best Practices

When deploying this bot, follow these security guidelines:

### Credentials

- **Never commit credentials** to the repository
- Use n8n's built-in credential management
- Rotate API keys regularly
- Use environment variables for sensitive data

### Qdrant

- Use API key authentication
- Restrict network access where possible
- Use TLS/SSL for connections
- Consider data encryption at rest

### Telegram Bot

- Keep your bot token secret
- Consider restricting bot access to specific users
- Monitor for unusual activity

### n8n Instance

- Keep n8n updated to the latest version
- Use authentication for your n8n instance
- Run behind a reverse proxy with HTTPS
- Limit network exposure

### API Keys

| Service | Rotation Frequency | Storage |
|---------|-------------------|---------|
| Telegram Bot Token | If compromised | n8n Credentials |
| OpenAI API Key | Quarterly | n8n Credentials |
| Qdrant API Key | Quarterly | n8n Credentials |

## Known Security Considerations

### Data Privacy

- User queries and research topics are processed by OpenAI
- Paper content is stored in Qdrant
- Consider GDPR compliance if serving EU users

### Rate Limiting

- Implement rate limiting to prevent abuse
- Monitor for unusual usage patterns

### Input Validation

- User input is sanitized in the workflow
- SQL/NoSQL injection is not applicable (vector DB)
- XSS is not applicable (Telegram client)

## Security Checklist

Before deploying to production:

- [ ] All credentials stored securely in n8n
- [ ] No hardcoded secrets in workflow
- [ ] HTTPS enabled for n8n instance
- [ ] n8n authentication enabled
- [ ] Qdrant API key configured
- [ ] Rate limiting considered
- [ ] Backup strategy in place

---

Thank you for helping keep arXiv Research Bot secure!
