The following Gulp Tasks are provided:

<a name="gulp-serve" />

###  gulp serve or  npm run start:dev

If you are a **linux** user read this:
> Use CAP_NET_BIND_SERVICE to grant low-numbered port access to a process.

> With this you can grant permanent access to a specific binary to bind to low-numbered ports via the setcap command:

> After doing this, /path/to/binary will be able to bind to low-numbered ports.

You should execute this command once, this will prevent you need start the server with `sudo`:
```shell
 sudo setcap CAP_NET_BIND_SERVICE=+eip /path/to/binary/node
```

***NOTE: you can see more information on [superuser.com](http://superuser.com/questions/710253/allow-non-root-process-to-bind-to-port-80-and-443)***

This task will:

  1. create a local server;
  2. compile your hyperties to "local catalogue";
  3. make a distribution file on dist folder;
  4. reload your browser, with last changes;

```shell
# working with develop environment
# this will use the local catalogue
npm run start:dev

# working with production environment
# this will use the catalogue specified for production on system.config.json
npm start
```
The [system.config.json](system.config.json) file contains some configuration, just could be changed for each environment;

In both cases, you need to execute like `sudo` or, if you are using windows, open the terminal with **administrator permission**;

<a name="gulp-encode" />

### gulp encode

This task will:

  1. took a ES5 script, on resources folder;
  2. encode it to base64 format;
  3. provision the resource in the "local catalogue";

```shell
gulp encode
```