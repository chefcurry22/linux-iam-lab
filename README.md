# Linux User and Access Management Lab

A hands-on lab on an Ubuntu VM (running on macOS) practicing identity and access tasks: onboarding, group-based access, least privilege and offboarding.

## What I did

- Created department groups (`it`, `hr`) and user accounts
- Set up department folders with group-only access (`chmod 2770`)
- Gave the `it` group one specific `sudo` command through `visudo`
- Offboarded a user by locking the password and expiring the account
- Wrote a Bash script to onboard users from a CSV file

## Limited sudo rule

```
%it ALL=(root) /usr/bin/systemctl restart cron
```

## Offboarding

```bash
sudo usermod -L -e 1970-01-02 mjones
sudo chage -l mjones
```

## Onboarding script

`users.csv` has one `username,group` pair per line:

```
alee,it
bchen,hr
```

Run with `sudo ./onboard.sh users.csv`. The script creates missing groups and users, sets a random temporary password, forces a password change at first login and skips users that already exist.

## What broke and how I fixed it

| Problem | Cause | Fix |
|---|---|---|
| Terminal showed `>` and commands didn't run | Unclosed quote in a `printf` command | Pressed Ctrl+C and re-entered it on one line |
| Account still showed "Account expires: never" | Offboarding command had not applied | Re-ran `usermod` with a full date and verified with `chage -l` |
| Script syntax error on line 5 | Typed `:` instead of `;` before `then` | Edited the line and checked with `bash -n` |

## Screenshots

_Add images here: folder access test, `sudo -l -U jsmith`, `chage -l mjones`, script output and `id` results._

## Next steps

- Add an offboarding script
- Build a help desk ticketing system
