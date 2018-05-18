# With docker and docker-compose

```
mkdir nuage && cd nuage
curl -X GET https://raw.githubusercontent.com/mickael-kerjean/nuage/master/docker/docker-compose.yml > docker-compose.yml
docker-compose up -d
```

# Without docker
```
git clone https://github.com/mickael-kerjean/nuage
cd nuage
npm install
npm run build
node server/index.js
```

# With Termux

```
apt update
apt install curl nodejs git g++ make
curl https://raw.githubusercontent.com/mickaelcurl https://raw.githubusercontent.com/mickael-kerjean/nuage/master/.assets/scripts/termux_install.sh-kerjean/nuage/master/.assets/scripts/termux_install.sh | bash
apt remove git g++ make
```