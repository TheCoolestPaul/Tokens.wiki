All redeem commands are used with the base command 

Usage: `/redeem <sub-command> <sub-command usage>`

Each module has it's own sub-commands and it's own usages. Some modules have aliases that can replace the sub-command for ease of use.
# For McMMO
Sub-command: `mcmmo`

Aliases: `N/A`

Usage: `/redeem mcmmo <SKILL_NAME_HERE> <tokens to redeem>`

`SKILL_NAME_HERE` is the name of ANY VALID mcMMO skills which you can find on their wiki [here](https://mcmmo.org/wiki/Main_Page#Skills).
The mcMMO command also has auto-complete options for ease of use.

You can edit how many levels a Token is worth in the [config.yml](https://github.com/TheCoolestPaul/Tokens/blob/release/src/main/resources/config.yml) under the mcMMO section.
# For Factions
Sub-command: `factions`

Aliases: `faction, f`

Usage: `/redeem factions <tokens to redeem>`

The redeemed Tokens are converted into permanently boosting the player's `maximum faction power level`
DO NOTE: Players can STILL loose power to 0. Redeeming Tokens just changes their MAXIMUM power limit. You can edit how much power a Token is worth in the [config.yml](https://github.com/TheCoolestPaul/Tokens/blob/release/src/main/resources/config.yml) under the Factions section.
# For Vault Currency
Sub-command: `money`

Aliases: `cash, vault, eco`

Usage: `/redeem money <tokens to redeem>

The redeem Tokens are converted into Vault's current currency. You can edit how much money a Token is worth in the [config.yml](https://github.com/TheCoolestPaul/Tokens/blob/release/src/main/resources/config.yml) under the Vault section.