To add quest definitions, you need to create a JSON file for each quest. These JSON files should be placed in the `quests` directory of your mod's resources. The JSON file should contain the following fields:

- `type`: Determines the type of the quest. A full list is viewable in the [Quest Types](#quest-types) section.
- `total`: Determines the number of units required to complete the quest.

- `reward` (optional): See [Quest Rewards](#quest-rewards) for more information.
- `conditions` (optional): See [Quest Conditions](#quest-conditions) for more information.
- `triggers` (optional): See [Quest Triggers](#quest-triggers) for more information.

- `display`: Contains the display information for the quest. It should have the following fields:
    - `title`: Title of the quest. Shown in the quest GUI and notifications.
    - `description`: Description of the quest. Shown in quest details.
    - `icon` (optional): Object containing the quest icon. Only one of the following may be defined:
        - `texture`: Resource location of the texture. This should be a string in the format `namespace:path/to/texture.png`. The texture must be a 16x16 PNG file.
        - `item`: Resource location of the item. This should be an item ID, such as `minecraft:stone`.
    - `translatable` (optional, default: false): Whether the title and description should be interpreted as translatable keys. Set this to `true` if you want to use language files to localize the quest text.

Additional fields may be added to the JSON file depending on the type of quest.
For example, a block mining quest may require a `block` field to specify the block type to mine.
_(See: [Quest Types](#quest-types))_

Here is an example of a quest definition:

```json
{
  "type": "questlog:block_mine",
  "total": 100,
  "display": {
      "title": "Mine 100 Stone",
      "description": "Mine 100 stone blocks.",
      "icon": "minecraft:textures/item/stone.png",
  }
}
```