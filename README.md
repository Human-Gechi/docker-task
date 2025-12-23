# docker-task
## PROBLEM STATEMENT
**This repository python files, dockerfile and docker-compose.yml for containerizing an application build for MindFuel - A mental healthe startup for sending quotes to its users**

## Required `.env` Configuration

To run this Docker image [human434/email_service:latest], you **must** create a `.env` file and supply it at runtime.

The application depends on the environment variables listed below.
If any are missing or incorrect, the container may fail to start.

---

### Required Environment Variables

```env
#Valid database connections for a particular user.

DB_HOST= #valid db host
DB_PORT= #valid db port
DB_USER= #valid db user
DB_PASSWORD= #valid db password
DB_NAME= #valid db name
SENDER_EMAIL= #Sender email address
SENDER_PASSWORD=   # Google App Password
```

TO RUN THE IMAGE [dockerimage](https://hub.docker.com/r/human434/email_service)

FIRST pull the image using the command

[docker pull human434/email_service:latest]

Afterward, run

[docker run --env-file .env human434/email_service:latest]# docker-task
# docker-task
# docker-task
