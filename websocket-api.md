# autentication
type : request < br/>
repleis:
```
| Success  | Errors           |
------------------------------
| Done     | InvalidParams    |
|          | MalformedRequest |
|          | InvalidUser      |
```

```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "Verb" : "Authentication",
 "Params" : {
          "UserID" : 123456,
          "Token" : "--Token--"}
}
```

# GetActiveStream
