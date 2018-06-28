If you need customisation that isn't cover in here, you can either:
- open an issue or pull request
- [contact us directly](mailto:mickael@kerjean.me) if you need specific things

# Connection page
You can customise the connection page by editing [this file](https://github.com/mickael-kerjean/nuage/blob/master/config_client.js). For now, you can set values for different fields, rename fields or remove unecessary ones: 
![example of customisation](https://github.com/mickael-kerjean/nuage/blob/master/.assets/img/customisation_1.png?raw=true)

It's a good way to provide access to services to persons without them having knowledge about the underlying system they're connecting to.

# Editor keybinding

There's 3 different keybinding available: emacs, vim or sublime. It can be setup from the [config_client.js](https://github.com/mickael-kerjean/nuage/blob/master/config_client.js#L3)

# Usage statistics

By default, nuage is sending logs to `log.kerjean.me`. You can opt out by editing the [config_server.js](https://github.com/mickael-kerjean/nuage/blob/master/config_server.js#L14) file to `usage_stats: false`
The purpose of the usage statistics module is two folds:

1. Proactively findout about errors and slow request to fix the root cause in the code in order to make nuage better for everyone
2. Get an idea of how many install are in the wild and see if there's any usage from it. Without any metric it would be hard to know if the project is getting any traction at all

Last but not least it’s very motivating for me to watch the number of users grow over time. The collected data includes: timestamp, response time, HTTP status code, hostname, protocol (http or https), HTTP method, URI, referrer, log level
Those logs aren't share with anybody, the only person who has access to it is [Mickael Kerjean](http://mickael.kerkjean.me)