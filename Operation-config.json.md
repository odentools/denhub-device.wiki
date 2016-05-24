# config.json

config.json of configuration file for your device.

There is available following fields.

## denhubServerHost (Required)
An url of your [denhub-server](https://github.com/odentools/denhub-server).

Example:
```
"denhubServerHost": "wss://my-denhub.herokuapp.com/"
```

NOTE: If available, we recommended to use the "wss:" schema for secure connection.

HINT: If you don't have [denhub-server](https://github.com/odentools/denhub-server),
please try to creating your server. That will be finished right away.

## deviceName (Required)
Your device name.

Example:

```
"deviceName": "signage-entrance"
```

## deviceType (Required)
Example:

```
"deviceType": "signage"
```

### deviceToken

The device token that generated on your denhub-server.
Or, you can also be left empty this field.

Example:

```
"deviceToken": null
```

HINT: If this field is empty,
your server will be confirmed to whether to approve the device to you,
when the device has connected first time.
See details: [On-demand Approval Registration](https://github.com/odentools/denhub-server/wiki/Operation-Add-Devices) on denhub-server wiki.

## isDebugMode

## reconnectDelayTime
Interval time (millisec) for reconnecting to server. Default: 5000

## restartDelayTime
Interval time (millisec) for restarting when the fatal error occurred. Default: 6000

----

[Wiki home](Home)