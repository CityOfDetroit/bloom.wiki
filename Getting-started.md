This guide helps you get started running and interacting with a local development server and tests.

See also [Bloom's setup wiki](https://github.com/bloom-housing/bloom/wiki/Setup).

# Installing packages

## Install node
NOTE: At the time of editing, this project requires Node 14.

* Make sure you have node installed with `npm -v`
* Install node if you don't have it. You may want to use `nvm` if you need access to multiple versions. Here is a [super helpful link](https://johnpapa.net/node-and-npm-without-sudo/) on installing node without `sudo`.

## Install yarn
* Check if you have yarn installed with `yarn -v`
* If you don't have yarn, install with `npm install --global yarn`
# Setting up the repo and database

## Cloning the repository
1. [Join GitHub](https://github.com/join).
1. [Install git](https://github.com/git-guides/install-git) on your machine.
1. Clone the repository.

    Run this in your terminal (and/or refer to [this guide](https://docs.github.com/en/github/creating-cloning-and-archiving-repositories/cloning-a-repository)):

    ```
    git clone git@github.com:CityOfDetroit/bloom.git
    ```
1. In `backend/core`, copy `.env.template` into `.env`
1. Edit `.env` to look like this:

    ```
    PORT=3100
    NODE_ENV=development
    DATABASE_URL=postgres://your_ldap_here:something@localhost:5432/bloom
    REDIS_TLS_URL=redis://127.0.0.1:6379/0
    REDIS_URL=redis://127.0.0.1:6379/0
    REDIS_USE_TLS=0
    THROTTLE_TTL=60
    THROTTLE_LIMIT=2
    EMAIL_API_KEY='SOME-LONG-SECRET-KEY'
    EMAIL_FROM_ADDRESS='Bloom Dev Housing Portal <bloom-no-reply@exygy.dev>'
    APP_SECRET='SOME-LONG-SECRET-KEY'
    CLOUDINARY_SECRET=CLOUDINARY_SECRET
    CLOUDINARY_KEY=CLOUDINARY_KEY
    SECRET='SOME-LONG-SECRET-KEY'
    PARTNERS_BASE_URL=http://localhost:3001
    NEW_RELIC_APP_NAME=Bloom Backend Local
    NEW_RELIC_LICENSE_KEY=
    NEW_RELIC_ENABLED=false
    NEW_RELIC_LOG_ENABLED=false
    GOOGLE_API_ID=
    GOOGLE_API_KEY=
    GOOGLE_API_EMAIL=
    PARTNERS_PORTAL_URL=http://localhost:3001
    ```

    NOTE: If you're running redis and postgres through Docker, you should instead use
    ```
    DATABASE_URL=postgres://localhost:5432/bloom
    ```

1. Copy `sites/public/.env.template` and `sites/partners/.env.template` to their respective `.env` files.
1. Run `yarn install:all` from the main directory, which will run `yarn install` at both the top level and in `backend/core`.

## Set up database

For managing redis and postgres, you need to decide whether to:
* [Install and use directly on your machine](https://github.com/CityOfDetroit/bloom/wiki/Getting-started#install-directly)
* [Install and use Docker containers](https://github.com/CityOfDetroit/bloom/wiki/Getting-started#use-docker-containers)

### Install directly

#### Install and set up postgres
1. [Install PostgreSQL](https://www.postgresql.org)
  - On Linux, you can follow [these steps](https://linuxize.com/post/how-to-install-postgresql-on-debian-9/).
  - If you are hoping to rely on your username with `sudo -u postgres createuser your_username -s`, you'll need to edit your `pg_hba.conf` to `trust` local connections to the db.
  - Otherwise, you can create a user WITH a password (like bloom-dev, password bloom1) and put that in your `.env`:
    ```
    sudo -u postgres psql
    CREATE USER lemmy WITH PASSWORD 'myPassword';
    ```
  - Restart the service afterward: `sudo service postgresql restart`
1. Verify you have a postgres server running (this should happen automatically in the last step) with `psql postgres`. This should launch you into a `psql` shell, which you can exit with `\quit`.
1. Create a database with a name matching your username:
```
$ psql postgress
postgres=# CREATE DATABASE your_username_here;
postgres=# \quit
```

#### Install redis
1. [Install Redis](https://redis.io/topics/quickstart)
1. Open a terminal and start a redis server with `redis-server`.
1. To check that the server is running, open another terminal and run `redis-cli ping`.

### Use Docker containers
1. [Install Docker](https://www.docker.com/get-started)
1. [Install Docker Compose](https://docs.docker.com/compose/install)
1. Add these lines to your `~/.bashrc` file for authentication to the postgres container as the correct user:

    ```
    export PGUSER=postgres
    export PGPASSWORD=postgres
    ```
1. If you haven't already, change the `DATABASE_URL` line in your .env to be:
    ```
    DATABASE_URL=postgres://localhost:5432/bloom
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
      You can stop running the containers in the background via `docker-compose down`

## Seeding the database
1. To seed the database with a variety of listings (including CA listings), `cd backend/core` and `yarn db:reseed`.
    - For Detroit-only listings, use `yarn db:reseed:detroit`.
    - `psql` may give you permissions issues here. Locally you can give yourself superuser permissions as a workaround.
    - Some installations of `psql` use a different default port value. If `psql` gives error messages about socket 5433, try adding `export PGPORT=5432` to your `~/.bashrc`.

1. Check that you can connect to the bloom database and run a simple query:

    ```
    $ psql bloom
    bloom=# select count(*) from units;
    ```
