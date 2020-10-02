after pulling






### Common issues

`npm link`  fails due to write access

execute the following two commands to regain ownership of your user's npm folders:

`sudo chown -R $(whoami) ~/.npm`

`sudo chown -R $(whoami) /usr/local/lib/node_modules`