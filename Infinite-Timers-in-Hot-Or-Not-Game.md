Betting starts when the first user bets on a given post. Betting slot is alloted then and a timer for 1 hr is started.


## Here are two approaches to implement the timer:

1. have a timer for each post which is being betted on
2. have a global timer and a queue of posts that are being betted on.
   1. iterate over the queue and check if the timer has expired.
   2. if the timer has expired, then tabulate the outcome for the post and remove the post from the queue.

We chose the second approach because it is more efficient.

### Here are the scenarios that can happen for the timers:

post_2_Z => means post 2 for the user with id Z

1. User A bets on a post_1_Z at 04:00  and the global timer for 1 hr is started (to be finished at 05:00)
2. User B bets on a post_1_Z at 04:01 and no timer is started. (since there should be ONLY one timer in the canister at a time)
3. User C bets on a post_2_Z at 04:02 and no timer is started. (since there should be ONLY one timer in the canister at a time)


When timer expires, post_1_Z is `tabulate_hot_or_not_outcome_for_post_slot_v1` and post_1_Z is removed from the queue. Next timer is queued for the next post (post_2_Z) in queue. 

Note that this second timer actually needs to run only for 1 minute since this timer is started at 05:00 and the expiry of this timer needs to be at 05:01.  Computationally, the function `tabulate_hot_or_not_outcome_for_post_slot_v1` after 1 hr for post_2_Z. 


### Here are the technical details for implementing the timer:

1. queue is best implemented in stable memory as `ic_stable_structures::btree_map::BTreeMap` because it has `pop_first` and `insert` methods. The Vec in ic_stable_structures doesn't have `pop_first`.
2. we also need to keep track of the time when the first bet was placed for each post. This is because timer expires 1 hr after the first bet on the given post is placed.
```rust
    pub bet_timer_posts: ic_stable_structures::btreemap::BTreeMap<(SystemTimeInMs, PostId), (), Memory>,
```

#### Here are the scenarios that can happen for the timers:

Think of these sequentially.

A1. when first bet on post_1_Z is placed, and bet_timer_posts is empty. We insert into bet_timer_posts a tuple of (SystemTimeInMs, PostId) and `start_timer`.

A2. when second bet on post_1_Z is placed, we *check* if PostId(post_1_Z) exists in bet_timer_posts. if it doesn't, then we insert into bet_timer_posts a tuple of (SystemTimeInMs, PostId). we don't ned to call `start_timer` here. Since there must be a global timer running. It was set in A1. 

A3. when first bet on post_2_Z is placed, we *check* if PostId(post_2_Z) exists in bet_timer_posts. It doesn't. So, we insert into bet_timer_posts a tuple of (SystemTimeInMs, PostId). we don't ned to call `start_timer` here.

A4. when timer for post_1_Z expires, we `tabulate_hot_or_not_outcome_for_post_slot_v1` for post_1_Z and remove it from bet_timer_posts. also, start the next timer (via `start_timer`) for the next post (post_2_Z) in the queue bet_timer_posts.

Now, in A2 above, to check if the posts has already been betted upon, in O(1) time, we need a separate BTreeMap<PostId, ()>. we call this map `first_bet_placed_at_hashmap`.
now this map needs to be updated always along with bet_timer_posts. at the cost of memory, we are optimising for lookup speed.

