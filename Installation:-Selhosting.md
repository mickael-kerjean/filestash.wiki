# docker-compose

``` bash
mkdir nuage && cd nuage
curl -X GET https://raw.githubusercontent.com/mickael-kerjean/nuage/master/docker/docker-compose.yml > docker-compose.yml
docker-compose up -d
```

# without docker
- Ubuntu/Debian:
```
apt-get update && apt-get install curl
curl https://link.kerjean.me/nuage_install_debian | sudo bash
```
```
service nuage start
```
- Other:
``` bash
git clone https://github.com/mickael-kerjean/nuage
cd nuage
npm install
npm run build
node server/index.js
```

# Android
requires to install [Termux](https://termux.com/) (either from the [play store](https://play.google.com/store/apps/details?id=com.termux) or [fdroid](https://f-droid.org/packages/com.termux/))

open Termux and type:
``` bash
apt update
apt install curl
# The next step will take a long time to complete (~1h on my android device)
curl -L https://link.kerjean.me/nuage_install_termux | bash
# start the daemon
nuage
```
Open up a browser and navigate to: `http://127.0.0.1:8334`. From here you can either:
1. be a superhero and remember the url (if it helps: 8334 stands for beer)
2. make it appear as an app on your homescreen: `open up chrome -> open the menu -> Add to homescreen`