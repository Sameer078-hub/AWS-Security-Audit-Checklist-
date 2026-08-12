# AWS Security Audit Checklist

My checklist for external AWS QuickScans. I use this on every audit so I don't miss the basics that cost startups money.

> I build defenses that survive real attacks — I know because I test them like an attacker.

---

## What I Check (External Only, Zero Internal Access)

### 1. Public S3 Buckets
- [ ] Run ScoutSuite S3 module
- [ ] Manual check on bucket policies
- [ ] Look for exposed configs, backups, logs

### 2. Security Groups
- [ ] 0.0.0.0/0 open on 22, 3389, 3306, 5432, 27017
- [ ] Note rule ID & region

### 3. IAM Root Account
- [ ] MFA enabled?
- [ ] Any active root access keys? (should be none)

### 4. CloudTrail
- [ ] Enabled in all regions?
- [ ] Log file validation on?

### 5. SSL/TLS
- [ ] SSL Labs grade on all public endpoints
- [ ] testssl.sh for cipher details
- [ ] Flag TLS 1.0/1.1, weak ciphers, expired certs

---

## Tools
ScoutSuite, Prowler, Nuclei, SSL Labs, testssl.sh, AWS CLI

---

## Why This Exists
I kept missing small things on my first practice audits. This stops that. Gets updated every time I finish a real scan.

Last updated: 12 Aug 2026

---

**Muhammad Sameer**  
[LinkedIn](https://www.linkedin.com/in/muhammad-sameer07) | [GitHub](https://github.com/Sameer078-hub