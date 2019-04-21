# DoAutentication
type : request  
repleis:
```
| Success  | Errors           |
------------------------------
| AuthParams | InvalidParams    |
|            | MalformedRequest |
|            | InvalidUser      |
```

```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : null,
 "Verb" : "DoAuthentication",
 "Params" : {
          "UserID" : 123456,
          "Token" : "--Token--"}
}
```
## AuthParams
type: reply
```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : null,
 "Verb" : "AuthParams",
 "Params" : {
          "SessKey" : "--Token--"}
}
```


# GetActiveSessions
type : request  
repleis:
```
| Success            | Errors           |
-----------------------------------------
| ActiveSessions     | InvalidParams    |
|                    | MalformedRequest |
|                    | InvalidSessKey   |
```

```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : "--SessKey--",
 "Verb" : "GetActiveSessions",
 "Params" : {
          }
}
```

## ActiveSessions
type: reply
```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : null,
 "Verb" : "ActiveSessions",
 "Params" : {
            "Sessions" : [{"SessionID" : 123,
                           "publishUrl" : "url | null",
                           "PlayUrl" : ["--Url1--", "--Url2--"],
                           "StartDate" : "1398,3,25",
                           "StartTime" : "16:25",
                           "Description" : "--string--"}]
          }
}
```
# SubscribeOnSession
type : request  
repleis:
```
| Success            | Errors           |
-----------------------------------------
| Done               | InvalidParams    |
|                    | MalformedRequest |
|                    | InvalidSessKey   |
|                    | InvalidSession   |
```

```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : "--SessKey--",
 "Verb" : "SubscribeOnSession",
 "Params" : {
           "SessionID" : 123456
          }
}
```

## Done
type : reply
```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : null,
 "Verb" : "Done",
 "Params" : {
          }
}
```
# PublishMsg
type : request  
repleis:
```
| Success            | Errors           |
-----------------------------------------
| Msg                | InvalidParams    |
|                    | MalformedRequest |
|                    | InvalidSessKey   |
|                    | InvalidSession   |
```
```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : "--SessKey--",
 "Verb" : "PublishMsg",
 "Params" : {
           "SessionID" : 123456,
           "MsgInfo" : {"MsgType" : "TEXT | VOICE"},
           "MsgBody" : {"TextBody" : "--string--",
                        "VoiceOID" : "String | null",
                        "VoiceDuration" : 15}
          }
}
```

## Msg
type: reply | signal  
Note: RequestID in Signal = null
```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : null,
 "Verb" : "Msg",
 "Params" : {
           "SessionID" : 123456,
           "MsgInfo" : {"MsgType" : "TEXT | VOICE",
                        "PublisherName" : "--name--",
                        "Timestamp" : 554541212},
           "MsgBody" : {"TextBody" : "--string--",
                        "VoiceOID" : "String | null",
                        "VoiceDuration" : 15}
          }
}
```

# GetOnlineStats
type : request  
repleis:
```
| Success            | Errors           |
-----------------------------------------
| OnlineStats        | InvalidParams    |
|                    | MalformedRequest |
|                    | InvalidSessKey   |
|                    | InvalidSession   |
```
```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : "--SessKey--",
 "Verb" : "GetOnlineStats",
 "Params" : {
           "SessionID" : 123456
           }
}
```

## OnlineStats
type: reply | signal
Note: RequestID in Signal = null
```json
{"ApiVersion" : "v1",
 "RequestID" : 125422,
 "SessKey" : null,
 "Verb" : "OnlineStats",
 "Params" : {
           "SessionID" : 123456,
           "onlineViewer" : 12,
           "Like" : 18,
           "Dislike" : 16
          }
}
```
