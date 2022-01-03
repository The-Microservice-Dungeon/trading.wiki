## What is it?
The special items and the resources in the game will have a simulated economy.
This means that the prices will be adjusted according to a different parameters.

Every item and resource has an own economy entity.
An economy constists of a buy/sell-history and a stock/demand. The item-stock will not influence the amount of items that can be bought. Same for the resource-demand. It will not influence how many resources can be selled. They are only a virtual parameter to simulate the price adjustments. Additionally there is another parameter that determines a time range, over which the history should be analyzed.

This economy basically implements a very easy form of price adjustments:<br>
_more items are bought => less stock => price high<br>_
_less items are bought => more stock => price low<br>_

_more resources are selled => less demand => price low<br>_
_less resources are selled => more demand => price high<br>_

These economies will calculate new prices after every command-execution.
The prices will then be published through their corresponding events.

All prices will always be Integers.

## Resources
Resources are calculated with only the sell-history factor:
> newPrice = ceil(originalPrice * historyFactor)

This factor is calculated as follows (if the factor is greater than or equals 1, the factor will be 1 and the price will stay the same):
> historyFactor = resourceDemand / soldAmountInTimeRange

Example 1:
> demand = 10; sold = 15 <br>
> factor = 10 / 15 = 0,66 <br>
> factor <= 1 <br>

=> price will be changed by a factor of 0,66

Example 2:
> demand = 10; sold = 3 <br>
> factor = 10 / 3 = 3,33 <br>
> factor > 1 <br>

=> price will stay the same

## Items
Resources are calculated with the buy-history factor and an additional round-adjust factor:
> newPrice = ceil(originalPrice * historyFactor * roundAdjust)

The buy-history factor is calculated as follows (if the factor is smaller than or equals 1, the factor will be 1 and the price will stay the same):
> historyFactor = boughtAmountInTimeRange / itemStock

Example 1:
> stock = 5; bought = 3 <br>
> factor = 3 / 5 = 0,6 <br>
> factor <= 1 <br>

=> price will stay the same

Example 2:
> stock = 2; bought = 3 <br>
> factor = 3 / 2 = 1,5 <br>
> factor > 1 <br>

=> price will be changed by a factor of 1,5

As mentioned before, the items get an additional factor for an adjustment according to the current length of the game. This is to ensure that items will not be spammed everwhere due to their "cheapness" in the endgame.
> roundAdjust = floor(200 * (1 / (1 + e^(-0,014 * currentRound) * 199)))


