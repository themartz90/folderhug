# Folderhug on Unraid

The template runs the Linux amd64 image `ghcr.io/themartz90/folderhug:latest`. For an existing Compose install, keep using its volumes. A new Unraid template starts with the data in the host paths you select.

## Prepare the host paths

Folderhug runs as UID and GID `10001`. Before clicking **Apply**, prepare four separate directories that this account can write to. A read/write mapping alone does not grant filesystem access.

| Template field | Default host path | Container path |
| --- | --- | --- |
| Data | `/mnt/user/appdata/folderhug/data` | `/data` |
| Credential keys | `/mnt/user/appdata/folderhug/keys` | `/keys` |
| Server downloads | `/mnt/user/downloads/folderhug` | `/downloads` |
| Thumbnail cache | `/mnt/user/appdata/folderhug/cache` | `/cache` |

For a fresh install with existing **appdata** and **downloads** shares, run this in the Unraid terminal. It creates only missing directories. If you choose a different share or folder, use the same path here and in the template.

```bash
(
  set -eu
  test -d /mnt/user/appdata && test -d /mnt/user/downloads || {
    echo "Create or select the two shares first." >&2
    exit 1
  }
  for dir in /mnt/user/appdata/folderhug/{data,keys,cache} /mnt/user/downloads/folderhug; do
    if [ ! -e "$dir" ] && [ ! -L "$dir" ]; then
      install -d -m 0700 -o 10001 -g 10001 "$dir"
    fi
  done
)
```

For existing directories, check that UID `10001` can enter each directory and create files there. Keep data and keys private. Avoid changing permissions across a whole share.

## Start Folderhug

1. If Folderhug is listed in **Apps**, click **Install**. For a manual install, save [folderhug.xml](folderhug.xml) as `/boot/config/plugins/dockerMan/templates-user/my-Folderhug.xml` on your Unraid server, then select **Folderhug** under **Docker > Add Container > Template**. Check the four host paths and the host port, then click **Apply**.
2. From **Docker**, open Folderhug's **WebUI** on a trusted LAN. The default address is `http://UNRAID-IP:48321`. If you change the host port, the WebUI link uses that port. Anyone who can reach a fresh install can claim it. Create your owner password before sharing the address or enabling remote access.
3. Add your HTTP directory listing in Folderhug. Enter source credentials there if needed. To use a custom hostname or HTTPS proxy, set **Public URL** to the exact browser origin. See [operations and backups](../docs/OPERATIONS.md).

**Save to server** writes to the selected Server downloads directory. **Download to this device** uses your browser. To offer another destination, add a writable path such as `/mnt/media` inside the container. Jobs for that destination still stage in `/downloads` before copying to the mount, so leave space on both. See [download details](../docs/DOWNLOADS.md).

For updates, keep the same host paths. Stop Folderhug before backing up Data and the original Credential keys. Both are needed to reopen the database and use saved source passwords after recreation. Back up downloads you want to keep. The thumbnail cache can be rebuilt.
