Nutrition supports chat commands for setting and getting specific nutrients from the server.  These will function with any server running Nutrition.

<details>
<summary>Get nutrient</summary>
Returns the value of the specified nutrient.

`/nutrition <player> get <nutrient>`
</details>

<details>
<summary>Set nutrient</summary>
Sets the value of the specified nutrient.

`/nutrition <player> set <nutrient> <value>`
</details>

<details>
<summary>Add nutrient</summary>
Adds the value to the specified nutrient.

`/nutrition <player> add <nutrient> <value>`
</details>

<details>
<summary>Subtract nutrient</summary>
Subtracts the value from the specified nutrient.

`/nutrition <player> subtract <nutrient> <value>`
</details>

<details>
<summary>Reset nutrient</summary>

Resets the value of just one, or all nutrients to their starting value.  `<nutrient>` is an optional field.

`/nutrition <player> reset <nutrient>`
</details>

&nbsp;

Notes:
* `@p` or other selectors are accepted for player names.
* Values must be a valid number from 0 to 100.  Decimal points are supported.
* OP permissions (level 2) are required for any chat command.
* Prior to v3.2.0, player names were not an accepted field.  Add, subtract, and reset were also introduced in this version.