We have updated events. It works as follows:

## Reputation Token
Reputation Token doesn't emit `Transfer`, but emits `Mint` and `Burn` defined as follows:

```rust
pub struct Burn {
    pub address: Address,
    pub amount: U256,
}

pub struct Mint {
    pub address: Address,
    pub amount: U256,
}
```

## Voting Created

When voting starts, each voter contract emits `VotingCreated`.

In our system informal and formal votings are treated separately and each will have different ID.
That's becasue at some point we discussed different models of votings eg: 
- with just formal vote,
- with three stages.

`VotingCreated` event links informal and formal stages. We also reused it to signal the start of each voting. 

When new informal voting starts it emits below event with:
- `voting_id` the same as `informal_voting_id`
- `formal_voting_id` as `None`. 

When new formal voting starts it emits below event with:
- `voting_id` the same as `formal_voting_id`,
- `informal_voting_id` pointing at informal voting that lead to this formal one, 

`VotingCreated` also has the config used for the voting. All prefixed with `config_`.

```rust
pub struct VotingCreated {
    pub creator: Address,
    pub voting_id: VotingId,
    pub informal_voting_id: VotingId,
    pub formal_voting_id: Option<VotingId>,
    pub config_formal_voting_quorum: U256,
    pub config_formal_voting_time: u64,
    pub config_informal_voting_quorum: U256,
    pub config_informal_voting_time: u64,
    pub config_create_minimum_reputation: U256,
}
```

Becasue the voting creation also needs a `creator` to cast a first vote, a `BallotCast` event will follow. 

## Voting
After each VA vote, `BallotCast` is emitted.

```rust
pub struct BallotCast {
    pub voter: Address,
    pub voting_id: VotingId,
    pub choice: Choice,
    pub stake: U256,
}
```

## Voting Ended

After voting ends `VotingEnded` is emitted.

`voting_id`, `informal_voting_id` and `formal_voting_id` works the same as in `VotingCreated`.

`result` can be one of following values:
- `"informal_quorum_not_reached"`;
- `"converted_to_formal"`;
- `"formal_quorum_not_reached"`;
- `"rejected"`;
- `"passed"`;

`transfers`, `burns` and `mints` correspond with reputation releated actions after end of the voting.

```rust
pub struct VotingEnded {
    pub voting_id: U256,
    pub informal_voting_id: VotingId,
    pub formal_voting_id: Option<VotingId>,
    pub result: String,
    pub votes_count: U256,
    pub stake_in_favor: U256,
    pub stake_against: U256,
    pub transfers: BTreeMap<Address, U256>,
    pub burns: BTreeMap<Address, U256>,
    pub mints: BTreeMap<Address, U256>,
}
```