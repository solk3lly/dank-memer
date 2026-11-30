# Systems and feature logic

Snapshot date: **2026-09-18**. This is a synthesis of the official tutorials, current public catalogs, timeline, blog archive, and all 225 changelog entries. When sources disagree, the newest changelog wins.

## 1. Game structure

Dank Memer is a Discord-based economy and collection game. Its main loops are:

1. Run earning or activity commands.
2. Accumulate coins, items, XP, collectibles, pets, fish, and cosmetics.
3. Improve permanent or semi-permanent progression through levels, achievements, badges, prestige, omega, upgrades, fishing skills, pet prestige, and collections.
4. Spend or exchange resources in shops, crafting, the player market, subscriptions, server events, gambling, and seasonal systems.
5. Compete or cooperate through leaderboards, fights, wagers, robbery, marriage/friends, server pools, events, and giveaways.

The current public command catalog contains 93 top-level commands. Exact options and exposed cooldowns are in [03-commands.md](03-commands.md).

## 2. Identity, settings, and interaction control

- `/settings` controls user-level behavior and notifications.
- `/serversettings` and the web dashboard control server behavior. Dashboard rules can target a command, command category, item, or auto-response and scope it to channels, channel categories, roles, or users.
- `/audit` exposes server-setting changes, which is especially useful for detecting robbery-setting changes.
- `/block` limits direct interactions with another player. Blocking can affect fights, wagers, trading-style interactions, and other user-targeted operations.
- `/disableuse` and dashboard permission rules restrict commands or items.
- `/notifications`, `/currencylog`, and `/fish log` are the first places to check when coins, items, or catches appear to be missing.
- Discord can place a short interaction lock on a user while a command is still active. Starting overlapping commands can therefore fail even when the bot itself is healthy.

## 3. Core economy

### Coins and storage

Coins are divided between a wallet/pocket balance and bank balance. `/deposit` and `/withdraw` move funds; `/balance` reports holdings. Bank capacity can grow from levels and Bank Notes. Bank funds are harder—but not impossible—to lose through robbery because bankrob is a coordinated system.

### Items

Items have a key, type, rarity, base value, market value, net value, use flag, optional use mechanics, tags, and zero or more cosmetic skins. The current site exposes 322 items; see [04-items.md](04-items.md).

Key item operations are:

- `/inventory` and `/item` for inspection.
- `/use` for active items.
- `/remove` for disposal or removal workflows.
- `/craft` for recipes that convert inputs into other items.
- `/shop` for bot-sold inventory and rotating offers.
- `/market` for player listings and acceptances.
- `/trade` for supported trading interactions.
- `/collection`, `/bundles`, and `/showcase` for long-term collection goals and display.

The market supports offers for coins, items, and pets. A listing can permit partial acceptance, in which the accepted quantity, payment, and remaining listing quantity are adjusted together. Private market-offer codes are the recommended way to transact with a stranger; the current rules warn against adding strangers as friends merely to trade.

### Earning loops

The bot has many short-loop commands, including `/beg`, `/search`, `/crime`, `/dig`, `/hunt`, `/tidy`, and `/postmemes`. Longer or specialized loops include work, streaming, farming, fishing, adventures, quests, daily/monthly/weekly claims, lottery, events, and gambling. Most are governed by normal and premium cooldowns. Flows can sequence compatible commands without removing their cooldowns.

### Gambling

The current command catalog includes blackjack, coin toss, high-low, roulette, scratch, slots, and snake eyes. Coin Toss pays the normal win when the predicted side appears and has a very rare edge outcome with a larger payout. Losing certain bets no longer grants XP; this was introduced to discourage low-interaction XP farming.

## 4. Robbery, passive mode, and loss prevention

Regular robbery targets wallet coins; bankrob targets bank funds and needs multiple participants. A player can reduce or eliminate exposure through several layers:

- Passive mode blocks robbery in both directions but restricts hostile/player-affecting actions. As of changelog 2026.38.1 it expires after **90 inactive days**, not the 14 days still shown in an older tutorial.
- Leaving rob-enabled servers or disabling rob/heist in a server removes the relevant venue.
- A Padlock absorbs at least one robbery attempt and can break.
- A Landmine gives an attacker a chance to die and lose resources.
- Sand or Snowball can temporarily prevent a selected player from robbing the user.
- A Fake ID hides the user from the robber-oriented wishlist, but not ordinary leaderboards.
- A healthy pet with defense training may stop a robbery; attack training can make it kill the robber.
- Bank storage reduces exposure to ordinary robbing.
- Crafting coins into vouchers trades some value/liquidity for an item that is not stealable through robbery.

Current rules treat deception around rob-enabled servers as scamming. Merely running a rob-enabled server is not itself scamming if its status is represented honestly.

## 5. Progression and permanent advancement

### Levels, XP, achievements, and badges

Commands can award account XP and levels. Achievements and badges track longer objectives and may grant rewards. The current progression-related interfaces include `/achievements`, `/badges`, `/advancements levels`, `/quests`, `/multipliers`, `/leaderboard`, and `/profile`.

In Flows 2.0's balance pass, the chance for a command to award XP increased from 60% to 70%, maximum base XP increased from 3 to 4, and average command XP rose. The system deliberately favors varied flow-based grinding over repeatedly betting in a single gambling command.

### Prestige

Prestige exchanges short-term economy progress for compounding progression benefits. The official prestige tutorial says the reset includes wallet and bank coins, Dank levels/XP, level-earned bank space, active items, and the multiplier gained from Shredded Cheese; the player returns to level 50.

It preserves major collections and account systems: inventory/showcase items, gems, friends, marriage progress, work history/stars/job/promotions, streaming progress, daily streak, pets, purchased upgrades, fishing progress, Bank Note space, premium weekly XP bonuses, command history, badges, achievements, completed bundles, skins/fragments, and prior Omegas.

Rewards include a profile marker, Prestige Pack, Prestige Coin(s), coin and XP multipliers, and faster level-based bank-space growth. Requirement scaling differs for free and premium users; the 2026.26.0 changelog reduced free-player level and coin scaling.

### Omega and upgrades

`/advancements omega` is a later progression layer with an exclusive shop. `/advancements upgrades` contains permanent quality-of-life or capacity purchases, including advanced profile customization, monthly coins, refresh controls, automatic lottery participation, more flow capacity, and user leaderboards. Exact availability and prices are live data and can change.

### Session tracking

`/session` tracks activity over a chosen interval. The public rollout introduced fishing, gambling, and XP-grinding sessions. Up to five sessions may run at once; sessions can be paused/resumed, multiple sessions of the same type may coexist, and deleting a session deletes its collected data.

## 6. Current streak and inactivity rules

The newest changelog materially overrides the older “Maintaining Your Streaks” tutorial.

| System | Effective rule from 2026.38.1 |
|---|---|
| Daily streak | Decreases by the number of missed days; never fully resets. Item rewards follow the active streak. |
| Stream streak | Also decreases by missed days instead of fully resetting. |
| Streak Freeze | Freezes daily and stream streak reduction while active; it has no other function. |
| Work | A player is no longer fired for failing to work often enough. Required hours remain relevant to promotions and cooldown logic. |
| Marriage | Cannot be lost through inactivity. Marriage levels 10, 30, and 69 were removed. |
| Farming | Crops no longer wilt; anti-wilting upgrade costs were refunded. |
| Freemium | The streak reset window is 36 hours rather than 18. |
| Passive | Expires after 90 inactive days. Passive users can join coin bombs, coin nukes, and revolver minigames. |
| Vacation | New vacations cannot be started. Existing vacations retain their protections until they finish, after which the feature is intended for removal. |

## 7. Flows

Flows are reusable command sequences designed for grinding without repeatedly opening Discord's slash-command picker.

- A flow can contain up to 25 compatible commands.
- The older tutorial describes recording commands in order, saving or discarding the recording, starting by name, and using run/skip/end controls.
- Flows cycle and preserve normal command rewards and cooldowns. A cooldown can stop progression until the player retries or skips.
- Original flows could be imported by ID, edited by their creator, and use pocket-balance or cooldown conditions.
- Market commands and commands requiring a selected user are restricted.
- Flows 2.0 (2026.33.0) rebuilt the UI and backend, added optional item auto-equip, and added premium auto-buy from the coin shop.
- Subsequent updates added auto-use for more items and display toggles for XP, luck, coin multipliers, and pocket balance.

## 8. Work and streaming

Work provides hourly/shift-based coins, promotions, job-specific items, and work stars. Promotions are linked to work frequency relative to a job's required hours; work stars improve item-drop chances. Although “required hours” remain part of promotion and cooldown calculations, inactivity alone no longer fires the player.

Streaming is a repeated activity with XP, levels, sponsors, pay, and a stream streak. A longer streak improves sponsor/pay behavior and stream duration. Under the current rule, missed days subtract from the streak instead of fully resetting it.

## 9. Farming

Every player begins with a nine-tile plot. The primary loop is:

1. Till a tile with a hoe.
2. Water it.
3. Plant a seed.
4. Optionally fertilize; each fertilizer application halves the remaining growth time down to the system's minimum.
5. Wait and harvest the output.

Farm Processed Goods can buy additional plots and upgrades. The tutorial describes up to three plots. Farm tools and seeds rotate through the coin shop. Boosts are stored in `/farm boosts` and activated when useful; only one speed multiplier can run at a time, but a speed multiplier can combine with a different boost such as fertile soil. Permanent upgrades and additional boosts appear in `/farm store`.

Empty tilled/watered spaces can generate surprise items. Water Buckets automatically maintain nearby tiles for their duration. Older material describes crop wilting and post-harvest cleanup; changelog 2026.38.1 explicitly removes crop wilting.

## 10. Fishing

Fishing is a mostly self-contained game with separate equipment, storage, progression, shops, tokens, and collections. The current structured reference is in [06-fishing-reference.md](06-fishing-reference.md).

### Catch loop

- `/fish catch` selects location, tool, and bait and starts the minigame.
- The player moves a tool toward a shadow while avoiding mines. A shadow may be a creature, item, or hazard.
- Bare hands do not break but normally cannot use bait or catch bosses unless the relevant skill changes that behavior.
- Other tools have durability. Bait usually loses durability only when its effect contributes to a catch.
- Catches go to fish buckets, not the normal inventory. A full bucket still permits XP gain but cannot retain new creatures.

### Storage and selling

Players manage catches through buckets and tanks. Buckets have capacity, can be locked, equipped, and renamed, and can gain capacity through skills. `/fish sell` can sell across unlocked buckets and filter by variant, creature type, or value. Creatures can be sold for coins or Fish Tokens; tokens fund the fishing shop.

Tanks protect display creatures from normal selling and accept decorations. Multiple tanks can be acquired. A “Remove All” control returns creatures to buckets and clears decorations.

### Guide, skills, and challenges

The guidebook records discovered creatures, locations, NPCs, time windows, equipment statistics, and completion. Skill Challenges award a limited pool of skill points. Skills can affect storage, sale prices, cooldowns, travel, NPC behavior, catch quality, boss/mythical odds, tool/bait behavior, leaderboards, and idle fishing. Skills can be reset, with a normal waiting period or a gem bypass.

The idle machine catches while running and can restart after collection. Higher skills add controls such as bait or location selection.

### NPCs, locations, and shop

Locations have different catch pools, NPCs, availability windows, and travel time. NPC choices and tasks alter reputation; reputation can unlock shop stock or rewards. Fishing skills and tools can change encounter frequency and outcomes. The shop sells tools, bait, buckets, tank décor, and boosts, often for Fish Tokens.

### Season passes

Each catch grants season-pass XP separate from ordinary account XP. The pass has free and paid reward tracks. Premium ownership preserves continued access to that pass after retirement; Premium+ also unlocks 25 tiers immediately.

As of 2026.34.1, XP goes to the current season and one activated owned past season, not every owned premium pass. Legacy passes at least three seasons old can enter a purchase flow at 110% of their original base price. Season tasks consider accessible locations, current time, owned equipment, and target availability and allow up to three rerolls per day.

### Daily competition and hidden formulas

Daily boards cover creatures, locations, NPCs, bait, tools, and—after 2026.34.1—three mythical creatures. Scores use weighted combinations rather than one point per catch. The exact formulas are not public. Public guidance says creature boards emphasize biggest catch plus volume/quality; location boards emphasize catches, bosses, and variants; NPC boards emphasize reputation plus daily interaction; tool/bait boards emphasize largest catch, breakage, and volume.

### Timed modifiers

Fishing events can temporarily alter token value, gear breakage, location availability, idle rate, NPC availability, visible shadows, chroma odds, season XP, cooldown, travel, quality conversion, and cast placement. The 2026.34.1 update moved toward two randomly scheduled events per week and changed some older event behavior; for example, Quality Time converts regular variants to High Quality at a chance rather than always.

## 11. Pets

The current site lists 45 pet species; see [05-pets.md](05-pets.md).

### Ownership and rooms

- Basic pets can be bought with `/pets buy`; others come from adventures, fishing, passes, shops, achievements, levels, and the market.
- A room holds five active pets. A player starts with one room and can own up to ten, for 50 active pets.
- Only pets in the same room interact. Friendly pairs may breed; hostile pairs may fight and lose levels.
- Overflow and deliberately stored pets enter stasis. Stasis freezes interaction and care. On removal, a pet sleeps for six hours.
- A pet must be in stasis before it can be listed on the pet market.

### Care, XP, and activity

`/pets care` supports feeding, washing, playing, hugging, fetching, walking, and temporary boosting. Care awards pet XP. Fetch sends a trained pet away and later returns rewards through `/pets activity`. Neglect reduces love and can cost levels or cause sickness; sickness limits interaction and can spread within a room. Pet Medicine cures it. Sitters charge per room and per day, provide slower passive leveling, and differ in side effects and fetch support.

### Training and permanent skills

Leveling awards up to 35 training points across attack, defense, sustainability, and hunting. Prestige resets ordinary training to its starting allocation but grants prestige points. A Pet Collar domesticates the pet and enables permanent skills. Published skills affect care cost, breeding prevention or success, XP, sickness recovery/spread, sleep, post-fight recovery, fighting frequency, learning speed, and double fetch rewards. Selling a pet removes learned skills so the buyer can rebuild it.

### Breeding

Compatible pets must share a room with an empty slot and remain happy. After falling in love, they normally resolve a baby attempt after three days. The Loving skill raises success odds; Impatient shortens resolution time. A successful baby matches one parent's species.

## 12. Friends, marriage, and direct social play

Friends can share eligible items or coins and receive expanded slots through premium. Because the rules prohibit using friendship to trade with strangers, private market listings should be used for one-off transactions.

Marriage begins through an accepted Engagement Ring. Interaction can raise relationship love, and marriage levels historically unlocked perks. Current changelog logic removes inactivity divorce and removes levels 10, 30, and 69; older tutorials describing automatic divorce after low-love days are superseded.

## 13. Fights, games, and wagers

`/fight quick` is a ranked 1v1 system with preset modes such as normal, no-defend, single-attack, half-health, hidden-information, and random-action modes. Fighters choose simultaneously each round. Completed fights retain logs, replay, and analysis. Quick fights can award reputation, win streaks, weekly ranking points, and rank titles.

Weekly ranking buckets promote the top portion, demote the bottom, and leave the middle in place. Repeatedly fighting the same opponent yields fewer points.

`/fight create` supports customized moves, health visibility, and teams of up to six total players. Custom fights do not grant quick-fight reputation, streak, or ranking credit.

Wagers add coins or items to a fight. Equal bets and cross-bets use confirmations and automated payout logic. Separate `/wager` and `/game` interfaces cover other supported competitive play. Server pools may not be used as escrow for private fight/game wagers under the current rules.

## 14. Server systems

### Pool and event managers

Servers meeting the member requirement can maintain a shared pool of donated coins and items. Trusted event-manager roles can spend it. Owners can split permissions by event type, disable donations or payouts, lock the pool in an emergency, and inspect donation/outflow logs.

Gems can be donated to a pool in the tutorial's described state but cannot be paid out as ordinary event prizes. Current live behavior should be checked before accepting gem donations.

### Event types

- Giveaways choose one to five winners, run from one to 72 hours, and divide the total prize among winners.
- Raffles charge repeated coin or item entries, run from one to 30 days, and select one winner. Entry proceeds enter the server pool.
- Split or Steal chooses two players. Both split: divide the prize; one steals: the stealer gets all; both steal: neither wins and the prize returns to the pool.
- Server bankrobs distribute a pool-funded heist without charging entry and allow passive users to join; outcomes can include rewards, fines, or death.
- Rumbles integrate the external Rumble Royale experience with automatic prize handling.
- Manual payout supports externally hosted or custom events.

Entry can be restricted by server role, Dank level, message count, account age, or server leaderboard position, subject to the bot rules.

### Discovery, random events, boosts, and leaderboards

The server dashboard can publish eligible servers to Discovery, configure random server and channel events, select announcement channels and ping roles, manage purchased boosts, and expose weekly server leaderboards. Premium servers receive additional controls such as daily/monthly boards, visual customization, and boost allow/deny roles.

### Server shop

Servers can sell Discord roles for bot coins or items, with temporary or permanent duration. The price cannot be tied to prohibited real-money trading or paywall behavior.

## 15. Freemium, voting, gems, and premium

### Freemium

The website reward is available every six hours. A player reveals three randomized cards and selects one; optional ads can unlock the other selections. Claims are delivered to the linked bot account after anti-fraud checks. Each successful visit extends a streak and adds a small luck modifier to future card rolls. The current missed-time reset threshold is 36 hours.

Freemium prohibits alternate-account farming and may reject VPNs, proxies, private relays, or ad blockers. Rewards cannot be rerolled without claiming. The exact loot table changes over time and is documented through changelogs when updated.

### Gems and subscriptions

Gems are premium currency sold through the website and used for paid convenience, passes, boosts, cosmetics, travel, and timer bypasses. Website purchases are linked to the logged-in Discord account; wrong-account or delayed-delivery issues require support.

Premium benefits are tier-dependent and may include weekly automatic rewards, monthly cosmetics, shorter cooldowns, coin/XP/luck multipliers, premium server slots, `/weekly`, automeme, shop discounts, extra reward rerolls, unlimited reminders/friends, profile media/color, pet sitter access, prestige discounts, and robbery shields. The live `/premium info` and `/premium status` commands are authoritative for a player's tier.

### Voting and free rewards

Freemium is not a vote. `/vote` and `/advancements vote` track third-party voting and its separate monthly reward progression. Alternate-account voting violates the rules.

## 16. Cosmetics and profile display

Profiles can show or hide categories such as economy stats, progression, badges, titles, showcases, fishing, pets, and fight data. Advanced customization adds category ordering; premium can unlock images/GIFs and custom colors.

Skins are collectible visual variants for items and other display objects. They can come from levels, omega, vote progression, grind commands, shops, drops, fragments, passes, and seasonal content. Knockout logic prevents some already-owned unique rewards from repeating. Cosmetic systems also include fish-tank décor, pet rooms, fight frames, farm skins, titles, and monthly premium rewards.

## 17. Diagnostics, support, and safety

Before reporting a missing reward or suspected bug:

1. Reproduce it and rule out a one-off interaction lock.
2. Check `/currencylog`, `/fish log`, and `/notifications`.
3. Check the changelog and support announcements for intended changes or known incidents.
4. Record the action sequence, involved user IDs, device/platform, screenshots, and video where useful.
5. Submit through the support server's bug-report process. Exploits—especially duplication issues—must be reported privately and must not be tested or shared.

The current rules also prohibit automation, macros, unauthorized scrapers/services, exploit use, real-money trading, scams, abusive behavior, paywalled bot access, and advertising through bot systems. See [11-rules-and-faq.md](11-rules-and-faq.md).

## 18. Historical and superseded systems

- Prefix-era `pls` commands are historical; the live catalog is centered on slash/hybrid commands.
- The old pet-slot model is explicitly deprecated in favor of rooms and stasis.
- Tutorials describing full streak resets, work firing for inactivity, marriage loss from inactivity, crop wilting, 14-day passive expiry, or starting a vacation are outdated after 2026.38.1.
- Old fishing articles can predate the 2026 skill, season, selling, shop, leaderboard, event, bait, tool, creature, NPC, and bucket overhaul.
- Flows predating 2026.33.0 describe the original system, not the Flows 2.0 backend/UI.
- Blog posts and timeline entries document the state at publication time; they are not normative when a later changelog or current catalog differs.
