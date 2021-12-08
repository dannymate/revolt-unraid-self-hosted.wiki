
Things to move to variables in docker yaml. XX
- /mnt/user/appdata/Revolt/ XX
- Ports XX
- Remove duplicate values in .env XX Didn't remove just moved them down and copied other variables that already use it.
- Network type XX

Move .env to appdata folder. Permission issues currently. Env usage in networks.

Check if need websocket nginx "upgrade".

Use seperate mongodb and redis containers. Minio.

If nginx conf uses container names for routing then compose down to compose up breaks the routing. Need to restart letsencrypt.