# 📝 Changelog

Full version history for OpenSimulator Royal Flush.

For the complete changelog see [CHANGELOG.md](https://github.com/mteedev/opensim-royal-flush/blob/main/CHANGELOG.md) in the repository.

---

## [1.0.0] — 2026-07-01

### 🎉 Initial Public Release

First public release of OpenSimulator Royal Flush, built for and 
battle-tested on [NeverWorld Grid](https://neverworldgrid.com).

### Added
- Daily WP-Cron scan identifying all no-avatar WordPress accounts
- Day 30 reminder email with avatar creation link
- Day 59 final warning email
- Day 60 automatic admin queue flagging
- Admin review screen under **Users → 👑 Royal Flush**
- Stats bar — Total No-Avatar, Delete Queue, Disabled, Suspect Domains, Trusted Domains
- Bot farm domain detector
- Trusted domain management with 38 pre-populated providers
- Color-coded account table
- Bulk select buttons — Select All, Select Queued, Select Disabled, Deselect All
- D30 / D59 email sent indicators with timestamps on hover
- Manual scan trigger button
- Double-confirmation delete dialog
- Final server-side safety check at deletion time
- Self-deletion protection
- Clean activation/deactivation cron management
- GPL3 license

### Security
- All form submissions protected with WordPress nonces
- User capability checks on all admin actions
- Input sanitization on all POST data
- Accounts with `w4os_uuid` are invisible to the plugin at all times

---

## Planned for Future Releases

- WordPress plugin repository submission
- Multisite support
- Configurable email day thresholds
- Configurable email content via admin settings
- Export queue to CSV
- Additional language translations

---

*← [[FAQ]] | [[Home]] →*