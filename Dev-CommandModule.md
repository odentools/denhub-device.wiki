# Development / Command Module

In denhub-device, your commands file (commands.json) and command handler (handler.js) can be
put together to a new package and publish it.

## How to Make the Command Module

### 1. Make a commands.json & handler.js
Make a commands file (commands.json) and commands handler (handler.js) as same with generally.

### 2. Give a name

Please give a name as "denhub-device-XXX"  (e.g. denhub-device-rpi-gpio) to your module.

### 3. Make a package.json
Make a package.json as follows.
In addition, other fields also can be written as you want.

```json
{
  "name": "denhub-device-XXX",
  "description": "YOUR-DESCRIPTION",
  "version": "0.0.1",
  "author": "YOUR-NAME",
  "dependencies": {
  },
  "keywords": [
    "denhub", "denhub-device"
  ],
  "license": "MIT",
  "main": "handler.js"
}
```

NOTE: Don't forget to add the dependent modules to the dependencies field of package.json.

### 4. Publish to npm or GitHub
Let publish the your module directory to npm or repository on GitHub.

You must to include the following files.

* commands.json
* handler.js
* package.json

### 5. Try to install to a device

#### npm

    $ denhub-device-generator --init
    $ npm install
    $ npm install --save YOUR-MODULE-NAME
    $ npm start

#### GitHub

    $ denhub-device-generator --init
    $ npm install
    $ npm install --save https://github.com/YOUR-ACCOUNT/YOUR-MODULE-NAME.git
    $ npm start

----

[Wiki Home](Home)