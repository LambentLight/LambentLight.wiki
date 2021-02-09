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

## POST /builds

Updates the remote builds from the lists in the configuration. Returns the total number of builds after.

```js
{
    "count": 230
}
```

## GET /builds/{name}

Gets the information of a specific build. Returns a 200 OK if it was found, 404 Not Found otherwise.

**200 OK**

```js
{
    "name": "2410-1dd315b62c07d5571e0369e52b4987d01596d1b2",
    "url": "https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/2410-1dd315b62c07d5571e0369e52b4987d01596d1b2/server.zip",
    "is_ready": false
}
```

**404 Not Found**

```js
{
    "message": "No Builds were found with the specified Name."
}
```

## POST /builds/{name}

Downloads a build. Returns a 204 No Content if the build was downloaded, 409 Conflict is is already downloaded, 500 Internal Server Error if it could not be downloaded or 404 Not Found if the build was not found on the list.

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

**404 Not Found**

```js
{
    "message": "No Builds were found with the specified Name."
}
```

## DELETE /builds/{name}

Deletes a specific build.

If a server is using the build, you will be unable to delete it unless you tell that the servers should be stopped by sending a JSON payload with **stop** set to **true**.

Returns a 204 No Content on success, 409 Conflict if a server is using the build or 404 Not Found if it was not found.

**204 No Content**

```js
```

**409 Conflict**

```js
{
    "message": "There are servers running with this Build."
}
```

**404 Not Found**

```js
{
    "message": "No Builds were found with the specified Name."
}
```

## GET /folders

Gets the list of Data Folders available.

```js
[
    {
        "name": "My ESX Server",
        "path": "C:\\ProgramData\\LambentLight\\data\\My ESX Server"
    },
    {
        "name": "My Freeroam Server",
        "path": "C:\\ProgramData\\LambentLight\\data\\My Freeroam Server"
    }
}
```

## POST /folders

Updates the list of Folders. Returns the total number of Data Folders after.

```js
{
    "count": 5
}
```

## PUT /folders

Creates a new Data Folder with the specified **name** on the JSON Payload.

By default, it uses the [LambentLight/ServerData](https://github.com/LambentLight/ServerData) as a base. You can disable this behavior by sending **skip_resources** set to **true** on the JSON Payload.

It returns a 200 OK if the data folder was created, 400 Bad Request if the name is missing or 409 Conflict if a Data Folder exists with the same name.

**200 OK**

```js
{
    "name": "My Data Folder",
    "path": "C:\\ProgramData\\LambentLight\\data\\My Data Folder"
}
```

**400 Bad Request**

```js
{
    "message": "The Data Folder Name was not specified."
}
```

**409 Conflict**

```js
{
    "message": "Folder with the same name already exists."
}
```

## GET /folders/{name}

Gets the information of a specific data folder. Returns 200 OK if it was found or a 404 Not Found if not.

**200 OK**

```js
{
    "name": "My ESX Server",
    "path": "C:\\ProgramData\\LambentLight\\data\\My ESX Server"
}
```

**404 Not Found**

```js
{
    "message": "No Data Folders were found with the specified Name."
}
```

## DELETE /folders/{name}

Deletes the Data Folder. Returns a 204 No Content is everything went OK or a 500 Internal Server error if it failed.

## GET /folders/{name}/resources

Gets the resources installed for a specific data folder. Returns a 200 OK if the Data Folder was found or a 404 Not Found if not.

You can set the **simple** query parameter to **1** to get a more lightweight version with just the resource names instead of the full info.

**200 OK**

Simple:

```js
[
    "basic-gamemode",
    "fivem-map-hipster"
]
```

Normal:

```js
[
    {
        "name": "basic-gamemode",
        "path": "C:\ProgramData\LambentLight\data\Oofis\resources\[gamemodes]\basic-gamemode",
        "manifest": "C:\ProgramData\LambentLight\data\Oofis\resources\[gamemodes]\basic-gamemode\fxmanifest.lua"
    },
    {
        "name": "fivem-map-hipster",
        "path": "C:\ProgramData\LambentLight\data\Oofis\resources\[gamemodes]\[maps]\fivem-map-hipster",
        "manifest": "C:\ProgramData\LambentLight\data\Oofis\resources\[gamemodes]\[maps]\fivem-map-hipster\fxmanifest.lua"
    }
]
```

## GET /servers

Gets a dictionary of the servers currently running, where the Data Folder name is the key and the Server information is the value.

```js
{
    "My Server": {
        "pid": 13684,
        "cpu": 1.5,
        "mem": 59695104,
        "build": {
            "name": "2407-4e1082746b3fcf07a193f366bbaf922e0f139467",
            "url": "https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/2407-4e1082746b3fcf07a193f366bbaf922e0f139467/server.zip",
            "is_ready": true
        }
    }
}
```

## PUT /servers

Starts a new CFX Server. This endpoint takes a JSON Payload with the following information:

* **folder**: The Data Folder name to use for the server
* **build**: A specific Build to use
* **use_latest**: If the latest build should be used (takes precedence over **build**)

If either **folder** or **build** is missing, a 400 Bad Request is sent with the error. If the Data Folder or Build is not present on the list, a 404 Not Found is sent. If the Data Folder is already being used by a CFX Server, a 409 is sent. If the Server was unable to be started by any other reason, 500 Internal Server Error is returned. If everything went well, a 201 Created is returned.

**400 Bad Request**

```js
{
    "message": "The Target Data Folder was not specified."
}
```

or

```js
{
    "message": "The Target Build was not specified."
}
```

**404 Not Found**

```js
{
    "message": "No Data Folders were found with the specified Name."
}
```

or

```js
{
    "message": "No Builds were found with the specified Name."
}
```

**404 Not Found**

```js
{
    "message": "No Data Folders were found with the specified Name."
}
```

**409 Conflict**

```js
{
    "message": "The Data Folder is already in use by a Server."
}
```

**500 Internal Server Error**

```js
{
    "message": "The reason why the server can't be started (there are multiple, this is just an example)."
}
```

## GET /servers/{name}

Gets the process information of a specific server. Returns a 200 OK if it was found and a 404 Not Found if not.

**200 OK**

```js
{
    "pid": 13684,
    "cpu": 1.5,
    "mem": 59695104,
    "build": {
        "name": "2407-4e1082746b3fcf07a193f366bbaf922e0f139467",
        "url": "https://runtime.fivem.net/artifacts/fivem/build_server_windows/master/2407-4e1082746b3fcf07a193f366bbaf922e0f139467/server.zip",
        "is_ready": true
    }
}
```

**404 Not Found**

```js
{
    "message": "No Servers Running were found with the specified Name."
}
```

## DELETE /servers/{name}

Stops a specific server. Returns a 204 No Content if it was stopped and 404 Not Found if it never existed.

**204 No Content**

```js
```

**404 Not Found**

```js
{
    "message": "No Servers Running were found with the specified Name."
}
```
