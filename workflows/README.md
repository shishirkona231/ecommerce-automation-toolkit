# Workflows

Importable n8n workflow templates for eCommerce stores on any platform.
Import a JSON file into n8n, connect your store webhook, then replace the
placeholder alert node with your channel (Telegram, Slack, email, or SMS).

| Workflow | Trigger | What it does |
|---|---|---|
| `order-notification.json` | `POST /webhook/new-order` | Normalizes a new-order event and routes high-value orders to a priority alert |
| `abandoned-cart-followup.json` | `POST /webhook/abandoned-cart` | Builds a cart-recovery message with the checkout recovery link |
| `low-stock-alert.json` | `POST /webhook/low-stock` | Alerts when a product's stock falls below 10 units |

No credentials are included. Use n8n credentials and environment variables
for your own store and messaging accounts, and test with sample data before
activating.
