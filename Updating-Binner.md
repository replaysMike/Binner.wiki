Every so often a new version of Binner will become available for [download](https://github.com/replaysMike/Binner/releases) and you may be wanting to update to the latest version. When new versions are available you will be notified in the web interface. The process is generally the same across operating systems, with the exception of Windows which has a dedicated installer.

## Windows

Download the [latest installer](https://github.com/replaysMike/Binner/releases) for Windows and run it. Your existing configuration file `appsettings.json` will be backed up automatically during install, and your database file will be left untouched.

## Linux / Mac

Download the [latest file archive](https://github.com/replaysMike/Binner/releases) for your operating system. It will generally be packaged as a tar.gz archive format. Your database file (by default `./Binner.db`) will not be touched however it is recommended to back it up occasionally to a location outside of the installation folder.

From your Binner installation folder,

1) Shutdown the current running Binner process
```bash
# if running as a service
systemctl stop Binner.service
# otherwise
killall -15 Binner.Web
```

2) Backup your application configuration file
```bash
cp ./appsettings.json ./appsettings.json.bak
```

3) Extract the archive file
```bash
tar zxfv ./Binner_yourplatform-version.tar.gz .
```

4) Restore your configuration file
```bash
cp ./appsettings.json.bak ./appsettings.json
```

5) Start Binner
```bash
# if running as a service
systemctl start Binner.service
# otherwise
./Binner.Web&
```
