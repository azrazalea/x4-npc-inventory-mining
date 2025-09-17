# NPC Inventory Mining

A mod for X4: Foundations that adds rare inventory items to NPC mining ships as they work.

## Features

- Automatically adds rare items to mining ship pilot inventories:
  - Spacefly Eggs
  - Unstable Crystals
  - Lodestones
- Configurable drop chances for each item type
- Ships automatically deposit items to PHQ when threshold is reached
- Full configuration through Mod Extension Options menu
- Debug mode for testing and monitoring

## Requirements

- X4: Foundations (tested on version 7.0+)
- SirNuke's Mod Support APIs (Steam Workshop ID: 2042901274)

## Installation

1. Subscribe to SirNuke's Mod Support APIs on Steam Workshop if you haven't already
2. Download this mod and extract to your X4 extensions folder:
   - Steam: `steamapps/common/X4 Foundations/extensions/`
   - GOG: `X4 Foundations/extensions/`
3. Enable the mod in the Extensions menu from the main menu

## Configuration

Access the configuration through:
**Main Menu → Extensions → Mod Configuration Options → NPC Inventory Mining**

### Settings

- **Enable Mod**: Turn the mod on/off
- **Check Interval**: How often to check mining ships (30-900 seconds)
- **Deposit Threshold**: Number of items before auto-depositing to PHQ (5-50)
- **Enable Spacefly Eggs**: Toggle spacefly egg drops
- **Spacefly Chance**: Drop chance per check (0-100%)
- **Enable Unstable Crystals**: Toggle unstable crystal drops
- **Unstable Chance**: Drop chance per check (0-100%)
- **Enable Lodestones**: Toggle lodestone drops
- **Lodestone Chance**: Drop chance per check (0-100%)
- **Debug Mode**: Show detailed logging for troubleshooting

## How It Works

1. The mod scans all player-owned ships every check interval (default: 5 minutes)
2. Ships with active mining orders (MiningCollect) are identified
3. Random rolls determine if items are added to the pilot's inventory
4. When a pilot has collected the threshold amount, they automatically receive an order to deposit at your PHQ
5. Items can then be collected from the pilot or will be deposited when they dock

## Compatibility

- Works with vanilla and modded mining ships
- Compatible with other inventory mods
- Does not modify vanilla game files

## Credits

- **Author**: azrazalea
- **Special Thanks**: SirNuke for Mod Support APIs

## License

This mod is provided as-is for the X4 Foundations community. Feel free to modify for personal use.

## Version History

- **1.0.0** - Initial release
  - Basic functionality for adding items to mining ships
  - Full configuration support
  - Auto-deposit to PHQ