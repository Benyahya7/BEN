# Mira - AI Restaurant Telegram Bot

A production-ready Telegram bot for a restaurant that handles menu Q&A, order intake with storage and receipts, and table reservations with storage and confirmation. Built with n8n workflow automation, Telegram Bot API, and n8n Data Tables for storage.

## Prerequisites

- **n8n Instance**: Running n8n version 1.0 or higher with Data Table feature enabled
- **Telegram Bot Token**: Valid bot token from @BotFather
- **Data Tables**: Three tables created in n8n Data Tables with specific schemas (see below)
- **AI Model**: Access to a Gemini-compatible model for the LangChain agent

## Data Table Schemas

### Menu Table
- `name` (string): Item name
- `sku` (string): Stock keeping unit identifier
- `price_usd` (number): Price in USD

Optional columns: `category`, `description`, `dietary_flags`, etc.

### Orders Table
- `order_id` (string): Unique order identifier
- `created_at` (datetime): Timestamp of order creation
- `customer_name` (string): Customer name
- `customer_phone` (string): Customer phone number
- `customer_chat_id` (string): Telegram chat ID
- `currency` (string): Currency code (e.g., USD)
- `items` (json): Array of ordered items with pricing
- `subtotal` (number): Subtotal amount
- `tax` (number): Tax amount
- `total` (number): Total amount
- `notes` (string): Special instructions
- `status` (string): Order status (e.g., completed)

### Reservations Table
- `reservation_id` (string): Unique reservation identifier
- `customer_name` (string): Customer name
- `customer_phone` (string): Customer phone number
- `customer_chat_id` (string): Telegram chat ID
- `reservation_date` (date/datetime): Reservation date
- `reservation_time` (string): Reservation time
- `guests` (number): Number of guests
- `special_requests` (string): Special requests
- `status` (string): Reservation status (e.g., confirmed)

## Configuration

### Tax Rate and Currency
The workflow uses a hardcoded tax rate of 10% and USD currency. To modify:
1. Update the `Build Order From Agent` function node to change the `taxRate` variable
2. Modify the `currency` field in the same node

### Telegram Credentials
- Both `Telegram Customer Messages` and `Telegram Send Message` nodes must use the same Telegram credential
- Ensure the bot token is valid and the bot is started in chat

## Key Features

### 1. Menu Q&A
- Answers questions about items, prices, and dietary info
- Uses Menu table as the source of truth
- Final message sent via classic Telegram Send Message

### 2. Order Placement
- Extracts items, quantities, customer info from user messages
- Matches items to Menu table for accurate pricing
- Handles mismatched items by marking with $0 price for review
- Calculates subtotal, tax (10%), and total
- Generates and sends receipt after successful order
- Stores order in Orders table

### 3. Reservation Booking
- Extracts date, time, guest count, and special requests
- Normalizes reservation details
- Assigns unique reservation ID
- Sends confirmation message
- Stores reservation in Reservations table

### 4. Reliability & Error Handling
- **Always Reply**: Ensures users always get a response via `Ensure Reply Text` function node
- **Storage Errors**: Uses `continueOnFail` to handle storage failures gracefully
- **Fallback Messages**: Provides default responses when agent output is sparse

## Node Descriptions

### Core Nodes
- `Telegram Customer Messages`: Trigger that receives messages from customers
- `Restaurant AI Agent`: LangChain agent that processes messages and identifies intent
- `Ensure Reply Text`: Guarantees a response exists before sending
- `Telegram Send Message`: Sends responses back to customers

### Order Processing Nodes
- `Switch - Order Path`: Routes order-related messages
- `Menu Data (Main)`: Retrieves menu information
- `Build Order From Agent`: Prices items and creates order object
- `Orders Storage Tool`: Saves order to database
- `Generate Receipt Text`: Creates receipt message
- `Build Order Confirmation Message`: Prepares success message

### Reservation Processing Nodes
- `Switch - Reservation Path`: Routes reservation-related messages
- `Build Reservation From Agent`: Normalizes reservation details
- `Reservations Storage Tool`: Saves reservation to database
- `Build Reservation Confirmation Message`: Prepares confirmation

### Error Handling Nodes
- `If Order Error`: Checks for order storage failures
- `If Reservation Error`: Checks for reservation storage failures
- `Build Order Error Message`: Creates order error response
- `Build Reservation Error Message`: Creates reservation error response

## Testing

### Conversation Test
Send "Hi" or "What's the price of Margherita Pizza?" to test basic Q&A

### Order Happy Path
Message: "1 Margherita Pizza, 2 Chicken Curry. Name John, +1 555... note: no onions."
Expected: Receipt generation and row in Orders table

### Order Error Path
Temporarily break a required field in the Orders table to verify error handling

### Reservation Happy Path
Message: "Table for 4 tomorrow 7:30pm under Sarah"
Expected: Confirmation message and row in Reservations table

### Reservation Error Path
Break input validation to confirm graceful error handling

## Troubleshooting

1. **No Response**: Check that `Ensure Reply Text` is properly configured and `Telegram Send Message` credentials are valid
2. **Order Issues**: Verify Menu table has correct schema and items match expected names
3. **Storage Failures**: Check Data Table IDs in storage nodes and column mappings
4. **AI Misunderstanding**: Review and refine the agent prompt in `Restaurant AI Agent`

## Optional Enhancements (v5)

- Manual mapping in storage tools instead of auto-conversion
- Post-agent parser function node to normalize agent output
- Fuzzy matching for menu items with Levenshtein distance
- Parameterized tax rate and currency in configuration node