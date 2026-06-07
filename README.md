# Telegram Bot n8n Workflow

An n8n workflow for a Telegram-based personal assistant. The workflow listens for Telegram messages, routes requests through assistant/automation nodes, and sends responses back to the Telegram chat.

## Workflow

The export is stored in:

`workflows/telegram-bot.json`

## Importing

1. Open n8n.
2. Create a new workflow.
3. Use **Import from File** and select `workflows/telegram-bot.json`.
4. Reconnect your Telegram credentials and any other required services in your own n8n instance.
5. Test the trigger before activating the workflow.

## Security Notes

This workflow was sanitized before publishing. Exported n8n `credentials` blocks were removed, so no local tokens or credential IDs are included in this repository.
