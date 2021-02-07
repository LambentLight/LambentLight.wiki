The HTTP REST API is used to manage the LambentLight instance from the Clients, no matter if is a GUI or a CLI.

Please note that all of the request need to be authenticated with the [token](Configuration#token) via the Authorization header, like this:

> Authorization: Bearer WgYNJ6jhCNB1iJGMfZo9djSSUVEeqvEK

## GET /

Gets the basic information of the LambentLight instance.

```js
{
    "prog": "LambentLight",
    "version": "3.0"
}
```

## GET /builds

Gets the current list of builds.

```js
[
    {
        "name": "2410-1dd315b62c07d5571e0369e52b4987d01596d1b2",
        "url": "https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/2410-1dd315b62c07d5571e0369e52b4987d01596d1b2/server.zip",
        "is_ready": false
    },
    {
        "name": "2409-8848a12ca87b9f979c784e62e7e2343ff096e02a",
        "url": "https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/2409-8848a12ca87b9f979c784e62e7e2343ff096e02a/server.zip",
        "is_ready": false
    }
]
```

### POST /builds

Updates the remote builds from the lists in the configuration. Returns the total number of builds after.

```js
{
    "count": 230
}
```

### GET /builds/{name}

Gets the information of a specific build.

```js
{
    "name": "2410-1dd315b62c07d5571e0369e52b4987d01596d1b2",
    "url": "https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/2410-1dd315b62c07d5571e0369e52b4987d01596d1b2/server.zip",
    "is_ready": false
}
```

### POST /builds/{name}

Downloads a build. Returns a 204 No Content if the build was downloaded, 409 Conflict is is already downloaded or 500 Internal Server Error if it could not be downloaded.

**204 No Content**

```js
```

**409 Conflict**

```js
{
    "message": "Build is already Downloaded and Ready."
}
```

**500 Internal Server Error**

```js
{
    "message": "Error when downloading the build."
}
```

### DELETE /builds/{name}

Deletes a specific build.

If a server is using the build, a 409 Conflict is returned unless you send a JSON payload with **stop** set to **true**.

Returns a 204 No Content on success.

**204 No Content**

```js
```

**409 Conflict**

```js
{
    "message": "There are servers running with this Build."
}
```
