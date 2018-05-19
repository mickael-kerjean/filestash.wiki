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
```
To start the daemon:
```
nuage
```