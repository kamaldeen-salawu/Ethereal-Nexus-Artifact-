# Ethereal Nexus Artifact Contract

A Clarity smart contract for managing mystical digital artifacts with built-in marketplace functionality on the Stacks blockchain.

## Overview

The Ethereal Nexus Artifact Contract enables users to create, own, and trade unique digital relics within a decentralized ecosystem. Each relic is represented as a non-fungible token with customizable metadata and transferability settings.

## Features

- **Relic Manifestation**: Create unique digital artifacts with custom chronicles (metadata)
- **Sovereignty Management**: Transfer ownership of relics between users
- **Nexus Bazaar**: Built-in marketplace for trading relics
- **Fee Collection**: Configurable platform fees on all transactions
- **Access Control**: Administrative functions for contract governance

## Core Functions

### Public Functions

#### `manifest-relic`
```clarity
(manifest-relic (chronicle (string-ascii 256)) (conveyable bool))
```
Creates a new ethereal relic with specified metadata and transferability setting.
- **Parameters**: 
  - `chronicle`: Metadata string (max 256 characters)
  - `conveyable`: Whether the relic can be transferred
- **Returns**: Unique relic identifier

#### `convey-relic`
```clarity
(convey-relic (relic-identifier uint) (beneficiary principal))
```
Transfers relic ownership to another user (only if relic is conveyable).

#### `exhibit-relic`
```clarity
(exhibit-relic (relic-identifier uint) (valuation uint))
```
Lists a relic for sale in the nexus bazaar at specified price.

#### `withdraw-exhibition`
```clarity
(withdraw-exhibition (relic-identifier uint))
```
Removes a relic from the marketplace.

#### `acquire-relic`
```clarity
(acquire-relic (relic-identifier uint))
```
Purchases a listed relic from the bazaar. Automatically transfers STX to seller and platform fee to contract owner.

### Read-Only Functions

#### `retrieve-relic`
Returns detailed information about a specific relic including owner, metadata, and creation block.

#### `retrieve-exhibition`
Returns marketplace listing information for a relic.

#### `retrieve-custodian-inventory`
Returns the total number of relics owned by a specific user.

#### `retrieve-sovereign`
Returns the current owner of a specific relic.

## Administrative Functions

### `configure-nexus-tribute`
Allows the arcane overseer to modify the platform fee (maximum 10%).

### `transfer-arcane-dominion`
Transfers contract ownership to a new principal.

## Error Codes

| Code | Error | Description |
|------|-------|-------------|
| u100 | `ERR-FORBIDDEN-INCANTATION` | Unauthorized action |
| u101 | `ERR-RELIC-VANISHED` | Relic not found |
| u102 | `ERR-DEPLETED-ESSENCE` | Insufficient balance |
| u103 | `ERR-CORRUPTED-VALUATION` | Invalid price |
| u104 | `ERR-ALREADY-EXHIBITED` | Relic already listed |
| u105 | `ERR-NOT-EXHIBITED` | Relic not listed |
| u106 | `ERR-MALFORMED-INSCRIPTION` | Invalid parameters |
| u107 | `ERR-SELF-CONVEYANCE` | Cannot transfer to self |
| u108 | `ERR-TAINTED-CHRONICLE` | Invalid metadata |

## Data Structures

### Ethereal Relics
```clarity
{
    sovereign: principal,        // Current owner
    chronicle: (string-ascii 256), // Metadata
    forged-at: uint,            // Creation block height
    conveyable: bool            // Transfer permission
}
```

### Nexus Bazaar
```clarity
{
    valuation: uint,            // Sale price in microSTX
    merchant: principal,        // Seller address
    exhibited: bool            // Listing status
}
```

## Usage Example

```clarity
;; Manifest a new relic
(contract-call? .ethereal-nexus manifest-relic "Ancient Sword of Power" true)

;; List it for sale (1 STX = 1,000,000 microSTX)
(contract-call? .ethereal-nexus exhibit-relic u1 u1000000)

;; Purchase the relic
(contract-call? .ethereal-nexus acquire-relic u1)
```

## Fee Structure

- Default platform fee: 2.5% of transaction value
- Fees are collected in STX and transferred to the arcane overseer
- Maximum fee cap: 10%

## Security Considerations

- Only relic owners can transfer or list their relics
- Relics must be marked as `conveyable` to be transferred
- All price validations prevent zero or negative values
- Administrative functions restricted to contract owner
- Self-transfers are blocked

## Deployment

Deploy this contract to the Stacks blockchain using the Stacks CLI or compatible development tools. The deploying address becomes the initial arcane overseer with administrative privileges.