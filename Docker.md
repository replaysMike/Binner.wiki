Binner can be hosted in a docker container.

## Getting Started

### Prerequisites

Ensure you have [Docker](https://docker.com/) installed in order to run docker containers.

### Installing Binner as a Container

Simply pull the Docker image using `docker pull binnerofficial/binner` and run `docker compose up` to initialize the server in a new docker container.

After the container is installed, visit [https://localhost:8090](https://localhost:8090) in your web browser.

### Customizing the container

The container exposes 4 volumes.

`Binner-Certificates` [Read-Only] - exposes the generated SSL certificates that should be trusted by the host machine.

`Binner-Config` - exposes Binner's `appsettings.json` configuration file that can be customized.

`Binner-Database` - if using the Sqlite database type (default) the file for the database can be read here and used for performing backups.

`Binner-Logs` [Read-Only] - Binner's log files

### Environment Variables

`BINNER_ENVIRONMENT` - Production or Development

`BINNER_IP` - IP Address to bind to

`BINNER_PUBLICURL` - Public facing URL used for links and JWT

`BINNER_PORT` - Port number to host Binner on

`BINNER_SSLCERTIFICATE` - Filename of SSL certificate to use

`BINNER_SSLCERTIFICATEPASSWORD` - Password for SSL certificate

`BINNER_RESOURCESOURCE` - DNS name of CDN server for serving hosted resources

`BINNER_LANGUAGE` - Default language

`BINNER_CURRENCY` - Default currency

`BINNER_LICENSEKEY` - License key for paid subscriptions

`BINNER_DB_PROVIDER` - Database provider name

`BINNER_DB_FILENAME` - Filename of database, for Sqlite database provider

`BINNER_DB_HOST` - Hostname of database

`BINNER_DB_PORT` - Port of database

`BINNER_DB_USERNAME` - Username of database

`BINNER_DB_PASSWORD` - Password of database

