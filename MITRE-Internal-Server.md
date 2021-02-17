# Overview

An instance of the EHR and Knowledge Artifact Repository is running on `pathways.mitre.org`.

| Service                       | HTTP URL                            | HTTPS URL                            |
| ----------------------------- | ----------------------------------- | ------------------------------------ |
| EHR                           | http://pathways.mitre.org:8180/fhir | https://pathways.mitre.org:8440/fhir |
| Knowledge Artifact Repository | http://pathways.mitre.org:8190/fhir | https://pathways.mitre.org:8550/fhir |
| Public Health Authority       | http://pathways.mitre.org:8181/fhir | https://pathways.mitre.org:8660/fhir |

Note: These servers require an access token. The admin token is `admin`.

## Steps to Update

The service will not automatically deploy when changes are made. To update the services:

```
[localhost] $ git push
[localhost] $ ssh pathways.mitre.org
[pathways.mitre.org] $ cd /opt/medmorph-fhir-server
[pathways.mitre.org] $ sudo git pull
[pathways.mitre.org] $ docker-compose down
[pathways.mitre.org] $ ./build-docker-image.bat
[pathways.mitre.org] $ docker-compose up -d
```

Before running the last command you can optionally modify the urls and ports in the `docker-compose.yml` file.