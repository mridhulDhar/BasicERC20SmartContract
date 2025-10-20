# MyToken - ERC20 Token Smart Contract

A Foundry-based Ethereum smart contract project implementing a custom ERC20 token with comprehensive testing suite.

## Overview

This project demonstrates a basic ERC20 token implementation using OpenZeppelin's battle-tested contracts. The token "Mridhul" (symbol: MRIDHUL) includes unlimited minting capabilities and follows the ERC20 standard for transfers, approvals, and allowances.

## Features

- **ERC20 Token Standard**: Full implementation using OpenZeppelin contracts v5.4.0
- **Public Minting**: Unrestricted minting function for token creation
- **Comprehensive Testing**: 6 test cases covering all major functionality

## Smart Contract Details

### MyToken.sol

The main contract inherits from OpenZeppelin's ERC20 implementation:

- **Token Name**: Mridhul
- **Token Symbol**: MRIDHUL
- **Decimals**: 18 (ERC20 default)
- **Initial Supply**: 0 (tokens must be minted)

**Key Functions**:
- `mint(address to, uint256 amount)`: Mint new tokens to any address (public access)
- Standard ERC20 functions: `transfer()`, `approve()`, `transferFrom()`, `balanceOf()`, etc.

## Getting Started


### Run Tests

```bash
# Run all tests
forge test

# Run with verbosity
forge test -vv

# Run with maximum verbosity
forge test -vvvv

```

### Test Coverage

The test suite includes:

1. **testMint()** - Validates token minting functionality
2. **testTransfer()** - Tests token transfers between accounts
3. **testApprove()** - Verifies approval mechanism
4. **testRevertWhen_TransferExceedsApproval()** - Tests approval limits
5. **testRevertWhen_TransferExceedsAllocatedToken()** - Tests insufficient balance handling
6. **testExpectEmit()** - Validates event emission

## Testing Framework

This project uses Foundry's testing framework with advanced features:

- **Cheatcodes**: `vm.prank()`, `vm.expectRevert()`, `vm.expectEmit()`


## Development

### Import Remappings

The project uses remappings for cleaner imports:

```
@openzeppelin/contracts/=node_modules/@openzeppelin/contracts
```

This allows:
```solidity
import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
```

## Dependencies

- **@openzeppelin/contracts** (v5.4.0) - Industry-standard smart contract library
- **forge-std** - Foundry standard testing library