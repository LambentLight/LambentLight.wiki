LambentLight has a couple of configuration values that you can change on **config.json**. This configuration file can be found on the work directory specified on the command line, and it's full location is logged when LambentLight is started:

> [2021-02-06 22:36:54,870 - INFO] Loaded configuration from C:\ProgramData\LambentLight\config.json

## token

A string with the Token used to authenticate HTTP calls. Please note that every client will be unable to log in if this Token is changed and the value is not updated on every single client.

```js
{
    "token": "WgYNJ6jhCNB1iJGMfZo9djSSUVEeqvEK"
}
```

## builds

A list of URLs that LambentLight will use to fetch the list of builds.

```js
{
    "builds": [
        "https://raw.githubusercontent.com/LambentLight/Builds/master/builds.json"
    ]
}
```

## no_auth_local

If the calls from localhost/127.0.0.1 should be checked for authentication.

```js
{
    "no_auth_local": true
}
```

## allowed_ips

The list of IPs that are allowed to connect to the LambentLight instance.

```js
{
    "allowed_ips": [
        "127.0.0.1"
    ]
}
```
