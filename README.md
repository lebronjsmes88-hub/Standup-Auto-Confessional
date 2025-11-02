# Standup-Auto-Confessional

Generates honest-but-career-safe daily updates from commit dust.

## Overview

Standup-Auto-Confessional is a blockchain-based system built on the Stacks blockchain using Clarity smart contracts. It transforms the chaotic reality of software development into polished, professional updates suitable for daily standups. The system takes raw development activities—panic-driven patches, vague blockers, and last-minute fixes—and converts them into strategic initiatives and crisp, actionable updates.

## Architecture

The system consists of two core smart contracts that work independently to process and transform development updates:

### 1. Excuse Normalizer Contract
Transforms panic-driven patches into strategic initiatives. This contract takes raw, unfiltered commit messages and development activities, then normalizes them into professional, stakeholder-friendly language that maintains honesty while preserving career prospects.

**Key Features:**
- Raw input processing for commit messages and work descriptions
- Strategic transformation engine that reframes work appropriately
- Update history tracking with immutable blockchain storage
- User-specific update management
- Configurable transformation parameters

### 2. Blocker Alchemist Contract
Turns vague impediments into crisp, Jira-shaped atoms. This contract specializes in converting unclear obstacles and blockers into well-defined, actionable items that can be tracked and resolved systematically.

**Key Features:**
- Blocker submission and processing
- Severity classification (low, medium, high, critical)
- Status tracking (open, in-progress, resolved, blocked)
- Blockchain-based blocker resolution history
- User accountability through principal tracking

## Technical Stack

- **Blockchain:** Stacks
- **Smart Contract Language:** Clarity
- **Development Tool:** Clarinet
- **Testing Framework:** Vitest

## Project Structure

```
Standup-Auto-Confessional/
├── contracts/
│   ├── excuse-normalizer.clar
│   └── blocker-alchemist.clar
├── tests/
│   ├── excuse-normalizer.test.ts
│   └── blocker-alchemist.test.ts
├── settings/
│   ├── Devnet.toml
│   ├── Testnet.toml
│   └── Mainnet.toml
├── Clarinet.toml
├── package.json
└── README.md
```

## Getting Started

### Prerequisites

- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Node.js and npm (for testing)
- Basic understanding of Clarity and smart contracts

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd Standup-Auto-Confessional
```

2. Install dependencies:
```bash
npm install
```

3. Run syntax check:
```bash
clarinet check
```

4. Run tests:
```bash
npm test
```

## Usage

### Excuse Normalizer

Submit a raw update that needs professional transformation:

```clarity
(contract-call? .excuse-normalizer submit-update 
  "Fixed that thing that broke production last night" 
  u1)
```

Retrieve your transformed updates:

```clarity
(contract-call? .excuse-normalizer get-user-update tx-sender u0)
```

### Blocker Alchemist

Submit a vague blocker for transformation:

```clarity
(contract-call? .blocker-alchemist submit-blocker 
  "Something's not working with the API" 
  u2)
```

Update blocker status:

```clarity
(contract-call? .blocker-alchemist update-blocker-status u1 u1)
```

Resolve a blocker with details:

```clarity
(contract-call? .blocker-alchemist resolve-blocker u1 
  "Identified root cause: API timeout configuration")
```

## Contract Details

### Excuse Normalizer
- **Errors:** err-unauthorized, err-invalid-input, err-not-found, err-already-exists
- **Data Storage:** Maps for updates, counters for tracking
- **Public Functions:** submit-update, get-user-update, get-update-count

### Blocker Alchemist
- **Severity Levels:** 0=low, 1=medium, 2=high, 3=critical
- **Status Types:** 0=open, 1=in-progress, 2=resolved, 3=blocked
- **Public Functions:** submit-blocker, update-blocker-status, resolve-blocker, get-blocker-details

## Development

### Running Tests

```bash
clarinet test
```

or with npm:

```bash
npm test
```

### Checking Contract Syntax

```bash
clarinet check
```

### Deploying

Configure your deployment settings in `settings/Testnet.toml` or `settings/Mainnet.toml`, then deploy using Clarinet:

```bash
clarinet deploy --testnet
```

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## Security Considerations

- All updates and blockers are publicly visible on the blockchain
- No sensitive data should be stored in raw form
- Contract functions validate input parameters to prevent abuse
- Principal-based access control ensures users can only modify their own data

## License

MIT License - See LICENSE file for details

## Support

For issues, questions, or contributions, please open an issue on the GitHub repository.

## Roadmap

- [ ] Enhanced transformation algorithms
- [ ] Integration with popular project management tools
- [ ] Analytics dashboard for update patterns
- [ ] Team-wide aggregation features
- [ ] Machine learning-based suggestion improvements

---

**Note:** This is a development tool designed to help teams communicate more effectively. Always ensure your updates accurately represent your work while maintaining professional standards.
