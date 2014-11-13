Let's open `levitan.conf.example` and study it carefully:

```
{
    "bind": "127.0.0.1",
    "port": 10001,
    "rooms":
        {
            "pjk-cool": "Project L",
            "testing": "Levitan2 Test"
        }
    ,
    "plugins" : { ... }
}
```

| Key | Value| Type | Description |
|-----|-------|------|-------|
|bind| 127.0.0.1| String | Address for socket to listen to. By default it is 127.0.0.1, but you can check it to empty `""` to listen to external network. Otherwise, socket feature won't be available in outer network|
|port| 10001| Integer| Port for socket to listen to. |
|rooms| { "tag":"skype topic"}| Dictionary| Dictionary of tags associated with Skype rooms - groups chats, which have Topic. Please check your input. This is widely used by plugins | 
|plugins| { ... } | Dictionary | Dictionary of plugins to use. Please refer each plugin [page](https://github.com/Sicness/levitan/wiki/Plugins) for more information.

All of these fields are **obligatory**. They can be empty, but this can lead to unknown behaviour or crash. 