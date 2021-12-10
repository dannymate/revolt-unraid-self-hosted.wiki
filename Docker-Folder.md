You can add bash commands to [Docker Folders](https://github.com/GuildDarts/unraid-plugin-docker.folder) (can be found in the community app sotre.) so they show up on the folder context menu in the Docker tab. 

Docker Tab > Add/Edit Folder > Add Another Button

Config Type = Bash <br />
Name = Compose Up / Compose Down <br />
Icon = Pick Whatever <br />
CMD = <br />
Compose Up Command: "docker compose -f /boot/config/plugins/compose.manager/projects/<stackname>/compose.yml up" <br />
Compose Down Command: "docker compose -f /boot/config/plugins/compose.manager/projects/<stackname>/compose.yml down" <br />
**The docker-compose function doesn't work so it needs the space in the middle.**

Once you select the containers to be under that folder, even if they've been deleted they'll still show back up under that folder when recreated. If there's issues with that you can go into advanced view (top-right toggle button) and set a regex. e.g. If I want all containers with the word revolt in the name I'd put "revolt" (without the quotations) in the regex field.