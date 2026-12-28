# ChangeLog

## 1.0 (2026-12-28)

- First public release.
- Module ID 210480 (reserved range), instead of 527101.

## 0.02 (2026-12-27)

- "About" page (gear icon in the module list), French and English translations.
- fail2ban filter: `instance` parameter, to count the failures of one Dolibarr instance only.
- rsyslog and logrotate examples: one log file per vhost.
- The log line and the syslog ident are unchanged: 0.01 works with the new server files.

## 0.01 (2026-10-01, labelled 24.0.1-ldx1)

- Trigger `USER_LOGIN_FAILED` → syslog (facility auth, ident `dolibarr-auth`), one line per failure:
  `login failed ip=<REMOTE_ADDR> host=<instance> login="..." reason="..."`
