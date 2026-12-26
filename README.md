# LaseHandcuff

[Download 1.1.0](https://github.com/Tokinnsss/LaseHandcuff/releases/tag/v1.1.0) · [Issues](https://github.com/Tokinnsss/LaseHandcuff/issues)

Handcuffs and a baton for the police of your server. Cuff an offender, lead them behind you and let them go when it is over.

## Features

- Handcuffs. Right-click a player to cuff or release them. A cuffed player cannot walk, use items or blocks, drop items or run commands.
- Baton. Right-click a cuffed player to lead them behind you, right-click again to stop.
- 3D models. Both items have their own models in the resource pack, and can also work as ordinary items without it.
- Items bound to the owner. An issued item stays after death and cannot be dropped or put into a chest, bundle, item frame or pot. It does not work in someone else's hands.
- Commands for staff. Cuff, release and lead a player even from far away. These commands are hidden from tab completion and /help.
- Protected players. A permission makes a player immune to the handcuffs item.
- Allowed commands. Private messages, reports and login commands keep working while cuffed. The list is in the config.

## Commands

- `/handcuff <player>` — cuff a player
- `/unhandcuff <player>` — release a player
- `/carry <player>` — lead a cuffed player
- `/carrystop` — stop leading
- `/lasehandcuff give <player> <handcuffs|baton>` — issue an item
- `/lasehandcuff reload` — reload config and messages
Permissions: lasehandcuff.police (nobody by default, use of both items), lasehandcuff.exempt (nobody, cannot be cuffed with the item), lasehandcuff.admin (operators, everything), lasehandcuff.command.handcuff, .unhandcuff, .carry, .give, .reload (operators).

## Resource pack

- LaseHandcuff-ResourcePack.zip contains the item models. Set a direct link to it in resource-pack.url and the plugin will send it to players, or add its assets folder to your own pack. To run without a pack, set items.use-models: false before issuing the items.

## Notes

- Bedrock players are supported through Geyser.
- Messages are in Russian and can be changed in messages.yml.

## Requirements

- Paper or Purpur 26.3, tested on Purpur 26.3
- Java 25+
- Geyser-Spigot (optional)

## Downloads

This repository contains documentation and release files. Download the following assets from the release page.

- `LaseHandcuff-1.1.0.jar`
- `LaseHandcuff-ResourcePack.zip`

## Gallery

![LaseHandcuff 1](gallery/1.jpg)

![LaseHandcuff 2](gallery/2.jpg)

![LaseHandcuff 3](gallery/3.jpg)

## License

All Rights Reserved.
