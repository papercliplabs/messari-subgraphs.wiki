Maple Finance is a lending protocol intended to connect both retail and institutional investors with innovative blue chip companies.

Explained in this high level overview, the lending protocol functions in the following manner.

Deploying this sugraph indexes the [events you can find here.](https://github.com/papercliplabs/messari-subgraphs/wiki/Maple-Finance-entities-indexed)

# Key players

There are four primary protocol actors are relevant to this subgraph.

- Liquidity Providers
- Stakers
- Pool Delegates
- Borrowers

There is also the "Governor" which is present on the protocol map, but this account serves a limited role in this subgraph.

# Liquidity Providers / Stakers

![Maple-Finance-staker-supplier](https://github.com/papercliplabs/messari-subgraphs/wiki/Maple-Finance-staker-provider.png) 


### Liquidity Provider
The **Liquidity Provider** deposits liquidity (usually in the form of USDC) to the **Pool** contracts of the Maple Finance protocol. This liquidity is transfered to a **Liquidity Locker** contract, where it is used to facilitate loans to borrowers. Liquidity Lockers and Pools share a one-to-one relationship, meaning one Locker per Pool, and vice versa.

### Staker
The **Staker** stakes Balancer Pool Tokens (BPT) in the **Stake Locker**. These tokens stay in the **Stake Locker** unless a default occurs, in which they are burned to cover any losses to the pool which a default ocurred.

The entities which pertain to **Liquidity Provider** in the schema.graphql are
- 





