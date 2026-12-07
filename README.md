# Best Rent Fleet Calendar – app updates

This repository holds the current published version of the **Best Rent Fleet Calendar** Android app.

The app reads `latest.json` here (Settings → App updates) and offers the download when a newer version exists.

- `latest.json` names the current version and its download link.
- `Best-Rent-Fleet-Calendar-x.y.z.apk` is the clean edition: it contains no cars, bookings or client details.
- Installing a newer version over an older one keeps the data already on the phone.

## Moving from 1.24 or older to 1.25 or newer (once per phone)

Version 1.25.0 and later are signed with a new key, so they cannot install over 1.24 or older. Once per phone:

1. In the old app: Import / Export → **Back up now** (saves a file to Downloads/Best Rent).
2. Uninstall Best Rent Fleet Calendar.
3. Install the current `Best-Rent-Fleet-Calendar-x.y.z.apk`.
4. On the first screen tap **Restore a backup** and pick that file.

From 1.25.0 on, every update installs over the previous one with the Update button.
