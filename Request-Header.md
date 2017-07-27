Welcome to the SSU-Golang-252-Chat wiki!

**Common header for any request which came from UI**:

`{header:
{
"type" : "yourType",`

`"command" : "yourCommand",`

`"userName" : "name",`

`"token" : "tokenValue"`

`}`

`}`

Values for `type` should be: "message" (for messageService), "authorization" (for authorization service), "contact" (for contact menagement service), "setting" (for setting management service).
Command should be named according to action, e.g. in message service header will be:

 `{header:`

`{`

`"type" : "message",`

`"command" : "sentMessage",`

`"userName" : "userOne",`

`"token" : "someToken"`

`}`

`}`

it means that its message came from UI and it should be sent.

**The registry structure**

```
UserName string `json:"user_name"`
Password string `json:"password"`
NickName string `json:"nick_name"`
```


**The auth structure**

```
UserName string `json:"user_name"`
Password string `json:"password"`
```
