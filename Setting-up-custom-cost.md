## Introduction
RepairGui not only support money and level to repair item, it also support other custom currency such as PlayerPoint, Coin, Token, etc... 


## Requirement
Before enabling custom cost, make sure you have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed in your server!

Also check the custom currency plugin you using provide a placeholder that showing player's balance and it is registered into PlaceholderAPI!

For example: `%player_coin%`

## Setup
In the `config.yml`, you will see there is a section called `custom` in both single-repair and multi-repair

```yaml
    custom:
      enable: false # This feature requires PlaceholderAPI
      cost:
        1:
          #TokenManager
          id: token
          name: tokens
          balance_placeholder: '%tm_token%'
          cost: '({DURABILITY} + 200) / 100'
          command: 'tokenmanager remove %player_name% %cost%' # Doesn't need to put "/"

        2:
          #Coins
          id: coin
          name: coins
          balance_placeholder: '%gemseconomy_balance%'
          cost: '({DURABILITY} + 200) / 100'
          command: 'coins take %player_name% %cost%'
```
| Variable | |
| --------- | ----------- |
| id | Will be used as a part of placeholder in the gui, to show the prices|
| name | will replace the placeholder `%name%` in the `Not-Enough-Custom-Currencies` message|
| balance_placeholder | The placeholder provided by the plugin that show player's balance|
| cost | To calculate the price for repairing the item(s).|
| command | The command that will get executed after player repair the item. You have to put the command that your currency plugin use to withdraw player's balance. <br />`%player_name%` will be replaced with player's name <br />`%cost%` will be replaced with the amount of balance needed for repairing the item


For example, setting up PlayerPoints as one of the custom cost.

```yaml
    custom:
      enable: false # This feature requires PlaceholderAPI
      cost:
        1:
          id: point
          name: points
          balance_placeholder: '%playerpoints_points%'
          cost: '({DURABILITY} / 2) + 20'
          command: 'points take %player_name% %cost%'
```

When player want to repair a diamond sword that has `561/1561` durability left, the player will need to pay 520 points

## Showing the price in gui

As I mentioned just now, the `id` you set will be used as a part of placeholder to display in the gui.

To display the price in the gui, add `%repairgui_custom_<id>%` (replace the `<id>` to the id you set in config.yml) in the button's lore

For example

```yaml
    custom:
      enable: false # This feature requires PlaceholderAPI
      cost:
        1:
          id: point
          name: points
          balance_placeholder: '%playerpoints_points%'
          cost: '({DURABILITY} / 2) + 20'
          command: 'points take %player_name% %cost%'
```
The placeholder will be `%repairgui_custom_point%`

```yml
  accept-button:
    item:
      material: GREEN_STAINED_GLASS
      display_name: '&aAccept'
      quantity: 1
      lore:
        - '&aCost: ${PRICES_MONEY_FORMATTED} + {PRICES_LEVEL} level(s) + %repairgui_custom_point% points' # <--- here
        - '&aCurrent money: ${PLAYER_MONEY}'
        - '&aCurrent level: {PLAYER_LEVEL}'
        - '&aCurrent point: %playerpoints_point%'
    slot: 38
```
Now you can `/repairgui reload`, you should be able to see the custom cost that you just set is now displaying in the gui
![](https://imgur.com/usPNxFp.png)

After repairing the item

![](https://imgur.com/hFwvOMh.png)