# AWS Security Audit Checklist

My checklist for external AWS QuickScans. I use this on every audit so I don't miss the basics that cost startups money.

> I build defenses that survive real attacks — I know because I test them like an attacker.

---

## What I Check (External Only, Zero Internal Access)

### 1. Public S3 Buckets
- [ ] `aws s3 ls` — list all buckets
- [ ] ScoutSuite S3 module
- [ ] Manual check on bucket policies
- [ ] Look for exposed configs, backups, logs

### 2. Security Groups
- [ ] `aws ec2 describe-security-groups` — filter for 0.0.0.0/0
- [ ] Flag ports 22, 3389, 3306, 5432, 27017 open to the world
- [ ] Note rule ID & region

### 3. IAM Root Account
- [ ] `aws iam get-account-authorization-details` — check root MFA
- [ ] `aws iam list-access-keys --user-name root` — should be none
- [ ] Any active root access keys? (should be none)

### 4. CloudTrail
- [ ] `aws cloudtrail describe-trails` — is it enabled?
- [ ] Log file validation on?
- [ ] Logs going to S3 with encryption?

### 5. SSL/TLS
- [ ] SSL Labs scan on all public endpoints
- [ ] `testssl.sh --severity HIGH <target>` for cipher details
- [ ] Flag TLS 1.0/1.1, weak ciphers, expired certs

---

## Tools
ScoutSuite, Prowler, Nuclei, SSL Labs, testssl.sh, AWS CLI

---

## Severity Notes
| Severity | Example | Fix Timeline |
|----------|---------|-------------|
| **Critical** | Public S3 bucket with customer data | Immediate |
| **High** | Security group open 0.0.0.0/0 on SSH/RDP | 24 hours |
| **Medium** | TLS 1.1 still enabled | 1 week |
| **Low** | CloudTrail log validation off | Next sprint |

---

## Why This Exists
I kept missing small things on my first practice audits. This stops that. Gets updated every time I finish a real scan.

Last updated: 12 Aug 2026

---

**Muhammad Sameer**  
[LinkedIn](https://www.linkedin.com/in/muhammad-sameer07) | [GitHub](https://github.com/Sameer078-hub)
