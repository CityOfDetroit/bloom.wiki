To add a new filter to the backend, see [this doc](https://github.com/CityOfDetroit/bloom/wiki/Add-a-new-backend-filter).

Frontend filter logic may be in flux and change with [#629](https://github.com/CityOfDetroit/bloom/issues/629), but there are core ideas:
- Frontend filters don't require specifying a comparison, since often the comparison can be assumed based on the filter (i.e. `minRent` only makes sense with a `>=` comparison). A comparison is selected from `getComparisonForFilter()` when building the backend URL, because the backend needs to be told exactly which comparison to use.
- The filter state is stored in the query string of the frontend URL. The state update cycle looks like
  <img src="https://user-images.githubusercontent.com/1295824/135149015-d53d9e17-9cb6-46a9-882f-908eec1bf174.png" width=800 />  
  We encode/decode filter data into the URL, instead of setting the filterState directly in onSubmit(), to avoid a short circuit in this flow. If we updated filterState directly _and_ by listening for changes in the URL, and onSubmit() also updated the URL to match the new filters, the React Effect that updates the filter state would be triggered twice and we’d have to check if currentFilters != prevFilters to ensure that we don’t get stuck in the loop. 

The frontend filter logic is in two major places:
- encode/decode and other helpers are in [ui-components/src/helpers/filters.ts](https://github.com/CityOfDetroit/bloom/blob/88d56326142a977b33691bce7a54935f065875a2/ui-components/src/helpers/filters.ts)
- The filter state management on [listings/filtered.tsx](https://github.com/CityOfDetroit/bloom/blob/88d56326142a977b33691bce7a54935f065875a2/sites/public/pages/listings/filtered.tsx)
- The filter modal/form in [FilterForm.tsx](https://github.com/CityOfDetroit/bloom/blob/88d56326142a977b33691bce7a54935f065875a2/sites/public/src/forms/filters/FilterForm.tsx)
- The form submit handler on [listings.tsx](https://github.com/CityOfDetroit/bloom/blob/88d56326142a977b33691bce7a54935f065875a2/sites/public/pages/listings.tsx#L33-L35)

The major steps are currently:
- Ensure your filter key is included in `FrontendListingFilterStateKeys` and `ListingFilterState`
- Add a form element to the filter modal that sets its value based on the field you added to `ListingFilterState`