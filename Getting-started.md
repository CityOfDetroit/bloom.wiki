This guide helps you get started running and interacting with a local development server and tests.

See also [Bloom's setup wiki](https://github.com/bloom-housing/bloom/wiki/Setup).

# Setting up your environment
1. [Join GitHub](https://github.com/join).
1. [Install git](https://github.com/git-guides/install-git) on your machine.
1. Clone the repository.

    Run this in your terminal (and/or refer to [this guide](https://docs.github.com/en/github/creating-cloning-and-archiving- 
    repositories/cloning-a-repository)):

    ```
    git clone git@github.com:CityOfDetroit/bloom.git
    ```

1. Decide whether to use the Docker containers to manage postgres and redis or have those services installed directly on your machine.

## Installing services directly
1. [Install PostgreSQL](https://www.postgresql.org)
1. [Install Redis](https://redis.io/topics/quickstart)

Ensure that both services are running locally before proceeding.

## Using Docker containers
1. [Install Docker](https://www.docker.com/get-started)
1. [Install Docker Compose](https://docs.docker.com/compose/install)
1. Add this line to your `~/.bashrc` file for authentication to the postgres container as the correct user:

    ```
    export PGUSER=postgres
    ```

1. Navigate to the `bloom` directory that you created when you cloned the repo and run the following:

    ```
    docker-compose up redis postgres
    ```

    * You should see some output indicating that the containers have successfully started.
    * If you wish to stop running the services, you can Ctl-C to kill the processes.
    * If you wish to run the containers in the background and not need to keep the terminal open, kill the previous containers and run:

        ```
        docker-compose up -d redis postgres
        ````
