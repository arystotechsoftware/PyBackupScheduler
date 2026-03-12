# PyBackupScheduler

PyBackupScheduler is a closed-source Windows desktop app for scheduled file backups, ZIP archiving, and backup audit visibility. This public repository exists mainly for issue reporting, release communication, and user feedback.

## Report An Issue

Please use [GitHub Issues](https://github.com/arystotechsoftware/pybackupscheduler/issues) for bugs, install problems, compatibility reports, and feature requests.

Before opening an issue, please include:

- app version or build number
- license tier: Free, Pro, Team, or Enterprise
- Windows version and edition
- source path, destination type, and whether a network share is involved
- exact steps to reproduce
- screenshots or relevant log snippets when available

For license-account questions or sensitive information, contact `admin@arystotech.com` instead of posting private details publicly.

## What PyBackupScheduler Does

PyBackupScheduler helps SMBs, IT admins, and MSPs automate file backups with ZIP compression, wildcard filtering, verification details, and optional encryption and retention controls.

## Free Features

- Up to 3 concurrent backup jobs
- File-type filtering with wildcard patterns
- Built-in ZIP compression in normal or fast modes
- Clear audit output for file counts, sizes, and archive results

## Paid Features (Pro / Team / Enterprise)

- Unlimited backup jobs
- Run backups in Windows background service mode
- Network drive authentication for UNC paths
- Maximum LZMA compression
- AES-256 ZIP encryption
- Blackout hours and day-of-week targeting
- Skip unchanged source folders
- Auto-retry for transient failures
- Retention by file age or file count
- Email alerts and CSV audit logs

## GBB Pricing (USD)

| Plan | Price | Seats | Best For |
| --- | --- | --- | --- |
| Free | $0 | 1 | Testing and evaluation |
| Pro | $79 | 1 | Individual users and developers |
| Team (Most Popular) | $129 | 3-5 | Small teams and commercial use |
| Enterprise | $199 | 10 | IT departments and MSPs |

Optional Pro maintenance add-on: `+$49/year`.

## Automation Suite Bundle (All 8 Apps)

| Bundle Plan | Price | Seats |
| --- | --- | --- |
| Automation Suite Personal | $299 | 1 |
| Automation Suite Team | $499 | 3-5 |
| Automation Suite Enterprise | $799 | 10 |

## System Requirements

- Windows 10 or Windows 11, 64-bit
- 4 GB RAM minimum, 8 GB recommended
- 250 MB free disk space for the app, plus enough free storage for backup archives
- Read access to source folders and write access to the backup destination
- Network connectivity and share permissions if backing up to or from UNC paths
- Administrator rights only if you want service-mode/background task registration

## Links

- Product page: [arystotech.com/pybackupscheduler](https://www.arystotech.com/pybackupscheduler)
- Issue tracker: [github.com/arystotechsoftware/pybackupscheduler/issues](https://github.com/arystotechsoftware/pybackupscheduler/issues)
