# Security Checklist

- [ ] **Secrets:** Zero API keys, tokens, or passwords in source code, commits, or logs.
- [ ] **Input Validation:** All user inputs (params, body, headers, uploads) validated with strict schemas.
- [ ] **Injection & XSS:** Parameterized DB queries only; escape/sanitize all rendered HTML; no `eval`.
- [ ] **AuthN & AuthZ:** Every protected route checks both identity and resource ownership (no IDOR).
- [ ] **Headers & CORS:** Strict CORS origins; CSP, HSTS, and `X-Content-Type-Options: nosniff` enabled.
- [ ] **Dependencies:** Run dependency audit; zero known critical/high vulnerabilities.