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

If you encounter errors, you can try our automated scripts for debian/ubuntu:
```
curl -L https://link.kerjean.me/install_nuage_debian.sh | sudo bash
```


# Android (with termux)
```
apt update
apt install curl
curl -L https://link.kerjean.me/install_nuage_termux | bash
# start the daemon
nuage
```
Open up a browser and navigate to: `http://127.0.0.1:8334`. From here either you can either:
1. be a superhero and remind the url (to help you remind: 8334 => beer)
2. make it appear as an app on your homescreen: 
```
open up chrome -> open the menu -> Add to homescreen
```