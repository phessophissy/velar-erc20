# VELAR Token (ERC20)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Solidity](https://img.shields.io/badge/Solidity-0.8.20-blue.svg)](https://soliditylang.org/)

The official VELAR ERC20 token contract deployed on Ethereum.

## Token Details

| Property | Value |
|----------|-------|
| **Name** | Velar |
| **Symbol** | VELAR |
| **Decimals** | 6 |
| **Total Supply** | 1,000,000,000 (1 Billion) |
| **Initial Recipient** | `0x4624CAEBd4F446580aFCF290c2DbaF046F4f0187` |

## Contract Overview

The VELAR token is a standard ERC20 token built using OpenZeppelin's battle-tested contracts (v5.0.0). It includes:

- Standard ERC20 functionality (transfer, approve, transferFrom)
- ERC20Metadata extension (name, symbol, decimals)
- Fixed supply minted at deployment

## Technical Details

- **Solidity Version**: ^0.8.20
- **OpenZeppelin Version**: 5.0.0
- **License**: MIT

## Security

The contract uses OpenZeppelin's audited ERC20 implementation with:
- Safe math operations (built into Solidity 0.8+)
- Custom errors for gas-efficient reverts (ERC-6093)
- No mint/burn functions exposed after initial deployment

## Verification

To verify the contract on Etherscan:

1. Flatten the contract (already flattened in `Velar.sol`)
2. Use Solidity compiler version 0.8.20
3. Enable optimization if used during deployment
4. Verify with the constructor arguments (none required)

## Links

- [Velar Protocol](https://velar.com/)
- [Twitter](https://twitter.com/VelarBTC)
- [Discord](https://discord.com/invite/velarbtc)
- [Telegram](https://t.me/velarofficial)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
