# Security Policy

## Reporting a vulnerability
Do not publish exploit details, credentials, or sensitive data in a public issue. Contact the repository maintainers privately through the security contact configured on the GitHub repository. If no private contact is configured, open a minimal issue asking for a secure reporting channel without disclosing the vulnerability.

## Security guidance for examples
- Never commit API keys, passwords, tokens, or private datasets.
- Use environment variables or a secret manager.
- Validate model-generated tool arguments on the server.
- Restrict tools to least privilege and require approval for consequential actions.
- Treat retrieved documents and tool outputs as untrusted input.
