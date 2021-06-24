# Gotchas
- Difference between _buildtime_ environment variables and _runtime_ environment variables in the Docker containers and the static props.
  - Example:
    - The production site had nothing in the database as shown by using https://backend-core-tj3gg4i5eq-uc.a.run.app/docs/ to execute a few queries.
    - The _deployed_ partners and public sites were able to login and display applications and listings management, how?
    - Answer: when the images were being built, the env variable BACKEND_API_BASE was undefined in GCP, so it used the default value of localhost:3100 to build all the links and get the static props. Then, when I clicked login, the production site talked to the _dev instance_ of backend/core running on my local machine! Very unexpected.