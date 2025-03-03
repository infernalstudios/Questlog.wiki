Questlog has debug / development commands to ease quest creation.

## Arguments
Arguments written within `<>` are required, where as within `[]` are not.<br>
`<quest>` - the quest ID (this is the thing you write in `quests.json`). Autocompleted.<br>
`<objective>`, `<trigger>`, `<reward>` - the index of the entry. Starts at 0, and is in the order they're specified in the quest definition.

### `/questlog <quest>`
Lists information about a quest.

### `/questlog <quest> reset`
Resets a quest to its default state.<br>
Equivalent to running `/questlog <quest> trigger reset`, `/questlog <quest> objective reset`, and `/questlog <quest> reward uncollect`

### `/questlog <quest> trigger <trigger> set [amount]`
If an amount is specified, sets the trigger's completion value to the amount.<br>
Otherwise, completes the trigger.

### `/questlog <quest> trigger set`
Equivalent to running `/questlog <quest> trigger <trigger> set` for every trigger.<br>
Cannot specify the amount, since triggers' total value can vary.

### `/questlog <quest> trigger <trigger> reset`
Equivalent to `/questlog <quest> trigger <trigger> set 0`.

### `/questlog <quest> trigger reset`
Equivalent to running `/questlog <quest> trigger <trigger> reset` for every trigger.

### `/questlog <quest> objective`
Completes all quest's objectives.

### `/questlog <quest> objective <objective> set [amount]`
If an amount is specified, sets the objective's completion value to the amount.<br>
Otherwise, completes the objective.

### `/questlog <quest> objective set`
Equivalent to running `/questlog <quest> objective <objective> set` for every objective.<br>
Cannot specify the amount, since objectives' total value can vary.

### `/questlog <quest> objective <objective> reset`
Equivalent to `/questlog <quest> objective <objective> set 0`.

### `/questlog <quest> objective reset`
Equivalent to running `/questlog <quest> objective <objective> reset` for every objective.

### `/questlog <quest> reward <reward> collect`
Collects the specific reward (along with it's specific effect), regardless of the quest's completion/trigger state.

### `/questlog <quest> reward collect`
Equivalent to running `/questlog <quest> reward <reward> collect` for every reward.

### `/questlog <quest> reward <reward> uncollect`
Uncollects the specific reward if it has already been collected. Does not revert it's effect.

### `/questlog <quest> reward uncollect`
Equivalent to running `/questlog <quest> reward <reward> uncollect` for every reward.
