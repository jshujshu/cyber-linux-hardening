# cyber-linux-hardening

A baseline security audit of an Ubuntu 26.04 server, run with [Lynis](https://cisofy.com/lynis/), as the starting point for hardening it.

## Baseline result

| | |
|---|---|
| Lynis version | 3.1.6 |
| Tests performed | 241 |
| Hardening index | **60 / 100** |
| Warnings | 0 |
| Suggestions | 36 |

The full report is in [findings/lynis-report.html](findings/lynis-report.html).

## Main findings

- **Authentication:** no password-strength PAM module, default password hashing rounds, and no minimum password age.
- **Brute-force protection:** fail2ban is not installed.
- **Boot:** the GRUB boot loader has no password, so single-user mode is unprotected.
- **Services:** systemd units run without sandboxing (`systemd-analyze security` flags them).
- **Package hygiene:** apt-listbugs and apt-listchanges are missing, so upgrades show no bug or change warnings.
- **Sessions:** libpam-tmpdir is missing, so PAM sessions share the system temp directory.

## Next steps

Work through the suggestions, re-run Lynis, and record the new hardening index here.
