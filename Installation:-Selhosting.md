# docker-compose

```
mkdir nuage && cd nuage
curl -X GET https://raw.githubusercontent.com/mickael-kerjean/nuage/master/docker/docker-compose.yml > docker-compose.yml
docker-compose up -d
```

# without docker
```
git clone https://github.com/mickael-kerjean/nuage
cd nuage
npm install
npm run build
node server/index.js
```


# Android
requires to install [termux](https://termux.com/) (either from the [play store](https://play.google.com/store/apps/details?id=com.termux) or [fdroid](https://f-droid.org/packages/com.termux/))

open termux and copy and paste:
```
apt update
apt install curl
curl -L https://link.kerjean.me/nuage_install_termux | bash
# start the daemon
nuage
```
Open up a browser and navigate to: `http://127.0.0.1:8334`. From here you can either:
1. be a superhero and remember the url (if it helps: 8334 stands for beer)
2. make it appear as an app on your homescreen: `open up chrome -> open the menu -> Add to homescreen`