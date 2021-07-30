# Getting it running on bloom-housing/bloom
* Ensure redis/postgres are running.
* `yarn dev:backend` in a separate terminal.
* `yarn test:app:public:headless`
  * `QueryFailedError: relation "paper_applications" does not exist`
  * I wonder if my bloom_test database is not set up correctly?
    * `cd backend/core`
    * `yarn test:e2e:local` - this command has the `bloom_test` database setup
* `yarn test:app:public:headless`
  * `QueryFailedError: relation "paper_applications" does not exist`
  * Maybe it's actually my production database that's not set up correctly.
  * `cd backend/core && yarn db:reseed`
* `yarn test:app:public:headless`
  * All specs pass!

# Running on CityOfDetroit/bloom
* Ensure redis/postgres are running
* Seed with test data
  * `cd backend/core`
  * `yarn db:reseed`
* `yarn dev:backend` in a separate terminal
* `yarn test:app:public:headless`
  * see failures
* Run once you know the backend is running
  * `cd sites/public && yarn test:headless`