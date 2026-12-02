# Security and privacy

Report suspected vulnerabilities privately via [GitHub private vulnerability reporting](https://github.com/simon-hirst/lemon-stand/security/advisories/new), if enabled. Otherwise request a private contact channel in an issue without posting exploit details. Never publish secrets in an issue.

Review committed environment and Kubernetes secret examples before deployment. Do not reuse sample credentials or expose development ports. Handle JWT signing secrets, database credentials, Stripe keys and SMTP credentials outside Git. Verify webhook signatures and access controls before any real payment processing. This project is a proof of concept, not a production security audit.
