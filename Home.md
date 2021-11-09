# Rcon-Console

- [Rcon-Console](#Rcon-Console)
  - [Commands](#Commands)
  - [Options](#Options)
  - [Configuration](#Configuration)
    - [Protocols](#Prototcols)
    - [Default Configuration](#Default-Configuration)
## Commands
| Command | Description | example|
|:-|-| - |
| help | display the help menu | rcon help|
| [command] | command to run once connected (use quotations if more than 2 words) | rcon summon lightning_bolt |
| config | view your current configuration (see [configuration](#Configuration))

## Options
| Option | Description | Default |
|:-|-|-|
| -h, --help | display the help menu | N/A |
| -H, --host | set the host for that session | localhost |
| -P, --port | set the port for that session | 25575 |

## Configuration
### Default Configuration
```json
{
    "host": "localhost",
    "port": 25575,
    "password": "password",
    "options": {
        "protocol": "tcp",
        "protocol-notes": "options are tcp or udp (Case Insensitive)",
        "tcp": true,
        "tcp-notes": "This will automaticly update based off of what protocol is configured to",
        "challenge": true,
        "challenge-notes": "true to use the challenge protocol (default true)"
    },
    "keepAlive": true,
    "betaUpdates": false
}
```
### Protocols
Here's a non-exhaustive list of which games use which options:

| Game              | Protocol  | Challenge |
| :- | - | - |
| Any Source game | TCP | N/A |
| Minecraft | TCP | N/A |
| Any GoldSrc game  | UDP       | Yes       |
| Call of Duty      | UDP       | No        |

Source games include CS:S, CS:GO, TF2, etc. GoldSrc games include CS 1.6, TFC, Ricochet (lol), etc.

If there's a game you know uses a certain protocol, feel free to submit a feature suggestion issue request.
