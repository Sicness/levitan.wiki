Description
===========
EnvPlugin - managing environments across developers. You can take or free envs, which are gathered from
configuration file. It doesn't actually lock any server to you, but gives information to your teammates with which environment you are currently working.

This was the most useful part of classical Levitan.

Input
=====

###Regexps

* `^\s*\?env\s*$`
* `^\s*\?env\s+([^ ]*)\s*$`
* `^\s*\?env\s+take\s+([^ ]*)\s*$`
* `^\s*\?env\s+free\s+([^ ]*)\s*$`
* `^\s*\?env\s+help*$`
* `^\s*\?env\s+take\s+([^ ]*)\s+([^ ]*)\s*$`
* `^\s*\?env\s+free\s+([^ ]*)\s+([^ ]*)\s*$`

###Examples

* For both personal chats and chat rooms:
 * `?env <room tag>` - get the list of all the envs and statuses. If used in chat room, empty argument will be valid, command will return envs for the room it was called in
 * `?env take <env name>` - take an env
 * `?env free <env name>` - set the env free
 *  `?env help` - print this help
* For personal chats:
 * `?env take <env name> <room tag>` - take an env, used if duplicates found.
 * `?env free <env name> <room tag>` - free an env, used if duplicates found.


Output
======

* `?env`

```
     alpha free
     beta free
     gamma free
```

* `?env take alpha`

```
    Env alpha is now taken by Vlad Slepukhin
```

* `?env free me` (in this case is equal to `?env free alpha`)

```
    Env alpha is now free
```

Configuration
=============

```
"EnvPlugin": {
            "rooms": {
                "test": {
                    "envs": [
                        "alpha",
                        "beta",
                        "gamma"
                    ],
                    "expireTime": 12
                },
               "test2": {
                   "envs": [
                       "my_ci",
                       "my_prod"
                   ]
               }
            }
        }
```

* `EnvPlugin` is plugin name.
* `rooms` is an obligatory parameter, describing envs for each room.
* For each room there is a tag, which should exist in pre-defined `rooms` list in the main block of configuration file. Otherwise, plugin won't work for not define tag.
* `envs` is obligatory as well. Otherwise, plugin will fail to load. It describes names of environments.
* `expireTime` in *hours* defines how many hours should pass before env automatically sets free. By default it equals 6. You can set it to `-1` to disable this check. 