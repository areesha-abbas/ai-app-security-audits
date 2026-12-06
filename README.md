# 34-Point AI-App Security & Deployment Checklist

A plain-English pre-launch security checklist for web apps built with AI coding tools like **Lovable**, **Bolt**, **Cursor**, and **v0**.

AI assistants are fast at building working features, but they often leave behind exposed keys, open database rules, missing rate limits, and unconfigured security headers. Use this checklist before launching to catch the gaps that leak user data or run up surprise API bills.

> **Responsible Use:** Use this checklist only on apps you built or have written permission to test.

---

## Severity Legend

- **Critical** — Immediate data leak, unauthorized access, or full account/cost takeover risk. Fix before launch.
- **High** — Serious security, abuse, or billing risk that can be exploited with moderate effort.
- **Medium** — Hardening, hygiene, and reliability gaps that reduce defense-in-depth.

---

## How to Use This Checklist

1. Clone or copy this checklist into your project before shipping to production.
2. Work through sections **A → H** on a staging or local copy of your app.
3. Fix all **Critical** and **High** items first, then verify in production after deployment.

---

## The 34-Point Checklist

### A. Secrets and keys
- [ ] **[Critical]** No API keys, tokens, or passwords in front-end code. Check page source, Network tab, and built JS files.
- [ ] **[Critical]** No secrets committed to GitHub. Run `gitleaks` or `trufflehog` on the repo, including Git history.
- [ ] **[Critical]** Secret keys (Stripe secret, Supabase service role, OpenAI) are used only on the server, never in the browser.
- [ ] **[High]** `.env` files are listed in `.gitignore` and not deployed publicly.
- [ ] **[High]** Leaked keys are rotated immediately, not just deleted from the code.

### B. Database and access rules
- [ ] **[Critical]** Row Level Security (RLS) is enabled on every Supabase table that holds user data.
- [ ] **[Critical]** Policies are specific. Test with two accounts: can User A read or edit User B's rows?
- [ ] **[High]** Public tables contain nothing private (emails, phone numbers, notes).
- [ ] **[High]** Firebase or storage buckets are not open to "anyone can read and write".
- [ ] **[Medium]** Sensitive fields (payment info, personal data) aren't stored in plain text where avoidable.

### C. Login and permissions
- [ ] **[Critical]** Every API route and server action checks who the user is, not just that a login page exists.
- [ ] **[Critical]** Admin pages and admin actions are protected on the server, not just hidden in the UI.
- [ ] **[High]** Users can't change their own role or another user's ID by editing a request body or URL.
- [ ] **[High]** Password reset and email verification work and don't leak whether an account exists.
- [ ] **[Medium]** Sessions expire, and logout actually ends the session.

### D. Inputs and uploads
- [ ] **[High]** Forms and API inputs are validated on the server (type, length, format).
- [ ] **[High]** No raw user input goes into database queries or HTML without escaping or parameterization.
- [ ] **[High]** File uploads limit type and size, and don't run or serve uploaded files as code.
- [ ] **[Medium]** Error messages don't show stack traces, database details, or file paths to users.

### E. Abuse and cost protection
- [ ] **[High]** Rate limits are set on login, signup, password reset, and any endpoint that calls a paid API.
- [ ] **[High]** Paid API usage has spending caps or billing alerts so a bot or bug can't run up a huge bill.
- [ ] **[Medium]** Bot protection (Cloudflare Turnstile, hCaptcha, or similar) is enabled on public forms.
- [ ] **[Medium]** CORS only allows the domains you actually use (no wildcard `*` on authenticated/private endpoints).

### F. Deployment and environment
- [ ] **[High]** Development and production use separate keys, databases, and settings.
- [ ] **[High]** HTTPS is enforced everywhere, and security headers are set (`Content-Security-Policy`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`).
- [ ] **[Medium]** Debug mode and test routes are turned off in production.
- [ ] **[Medium]** Deploys are automatic from Git, with a fast way to roll back.

### G. Reliability
- [ ] **[High]** Database backups exist, and a restore has been tested at least once.
- [ ] **[High]** Errors are logged somewhere someone will see (Sentry free tier or platform logs).
- [ ] **[Medium]** Uptime monitoring is configured with alerts (e.g. UptimeRobot free tier).
- [ ] **[Medium]** The app handles third-party service outages gracefully without losing user state.

### H. Dependencies and code hygiene
- [ ] **[High]** `npm audit` shows no critical or high vulnerabilities, or each one is reviewed and understood.
- [ ] **[Medium]** Unused packages and leftover template/test code are removed.
- [ ] **[Medium]** A `README.md` explains how to run, deploy, and restore the app.

---

## Need an Audit?

I'm **Areesha Abbas**, an AI-App Security & Deployment Auditor. If you built an app with Lovable, Bolt, or Cursor and want a second pair of eyes before launching:

- **Email:** [areeshabbas07@gmail.com](mailto:areeshabbas07@gmail.com)
- **GitHub:** [github.com/areesha-abbas](https://github.com/areesha-abbas)
- **LinkedIn:** [linkedin.com/in/areesha-abbas](https://www.linkedin.com/in/areesha-abbas)
