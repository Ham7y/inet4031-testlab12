# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

This application is a simple full-stack web system. The user interacts with a web page served by Apache. When a request is made, Apache forwards API calls to a Flask application. The Flask app connects to a MariaDB database to retrieve or store data.

# Prerequisites
Before running this project, the following must be installed and configured on the VM. Docker Engine, Docker Compose plugin, Ubuntu 24.04 VM (or compatible Linux environment), Internet access to pull Docker images, A working terminal/VSCode connection to the VM

# Getting Started
To run this project, you first need to clone the repository onto your virtual machine using git clone <your-repo-url>, and then navigate into the project directory using cd inet4031-testlab12. Once inside the directory, you must create your environment file by copying the template file using cp .env.example .env, and then open it with a text editor such as nano .env to fill in the required database credentials. After the environment file is configured, you can build and start the entire application stack by running docker compose up --build. This command will download the required images, build the Flask and Apache containers, and start all services defined in the Docker Compose file. Once everything is running, you can verify the containers are active by using docker compose ps, which will show the status of each service. When you are finished using the application, you can stop all running containers with docker compose down, and if you need to fully reset the environment including the database, you can use docker compose down -v to remove all containers and stored volumes.
# Configuration
This project uses a .env file to manage sensitive configuration values such as database credentials. The .env file is not included in the repository because it contains private information that should not be shared publicly or pushed to GitHub. Instead, each user must create their own local copy by copying the provided template file using cp .env.example .env. This file contains variables that are used by both MariaDB and the Flask application. MariaDB uses these values to initialize the database, create the root password, and set up the application user and database. The Flask application uses the same file to connect to the database using the correct host, username, password, and database name. Without properly configuring the .env file, the services will not be able to communicate correctly and the application will fail to run.

# Verification
To verify that the system is working correctly, run the provided script:
chmod +x check-lab.sh
./check-lab.sh

=======
# inet4031-testlab12
