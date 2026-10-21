# Frequently Asked Questions (FAQ)

---

**Q: Why can't my players use `/rofvault`?**
> `rofvault.use` is `false` by default. Give players the permission:
> ```
> /lp group default permission set rofvault.use true
> /lp group default permission set rofvault.storage.1 true
> ```

---

**Q: How do I give players different vault sizes?**
> Use the `rofvault.size.X` permission where X is the number of rows (1–6).
> The highest permission the player has wins.
> ```
> /lp group default permission set rofvault.size.3 true   # 27 slots
> /lp group vip permission set rofvault.size.6 true       # 54 slots
> ```

---

**Q: How do I give players more than one vault?**
> Give them `rofvault.storage.X` for each vault number they should access:
> ```
> /lp group vip permission set rofvault.storage.2 true
> /lp group vip permission set rofvault.storage.3 true
> ```

---

**Q: Can I charge players to open a vault?**
> Yes — install [Vault](https://www.spigotmc.org/resources/vault.34315/) and an economy plugin, then enable it in `config.yml`:
> ```yaml
> economy:
>   enable: true
>   cost-per-open:
>     2: 100
>     3: 500
> ```

---

**Q: What happens to items when a vault is deleted?**
> Controlled by `delete-action` in `config.yml`:
> - `DROP` — items are dropped at the player's last known location (default)
> - `CLEAR` — items are silently deleted

---

**Q: Does the plugin support MySQL?**
> Yes. Set `storage.type: MYSQL` in `config.yml` and fill in your database credentials.
> All reads and writes are async so there is no server lag.

---

**Q: Which Minecraft versions are supported?**
> **1.8.8 through 1.21+**. One jar covers all versions.

---

**Q: I still need help — where do I go?**
> Join the [Discord server](https://discord.com/invite/FSUsV3jZ6G) for support.
