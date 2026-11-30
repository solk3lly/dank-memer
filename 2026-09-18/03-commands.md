# Current command reference

Snapshot: 2026-09-18. Source: [official command catalog](https://dankmemer.lol/commands). Discord option types are translated to readable names. Cooldown numbers are preserved exactly as exposed by the public API because the endpoint does not label their unit.

Total commands: **93**. Categories: **7**.

## Config (8)

| Command | Purpose | DMs | Hybrid | Cooldown | Premium cooldown |
|---|---|:---:|:---:|---:|---:|
| `/alert` | Read the last important message from the developers. | yes | yes | 0 | 0 |
| `/audit` | See who has made changes to Dank Memer's settings in your server. | no | yes | 0 | 0 |
| `/automeme` | Set up a channel to automatically post memes to every x minutes. | no | no | 0 | 0 |
| `/block` | Block other users from interacting with you in various ways. | yes | yes | 0 | 0 |
| `/disableuse` | Block the usage of certain items within your server. | no | no | 0 | 0 |
| `/premium` | Manage your premium features and status. | yes | yes | 0 | 0 |
| `/serversettings` | Adjust server-specific settings. | no | yes | 0 | 0 |
| `/settings` | Adjust user-specific settings and cool stuff such as DM notifications or passive mode. | yes | yes | 0 | 0 |

### Options

#### `/alert`

- No public options.

#### `/audit`

- No public options.

#### `/automeme`

- No public options.

#### `/block`

- `add` — subcommand, optional. Block a user
  - `user` — user, required. The user who's you want to block.
- `remove` — subcommand, optional. Unblock a user
  - `user` — user, required. The user who's you want to unblock.
- `list` — subcommand, optional. List all blocked users

#### `/disableuse`

- No public options.

#### `/premium`

- `status` — subcommand, optional. View your premium status.
- `info` — subcommand, optional. View detailed information about different tiers.
- `premiumserver` — subcommand group, optional. Manage your premium servers.
  - `add` — subcommand, optional. Add a premium server.
  - `remove` — subcommand, optional. Remove a premium server.
    - `id` — text, required. Server ID
  - `list` — subcommand, optional. List the servers you made premium.

#### `/serversettings`

- No public options.

#### `/settings`

- No public options.

## Currency (65)

| Command | Purpose | DMs | Hybrid | Cooldown | Premium cooldown |
|---|---|:---:|:---:|---:|---:|
| `/achievements` | View your progress towards achievements to flex and earn rewards. | yes | yes | 0 | 0 |
| `/advancements` | Includes prestige, omega, upgrades, level rewards, and vote rewards. | yes | yes | 0 | 0 |
| `/adventure` | Exchange adventure tickets to go on exciting adventures for unique rewards! | yes | yes | 0 | 0 |
| `/badges` | View and manage your badges. | yes | yes | 0 | 0 |
| `/balance` | See someone's balance. Pocket, bank, net worth, and more. | yes | yes | 0 | 0 |
| `/bankrob` | Gather a large group of people to rob someone's bank account! | no | no | 1,200,000 | 300,000 |
| `/beg` | Beg for coins to help bolster your pocket balance. | yes | yes | 15,000 | 8,000 |
| `/blackjack` | Take your chances and test your skills at blackjack. | yes | yes | 3,000 | 1,000 |
| `/bundles` | View and complete bundles to work towards the collectors badge. | yes | yes | 0 | 0 |
| `/calculate` | Calculate a simple equation. | yes | yes | 0 | 0 |
| `/cointoss` | Flip a coin and bet on heads or tails! | yes | yes | 3,000 | 1,000 |
| `/collection` | See and manage all collection opportunities in-game. | yes | yes | 0 | 0 |
| `/compare` | Compare yourself with another user. | no | yes | 0 | 0 |
| `/craft` | Craft items together to make different items! | yes | yes | 0 | 0 |
| `/crime` | Commit a (fake) crime for items and coins, with some risk. | yes | yes | 20,000 | 5,000 |
| `/currencylog` | See a complete log of all currency going in or out of your inventory. | yes | yes | 0 | 0 |
| `/daily` | Each day you can get an injection of coins and maintain a streak. | yes | yes | 0 | 0 |
| `/deposit` | Deposit coins into your bank out of your pocket. | yes | yes | 0 | 0 |
| `/dig` | Dig in the dirt for bugs and other fun items. | yes | yes | 15,000 | 8,000 |
| `/drops` | See upcoming limited drop sales and buy any that might be active. | yes | yes | 0 | 0 |
| `/event` | See and join any current global event! | no | yes | 0 | 0 |
| `/farm` | Plant, grow, and harvest your crop for relaxing profit! | yes | yes | 10,000 | 0 |
| `/fish` | A fishing game WITHIN Dank Memer, collect them all. | yes | yes | 12,000 | 6,000 |
| `/flow` | Grind easier with flow. | yes | yes | 0 | 0 |
| `/friends` | Manage your friendships within Dank Memer. Friends can share things!. | yes | yes | 0 | 0 |
| `/giveaway` | Create and view global giveaways. | yes | yes | 0 | 0 |
| `/highlow` | Guess if the number is higher or lower for a prize. Jackpot wins big! | yes | yes | 10,000 | 2,000 |
| `/hunt` | Grab a rifle from the shop and go hunting for fun items! | yes | yes | 15,000 | 8,000 |
| `/inventory` | View somebody's inventory. Leave the user argument empty to view your own. | yes | yes | 0 | 0 |
| `/item` | See more detailed info on a specific item. | yes | yes | 0 | 0 |
| `/leaderboard` | Check various leaderboards for some fun stats. | yes | yes | 0 | 0 |
| `/lottery` | Buy lottery tickets every hour. The winner is randomly drawn on the hour. | yes | yes | 30,000 | 0 |
| `/market` | Trade items with other users on a global market. | yes | yes | 0 | 0 |
| `/marriage` | Inform yourself about marriage and check status of your own relationship! | yes | yes | 0 | 0 |
| `/monthly` | Each month, you can run this for a large sum of coins. | yes | yes | 0 | 0 |
| `/multipliers` | Check your current coin, xp and luck multipliers within the bot. | yes | yes | 0 | 0 |
| `/notifications` | View your bot notifications. | yes | yes | 0 | 0 |
| `/pets` | Take care of your own virtual pets! | yes | yes | 0 | 0 |
| `/play` | A central command to quickly access your important features. | yes | yes | 0 | 0 |
| `/postmemes` | Post (fake) memes with the chance to earn some great rewards. | yes | yes | 15,000 | 2,000 |
| `/profile` | See a user's profile. Leave the user argument empty to see your own. | yes | yes | 0 | 0 |
| `/quests` | Check your daily and weekly quests. | yes | yes | 0 | 0 |
| `/remove` | Remove an active item that is currently affecting you. | yes | no | 0 | 0 |
| `/rob` | Try and steal from someone's pocket. | no | yes | 20,000 | 8,000 |
| `/roulette` | Bet on a roulette result and win or lose coins! | yes | yes | 3,000 | 1,000 |
| `/scratch` | Scratch off some spots on a card to try and win free stuff! | yes | yes | 0 | 0 |
| `/search` | Search various places for items and coins, with some risks. | yes | yes | 20,000 | 5,000 |
| `/server` | View server information and leaderboards. | no | yes | 0 | 0 |
| `/serverevents` | Manage and donate to server events. | no | no | 0 | 0 |
| `/session` | Track a session and review what changed. | yes | yes | 0 | 0 |
| `/shop` | See what's in the shop to buy or sell! | yes | yes | 0 | 0 |
| `/showcase` | Create your own showcase of items to flex within your profile | yes | no | 10,000 | 0 |
| `/skins` | See and select your various skins for items, pets, and more. | yes | yes | 0 | 0 |
| `/slots` | Bet some coins on the slot machine! | yes | yes | 4,000 | 2,000 |
| `/snakeeyes` | Bet on whether you'll get "snake eyes" or not! | yes | yes | 3,000 | 1,000 |
| `/stream` | A streamer simulator! The more involved you are the more coins and items you will receive! | yes | yes | 0 | 0 |
| `/taxcalc` | Calculate tax on a number according to dank memer tax rates | yes | no | 0 | 0 |
| `/tidy` | Tidy up around you and earn some basic rewards. | yes | yes | 20,000 | 8,000 |
| `/title` | View and change your active profile title. | yes | no | 0 | 0 |
| `/trade` | Trade with the Traveling Merchant, rotates daily. | yes | yes | 0 | 0 |
| `/use` | Use currency items that you own. | yes | yes | 10,000 | 2,000 |
| `/vacation` | Check the status of your active vacation. | yes | yes | 0 | 0 |
| `/weekly` | Once per week, get an injection of a moderate amount of coins. | yes | yes | 0 | 0 |
| `/withdraw` | Withdraw money from your bank into your pocket. | yes | yes | 0 | 0 |
| `/work` | Get a job and work for coins and some random rare items. | yes | yes | 0 | 0 |

### Options

#### `/achievements`

- `search` — text, optional. Search for a specific achievement.

#### `/advancements`

- `prestige` — subcommand, optional. Sacrifice levels, coins, and much more in exchange for incremental perks.
- `omega` — subcommand, optional. Go Omega and shop for exclusive items available only to Omega'd users.
- `upgrades` — subcommand, optional. View and purchase major upgrades to your QoL and gameplay.
- `levels` — subcommand, optional. View the current rewards for leveling up.
- `vote` — subcommand, optional. View the current rewards for voting repeatedly in a calendar month.

#### `/adventure`

- No public options.

#### `/badges`

- `list` — subcommand, optional. View your progress towards unlockable badges.
  - `search` — text, optional. Search for a specific badge.
- `manage` — subcommand, optional. Manage your unlocked badges.

#### `/balance`

- `user` — user, optional. The user who's balance you want to see.

#### `/bankrob`

- `user` — user, required. The user you want to attempt to bankrob.

#### `/beg`

- No public options.

#### `/blackjack`

- `bet` — text, optional. A constant number like "1234", a shorthand ("2k"), or a relative keyword like "30%" or "max".

#### `/bundles`

- `list` — subcommand, optional. View all active bundles and your progress towards them.
  - `search` — text, optional. Search for a specific bundle.
- `complete` — subcommand, optional. Complete a bundle by turning in all the items for it.
  - `bundle` — text, required. The bundle you want to complete.

#### `/calculate`

- `equation` — text, required. An equation using numbers, k/m/b/t suffixes, and + - * / operators.

#### `/cointoss`

- `bet` — text, required. A constant number like "1234", a shorthand ("2k"), or a relative keyword like "30%" or "max".

#### `/collection`

- `user` — user, optional. The user whose collection you want to see.

#### `/compare`

- `user` — user, required. The user you want to compare with.

#### `/craft`

- No public options.

#### `/crime`

- No public options.

#### `/currencylog`

- No public options.

#### `/daily`

- No public options.

#### `/deposit`

- `amount` — text, required. A constant number like "1234", a shorthand ("2k"), or a relative keyword like "30%" or "max".

#### `/dig`

- No public options.

#### `/drops`

- No public options.

#### `/event`

- No public options.

#### `/farm`

- `view` — subcommand, optional. View and manage your farms.
  - `user` — user, optional. The user whose farm you want to see.
- `store` — subcommand, optional. View the farm store for boosts and upgrades.
- `boosts` — subcommand, optional. View your farming boosts and activate them.

#### `/fish`

- `catch` — subcommand, optional. Catch fish, manage equipment, and travel to locations.
- `buckets` — subcommand, optional. Manage your buckets and sell your fish.
- `sell` — subcommand, optional. Sell creatures from all of your unlocked buckets.
- `guide` — subcommand, optional. See your stats, data, challenges, and completion.
  - `search` — text, optional. Search for a specific guidebook page
  - `user` — user, optional. The user to view the guide of.
- `log` — subcommand, optional. See a log of all fishing system transactions for your data.
- `leaderboard` — subcommand, optional. Check the daily leaderboards and battle for 1st place.
- `skills` — subcommand, optional. Change the game with skills, make builds to perfect your fishing.
  - `search` — text, optional. Search for a specific skill
  - `user` — user, optional. The user to view the skills of.
- `tank` — subcommand, optional. See and manage your personal fish tanks.
  - `user` — user, optional. The user to view the tank of.
- `idle` — subcommand, optional. Unlocked by the AFK skill, be idle and still catch fish.
- `season` — subcommand, optional. See your season pass progress, tasks, and rewards.
  - `season` — text, optional. The season you want to view.
- `shop` — subcommand, optional. Visit the fish shop to buy gear and decor.
- `settings` — subcommand, optional. Change your fish settings.
- `boosts` — subcommand, optional. Spend coins, gems, or tokens to activate fishing boosts.
- `npc` — subcommand, optional. View ongoing tasks and summon NPCs.

#### `/flow`

- `flow` — text, optional. Jump directly to one of your flows.

#### `/friends`

- `add` — subcommand, optional. Add a friend.
  - `user` — user, required. A member in this server.
- `remove` — subcommand, optional. Remove a friend.
  - `user` — user, required. The friend you want to remove.
- `list` — subcommand, optional. List your current friends.
- `inspect` — subcommand, optional. Inspect a friendship's stats.
  - `user` — user, required. A member in this server.
- `share` — subcommand group, optional. Share items, coins, and pets with your friend.
  - `items` — subcommand, optional. Share items with your friend.
    - `user` — user, required. A member in this server.
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
    - `message` — text, optional. A short message to send with the items.
  - `coins` — subcommand, optional. Share coins with your friend.
    - `user` — user, required. A member in this server.
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `message` — text, optional. A short message to send with the coins.
  - `pet` — subcommand, optional. Share a pet with your friend.
    - `user` — user, required. A member in this server.
    - `pet` — text, required. The pet you want to share.

#### `/giveaway`

- `create` — subcommand group, optional. Create a giveaway for others to enter.
  - `items` — subcommand, optional. Create a giveaway with items as the prize.
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
    - `winners` — text, required. Amount of winners
    - `hours` — text, required. A constant number like "123" or a shorthand like "2k"
    - `message` — text, optional. Giveaway message, premium members only. No advertising.
  - `coins` — subcommand, optional. Create a giveaway with coins as the prize.
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `winners` — text, required. Amount of winners
    - `hours` — text, required. A constant number like "123" or a shorthand like "2k"
    - `message` — text, optional. Giveaway message, premium members only. No advertising.
- `view` — subcommand, optional. View random active global giveaways.

#### `/highlow`

- No public options.

#### `/hunt`

- No public options.

#### `/inventory`

- `user` — user, optional. The user whose inventory you want to see.
- `page` — number, optional. The page you want to start with.

#### `/item`

- `item` — text, required. Select an item

#### `/leaderboard`

- `stats` — subcommand, optional. Check various stats leaderboards.
  - `stat` — text, optional. The leaderboard you want to see.
  - `scope` — text, optional. Scope of the leaderboard, global or server-wide.
- `item` — subcommand, optional. Check various item leaderboards.
  - `item` — text, required. Select an item
  - `scope` — text, optional. Scope of the leaderboard
- `user` — subcommand, optional. Check a user's entire leaderboard rankings.
  - `user` — user, required. User to check.
  - `scope` — text, optional. Scope of the leaderboard, global or server-wide.
- `adventure` — subcommand, optional. Check various adventure leaderboards.
  - `adventure` — text, required. The leaderboard you want to see.
  - `scope` — text, optional. Scope of the leaderboard, global or server-wide.

#### `/lottery`

- `buy` — subcommand, optional. Buy lottery tickets for the hourly lottery.
  - `tickets` — text, required. Amount of tickets you want to buy
- `auto` — subcommand, optional. Automatically enter the lottery every hour.
  - `tickets` — text, required. Amount of tickets you want to enter with automatically (enter "0" to not enter any at all)

#### `/market`

- `post` — subcommand group, optional. Post a market offer.
  - `for_items` — subcommand, optional. Post an offer where you get items in return.
    - `type` — text, required. Offer type
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
    - `for_quantity` — text, required. For how many items? A constant number like "123" or a shorthand like "2k"
    - `for_item` — text, required. Select an item
    - `days` — text, required. How many days should the offer last? A constant number like "123" or a shorthand like "2k"
    - `allow_partial` — boolean, required. Can other users partially fulfill your offer?
    - `private` — boolean, optional. Hide the offer from the market view command?
    - `partial_minimum` — text, optional. The minimum quantity to accept partially. A constant number like "123" or a shorthand like "2k"
  - `for_coins` — subcommand, optional. Post an offer where you get coins in return.
    - `type` — text, required. Offer type
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
    - `for_coins` — text, required. For how many coins? A constant number like "123" or a shorthand like "2k"
    - `days` — text, required. How many days should the offer last? A constant number like "123" or a shorthand like "2k"
    - `allow_partial` — boolean, required. Can other users partially fulfill your offer?
    - `private` — boolean, optional. Hide the offer from the market view command?
    - `partial_minimum` — text, optional. The minimum quantity to accept partially. A constant number like "123" or a shorthand like "2k"
  - `selling_pet` — subcommand, optional. Post an offer where you sell your pet.
    - `pet` — text, required. The pet you want to sell!
    - `for_quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `days` — text, required. How many days should the offer last? A constant number like "123" or a shorthand like "2k"
    - `for_item` — text, optional. Select an item
    - `private` — boolean, optional. Hide the offer from the market view command?
- `view` — subcommand, optional. View market offers, use the item filter to search for a specific item.
  - `item_filter` — text, optional. Which item are you looking for?
  - `pet_filter` — text, optional. Which pet are you looking for?
- `remove` — subcommand, optional. Remove one of your own market offers.
  - `id` — text, required. Offer ID to remove.
- `accept` — subcommand, optional. Accept a market offer by ID.
  - `id` — text, required. Offer ID to accept.
  - `quantity` — text, optional. A constant number like "123" or a shorthand like "2k"
- `edit` — subcommand group, optional. Edit your market offer by ID.
  - `for_items` — subcommand, optional. Edit an offer where you get items in return.
    - `id` — text, required. Offer ID to edit.
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
  - `for_coins` — subcommand, optional. Edit an offer where you get coins in return.
    - `id` — text, required. Offer ID to edit.
    - `coins` — text, required. A constant number like "123" or a shorthand like "2k"

#### `/marriage`

- `view` — subcommand, optional. View your in-game marriage.
- `levels` — subcommand, optional. View unlocked marriage levels benefits.
- `divorce` — subcommand, optional. Divorce your partner.

#### `/monthly`

- No public options.

#### `/multipliers`

- `coins` — subcommand, optional. Check your current coin multipliers within the bot.
- `xp` — subcommand, optional. Check your current xp multipliers within the bot.
- `luck` — subcommand, optional. Check your current luck multipliers within the bot.

#### `/notifications`

- `list` — subcommand, optional. List all notifications.
  - `page` — number, optional. The page you want to start with.
- `search` — subcommand, optional. Search for notifications.
  - `query` — text, required. Search query.
- `view` — subcommand, optional. View a specific notification.
  - `id` — text, required. Notification id

#### `/pets`

- `view` — subcommand, optional. View your pets and their stats.
- `care` — subcommand, optional. Take care of your pets like a decent pet owner.
- `buy` — subcommand, optional. Buy a pet to keep as your own.
- `rooms` — subcommand, optional. View and edit your pet rooms.
  - `user` — user, optional. The user who's rooms you want to see.
- `stasis` — subcommand, optional. View and manage your inactive pets in stasis.
- `activity` — subcommand, optional. View your pet's recent activities.
- `sitter` — subcommand, optional. View and hire pet sitters.

#### `/play`

- No public options.

#### `/postmemes`

- No public options.

#### `/profile`

- `user` — user, optional. The user who's profile you want to see.
- `editor` — boolean, optional. Start editing your profile.

#### `/quests`

- No public options.

#### `/remove`

- `item` — text, required. Select an item

#### `/rob`

- `user` — user, required. The user you want to steal money from.

#### `/roulette`

- `bet` — text, required. A constant number like "1234", a shorthand ("2k"), or a relative keyword like "30%" or "max".

#### `/scratch`

- No public options.

#### `/search`

- No public options.

#### `/server`

- `leaderboards` — subcommand, optional. View server's leaderboards.

#### `/serverevents`

- `donate` — subcommand, optional. Donate items, coins, or gems for future server events.
  - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
  - `item` — text, optional. Select an item
  - `gems` — boolean, optional. Donate gems instead of coins.
- `pool` — subcommand, optional. Show the server's current donation pool.
- `donations` — subcommand, optional. Show the server's recent donations.
  - `user` — user, optional. A member in this server.
- `logs` — subcommand, optional. Check where the server's donations went.
  - `user` — user, optional. A member in this server.
- `payout` — subcommand, optional. Manually payout from the server's donation pool.
  - `user` — user, required. A member in this server.
  - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
  - `item` — text, optional. Select an item from the server's pool
  - `message` — text, optional. A short message to DM with the payout.
- `run` — subcommand group, optional. Run a server event.
  - `raffle` — subcommand, optional. Run a raffle event. (Pay an entry fee for a giveaway)
    - `duration` — text, required. A time duration like 10m, 2 hours or 5h 20m
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item from the server's pool
    - `entry_item` — text, optional. Select an item
    - `entry_coins` — text, optional. A constant number like "123" or a shorthand like "2k"
    - `message` — text, optional. A short message to show in the raffle.
  - `raffleroyale` — subcommand, optional. Run a raffle royale event.
    - `duration` — text, required. A time duration like 10m, 2 hours or 5h 20m
    - `entry_coins` — text, required. Coins each user has to stake to enter.
  - `giveaway` — subcommand, optional. Run a giveaway event.
    - `winners` — text, required. Amount of winners
    - `duration` — text, required. A time duration like 10m, 2 hours or 5h 20m
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, optional. Select an item from the server's pool
    - `message` — text, optional. A short message to show in the giveaway.
    - `double_entries` — role, optional. Users with this role get 2x chance to win.
  - `bankrob` — subcommand, optional. Run a friendly bankrob event.
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `duration` — text, optional. A time duration like 10m, 2 hours or 5h 20m
  - `splitorsteal` — subcommand, optional. Run a split or steal event.
    - `quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, optional. Select an item from the server's pool
    - `duration` — text, optional. A time duration like 10m, 2 hours or 5h 20m
    - `role` — role, optional. The role to automatically add participants to.
  - `vault` — subcommand, optional. Run a vault code guessing event.
    - `prize_quantity` — text, required. A constant number like "123" or a shorthand like "2k"
    - `item` — text, optional. Select an item from the server's pool
  - `rumble` — subcommand, optional. Run a rumble royale event.
    - `winner_prize_quantity` — text, required. A number, can be coins if no item argument is selected.
    - `winner_prize_item` — text, optional. An item for the winner of the rumble.
    - `era` — text, optional. Battle era.
    - `bounty_target` — user, optional. The user to add a bounty to.
    - `bounty_prize_quantity` — text, optional. A number, can be coins if no bounty item is selected.
    - `bounty_prize_item` — text, optional. An item for the winner of the bounty.
    - `countdown` — text, optional. Battle countdown.
- `shop` — subcommand, optional. View the server shop.

#### `/session`

- No public options.

#### `/shop`

- `view` — subcommand, optional. View all shop items.
- `sell` — subcommand group, optional. Sell select items to the dank memer store for some PROFIT!
  - `item` — subcommand, optional. Sell an item.
    - `item` — text, required. Select an item
    - `quantity` — text, optional. The amount of items that should be sold. A constant number like "123" or a shorthand like "2k"
  - `all` — subcommand, optional. Sell all sellable items.
    - `exclude_item_1` — text, optional. Select an item
    - `exclude_item_2` — text, optional. Select an item
    - `exclude_item_3` — text, optional. Select an item
    - `exclude_quantity_of_each` — text, optional. A constant number like "123" or a shorthand like "2k"

#### `/showcase`

- `view` — subcommand, optional. View your current showcase slots and purchase new ones.
- `add` — subcommand, optional. Add an item to your showcase.
  - `item` — text, required. Select an item
- `remove` — subcommand, optional. Remove an item from your showcase.
  - `item` — text, required. Select an item

#### `/skins`

- `view` — subcommand, optional. See skins that you have unlocked.
- `select` — subcommand group, optional. See skins that you have unlocked.
  - `item` — subcommand, optional. Select a skin for desired item!
    - `item` — text, required. Select an item
  - `pet` — subcommand, optional. Select a skin for desired pet!
    - `pet` — text, required. The pet you want to the change skin of!
  - `farm` — subcommand, optional. Select a skin for desired farm!
    - `farm` — text, required. The farm you want to the change skin of!
  - `badge` — subcommand, optional. Select a skin for desired badge!
    - `badge` — text, required. The badge you want to the change skin of!
  - `fishtank` — subcommand, optional. Select a skin for your fish tank!
    - `tank` — text, required. The tank you want to the change skin of!
  - `fishguidebook` — subcommand, optional. Select a skin for your fish guidebook!
  - `fightframe` — subcommand, optional. Select a skin for your fight frame!
  - `fishnpc` — subcommand, optional. Select a skin for desired fish NPC!
    - `npc` — text, required. The fish NPC you want to the change skin of!

#### `/slots`

- `bet` — text, required. A constant number like "1234", a shorthand ("2k"), or a relative keyword like "30%" or "max".

#### `/snakeeyes`

- `bet` — text, required. A constant number like "1234", a shorthand ("2k"), or a relative keyword like "30%" or "max".

#### `/stream`

- No public options.

#### `/taxcalc`

- `coins` — text, required. A constant number like "123" or a shorthand like "2k"

#### `/tidy`

- No public options.

#### `/title`

- `list` — subcommand, optional. View your unlocked profile titles.
- `set` — subcommand, optional. Change your active profile title.
  - `title` — text, required. Desired title
- `remove` — subcommand, optional. Remove your active profile title.

#### `/trade`

- No public options.

#### `/use`

- `item` — text, required. Select an item
- `quantity` — integer, optional. Amount of items you want to use when possible.
- `user` — user, optional. Used to choose a user when required.

#### `/vacation`

- No public options.

#### `/weekly`

- No public options.

#### `/withdraw`

- `amount` — text, required. A constant number like "1234", a shorthand ("2k"), or a relative keyword like "30%" or "max".

#### `/work`

- `shift` — subcommand, optional. Play a minigame to fulfill your work shift.
- `stars` — subcommand, optional. View all work stars you have collected.
- `apply` — subcommand, optional. Apply for a job.
  - `job` — text, required. The job you want to apply for.
- `resign` — subcommand, optional. Resign from a job.
- `list` — subcommand, optional. List of available jobs.

## Fun (6)

| Command | Purpose | DMs | Hybrid | Cooldown | Premium cooldown |
|---|---|:---:|:---:|---:|---:|
| `/8ball` | Ask the magik 8ball a question. | yes | yes | 0 | 0 |
| `/clap` | Make the bot say whatever you want with sass! | yes | yes | 0 | 0 |
| `/kill` | Kill your friends in funny ways! (Fake, of course) | yes | yes | 0 | 0 |
| `/rate` | Rate users in various funny ways. | yes | yes | 0 | 0 |
| `/roast` | Roast your friends until they're crispy! | yes | yes | 0 | 0 |
| `/xkcd` | Grabs a random comic from https://xkcd.com/ | yes | yes | 0 | 0 |

### Options

#### `/8ball`

- `question` — text, required. What you want to ask the magic 8ball?

#### `/clap`

- `text` — text, required. what you want the bot to say

#### `/kill`

- `user` — user, required. User to kill

#### `/rate`

- `type` — text, required. Type of rating
- `user` — user, required. User to rate

#### `/roast`

- `user` — user, optional. User to roast.

#### `/xkcd`

- No public options.

## Games (4)

| Command | Purpose | DMs | Hybrid | Cooldown | Premium cooldown |
|---|---|:---:|:---:|---:|---:|
| `/fight` | Fight with other users. | yes | no | 0 | 0 |
| `/game` | Game with other users. | yes | no | 0 | 0 |
| `/trivia` | Answer some trivia for a chance to win some trophies | yes | yes | 10,000 | 2,000 |
| `/wager` | Bet on games with other users. | no | no | 10,000 | 0 |

### Options

#### `/fight`

- `quick` — subcommand, optional. Quickly fight with another user!
  - `user` — user, required. A member in this server.
  - `mode` — text, required. Predefined fighting mode
  - `quantity` — text, optional. Wager quantity (coins if item is not specified).
  - `item` — text, optional. Wager item.
  - `for_quantity` — text, optional. Wager quantity for the opponent (coins if item is not specified).
  - `for_item` — text, optional. Wager item for the opponent.
- `create` — subcommand, optional. Create a custom fight with another user!
  - `user_1` — user, required. A member in this server.
  - `user_2` — user, optional. A member in this server.
  - `user_3` — user, optional. A member in this server.
  - `user_4` — user, optional. A member in this server.
  - `user_5` — user, optional. A member in this server.
  - `quantity` — text, optional. Wager quantity (coins if item is not specified).
  - `item` — text, optional. Wager item.
  - `for_quantity` — text, optional. Wager quantity for the opponent (coins if item is not specified).
  - `for_item` — text, optional. Wager item for the opponent.
- `ranking` — subcommand, optional. View your fight ranking.
- `history` — subcommand, optional. View your fight history.

#### `/game`

- `fight` — subcommand, optional. Fight to the death!
  - `user` — user, required. A member in this server.
- `tictactoe` — subcommand, optional. Play a nice calm game of tic tac toe with your mates.
  - `user` — user, required. A member in this server.
- `rps` — subcommand, optional. Play a nice calm game of rock paper scissors with your mates.
  - `user` — user, required. A member in this server.
- `connect4` — subcommand, optional. Play a nice calm game of connect4 with your mates.
  - `user` — user, required. A member in this server.
- `petfight` — subcommand, optional. Fight with your pet!
  - `user` — user, required. A member in this server.

#### `/trivia`

- No public options.

#### `/wager`

- `fight` — subcommand group, optional. Fight to the death!
  - `coins` — subcommand, optional. Bet coins on fight game
    - `user` — user, required. A member in this server.
    - `amount` — text, required. A constant number like "123" or a shorthand like "2k"
  - `items` — subcommand, optional. Bet items on fight game.
    - `user` — user, required. A member in this server.
    - `quantity` — text, required. Amount of items. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
- `tictactoe` — subcommand group, optional. Play a nice calm game of tic tac toe with your mates
  - `coins` — subcommand, optional. Bet coins on tictactoe game
    - `user` — user, required. A member in this server.
    - `amount` — text, required. A constant number like "123" or a shorthand like "2k"
  - `items` — subcommand, optional. Bet items on tictactoe game
    - `user` — user, required. A member in this server.
    - `quantity` — text, required. Amount of items. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
- `rps` — subcommand group, optional. Play a nice calm game of rock paper scissors with your mates
  - `coins` — subcommand, optional. Bet coins on rps game
    - `user` — user, required. A member in this server.
    - `amount` — text, required. A constant number like "123" or a shorthand like "2k"
  - `items` — subcommand, optional. Bet items on rps game.
    - `user` — user, required. A member in this server.
    - `quantity` — text, required. Amount of items. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
- `connect4` — subcommand group, optional. Play a nice calm game of connect4 your mates
  - `coins` — subcommand, optional. Bet coins on connect4 game
    - `user` — user, required. A member in this server.
    - `amount` — text, required. A constant number like "123" or a shorthand like "2k"
  - `items` — subcommand, optional. Bet items on connect4 game
    - `user` — user, required. A member in this server.
    - `quantity` — text, required. Amount of items. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item
- `petfight` — subcommand group, optional. Fight with your pet!
  - `coins` — subcommand, optional. Bet coins on petfight game
    - `user` — user, required. A member in this server.
    - `amount` — text, required. A constant number like "123" or a shorthand like "2k"
  - `items` — subcommand, optional. Bet items on petfight game
    - `user` — user, required. A member in this server.
    - `quantity` — text, required. Amount of items. A constant number like "123" or a shorthand like "2k"
    - `item` — text, required. Select an item

## Images (3)

| Command | Purpose | DMs | Hybrid | Cooldown | Premium cooldown |
|---|---|:---:|:---:|---:|---:|
| `/animals` | Get animal images! | yes | yes | 0 | 0 |
| `/image` | Generate various images! | yes | yes | 0 | 0 |
| `/meme` | Display a random trending meme from Reddit! | yes | yes | 0 | 0 |

### Options

#### `/animals`

- `type` — text, required. Animal type.

#### `/image`

- `type` — text, required. Image type
- `user1` — user, optional. First user
- `user2` — user, optional. Second user
- `text` — text, optional. First text

#### `/meme`

- `type` — text, optional. Meme type

## Misc (1)

| Command | Purpose | DMs | Hybrid | Cooldown | Premium cooldown |
|---|---|:---:|:---:|---:|---:|
| `/ping` | Pong! See some latency stats. | yes | yes | 0 | 0 |

### Options

#### `/ping`

- No public options.

## Utility (6)

| Command | Purpose | DMs | Hybrid | Cooldown | Premium cooldown |
|---|---|:---:|:---:|---:|---:|
| `/help` | Get help using the bot's commands! | yes | yes | 0 | 0 |
| `/invite` | Get an invite for the bot or to the support server. Also some extra common links to use! | yes | yes | 0 | 0 |
| `/reminder` | Set and manage your reminders. | yes | yes | 0 | 0 |
| `/report` | Report a user breaking Dank Memer's rules | yes | yes | 0 | 0 |
| `/usage` | See your total command usage per command! | yes | yes | 5,000 | 3,000 |
| `/vote` | Get the links to vote for Dank Memer in exchange for cool rewards! | yes | yes | 0 | 0 |

### Options

#### `/help`

- `command` — subcommand, optional. Check more details about a certain command.
  - `command` — text, required. The command you want to see more info about
- `categories` — subcommand, optional. See commands sorted by category and what they do!
- `tutorial` — subcommand, optional. See specific short form tutorials on some commands
  - `command` — text, optional. The command you want to see a tutorial for
- `tip` — subcommand, optional. See a random helpful tip!
- `start` — subcommand, optional. Learn to get started with Dank Memer!
- `table` — subcommand, optional. See a loot table for a specific command
  - `name` — text, optional. The loot table you want to see.

#### `/invite`

- No public options.

#### `/reminder`

- `add` — subcommand, optional. Add a reminder for yourself.
  - `when` — text, required. When do you want to get reminded?
  - `about` — text, required. What do you what to get reminded about?
- `every` — subcommand, optional. Add a recurring reminder for yourself.
  - `time` — text, required. How often do you want to get reminded?
  - `about` — text, required. What do you what to get reminded about?
  - `start_at` — text, optional. When do you want to start getting reminded?
- `list` — subcommand, optional. See all your current reminders.
- `remove` — subcommand, optional. Remove an upcoming reminder.
  - `reminder` — text, required. Reminder that you want to remove

#### `/report`

- `user` — subcommand, optional. Report a user
  - `user` — user, required. The user to report
- `server` — subcommand, optional. Report a server
  - `server` — text, required. The server id to report

#### `/usage`

- No public options.

#### `/vote`

- No public options.
