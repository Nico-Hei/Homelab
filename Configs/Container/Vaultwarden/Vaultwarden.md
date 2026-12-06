# Errors:

## Network Error when attempting to fetch resources

[Error Message](https://github.com/Nico-Hei/Homelab/blob/main/Images/Vaultwarden/Error_1/Error_Message.png)

caused because i configured "vw.nicoshl.de" as my domain in the docker-compose file but accessed
Vaultwarden via "pwd.nicoshl.de". Firefox did'nt recognize "pwd." as the correct origin domain and refused to download.

I found this out through error messages in the f12 menu.

I fixed this error by simply removing "vw." changing the compose to "pwd." and only using one domain name.