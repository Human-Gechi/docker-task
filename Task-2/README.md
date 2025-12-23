# Task-2
**This folder contains the docker-compose.yml file for building the container from the already published image**

## Required `.env` Configuration

To run this Docker container, you **must** create a `.env` file and supply it at runtime.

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

To set up the container,
docker compose up --build

It is important you check the container is running by executing **docker ps** to list the number of active containers
