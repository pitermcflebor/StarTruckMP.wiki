# How to host a StarTruckMP server

> [!CAUTION]
> This is an early build of the server, it's not ready for production yet!<br/>
> Expect bugs and changes.

## Download the server executable

1. Download the `server-[your_os]-x64.7z` from [latest release](https://github.com/pitermcflebor/StarTruckMP/releases/latest).
1. Extract the content.
1. If you are on Windows:
    * Run the StarTruckMP.Server.exe
1. If you are on Linux:
    * Run the StarTruckMP.Server binary file
1. After the first run it will create a `settings.json` file

> [!NOTE]
> You need to install .NET 10 Runtime to start the server.

## Docker deployment

1. Download the `server-docker.7z` from [latest release](https://github.com/pitermcflebor/StarTruckMP/releases/latest).
1. Unzip the file & enter the unzipped folder
1. Run the command:
    * `docker compose up -d --build`

> [!NOTE]
> When a new update release, download the new version from releases and change the `StarTruckMP-server` folder
> and re-run the `--build` command.