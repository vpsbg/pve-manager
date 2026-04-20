# pve-manager

This fork currently carries one change: allow entering multiple IPv4 and IPv6 addresses for Cloud-Init `ipconfigN` fields in the QEMU web UI using semicolon-delimited lists.

Branch:

- `ipconfig-multi-address-9.1.8` for `pve-manager 9.1.8`

Build and apply:

1. Check out branch `ipconfig-multi-address-9.1.8`.
2. Build the bundle:

```bash
make -C www/manager6 pvemanagerlib.js
```

3. Copy `www/manager6/pvemanagerlib.js` to `/usr/share/pve-manager/js/pvemanagerlib.js`.
4. Run:

```bash
systemctl restart pveproxy
```
