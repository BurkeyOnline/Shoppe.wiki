## Configuration

### ```Inv Name```
* The name that the inventory displays.
* Default: ```&2Shoppe```

### ```Sell Per```
* The percentage of the buy cost that an item can sell for. (```Percent / 100```)
* Default: ```.25```

### ```Tabs```
* The tabs for the items or blocks being sold.
* Format: ```TabID,Name,Icon:DataValue```
* Example: ```0,Building Blocks,STONE:1```
  * TabID: 0
  * Name: Building Blocks
  * Icon: Granite

### ```Items```
* List of items sold in the shop.
* Format: ```TabID,Item/Block:Data,BuyCost```
* Example: ```0,STONE:1,5```
  * TabID: 0(Building Blocks)
  * Item/Block: Granite
  * Buy: $5
  * Sell: .25 * 5($1.25)

### Final Note
* Make sure to always include the ```:data``` at the end of the icon or item/block.
* If the item does not have a data value, put ```:0``` at the end.