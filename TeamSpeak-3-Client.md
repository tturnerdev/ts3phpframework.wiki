Download: http://dl.4players.de/ts/releases/

## Linux (64-bit)
_Similar layout for 32-bit._

Example - Download Installer:

`wget http://dl.4players.de/ts/releases/3.1.1/TeamSpeak3-Client-linux_amd64-3.1.1.run`

### Binaries

_(installed directly where downloaded / ran from)_

- `teamspeak.run`: Initial download installer. Accept license, extract, etc.
- `ts3client_runscript.sh`: Handles some SSL, calls `ts3client_linux_amd64` binary.
- `ts3client_linux_amd64` Actual client binary (what you see as running process).


### Local Settings

**Location:** `~/.ts3client`:

```shell
$ tree ~/.ts3client/
~/.ts3client/
|-- addons.ini
|-- cache
|   |-- badges
|   `-- license_2_en.html
|-- clientquery.ini
|-- crashdumps
|-- logs
|   `-- ts3client_2018-NN-NN__NN_NN_NN.NNNNNN.log
|-- plugins
|   |-- clientquery_plugin
|   |   |-- README.txt
|   |   |-- auth.txt
|   |   |-- banadd.txt
|   |   |-- ...
|   |   `-- whoami.txt
|   `-- libclientquery_plugin_linux_amd64.so
`-- settings.db
```

### Query Configuration

Example client query configuration:

```shell
$ cat clientquery.ini
[General]
api_key=ABCD-1234-AA11-B2B2-CCCC-3333
logging_enabled=false
open_remote=false
```