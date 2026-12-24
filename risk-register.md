# Risk Register: Student Notes App

Score = Likelihood (1-5) x Impact (1-5)
High: 15+, Medium: 8-14, Low: 7 or less

| Rank | STRIDE | Threat | L | I | Score | Priority | Fix |
|---|---|---|---|---|---|---|---|
| 1 | Information Disclosure | A user can see other users' notes | 4 | 5 | 20 | High | Permission check on every request |
| 2 | Spoofing | Attacker guesses a password and logs in | 4 | 4 | 16 | High | MFA and login attempt limit |
| 3 | Tampering | SQL injection changes database data | 3 | 5 | 15 | High | Parameterized queries |
| 4 | Elevation of Privilege | A student gets admin access | 2 | 5 | 10 | Medium | Role check on the server |
| 5 | Denial of Service | Too many requests make the site go down | 3 | 3 | 9 | Medium | Rate limiting |
| 6 | Repudiation | A user denies deleting data | 2 | 3 | 6 | Low | Activity logs |
