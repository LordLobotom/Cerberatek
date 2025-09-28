# Cerberatek

Cerberatek is a **SaaS platform** for *authorized* security testing.  
Users register, prove ownership of a URL or domain, schedule a test, and receive a signed, auditable report.  

Safe by design — every test requires explicit authorization, scope, and rate limits.

---

## How it works

1. **Sign up** — create an account.  
2. **Add target** — enter your domain or URL.  
3. **Verify ownership** — complete a DNS TXT or HTTP token challenge.  
4. **Request a test** — choose from safe checks (discovery, headers, light port scan).  
5. **Receive a report** — structured findings, remediation advice, signed JSON/PDF export.  

---

## Key MVP features

- User registration & login  
- Target management with ownership verification  
- Safe test catalog: passive discovery, HTTP health & header checks, light port enumeration  
- Job scheduling with enforced rate limits and timeouts  
- Immutable audit logs and digitally signed reports  
- Simple JWT-based authentication (SSO optional in future)  

---

## Quickstart (development)

Clone and launch the local stack:

```bash
git clone https://github.com/your-org/cerberatek-saas.git
cd cerberatek-saas

# Start orchestrator, worker, DB, storage, frontend
docker compose up -d
