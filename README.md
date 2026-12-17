# WhatsApp sales assistant

General overview of an n8n automation built for a made-to-order fashion retailer. Workflow files and business details are private.

**[High-level design and flow diagrams](HLD.md)**

## The commercial task

Customers ask about price, model, size, returns and order status at any hour, in several languages, often with just a photo.

## What the automation does

- Replies in Turkish, English, Arabic or Russian
- Finds the product from a photo, code or budget
- Waits for a burst of messages to finish, then sends one combined answer
- Creates the online store order and reads payment receipts

## Where people stay in control

- Uncertain cases go to the team in Telegram, to send or reject
- Rules check each AI draft before it reaches a customer
- The assistant stays quiet while staff are talking to the customer

## Tools

n8n, Claude API, WhatsApp Business API, Shopify, Odoo, Telegram

---
Part of [my AI Forward Deployed Engineer profile](https://github.com/Musawer-Najmi).
