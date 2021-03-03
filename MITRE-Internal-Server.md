# Overview

An instance of the Backend App is running on `http://pathways.mitre.org:3000` (or `https://pathways.mitre.org:8770`).

Note: This server require an access token. The admin token is `admin`.

## Steps to Update

The service will not automatically deploy when changes are made. To update the services:

```
[localhost] $ git push
[localhost] $ ssh pathways.mitre.org
[pathways.mitre.org] $ cd /opt/medmorph-backend
[pathways.mitre.org] $ sudo git pull
[pathways.mitre.org] $ docker-compose down
[pathways.mitre.org] $ ./build-docker-image.bat
[pathways.mitre.org] $ docker-compose up -d
```

Before running the last command you can optionally modify the configurations in the `docker-compose.yml` file.