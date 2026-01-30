# docker-ubuntu-env-demo
Running an Ubuntu container using Docker and testing environment variables
# Docker Ubuntu Environment Variable Demo

## Aim
To run an Ubuntu container using Docker, pass an environment variable, check it,
stop the container, and observe what happens after restarting.

---

## Step 1: Run Ubuntu Container
Command used:
```bash
docker run -it -e COLLEGE=CSE ubuntu
