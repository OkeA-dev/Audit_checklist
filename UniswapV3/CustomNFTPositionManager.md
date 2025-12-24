# Custom NFT Position Manager Audit Checklist

> **Purpose:** Checklist for auditing custom NFT position managers in correlation with Uniswap's NFTPositionManager standard (SFPM).

---

## Threat Model to Audit SFPM

### 1. Uncollected Fees Must Be Calculated BEFORE Liquidity Operations

- [ ] When liquidity is added or removed, uncollected fees are properly calculated **BEFORE** the operation

**Why it matters:**
- Fees accrue based on the **OLD** liquidity amount before modification
- If you update liquidity first, then calculate fees, you'll use the wrong base amount
- This can lead to users losing accumulated fees or protocol accounting errors

---

### 2. The Zero-Burn Trick for Fee Updates

- [ ] Implementation uses `burn(0)` to trigger fee growth snapshot updates

**Why it matters:**
- Calling `burn(0)` triggers the pool to update fee growth snapshots without removing liquidity
- Without this, you'd collect stale fee data
- Custom implementations often miss this and users can't collect fees without decreasing liquidity

---

### 3. Rounding Down Tolerance in Collect

- [ ] Collect function handles rounding differences correctly (uses actual amounts, not expected)

**Why it matters:**
- The core pool may return slightly less due to rounding down
- If you subtract `amount0` (actual) instead of `amount0Collect` (expected), accounting gets permanently broken
- The comment explicitly warns about this: *"sometimes there will be a few less wei than expected"*

---

### 4. Pool ID Caching System

- [ ] Implementation uses efficient pool ID storage (80-bit pool ID vs full address)

**Why it matters:**
- Storing pool addresses directly in each position is expensive (20 bytes)
- Using an 80-bit pool ID saves significant storage costs
- Custom implementations that store full pool keys in positions will be much more expensive

---

### 5. Position Must Be Fully Cleared Before Burning

- [ ] Users must fully withdraw liquidity **AND** collect all fees before burning NFT

**Why it matters:**
- Users must fully withdraw liquidity AND collect all fees before burning
- Prevents accidental loss of funds
- Custom implementations that allow burning with remaining balances will trap user funds

---

### 6. Operator Packing with Nonce

- [ ] Operator is stored efficiently (packed with nonce in position struct)

**Why it matters:**
- This is a deliberate storage optimization
- `operator` is stored in the position struct, not using the standard ERC721 approval mapping
- The `_approve` function is overridden to write to the position struct
- This saves gas but requires careful implementation

---

### 7. Token ID Validity Check

- [ ] Token validity is checked efficiently (poolId == 0 indicates invalid/burned token)

**Why it matters:**
- Since `_nextId` starts at 1 and increments, `poolId == 0` indicates an invalid/burned token
- This is more gas-efficient than checking `_exists(tokenId)`
- Custom implementations must ensure their validity checks are sound

---

### 8. Slippage Protection in Decrease Liquidity

- [ ] Decrease liquidity includes slippage protection (minimum amounts check)

**Why it matters:**
- Price can move between transaction submission and execution
- Without this check, users could get far less value than expected
- The check happens **AFTER** the burn but **BEFORE** updating position state (though state changes are reverted on failure)

---

### 9. Recipient Address Zero Handling

- [ ] Collect function properly handles `recipient = address(0)`

**Why it matters:**
- Allows collecting fees back to the position manager contract
- Useful for certain contract-to-contract interactions
- Custom implementations should consider whether they want this behavior

---

### 10. No Deadline Check in Collect

- [ ] Deadline checks are applied consistently based on operation risk

**Why it matters:**
- Collecting fees doesn't have price risk (you're just withdrawing owed tokens)
- Mint/increase/decrease operations **do** have price risk from slippage
- Custom implementations should apply deadline checks consistently based on risk

---

## Quick Reference Summary

| Check                  | Risk Level | Category         |
| ---------------------- | ---------- | ---------------- |
| Fee calculation timing | 🔴 High     | Accounting       |
| Zero-burn trick        | 🔴 High     | Fee Collection   |
| Rounding tolerance     | 🔴 High     | Accounting       |
| Pool ID caching        | 🟡 Medium   | Gas Optimization |
| Clear before burn      | 🔴 High     | Fund Safety      |
| Operator packing       | 🟡 Medium   | Gas Optimization |
| Token ID validity      | 🟡 Medium   | Security         |
| Slippage protection    | 🔴 High     | User Protection  |
| Address zero handling  | 🟡 Medium   | Functionality    |
| Deadline consistency   | 🟡 Medium   | Security         |
