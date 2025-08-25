# 🎟️ Decentralized Event Ticketing Platform

A blockchain-based event ticketing system built on the **Stacks blockchain** using **Clarity smart contracts**. This platform enables secure, transparent, and decentralized ticket sales with features like refunds, revenue tracking, and fraud prevention.

## 🌟 Features

### Core Functionality

- **Event Creation**: Organizers can create events with customizable parameters
- **Ticket Sales**: Secure ticket purchasing with STX cryptocurrency
- **Ticket Validation**: Smart contract-based ticket verification system
- **Refund System**: Time-based refund mechanism for purchased tickets
- **Revenue Tracking**: Real-time revenue analytics for event organizers
- **Platform Fees**: Configurable platform fee structure

### Security & Transparency

- **Immutable Records**: All transactions recorded on Stacks blockchain
- **Fraud Prevention**: Smart contract validation prevents double-spending and fake tickets
- **Ownership Verification**: Cryptographic proof of ticket ownership
- **Transparent Pricing**: All fees and prices visible on-chain

## 🏗️ Architecture

### Smart Contract Structure

```
contracts/
└── event-ticketing.clar    # Main smart contract
```

### Key Components

- **Events Management**: Create and manage event details
- **Ticket System**: Purchase, validate, and manage tickets
- **User Profiles**: Track user ticket history and organizer revenue
- **Fee Management**: Platform fee configuration and collection

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18 or higher)
- **Clarinet** (Stacks development environment)
- **Git**

### Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/TheSoftNode/Decentralised-Event-Ticketing-Platform.git
   cd Decentralised-Event-Ticketing-Platform/event-ticketing-platform
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Verify Clarinet installation**
   ```bash
   clarinet --version
   ```

### Development Setup

1. **Start local devnet**

   ```bash
   clarinet devnet start
   ```

2. **Run tests**

   ```bash
   npm test
   ```

3. **Run tests with coverage**

   ```bash
   npm run test:report
   ```

4. **Watch mode for development**
   ```bash
   npm run test:watch
   ```

## 📋 Smart Contract API

### Read-Only Functions

#### `get-event (event-id uint)`

Retrieves event details by ID.

**Returns**: Event object with all details or `none`

#### `get-ticket (ticket-id uint)`

Retrieves ticket information by ID.

**Returns**: Ticket object with ownership and status details

#### `get-user-tickets (user principal)`

Gets all tickets owned by a specific user.

**Returns**: List of ticket IDs owned by the user

#### `get-organizer-revenue (organizer principal)`

Retrieves revenue statistics for an event organizer.

**Returns**: Revenue data including total earnings and pending withdrawals

#### `calculate-platform-fee (amount uint)`

Calculates platform fee for a given ticket price.

**Returns**: Fee amount in microSTX

### Public Functions

#### `create-event`

Creates a new event with specified parameters.

**Parameters**:

- `name`: Event name (max 100 characters)
- `description`: Event description (max 500 characters)
- `venue`: Event venue (max 100 characters)
- `date`: Event date (block height)
- `total-tickets`: Maximum number of tickets
- `ticket-price`: Price per ticket in microSTX
- `refund-window`: Refund period in blocks
- `category`: Event category (max 50 characters)

**Returns**: Success with event ID or error

#### `purchase-ticket (event-id uint)`

Purchase a ticket for a specific event.

**Parameters**:

- `event-id`: ID of the event

**Returns**: Success with ticket ID or error

#### `validate-ticket (ticket-id uint)`

Validates a ticket (organizer only).

**Parameters**:

- `ticket-id`: ID of the ticket to validate

**Returns**: Success or error

#### `refund-ticket (ticket-id uint)`

Request refund for a purchased ticket.

**Parameters**:

- `ticket-id`: ID of the ticket to refund

**Returns**: Success or error

### Administrative Functions

#### `update-platform-fee (new-fee uint)`

Updates platform fee percentage (contract owner only).

#### `update-min-ticket-price (new-price uint)`

Updates minimum ticket price (contract owner only).

## 🧪 Testing

The project uses **Vitest** with Clarinet SDK for comprehensive testing.

### Test Structure

```
tests/
└── event-ticketing.test.ts    # Test suite
```

### Running Tests

```bash
# Run all tests
npm test

# Run tests with coverage and cost analysis
npm run test:report

# Watch mode for development
npm run test:watch
```

### Test Coverage

- Event creation and management
- Ticket purchasing and validation
- Refund functionality
- Error handling and edge cases
- Revenue tracking
- Access control

## 🌐 Deployment

### Local Development

```bash
# Start local devnet
clarinet devnet start

# Deploy to devnet
clarinet devnet deploy
```

### Testnet Deployment

```bash
# Deploy to testnet
clarinet deployment deploy --network testnet
```

### Mainnet Deployment

```bash
# Deploy to mainnet
clarinet deployment deploy --network mainnet
```

## 💰 Economic Model

### Platform Fees

- **Default Fee**: 5% of ticket price
- **Configurable**: Contract owner can adjust fees
- **Transparent**: All fees visible on-chain

### Revenue Distribution

- **Organizer**: Receives ticket sales minus platform fees
- **Platform**: Collects configurable percentage fee
- **Refunds**: Processed automatically through smart contract

### Pricing Structure

- **Minimum Ticket Price**: 1 STX (configurable)
- **Maximum Refund Window**: 14 days (configurable)
- **Currency**: STX (Stacks native token)

## 🔒 Security Features

### Smart Contract Security

- **Access Control**: Role-based permissions
- **Input Validation**: Comprehensive parameter checking
- **Overflow Protection**: Safe arithmetic operations
- **Reentrancy Prevention**: Secure state management

### Anti-Fraud Measures

- **Unique Ticket IDs**: Prevents duplication
- **Ownership Tracking**: Immutable ownership records
- **Validation System**: Cryptographic ticket verification
- **Time-based Controls**: Refund and event windows

## 🛠️ Configuration

### Network Settings

```toml
# Devnet configuration in settings/Devnet.toml
[network]
name = "devnet"
deployment_fee_rate = 10

# Multiple pre-funded accounts for testing
[accounts.deployer]
balance = 100_000_000_000_000
```

### Smart Contract Configuration

```clarity
;; Platform settings
(define-data-var platform-fee-percent uint u5)     ;; 5%
(define-data-var min-ticket-price uint u1000000)   ;; 1 STX
(define-data-var max-refund-window uint u1209600)  ;; 14 days
```

## 📚 Error Codes

| Code | Constant                 | Description                     |
| ---- | ------------------------ | ------------------------------- |
| u1   | ERR-NOT-AUTHORIZED       | User lacks required permissions |
| u2   | ERR-EVENT-NOT-FOUND      | Event does not exist            |
| u3   | ERR-SOLD-OUT             | No tickets available            |
| u4   | ERR-TICKET-NOT-FOUND     | Ticket does not exist           |
| u5   | ERR-INVALID-PRICE        | Invalid price parameters        |
| u6   | ERR-EVENT-EXPIRED        | Event is no longer active       |
| u7   | ERR-INSUFFICIENT-FUNDS   | Insufficient STX balance        |
| u8   | ERR-ALREADY-EXISTS       | Resource already exists         |
| u9   | ERR-TRANSFER-NOT-ALLOWED | Transfer not permitted          |
| u10  | ERR-TICKET-USED          | Ticket already used/refunded    |
| u11  | ERR-REFUND-WINDOW-CLOSED | Refund period expired           |

## 🤝 Contributing

We welcome contributions to improve the platform!

### Development Process

1. Fork the repository
2. Create a feature branch
3. Write tests for new functionality
4. Ensure all tests pass
5. Submit a pull request

### Code Standards

- Follow Clarity best practices
- Write comprehensive tests
- Document public functions
- Use meaningful variable names

## 📄 License

This project is licensed under the **ISC License**.

## 🔗 Links

- **Stacks Documentation**: [docs.stacks.co](https://docs.stacks.co)
- **Clarinet Documentation**: [docs.hiro.so/stacks/clarinet](https://docs.hiro.so/stacks/clarinet)
- **Clarity Language**: [clarity-lang.org](https://clarity-lang.org)

## 👥 Team

Built by **ONYEBUCHI** as part of the **CODE4STX** initiative.

---

**Built with ❤️ on Stacks Blockchain**
