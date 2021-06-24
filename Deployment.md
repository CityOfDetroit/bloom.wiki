# Connecting to the deployed CloudSQL instance

- Using https://cloud.google.com/sql/docs/postgres/connect-admin-proxy
- Download and install Cloud SQL Auth proxy and make it executable.
  ```
  wget https://dl.google.com/cloudsql/cloud_sql_proxy.linux.amd64 -O cloud_sql_proxy
  chmod +x cloud_sql_proxy
  ```
- Start it and use the TCP sockets.
  ```
  ./cloud_sql_proxy -instances=INSTANCE_CONNECTION_NAME=tcp:5432 -ip_address_types=PRIVATE
  ```
- Change env variables to production values.
  - It is sufficient for your .env file to have `DATABASE_URL=postgres://PRODUCTION_USER:PRODUCTION_PW@localhost:5432/bloom`.