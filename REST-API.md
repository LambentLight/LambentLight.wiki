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
