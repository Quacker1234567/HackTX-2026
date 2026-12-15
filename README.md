# Flow

**See the impact of your spending before you pay.**

Flow combines a visual budgeting app with an ESP32 smart wallet to help users follow through on their spending goals. Built at **HackTX 2026**, it uses Capital One’s Nessie API to connect mock banking activity with a physical purchase experience.

[View our project on Devpost](https://devpost.com/software/cash-flow-yf3q2l)

## Inspiration

Setting a budget is easy. Sticking to it when friends want to go out is harder.

That experience inspired us to bring budgeting into the moment of purchase. Flow makes the consequences visible before a transaction happens, giving users a chance to reconsider.

## What it does

### A visual budgeting app

- Generates category budgets from spending history, available funds, bills, and savings goals.
- Shows remaining balances through animated budget bars.
- Supports multiple savings goals and adjustable spending reductions across categories.
- Highlights spending patterns and provides searchable transaction history.

### A connected physical wallet

An ESP32-powered display brings the budget off the phone and into the purchase experience.

1. Tap a configured NFC card to preview a purchase.
2. See how the purchase would affect the category’s remaining budget.
3. Hold the button to confirm.
4. Flow checks the budget and creates an approved purchase in the Nessie sandbox.
5. The wallet receives the updated balance and shows a happy face. Over-budget attempts show a sad face without creating a purchase.

The prototype uses mock banking data and sandbox transactions; no real money moves.

## How we built it

| Component | Technology |
| --- | --- |
| Mobile app | React Native, Expo, TypeScript |
| Backend | Node.js |
| Banking data and transactions | Capital One Nessie API |
| Authentication and device communication | Firebase Authentication and Realtime Database |
| Hardware | ESP32, display, NFC reader/cards, button, and buzzer |

Nessie supplies sample customers, checking and savings accounts, merchants, purchases, deposits, and bills. Flow turns that information into budgets and spending insights.

Firebase carries purchase confirmations from the wallet to the app and sends updated budgets and transaction feedback back to the device.

## What we learned

This was our first hardware project. We worked through limited components, wiring and display problems, and the challenge of keeping the device and app synchronized throughout a transaction.

Our biggest accomplishment was connecting the complete experience: a physical confirmation, a recorded sandbox purchase, an updated app budget, and feedback on the wallet.

## What’s next

We want to shrink the hardware into a practical wallet-sized device, expand banking integrations, and explore an emergency override for exceptional purchases.

## Explore the repository

- `mobile/` — Expo app and budgeting interface
- `backend/` — Nessie integration and transaction handling
- `hardware/` — ESP32 firmware and Firebase device rules
- `docs/` — setup guides, architecture, and demo documentation

## Run the project

See the [setup guide](docs/setup.md) for Expo Go, backend configuration, and Android builds, and the [hardware guide](docs/firebase-wallet.md) for connecting the ESP32 wallet.
