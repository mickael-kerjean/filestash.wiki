# FAQ

- How to install nuage? [demo](http://nuage.kerjean.me), desktop, [selfhosting](https://github.com/mickael-kerjean/nuage/wiki/Installation:-Selhosting), [PaaS](https://github.com/mickael-kerjean/nuage/wiki/Installation:-PaaS), [SaaS](https://github.com/mickael-kerjean/nuage/wiki/Installation:-SaaS)
- How to customise nuage? [see documentation](https://github.com/mickael-kerjean/nuage/wiki/Customisation)
- What happens to my credentials? Credentials are stored client's side using an http only cookie (encrypted using aes-256-cbc), only the server knows the key. Nuage is stateless, nothing is kept server side.
- Where is the code of the transcoder? [here](https://github.com/mickael-kerjean/nuage_transform)
- Why is there 2 repositories: nuage and nuage_transform? Nuage is meant to run great on low end box and transcoding is a CPU intensive task, we didn't want to end up in a situation where the server is unresponsive because some transcoding tasks are pending. 