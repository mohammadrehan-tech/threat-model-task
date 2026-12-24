# Prioritized Hardening Checklist

## High priority (score 15+)
- [ ] Check permission on every request for notes
- [ ] Enable MFA and limit login attempts
- [ ] Use parameterized queries

## Medium priority (score 8-14)
- [ ] Check the admin role on the server
- [ ] Add rate limiting

## Low priority (score 7 or less)
- [ ] Keep activity logs

## General secure configuration
- [ ] Use HTTPS everywhere
- [ ] Store passwords as hashes (bcrypt)
- [ ] Do not expose the database to the internet
- [ ] Keep software updated and take backups
