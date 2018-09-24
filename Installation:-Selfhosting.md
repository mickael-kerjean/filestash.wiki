*Disclaimer:* 
- **SSL is very strongly recommended**. Your session cookie are encrypted but anyone stealing it could access your storage backend. Do yourself a favor and don't use plain HTTP.
- Nuage will not work on those weird servers providing support for nothing else than PHP based applications. If you run one of those, it's time for an upgrade, we've pass 2000 since quite a few years already.
- It is possible to customise nuage in a few ways including disabling the usage statistics module, restricting the access to a predefined backend, setup your own api keys for different Oauth providers, editor, keybindings, company name, ... For more information, see the [Customisation page](https://github.com/mickael-kerjean/nuage/wiki/Customisation)

# with docker

- Basic Installation:
``` bash
mkdir nuage && cd nuage
curl -X GET https://raw.githubusercontent.com/mickael-kerjean/nuage/master/docker/prod/docker-compose.yml > docker-compose.yml
docker-compose up -d
```

- Dropbox alternative installation:
```
COMING SOON (< end of year 2018)
```

# Support for other platforms

Support for Ubuntu, Debian, Red Hat Enterprise Linux and Windows is for companies or individual supporting the project: 
- Individual via [Patreon](https://patreon.com/mickaelk)
- Companies via [Patreon](https://patreon.com/mickaelk) or [contact us directly](mailto:mickael@kerjean.me)

# Android (UNMAINTAINED)
The installation is broken on Android (https://github.com/mickael-kerjean/nuage/issues/104) and I don't have a Android phone to fix this. Feel free to send a pull request if you got a working script. Nuage needs 2 main dependencies: Libraw and libvips that needs to be compile from source.

======================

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