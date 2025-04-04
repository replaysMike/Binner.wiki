Binner can be hosted in a lightweight [Docker](https://docker.com/) linux container.

### Prerequisites

Ensure you have [Docker](https://docker.com/) installed in order to run docker containers on your host operating system.

# Quick reference

- **Maintained by**\
[Binner Community](https://github.com/replaysMike/Binner)

- **Where to get help**\
  the [Binner Discord](https://discord.gg/74GEJY5g7G), the official [Wiki](https://github.com/replaysMike/Binner/wiki) or [GitHub Issue Tracker](https://github.com/replaysMike/Binner/issues)

# How to use this image

Pull the [latest docker image](https://hub.docker.com/repository/docker/binnerofficial/binner/tags):

```console
$ docker pull binnerofficial/binner
```

and configure it:

## ...[via Docker Compose](https://github.com/docker/compose)

Example compose.yml:
```
# Default user is admin/admin. You can change this after installation in the UI.
# access at https://localhost:8090
services:
  binner:
    container_name: Binner
    image: binnerofficial/binner:latest
    restart: always
    environment:
      BINNER_PORT: 8090
      BINNER_PROVIDER: Binner
      BINNER_DB_FILENAME: ./binner.db
    build:
      dockerfile: ./Dockerfile
    expose:
      - 8090
    ports:
      - 8090:8090
    volumes:
      - binner-data:/data
      - binner-certificates:/Certificates:ro
      - binner-logs:/logs:ro
volumes:
  binner-data:
    name: "Binner-Data"
  binner-logs:
    name: "Binner-Logs"
  binner-certificates:
    name: "Binner-Certificates"
```

and start the container using your compose file using:

```console
$ docker compose up
```

Alternatively, you can achieve the same configuration using the following CLI:

```console
docker volume create Binner-Data
docker volume create Binner-Logs
docker volume create Binner-Certificates
docker run --name Binner --restart always -e BINNER_PORT=8090 -e BINNER_PROVIDER=Binner -e BINNER_DB_FILENAME=./binner.db --expose 8090 -p 8090:8090 -v binner-data:/data -v binner-certificates:/Certificates:ro -v binner-logs:/logs:ro binnerofficial/binner:latest
```

## Trusting the SSL Certificate

This varies by host operating system. When bringing up the container an SSL certificate will be automatically generated. You can access this certificate on the `Binner/Certificates` volume as `binner-docker.pfx` or `binner-docker.crt` and use the password `password` when importing into your trusted certificates.

### Trusting on a Windows host

right click on the `binner-docker.pfx` and choose "Install PFX". Install to the Local Machine store, and use the password "password" when asked. Then choose "Place all certificates in the following store" + Browse... and select the Trusted Root Certification Authorities".

### Trusting on most Unix hosts

copy the `binner-docker.crt` to `/usr/local/share/ca-certificates` and run `update-ca-certificates` in an elevated prompt.

For more details on configuring the Docker environment please see the [Binner Wiki](https://github.com/replaysMike/Binner/wiki/Docker).

## Getting Started

Visit [https://localhost:8090](https://localhost:8090) in your web browser to bring up the interface.

When using for the first time you will be prompted for a username/password, which is `admin/admin`.

![Binner](https://github.com/replaysMike/Binner/wiki/binner-v2.4.png)

## Environment Variables

The following environment variables can be used by your compose file to configure the running instance of Binner.

**NOTE**: Any environment variables set in your container will override supported values in the `appsettings.json` configuration file.

`BINNER_PORT`:

> This is the port number Binner will listen on. The default is `8090`.

`BINNER_PROVIDER`: 

> The default provider is Binner, which uses Sqlite internally as the database provider. 
> Supported values: `Binner`, `SqlServer`, `Postgresql`, `MySql`, `Sqlite``

`BINNER_DB_FILENAME`: 
> When using the Binner/Sqlite database you can specify the name of the database file to use. Default is `./binner.db`

`BINNER_DB_HOST`:

> When using an external database server you can specify the hostname or IP of the server.

`BINNER_DB_PORT`:

> When using an external database server you can specify the connection port of the server.

`BINNER_DB_USERNAME`:

> The username of the external/remote database server.

`BINNER_DB_PASSWORD`:

> The password of the external/remote database server.

`BINNER_DB_CONNECTIONSTRING`:

> As an alternative to individual settings you can specify the full connection string of the database to connect to.

`BINNER_ENVIRONMENT`:

> The environment the web server is running in. Values: Development, Production.

`BINNER_IP`:

> The IP the web server should bind to. Default: `*`

`BINNER_PUBLICURL`:

> The public URL used to set JWT security authentication tokens and public links. Default: `https://localhost:8090`

`BINNER_SSLCERTIFICATE`:

> The filename of the SSL certificate to load. Default on Docker: `./Certificates/binner-docker.pfx`

`BINNER_SSLCERTIFICATEPASSWORD`:

> The password of the SSL certificate to load. Default: `password`

`BINNER_RESOURCESOURCE`:

> The hostname of the CDN server to load public resources (datasheets, images) from. Default: `d6ng6g5o3ih7k.cloudfront.net`

`BINNER_LANGUAGE`:

> The language used for API requests. Default: `en`. 
> Supported values: `en, br, cs, da, de, es, fi, fr, he, hu, it, ja, ko, nl, no, pl, pt, ro, sv, th, zhs, zht, bg, rm, el, hr, lt, lv, ru, sk, tr, uk`

`BINNER_CURRENCY`:

> The currency used for API requests. Default: `USD`.
> Supported values: `USD, CAD, JPY, GBP, EUR, HKD, SGD, TWD, KRW, AUD, NZD, INR, DKK, NOK, SEK, ILS, CNY, PLN, CHF, CZK, HUF, RON, ZAR, MYR, THB, PHP` 

`BINNER_LICENSEKEY`:

> The license key to enable subscription based features. See [https://binner.io](https://binner.io) for available subscription levels.
