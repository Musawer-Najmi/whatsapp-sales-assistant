# High-level design: AI sales assistant on messaging

A generic design you can adapt to any business that sells through chat.

## Generic pattern

```mermaid
flowchart LR
  A["Incoming message"] --> B["Gather context"]
  B --> C["AI drafts reply"]
  C --> D{"Safe to send?"}
  D -->|"Yes"| E["Send"]
  D -->|"No"| F["Staff approve or reject"]
  F -->|"Approve"| E
  E --> G["Log"]
```

## System context

```mermaid
flowchart LR
  Customer["Customer"] <--> WA["WhatsApp Business API"]
  WA <--> Bot["Assistant workflows"]
  Bot <--> AI["Claude"]
  Bot <--> Shop["Online store (Shopify)"]
  Bot --> ERP["ERP (Odoo)"]
  Bot <--> TG["Staff chat (Telegram)"]
  Bot <--> Store["Chat log and state"]
```

## Components

| Component | Responsibility |
| --- | --- |
| Customer messaging assistant | Receives events, drafts and sends replies, handles receipts and orders |
| Staff approval and command router | Turns staff taps and replies into actions |
| Delayed re-check relay | Waits, then asks the assistant to look again |
| Template registration utility | One-off setup of message templates |
| Past order analysis utility | One-off job that builds a reference table from order history |

## Flow 1: intake and routing

```mermaid
flowchart TD
  A["Event: customer, staff or platform"] --> B["Normalise the event"]
  B --> C["Save and read chat log"]
  C --> D{"Event type"}
  D -->|"Staff lesson or reference data"| E["Store and stop"]
  D -->|"On or off command"| F["Switch automatic replies"]
  D -->|"Payment decision"| G["Create order if approved"]
  D -->|"Staff answer"| H["Draft reply using the answer"]
  D -->|"Duplicate, old or switched off"| I["No reply"]
  D -->|"Customer still typing or staff active"| J["Wait, then check again"]
  D -->|"Expected payment receipt"| K["Receipt flow"]
  D -->|"Platform quality notice"| L["Alert staff"]
  D -->|"Anything else"| H
```

## Flow 2: reply drafting

```mermaid
flowchart TD
  A["Message needs a reply"] --> B{"Photo attached?"}
  B -->|"Yes"| C["AI ranks matching products"]
  B -->|"No"| D["Look up orders, products and production stage"]
  C --> D
  D --> E["AI drafts a structured reply"]
  E --> F["Safety checks: content, language, confidence, repeats, staff activity"]
  F --> G{"Outcome"}
  G -->|"No reply needed"| H["Log and stop"]
  G -->|"Unreadable output"| I["Hand over to staff"]
  G -->|"Safe"| J["Send and log"]
  G -->|"Needs review"| K["Draft card with send and reject"]
  J -->|"Send fails"| K
```

Alongside the reply, the assistant can add a note to the matching order, create an order whose payment is already confirmed, or schedule a re-check.

## Flow 3: payment receipt

```mermaid
flowchart TD
  A["Receipt received"] --> B["Card to staff: did the money arrive?"]
  A --> C["AI reads the amount and tells staff"]
  B -->|"Confirmed"| D{"Order waiting?"}
  B -->|"Rejected"| E["Stop"]
  D -->|"Yes"| F["Create the order"]
  D -->|"No, open unpaid order"| G["Add payment note, ask staff to update it"]
  D -->|"No order at all"| H["Build the order from the chat"]
```

## Flow 4: order creation

```mermaid
flowchart TD
  A["Order requested"] --> B["Check products and recent orders"]
  B --> C{"Duplicate, missing or unavailable item?"}
  C -->|"Yes"| D["Send error to staff for correction"]
  C -->|"No"| E["Create draft, then complete it"]
  E -->|"Success"| F["Confirm to customer and staff"]
  E -->|"Failure"| D
```

## Flow 5: staff approval router

```mermaid
flowchart TD
  A["Staff message or button"] --> B{"Authorised?"}
  B -->|"No"| C["Stop"]
  B -->|"Yes"| D{"What is it?"}
  D -->|"Draft send or reject"| E["Validate, send, report, log"]
  D -->|"Reply to a card"| F["Assistant composes the answer"]
  D -->|"Payment or receipt button"| G["Check not already handled, then act"]
  D -->|"Order or production command"| H["Call the matching workflow"]
  D -->|"Free text"| I["Internal AI assistant"]
  D -->|"Learning or correction"| J["Save or skip the rule"]
```

## Flow 6: supporting jobs

```mermaid
flowchart LR
  S["Schedule or manual request"] --> A["AI activity summary to owner"]
  S --> B["Refresh product catalogue cache"]
  S --> C["AI proposes rules, owner accepts or skips"]
  S --> D["Back up learned knowledge, without chats"]
  R["Delayed re-check"] --> W["Wait"] --> X["Call the assistant again"]
```

**One-off utilities:** template registration builds a message template and submits it. Past order analysis pages through order history with retries, summarises chosen options and hands the table to the assistant.

## Design decisions

- **Human approval:** unsafe drafts, payment confirmation and new rules need a person.
- **Failure handling:** AI calls time out, failed sends and order errors reach staff, duplicate messages, taps and orders are blocked.
- **State:** chat log, pending orders, seen-message markers, learned knowledge and catalogue cache.
