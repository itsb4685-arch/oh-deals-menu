# data feed

Encrypted data feed used by a private app. Files are AES-256-GCM encrypted and are not readable without a key.

- menu.enc - encrypted payload
- alpr.enc - encrypted payload (map data)
- manifest.json - timestamp, size and checksum
- map/ - public camera map (OpenStreetMap camera data): https://itsb4685-arch.github.io/oh-deals-menu/map/
