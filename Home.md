<span align="center">

# Rcon-Console
[![version](https://badgen.net/npm/v/rcon-console?cache=300)](https://www.npmjs.com/package/rcon-console)
[![downloads](https://badgen.net/npm/dt/rcon-console?cache=300&scale=1.15)](https://npmcharts.com/compare/rcon-console?minimal=true)
[![license](https://badgen.net/github/license/bloomkd46/rcon-console)](https://github.com/bloomkd46/rcon-console/blob/master/LICENSE.md)

</span>

## Commands
> note: [] means optional, <> means required

| Command | Description | example command |
|:-|-| - |
| help | display the help menu | `rcon help` |
| [command] | command to run once connected (use quotations if more than 2 words) | `rcon summon lightning_bolt` |
| config | view your current configuration (see [configuration](#Configuration)) | `rcon config` |
| config edit | edit your configuration (see [configuration](#Configuration)) | `rcon config edit` |
| config reset | reset your configuration (see [configuration](#Configuration)) | `rcon config reset` |
| rebuild | re-install all files (does not reset your configuration) | `rcon rebuild` |
| update [version] | updates Rcon-Console to specified version if provided, otherwise updates to latest version | `rcon update` |
| uninstall | uninstalls Rcon-Console | `rcon uninstall` |

## Options
> note: [] means optional, <> means required

| Option | Description | Default |
|:-|-|-|
| -h, --help | display the help menu | N/A |
| -H, --host | set the host for that session | localhost |
| -P, --port | set the port for that session | 25575 |
| -p, --password | set password for that session | password |
| --protocol | set the protocol for that session (TCP or UDP)| TCP |
| -c, --challenge <true/false> | set the challenge protocol for that session | true |
| -S, --save | save your login credentials specified above to your config | N/A |

## Configuration
To view run 
```bash
rcon config #This will display your config in multi-line format
```
To reset run
```bash
rcon config reset #This will reset your config to the default values
```
To change run
```bash
rcon config edit #Press enter to use the default value, otherwise, type in a custom value
```
### Default Configuration
```json
{
    "host": "localhost",
    "port": 25575,
    "password": "password",
    "options": {
        "protocol": "tcp",
        "tcp": true,
        "challenge": true,
    },
    "keepAlive": true,
    "betaUpdates": false
}
```
### Configuration Options
| Key | Description | Default Value | Type |
|:-|-|-|-|
| host | The host to connect to | localhost | String |
| port | The port of the host to connect to | 25575 | Integer |
| password | The Rcon password configured on your server | password | String |
| options.protocol | The protocol to use (TCP or UDP, see [protocols](#protocols)) | TCP | String |
| options.tcp | Ignore this field, it auto-updates based on your options.protocol (soon to be deprecated) | N/A | Boolean |
| options.challenge | Whether to use the challenge protocol or not (see [protocols](#protocols))| true | Boolean |
| keepAlive | Whether or not to try to reconnect if the connection is closed | true | Boolean |
| betaUpdates | Whether or not if it should notify you about pre-releases on start | false | Boolean |

### Protocols
Here's a non-exhaustive list of which games use which options:

| Game              | Protocol  | Challenge |
| :- | - | - |
| Any Source game | TCP | N/A |
| Minecraft | TCP | N/A |
| Any GoldSrc game  | UDP       | Yes       |
| Call of Duty      | UDP       | No        |

> Source games include CS:S, CS:GO, TF2, etc. GoldSrc games include CS 1.6, TFC, Ricochet (lol), etc.
If there's a game you know uses a certain protocol, feel free to submit a [feature request](../issues/new?assignees=bloomkd46&labels=enchancment&template=feature-request.yaml&title=Feature+Request%3A+)