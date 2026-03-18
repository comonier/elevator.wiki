# Configuration Guide ⚙️

The configuration allows you to customize every aspect of your elevators. Below is a breakdown of the available settings.

### 🧱 Block Selection
You can define multiple materials. Use the official Spigot Material names.
(See the raw code box below for the format).

### ↔️ Distance and Height
- **max-distance**: Set to -1 for unlimited range (within world limits).
- **Height Limits**: Automatically adjusted per dimension (Overworld, Nether, and End).

### 🔗 Discord Integration
To enable alerts, create a Webhook in your Discord Server and paste the URL in the config.
(The plugin uses async requests to prevent server lag).

### 🔊 Sound Customization
The plugin uses different sounds for Up and Down movements.
- **Volume 2.0**: Heard within ~32 blocks (2 chunks).
- **Pitch**: Adjust from 0.5 (low) to 2.0 (high).


```yaml
# Elevator Plugin Configuration
lang: "messages_en"

# Define your elevator materials here
block-types:
  - IRON_BLOCK
  - GOLD_BLOCK

# Set to true to require 'elevator.use' permission
require-permission: false

# Max teleport distance (-1 = unlimited)
max-distance: -1

# Discord Webhook for global announcements
discord-webhook: ""

# Sound Settings
sound-up-type: "ENTITY_SHULKER_TELEPORT"
sound-up-pitch: 1.2
sound-down-type: "BLOCK_PISTON_EXTEND"
sound-down-pitch: 0.8
sound-volume: 2.0
```