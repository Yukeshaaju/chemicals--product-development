# Security and Data Handling

- Keep repository access limited to authorized people; apply least privilege and MFA.
- Never commit passwords, API keys, tokens, private keys or customer personal data.
- Do not store restricted formulations, sensitive hazard information, confidential contracts or negotiated supplier prices in an uncontrolled repository.
- Use approved secure storage for restricted documents and reference them by internal document ID.
- Enable secret scanning and push protection where available.
- Review access periodically and remove access when no longer needed.
- If sensitive information is committed, treat it as exposed, notify the administrator, rotate credentials and follow the incident process. A later deletion does not remove it from Git history.