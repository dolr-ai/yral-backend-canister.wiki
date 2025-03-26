## Referral Flow



```mermaid
sequenceDiagram
User A ->> canister A: was alloted canister A from subnet A and is logged in user.
User B ->> Subnet B: comes on the platform requests for a canister
Subnet B --> User B: allots Canister B
User B ->> Canister B: interacts with the platform
User A ->> User B: referres canister B
User B ->> Canister B: stores referrer details inside canister `update_referrer_details`
User B ->> Frontend: LogIn successful
Frontend ->> Canister B: `update_session_type` update the session type as registered session (will throw error if already marked as registered). Should be used with Backend admin key.
alt Update session type failed because session type was already registered
    Note over Frontend: No need of reward as user was already registered.
else 
Frontend ->> Subnet A: `issue_rewards_for_referral(canister A, User A, User B)`. Should be used with backend admin key
Subnet A ->> Canister A: issues reward for referral
Backend Admin ->> Subnet B: `issue_rewards_for_referral(canister B, User A, User B)`. Should be used with backend admin key
Subnet B ->> Canister B: issues reward for referral
end
```