# Jumia Seller Order Alert & Notification

Never miss a new Jumia order again.

This workflow automatically polls the Jumia Vendor API for newly created
orders, filters out orders that have already been processed, formats a
readable order summary, sends instant notifications to Telegram and
WhatsApp, and records every processed order to prevent duplicate alerts.
It is designed as a lightweight notification layer that can later be
extended into a complete fulfillment automation.

Built for sellers who want immediate visibility into new orders without
constantly checking the Jumia Seller Center.

------------------------------------------------------------------------

## Features

-   Automatically retrieves an access token from the Jumia Vendor API
-   Fetches recent orders
-   Normalizes the Jumia response into a clean data model
-   Prevents duplicate notifications using an n8n Data Table
-   Sends beautifully formatted Telegram notifications
-   Sends WhatsApp notifications
-   Stores processed orders for idempotency
-   Includes retry logic on Jumia API requests
-   Supports both manual execution and scheduled polling (every 5
    minutes by default)

------------------------------------------------------------------------

## Workflow

``` text
Schedule Trigger
        │
        ▼
Get Jumia Access Token
        │
        ▼
Fetch Recent Orders
        │
        ▼
Normalize Orders
        │
        ▼
Check if Order Already Processed
        │
        ▼
Format Notification
        │
        ├────────► Telegram
        │
        └────────► WhatsApp
                    │
                    ▼
          Save Processed Order
```

------------------------------------------------------------------------

## Requirements

Before using this workflow, you'll need:

-   n8n
-   Jumia Vendor API credentials
-   Telegram Bot
-   WhatsApp Cloud API
-   n8n Data Tables enabled

------------------------------------------------------------------------

## Setup

### 1. Configure Jumia API

Replace:

``` text
REPLACE_WITH_JUMIA_CLIENT_ID
```

``` text
REPLACE_WITH_JUMIA_REFRESH_TOKEN
```

``` text
REPLACE_WITH_SELLER_ID
```

with your own Jumia Vendor API credentials.

### 2. Configure Telegram

Replace:

``` text
REPLACE_WITH_TELEGRAM_CHAT_ID
```

Authenticate the Telegram node using your Telegram Bot credentials.

### 3. Configure WhatsApp

Replace:

``` text
REPLACE_WITH_WHATSAPP_PHONE_NUMBER_ID
```

``` text
REPLACE_WITH_SELLER_WHATSAPP_NUMBER
```

Authenticate the WhatsApp node using your Meta Cloud API credentials.

### 4. Create the Data Table

Create a Data Table named:

``` text
jumia_processed_orders
```

with the following fields:

  Field         Type
  ------------- --------
  seller_id     String
  marketplace   String
  order_id      String
  status        String
  first_seen    String
  notified_at   String
  raw_payload   String

This table is used to ensure each order is processed only once.

------------------------------------------------------------------------

## Notification Example

``` text
New Jumia Order

Order: 123456789
Status: pending

Customer: John Doe

Total: ₦45,000

Items: 2

Shipping City: Lagos

Please prepare this order for fulfillment.
```

------------------------------------------------------------------------

## Scheduling

The workflow includes a Schedule Trigger configured to poll Jumia every
**5 minutes**.

It is disabled by default so you can safely configure the workflow
before activating it.

You can change the polling interval to suit your business needs.

------------------------------------------------------------------------

## Duplicate Protection

Every processed order is recorded in the Data Table.

If the workflow encounters the same order again, it is skipped
automatically, preventing duplicate Telegram and WhatsApp notifications.

------------------------------------------------------------------------

## Error Handling

The workflow includes retry logic for Jumia API requests:

-   3 retry attempts
-   5-second delay between retries
-   HTTP request timeouts
-   Safe order normalization
-   Graceful handling of missing fields

------------------------------------------------------------------------

## Extend This Workflow

This template is a starting point and can easily be expanded to:

-   Automatically print packing slips
-   Create invoices
-   Sync inventory
-   Update ERP systems
-   Notify warehouse staff
-   Send Slack or Microsoft Teams notifications
-   Create fulfillment tasks
-   Trigger shipping label generation
-   Build a complete Jumia fulfillment automation

------------------------------------------------------------------------

## Who is this for?

-   Jumia Marketplace sellers
-   Warehouse teams
-   Ecommerce operations
-   Order fulfillment teams
-   Agencies managing multiple Jumia stores

------------------------------------------------------------------------

## License

Feel free to modify and extend this workflow for your own business
needs.
