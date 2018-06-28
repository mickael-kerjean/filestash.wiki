*Disclaimer:* 
- SSL is very strongly recommended. Your session cookie are encrypted but anyone stealing it could access your storage backend. Do yourself a favor and don't use plain HTTP.
- It is possible to customise nuage in a few ways including disabling the usage statistics module, restricting the access to a predefined backend, setup your own api keys for different Oauth providers, editor keybindings, ... For more information, see the [Customisation page](https://github.com/mickael-kerjean/nuage/wiki/Customisation)

# with docker

- Basic Installation:
``` bash
mkdir nuage && cd nuage
curl -X GET https://raw.githubusercontent.com/mickael-kerjean/nuage/master/docker/docker-compose.yml > docker-compose.yml
docker-compose up -d
```

- Dropbox alternative installation:
```
COMING SOON (< end of year 2018)
```

# without docker

The project is spread around 2 separate code base: the main server and the transcoding server ([technical reasons](https://github.com/mickael-kerjean/nuage/wiki), [code](github.com/mickael-kerjean/nuage_transform)). Once all the dependencies are installed, you need to run both programs:
```
# run the main server: https://github.com/mickael-kerjean/nuage
TRANSCODER_URL=http://127.0.0.1:8335 SECRET_KEY=randomthing node server/index.js

# run the transcoder server: https://github.com/mickael-kerjean/nuage_transform
node src/index.js
```

Support for Ubuntu, Debian, Red Hat Enterprise Linux and Windows is for companies or individual supporting the project: 
- Individual via [Patreon](https://patreon.com/mickaelk)
- Companies via [Patreon](https://patreon.com/mickaelk) or [contact us directly](mailto:mickael@kerjean.me)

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

*Notes:* For performance and battery saving reasons, CPU intensive features such as generating image preview on the fly aren't enable in the termux installer