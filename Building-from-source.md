The following dependencies are required to build:
 - make
 - maven
 - pnpm

```sh
git clone https://github.com/vinceh121/gmcserver
cd gmcserver
make
sudo make install
```

This will build all components of GMCServer (backend, frontend, emails), if you need to only build one specific component, cd to its folder (gmcserver-server, gmcserver-web, gmcserver-email) and run make in it.