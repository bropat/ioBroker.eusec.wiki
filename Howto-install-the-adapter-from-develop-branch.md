## Attention: Install this version only if requested by the developer, otherwise no support will be provided!

Execute the following statement from command line:

1. Install the adapter version from develope branch
    
    `iobroker url https://github.com/bropat/ioBroker.eufy-security/tarball/develop`

2. Restart the adapter

    `iobroker restart eufy-security`

Example output:
```
prompt> iobroker url https://github.com/bropat/ioBroker.eufy-security/tarball/develop
install https://github.com/bropat/ioBroker.eufy-security/tarball/develop
NPM version: 6.14.10
npm install https://github.com/bropat/ioBroker.eufy-security/tarball/develop --loglevel error --prefix "/opt/iobroker" (System call)
upload [5] eufy-security.admin /opt/iobroker/node_modules/iobroker.eufy-security/admin/words.js words.js application/javascript
upload [4] eufy-security.admin /opt/iobroker/node_modules/iobroker.eufy-security/admin/tsconfig.json tsconfig.json application/json
upload [3] eufy-security.admin /opt/iobroker/node_modules/iobroker.eufy-security/admin/style.css style.css text/css
upload [2] eufy-security.admin /opt/iobroker/node_modules/iobroker.eufy-security/admin/index_m.html index_m.html text/html
upload [1] eufy-security.admin /opt/iobroker/node_modules/iobroker.eufy-security/admin/eufy-security.png eufy-security.png image/png
upload [0] eufy-security.admin /opt/iobroker/node_modules/iobroker.eufy-security/admin/admin.d.ts admin.d.ts video/mp2t
Update "system.adapter.eufy-security.0"

prompt> iobroker restart eufy-security
The adapter "eufy-security.0" was started.
```