## 2026-12-06
- Set up Ubuntu VM, Docker, Odoo 19 + Postgres 16, portfolio repo.
- Broke: apt refused updates (VM clock 10 days behind); lost the Odoo master password.
- Fixed: synced the clock with timedatectl; reset the master password by recreating the Odoo container.
- Check: practice DB has 44 partners.
