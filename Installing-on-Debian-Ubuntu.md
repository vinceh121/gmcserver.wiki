GMCServer has been tester on Debian Buster and Bullseye both on OpenJDK 11

 - Install Java (`apt install default-jre`)
 - Install [MongoDB](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-debian/)
 - Download the deb file from GitHub actions "Make debian" and install it with dpkg:

```sh
unzip gmcserver-debian-master-abcdef012345.zip
dpkg -i work/gmcserver/gmcserver_0.0.0-1_amd64.deb
```