## Motivation

We are moving away from single canister per user model because of all the downsides. We would maintain one canister per responsibility. Looking at the current details in Individual canister there are three main domains: pump and dump info, user posts and user details which would lead to creating three separate canister. More details around this can be found under this issue: https://github.com/dolr-ai/product-roadmap/issues/760


## Phase I: Support for old and new canisters.


As part of phase one, to continue the app functionality for both new and old users we need our services to support both new and old canisters. This could be done by using yral-metadata service. For each unique principal `yral-metadata` holds mapping to it's individual canister. Going forward for new canisters `yral-metadata` would point to `USER_INFO_SERVICE`. On basis of this we could easily determine the user belongs to old architeture or is part of the newer service canister and use apis from respective canisters.


```mermaid
```