

# CoverStack - DeFi Insurance Pool (Clarity Smart Contract)

## Overview

**DeFi Insurance Pool** is a decentralized insurance protocol built on the **Stacks blockchain**, enabling users to collectively pool capital to underwrite risks. The protocol features **DAO-style governance**, where stakers vote on claims submitted by users, ensuring decentralized and transparent insurance operations.

The system is designed to:

* Allow creation of multiple insurance pools.
* Let users stake STX to participate as liquidity providers.
* Enable insured users to submit claims.
* Use token-weighted voting for decentralized claims adjudication.
* Automatically execute payouts upon approval.

---

## ✨ Key Features

* **Pooled Insurance Model:**
  Multiple insurance pools can be created, each with unique coverage limits and premium rates.

* **Decentralized Governance:**
  Claim approvals are determined by weighted voting from stakers of the respective pool.

* **Automated Claim Lifecycle:**
  From submission to voting to payout, all actions are managed transparently on-chain.

* **DAO-Like Structure:**
  No single authority decides outcomes; collective voting power governs the pool.

* **Modular and Extensible:**
  The architecture supports adding premium payments, staking rewards, oracles, or DAO extensions in future versions.

---

## ⚙️ Contract Structure

### Constants

| Constant                                                       | Description                              |
| -------------------------------------------------------------- | ---------------------------------------- |
| `CONTRACT-OWNER`                                               | Deployer’s address; admin-level control  |
| `ERR-*`                                                        | Predefined error codes for validation    |
| `POOL-ACTIVE / POOL-PAUSED / POOL-LIQUIDATED`                  | Possible states of an insurance pool     |
| `CLAIM-PENDING / CLAIM-APPROVED / CLAIM-REJECTED / CLAIM-PAID` | Lifecycle states of an insurance claim   |
| `VOTING-PERIOD`                                                | Duration of voting in blocks (~24 hours) |
| `MIN-VOTES-REQUIRED`, `APPROVAL-THRESHOLD`                     | Governance thresholds                    |

---

## 📊 Data Structures

### 1. `InsurancePools`

Stores metadata about each pool:

```clarity
{ pool-id, name, status, total-staked, coverage-limit, premium-rate, claim-count, creation-height }
```

### 2. `PoolStakes`

Tracks user stakes and accrued rewards:

```clarity
{ pool-id, staker, amount, rewards, last-reward-height }
```

### 3. `InsuranceClaims`

Manages submitted claims and their voting results:

```clarity
{ claim-id, pool-id, claimer, amount, evidence, status, yes-votes, no-votes, voters, claim-height, voting-end-height }
```

### 4. `StakerTotalStake`

Tracks each user’s total stake across all pools:

```clarity
{ staker, total-stake }
```

---

## 🧩 Read-Only Functions

| Function                          | Description                                       |
| --------------------------------- | ------------------------------------------------- |
| `get-pool-info(pool-id)`          | Fetch information about a specific insurance pool |
| `get-stake-info(pool-id, staker)` | Retrieve details of a staker’s position in a pool |
| `get-claim-info(claim-id)`        | Retrieve the full record of a submitted claim     |
| `get-staker-total(staker)`        | Returns total staked amount across all pools      |

---

## 💰 Public Functions

### 1. `create-insurance-pool(name, coverage-limit, premium-rate)`

Creates a new insurance pool.
**Access:** Only `CONTRACT-OWNER`
**Validations:**

* Coverage limit and premium rate must be > 0.
* The caller must be the contract owner.
  **Returns:** `(ok pool-id)`

---

### 2. `unstake-from-pool(pool-id, amount)`

Allows stakers to withdraw part or all of their stake.
**Validations:**

* Pool must be active.
* Staker must have sufficient balance.
  **Effects:**
* Updates pool and staker records.
* Transfers STX back to the staker.
  **Returns:** `(ok true)`

---

### 3. `submit-claim(pool-id, amount, evidence)`

Allows an insured user to submit a claim.
**Validations:**

* Pool must be active.
* Claim amount ≤ pool’s coverage limit.
  **Effects:**
* Creates a new claim record.
* Starts the voting period.
  **Returns:** `(ok claim-id)`

---

### 4. `vote-on-claim(claim-id, approve)`

Allows pool stakers to vote on active claims.
**Validations:**

* Voting still open (`block-height < voting-end-height`).
* Staker must not have voted before.
* Claim must be in `PENDING` state.
  **Effects:**
* Updates `yes-votes` or `no-votes` based on vote.
* Records voter participation.
  **Returns:** `(ok true)`

---

## 🔐 Governance Logic (Simplified)

1. **Voting Weight:**
   Voting power is proportional to the stake amount in that pool.

2. **Voting Period:**
   Defined by `VOTING-PERIOD` (~24 hours in blocks).

3. **Decision Criteria:**

   * A minimum of `MIN-VOTES-REQUIRED` must be cast.
   * At least `70%` of votes must approve for the claim to be accepted.
   * Future extensions could automate claim status updates post-vote.

---

## 🧠 Possible Extensions

* 💸 **Premium Payment Functionality:** Allow insured users to pay for coverage.
* 🏦 **Reward Distribution:** Periodically distribute premiums or yields to stakers.
* 🤝 **DAO Enhancements:** Add proposal systems for updating pool parameters.
* 🔍 **Oracle Integration:** Use off-chain oracles for risk validation or claim assessment.
* 📈 **Tokenized Shares:** Issue fungible tokens to represent pool stake positions.

---

## ⚠️ Error Codes

| Code                       | Meaning                               |
| -------------------------- | ------------------------------------- |
| `ERR-UNAUTHORIZED`         | Caller not authorized for this action |
| `ERR-INVALID-AMOUNT`       | Amount parameter invalid              |
| `ERR-INSUFFICIENT-BALANCE` | Not enough funds or stake             |
| `ERR-POOL-NOT-FOUND`       | Pool does not exist                   |
| `ERR-CLAIM-NOT-FOUND`      | Claim does not exist                  |
| `ERR-INVALID-POOL-STATE`   | Pool not in valid operational state   |
| `ERR-ALREADY-VOTED`        | User already voted on this claim      |
| `ERR-VOTING-CLOSED`        | Claim voting period has ended         |
| `ERR-INSUFFICIENT-VOTES`   | Not enough participation in voting    |

---

## 🧪 Example Usage

### 1. Create a new pool

```clarity
(create-insurance-pool "DeFi Liquidity Pool" u100000 u5)
```

### 2. Submit a claim

```clarity
(submit-claim u1 u5000 "Smart contract exploit on liquidity vault")
```

### 3. Vote on a claim

```clarity
(vote-on-claim u1 true)
```

### 4. Unstake from pool

```clarity
(unstake-from-pool u1 u1000)
```

---

## 🧾 License

This contract is open-source under the **MIT License**.
Use freely with attribution to the original author.

---
