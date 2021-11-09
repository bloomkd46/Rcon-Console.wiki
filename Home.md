# Rcon-Console

- [Rcon-Console](#Rcon-Console)
  - [Commands](##Commands)
## Commands
| Command | Description | example|
|:-|-| - |
| help | display the help menu | rcon help|
| [command] | command to run once connected (use quotations if more than 2 words) | rcon summon lightning_bolt |
| config | view your current configuration (see [configuration](#configuration))

## Options
| Option | Description | Default |
|:-|-|-|
| -h, --help | display the help menu | N/A |
| -H, --host | set the host for that session | localhost |
| -P, --port | set the port for that session | 25575 |

## Protocols
Here's a non-exhaustive list of which games use which options:

| Game              | Protocol  | Challenge |
| :- | - | - |
| Any Source game | TCP | N/A |
| Minecraft | TCP | N/A |
| Any GoldSrc game  | UDP       | Yes       |
| Call of Duty      | UDP       | No        |

Source games include CS:S, CS:GO, TF2, etc. GoldSrc games include CS 1.6, TFC, Ricochet (lol), etc.

If there's a game you know uses a certain protocol, feel free to submit a feature suggestion issue request.
