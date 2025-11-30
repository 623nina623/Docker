# Docker Exercise
This is a simple Docker exercise.
The goal of this project is to create a Dockerfile, build an image and run a container using Docker Compose.

##  Project Structure
docker-exercise/
├── Dockerfile
├── docker-compose.yaml
├── public/
│ └── index.html
│ └── style.css


## Dockerfile
The Dockerfile uses the image and copies the static files into the default Nginx directory.

## How to Run

To build and start the container, use:
docker compose up


## The page will be available at:
http://localhost:8080


## How to Stop
To stop and end the container, use:
docker compose down



