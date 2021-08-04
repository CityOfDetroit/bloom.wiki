Pre-requisites:
* Working directory is `backend/core`
* `yarn install`
* Postgres and redis are running
* `yarn test:db:setup`

# Run a single test with Jest
`yarn test:e2e --testPathPattern test/listings/listings.e2e-spec.ts`

# Continuously keep the test running
`yarn test:e2e --watch --testPathPattern test/listings/listings.e2e-spec.ts`