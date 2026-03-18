🔗 Discord Integration
To enable global announcements on your Discord server:
Go to your Discord Channel Settings > Integrations > Webhooks.
Create a new Webhook and Copy Webhook URL.
Paste it into your config.yml:
```yaml
discord-webhook: "https://discord.com..."
```
The plugin will automatically notify the channel whenever a player creates an elevator with 2 or more floors.