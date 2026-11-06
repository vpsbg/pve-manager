# pve-manager

This fork currently carries one change: allow entering multiple IPv4 and IPv6 addresses for Cloud-Init `ipconfigN` fields in the QEMU web UI using semicolon-delimited lists.

Branch:

- `ipconfig-multi-address-9.2.26` for `pve-manager 9.2.26`

Build and apply:

1. Check out branch `ipconfig-multi-address-9.2.26`.
2. Build the bundle:

```bash
make -C www/manager6 pvemanagerlib.js
```

3. Copy `www/manager6/pvemanagerlib.js` to `/usr/share/pve-manager/js/pvemanagerlib.js`.
4. Run:

```bash
systemctl restart pveproxy
```

The versioned branch also contains `dist/pvemanagerlib.js.patch`. The
`pve-provision-scripts` installer applies it to a pristine copy of the installed
`pve-manager 9.2.26` bundle, avoiding build-time dependencies on production
nodes.
