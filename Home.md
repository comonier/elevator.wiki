# 📖 Elevator Plugin Documentation

Welcome to the official documentation for the **Elevator Plugin v1.0**. Below you will find detailed information on how to configure and use all the features.

---

## 🏗 Block Configuration (`config.yml`)
You can define multiple block types to function as elevators. Use the official [Spigot Material Names](https://hub.spigotmc.org).

### Example:
```yaml
block-types:
  - IRON_BLOCK
  - GOLD_BLOCK
  - DIAMOND_BLOCK
```
Note: Any block added here will be recognized by the system for jumping (up) and sneaking (down).