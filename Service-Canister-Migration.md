## Motivation

We're moving away from the single-canister-per-user model due to its various limitations. Instead, we're transitioning to a model where each canister is responsible for a specific domain or function.
Based on the current structure of the individual user canister, we've identified three main domains:


- User posts
- User details
- This will lead to the creation of three separate canisters, each handling one of these responsibilities.
More details can be found in the following issue: https://github.com/dolr-ai/product-roadmap/issues/760
Here are all the ids for deployed ic service canisters: https://github.com/dolr-ai/hot-or-not-backend-canister/blob/main/canister_ids.json

## Phase 1: Supporting Both New and Old Canisters

As part of **Phase One**, in order to maintain app functionality for both new and existing users, our services need to support **both the old and new canister architectures**.

This compatibility can be achieved using the `yral-metadata` service. For each unique principal, `yral-metadata` maintains a mapping to its associated individual canister.

Going forward, for users on the new architecture, `yral-metadata` will point to the `USER_INFO_SERVICE`. Based on this mapping, we can easily determine whether a user belongs to the legacy architecture or the new service-based architecture, and route API requests accordingly to the respective canisters.



```mermaid
sequenceDiagram
    New User->>+ Metadata: Register new user principal with user-info-service mapping
    New User ->>+ Service-Canisters: Calling apis from either user-info service or post-service to fetch or update details.
    Old User ->>+ Metadata: Fetch the user-canister mapping
    alt user-canister principal matches user-info canister
     Old User ->>+ Service-Canisters: makes fetch and update calls to respective service canisters.
    else 
     Old User ->>+ Individual-Canister: makes fetch and update calls to respective Individual canisters.
    end

```


#### Offchain API changes

- events API -> https://icp-off-chain-agent.fly.dev/swagger-ui/#/events/handle_bulk_events_v2
- delete API -> https://icp-off-chain-agent.fly.dev/swagger-ui/#/posts/handle_delete_post_v2
- report API -> https://icp-off-chain-agent.fly.dev/swagger-ui/#/posts/handle_report_post_v3



## Phase 2: Migrate Existing Individual Users to New Service Canisters

Once the platform is stable and successfully serving both new and existing users, we will begin the migration of legacy users to the new service-based canister architecture.

### Migration Steps

- **Register the user** with the `user-info-service` canister.
- **Fetch all posts** from the user's individual canister and create corresponding entries in the `user-post-service` canister, preserving the original `video_uid` and `video_url`.
- **Update the metadata mapping** in `yral-metadata` to point the user from their individual canister to the `user-info-service`.

After successfully completing these steps, the user will be fully served by the new service canisters.

---

## Phase 3: Cleanup of Individual Canisters

Once all users have been migrated and verified to be functioning correctly on the new architecture, we can begin uninstalling the legacy individual canisters, as they will no longer be required.
