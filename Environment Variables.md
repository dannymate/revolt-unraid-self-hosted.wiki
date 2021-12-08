
1. In your file manager navigate to the location stated in brackets next to your Revolt stack. It should be something like (/boot/config/plugins/compose.manager/projects/Revolt), "boot" is listed as "flash" in samba. Once there place the .env file in that directory.
2. Open the .env file in your text editor of choice. You're going to want to change the variables under the "Base Configuration" and "Revolt Host Ports Configuration". It should be self explanitory. Under the ports make sure you change any ports that conflict with any existing containers. Make sure you save when finished.
3. Head over to the compose GUI in Unraid and "compose up". Restart your SWAG containers. Everything should now be working. Try creating an account and logging in and testing everything. 

[[Application Settings]]
[[Captcha]]
[[Email Settings]]