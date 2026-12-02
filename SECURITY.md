# Security Policy

## How Credentials Are Handled

- **No database or persistent server storage:** Roll numbers, passwords, and attendance records are never written to any database or disk.
- **In-memory fetch only:** Credentials are used ephemerally in memory solely to fetch attendance records from `dcrustm.samarth.edu.in`.
- **Browser-local autofill:** Saved credentials remain strictly in your device's `localStorage` and can be wiped immediately using the **clear** button in the app.
- **Abuse protections:** The backend enforces strict origin allowlisting, per-IP request rate limiting, and temporary lockouts after repeated failed login attempts.

## Reporting a Vulnerability

If you discover a security or privacy issue:

1. **Do not** post real roll numbers, passwords, or student attendance data publicly.
2. Open a concise issue on [GitHub Issues](https://github.com/Vishvjeetdahiya/DCRUST/issues) describing the vulnerability class without sensitive details, or reach out directly to the maintainer via the profile link in the README.
