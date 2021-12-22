Accessibility/LFF features refer to features such as elevator access, wheelchair ramps, in-unit laundry, etc.

The schema for the listing features is defined in the [Listing Features entity](https://github.com/CityOfDetroit/bloom/blob/main/backend/core/src/listings/entities/listing-features.entity.ts). 

* Accessibility feature filtering is implemented in the listing filters as well as the [eligibility questionnaire](https://github.com/CityOfDetroit/bloom/blob/main/sites/public/pages/eligibility/accessibility.tsx).
* Accessibility filter data is stored in the database in the [listing_features table](https://github.com/CityOfDetroit/bloom/pull/791/files).