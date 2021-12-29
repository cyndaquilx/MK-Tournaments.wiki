This page is dedicated to bot features that are too minor to have their own page.

# Adding more organizer/host roles

To add another organizer role, use the command `!addorganizerrole <role>`. You'll need Manage Server permissions to use this command.

To add another host role, use the command `!addhostrole <role>`.

# Replacing teams in a round

In the case that a team/player drops and you want to replace them last second, you can use the `!replace <old> <new>` command to replace them. For example:

![](https://i.gyazo.com/769419ec6d6b5523c087c9f5a839a4ed.png)

# Swapping teams in a round

If two teams are in different rooms and you want to swap them, just use `!swap <id1> <id2>` like so:

![](https://i.gyazo.com/fd2e9fb660560921f24d0f3857c1317b.png)

# Checking the top scorers

If the current round is using the top scorers rule (ex. Top 6 + 25 highest scoring 7th place players advance) you can check the ranking of those 7th place players by using the `!topscorers` command.

![](https://i.gyazo.com/a8f3580358f45cfd5196b4c81ef794ee.png)

If you see something like (6th), that means that they tied for that higher position in their room but lost due to tiebreaker rules. These teams are always placed at the top of the top scorers list.

# Seeding teams

You can give a team a seed by using `!seed <teamid> <seed>`:

![](https://i.gyazo.com/11a9ffd64a1d8a4ce44893eb9e64218f.png)

When teams are seeded, they are sorted and placed into rooms using a snake-style format. For example, if a round has 12 rooms, and all the players are seeded, this is how the rooms would be organized:

![](https://i.gyazo.com/17391f48a39175f34cbc7bd4ea5ee756.png)

If some teams are seeded and some are not, the seeded teams are given higher priority than the unseeded players. The unseeded players are sorted using RNG like normal.

# Reseeding teams after each round

This one is actually quite major, but still too small for its own page. Basically, you can choose to reseed teams based on their performance each round instead of sorting them using RNG. For example, if it's an FFA and the top 6 players advance from Round 1, the highest seeded player would be the highest scoring 1st place player, and the lowest seeded player would be the lowest scoring 6th place player. Teams would then be seeded into rooms using the snake seeding style shown above.

This feature can be toggled on or off at any time using `!reseed`. If you decide to turn off the feature mid-tournament, teams/players will be sorted using RNG again like normal.

# Deleting rooms

If, for some reason, you need to delete the rooms, you can just type `!deleterooms`. This will only work if no tables have been submitted yet, otherwise you won't be allowed to use it.

# Going to the previous round

If you need to go back to the previous round, you can use the `!prevround` command. This command will only work if rooms have not been made yet in the current round.