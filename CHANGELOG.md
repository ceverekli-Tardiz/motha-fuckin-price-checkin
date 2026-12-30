# Changelog

What changed, **in the words of someone who plays the game**. "Map tier is ticked automatically",
never "refactored initModFilters". Three of these lines land on the update prompt inside the app,
all of them land in the GitHub release, and both come from this one file — so it is not a
courtesy, it is a shipping artefact (`scripts/release-notes.mjs` reads it).

Rules for writing an entry:

- **The top section must be the version in `package.json`.** The release build refuses to publish
  otherwise, because the updater matches releases by version.
- Newest first, `## <version> — <YYYY-MM-DD>`.
- Lead with the line a player would care about most; only the first three reach the in-app prompt.
- Say what is different for them, not what moved in the code. If a change has no player-visible
  effect, it does not need a line.

<!-- minimum_supported: 0.0.0 -->

The line above is an **emergency lever**, not a routine field. Set it to a version number and
every older build stops offering to update and starts saying, in words, that it no longer works —
which is what we want the day a Path of Exile trade-API change breaks old builds mid-league.
Raising it strands everyone below it, so it is edited deliberately and never as housekeeping.

---

## 0.82.0 — 2026-12-30

- Path of Exile 2 items now offer "total to Attributes": Strength, Dexterity and Intelligence added together, so you can search for the total instead of one attribute.

## 0.81.1 — 2026-12-29

- Tablets (Path of Exile 2): searching by experience, item rarity, an additional Essence or Abyss, longer Delirium fog or several Expedition modifiers now finds results. Ticking them used to find nothing.
- A tablet with four modifiers no longer claims to have empty modifier slots.
- "Find in stash" no longer lights up ordinary Abyss tablets that only spawn more monsters.

## 0.81.0 — 2026-12-28

- Tablets (Path of Exile 2): point at a tablet in your inventory and its price appears above it when it has a modifier that sells for a lot. Ordinary tablets stay quiet. It is part of the inventory marks, which you turn on in Settings.
- Price checking a tablet now says which modifier makes it valuable and what tablets with it sell for, and searches by the two modifiers that matter most.
- New "Find in stash" button on tablets: it copies a search text; paste it into your stash search and the tablets with the most valuable modifiers light up.
- Inventory marks (Path of Exile 2): the mark on a unique with shifting colours, such as the ones from a Reliquary, now stays on instead of blinking. It still goes away when you close the inventory.

## 0.80.0 — 2026-12-28

- Inventory marks (Path of Exile 2): a blue "Check" now appears on a unique that is usually cheap but sells for a lot when it rolls well. Press your hotkey on it before you vendor it.
- "Check" is rare on purpose. It only shows when about one in four of that unique sells for at least twice your threshold.
- Ordinary tablets can no longer be marked with a price that belongs to a well-rolled one.

## 0.79.1 — 2026-12-28

- Inventory price marks (Path of Exile 2) now recognise belts, spears and other thin items that were often missed.
- A mark no longer flickers on and off on items it was only just recognising.

## 0.79.0 — 2026-12-28

- New for Path of Exile 2: open your Inventory and uniques worth selling show their price right on their slot, no hovering and no hotkey. If nothing in there is worth selling, nothing appears.
- You choose from what price a unique gets marked. It starts at 20 exalted.
- It is off until you switch it on: Settings → Mark valuable uniques in my inventory. It works at 2560×1440 for now.

## 0.78.0 — 2026-12-25

- When the trade site stops accepting searches for a while, the overlay now says so and counts down the time left, on the Search button and above the results. It used to stay on "Searching…" with no explanation.
- The countdown is there for every item you check during the wait, and the overlay tells you when you can search again.
- An item that could not be searched no longer reads as "No listings found".

## 0.77.1 — 2026-12-25

- PoE2: the app no longer gets you locked out of the trade site after you start it. Expedition gem prices are now measured slowly in the background, leaving most of the search limit to your own price checks.
- If you close the app while gem prices are being measured, it continues where it stopped the next time. It used to start over on every launch.
- The app now sees searches made by your other trade tools on the same connection and holds its background work back when they are busy.

## 0.77.0 — 2026-12-24

- PoE2: map history now shows the gold each map gave you, right under its gain, plus the total for your session and the average for every map.
- Gold is read from the number under your inventory whenever you open it in your hideout. Gold you spend while the inventory is open is not taken off a map.
- It needs the game on a 2560x1440 main screen and turns on and off together with Track gain.
- A map you were already in when XP tracking started no longer shows a partial XP number.

## 0.76.1 — 2026-12-23

- PoE2 Expedition: the price badges and the price list disappear in under a second when you close the game's reward window, instead of lingering for two or three.

## 0.76.0 — 2026-12-23

- PoE2: map history now shows the XP every map gave you, green when you gained and red when you lost, with your deaths right under it.
- Map history is easier to read: bigger text, one solid row per map and fewer columns. Portals sit under the time and the map level under its name.
- XP is read from the XP bar on your screen when you are back in your hideout. It needs the game on a 2560x1440 main screen, and you can switch it off with Track XP.

## 0.75.1 — 2026-12-23

- PoE2 Expedition: the price badges and the price list no longer blink on and off when the reward list is long.

## 0.75.0 — 2026-12-23

- PoE2: Home now shows what each map earned you. Drop your loot in your public special tabs, leave the hideout, and the gain appears next to the map, item by item.
- New Gain and Gain per hour numbers for the session, and the average gain of every map you run.
- Maps you empty together show one shared total instead of a made-up split.
- AFK time is now recognised and no longer counts as map time, in both games.

## 0.74.3 — 2026-12-23

- The currency converter no longer trusts a Currency Exchange full of joke orders. It showed a divine far below its real rate; now it uses poe.ninja when that happens, and says so.
- The same fix covers the rates behind My market and the ones a chat bot reads from the app.
- In PoE2 the "1 divine =" lines under the converter now show the right chaos and exalted amounts.

## 0.74.2 — 2026-12-23

- The price badges next to two-line gem rewards now sit beside their own row. They could land between two rows.

## 0.74.1 — 2026-12-23

- Skill and support gems on the Expedition reward list have prices again. In the new league they were all blank.
- Gem prices take about five minutes to fill in the first time you start the app in a league, then refresh at most once a day.
- If gem prices can't be measured, the list says so and the app tries again by itself.

## 0.74.0 — 2026-12-23

- The price badges next to the Expedition rewards are back. They had been invisible.
- When another window covers part of the reward list, the hidden rows say "Couldn't read this row" instead of showing scraps of text.
- An Uncut Spirit Gem with no level now shows a price range in maps of level 80 and up, from its cheapest to its dearest level.
- Reward counts such as "3x" are no longer lost on a dark screen.
- Long reward names fit in the list.

## 0.73.1 — 2026-12-23

- Drag the Expedition reward list anywhere by its title. It opens in the same place next time.
- The list is dark now, with larger currency icons that are easy to tell apart.
- Click the Price column to sort: most expensive first, cheapest first, then back to the game's order.
- Prices in the list show two decimals, so the unit price times the count adds up.

## 0.73.0 — 2026-12-23

- New Home tab, for both games: your character with its ascendancy art, where you are right now, and how this session's time splits between maps, side areas and hideout.
- Map history: every map you have run, with time, deaths, portals used and side areas such as Abyssal Depths. Your older maps are there from the first launch.
- See your average time and deaths for each map, plus maps per hour for the session.

## 0.72.0 — 2026-12-23

- Expedition rewards: press your price-check hotkey with the mouse over the Runeshape Combinations window to see every reward priced in one list.
- Rewards that come in a stack now show price × count = total, and the star marks the most valuable reward by its total.
- The list follows the game's order. One button sorts it from most to least expensive.
- Expedition prices refresh while the app is open, and gem prices for a new league appear without a restart.

## 0.71.0 — 2026-12-23

- The Stash Tracker now works in Path of Exile 2: total value, a breakdown per tab, prices per item and value over time, in divines and exalts.
- It reads your special tabs (Currency, Essence, Delirium, Runes, Uncut Gems and more). A setup screen gives you the exact name to copy onto each tab.
- Refreshing does not use up your price-check searches.

## 0.70.2 — 2026-12-17

- Tier marks are calmer: P6 or S3 is now a single colour, violet for prefixes and teal for suffixes. Only the roll percentage is colour-graded.

## 0.70.1 — 2026-12-17

- Tier numbers are smaller and line up properly, and each one says P or S again (P6, S3) so you can tell prefixes from suffixes at a glance.

## 0.70.0 — 2026-12-17

- The preview of a seller's item now shows each modifier's tier and how well it rolled, the same way your own item does.
- Tiers are easier to read: one big number per modifier (gold when it is tier 1), a small coloured roll percentage, and a thin bar that is violet for prefixes and teal for suffixes.
- When two modifiers add up to the same stat, each line now shows its own tier instead of both showing the same one.

## 0.69.9 — 2026-12-13

- Checking a Path of Exile 2 item (a Talisman, Trap, Crossbow…) while the app is set to Path of Exile 1 now says so plainly — "wrong game selected, switch Game in Settings" — instead of a bare search error.

## 0.69.8 — 2026-12-12

- Path of Exile 2: a rare staff or focus with "more Spell Damage" now finds its comparables — the search used the wand's version of the mod and came back empty.
- Jewels with "Recover % of maximum Mana on Kill" are now priced against real listings instead of nothing.
- About 50 more modifiers that 1.0 moved onto gear (for example "chance to gain an additional Endurance Charge") can now be ticked; before, only their rune version was known.

## 0.69.7 — 2026-12-12

- Forgemark materials (Crimson Leather, Iron, Copper and Silver, Hides, Gold, Bloodvials) now show their Currency Exchange value — on day one the trade site asked over three times the exchange rate for them.

## 0.69.6 — 2026-12-12

- Path of Exile 2: another 125 reworded or brand-new 1.0 modifiers are now recognised and searched, so fewer lines on a new item show up greyed out.
- About 90 more 1.0 bases and uniques (Kaom's Roots, Seven-League Step, Aegis Aurora and more) are now known by name.

## 0.69.5 — 2026-12-12

- Path of Exile 2 daggers now search on their physical DPS by default — in 1.0 they are an attack weapon, and a rare dagger used to be compared against every dagger on the market.

## 0.69.4 — 2026-12-12

- An item carrying an Upgrading Forgemark is no longer compared only against other forgemarked items — the mark shows on the card but is never ticked by default.
- When two of an item's modifiers grant the same stat (40% and 21% increased Physical Damage), they now search as one total (61%), the way the trade site lists it.

## 0.69.3 — 2026-12-12

- Runes, soul cores and their Bonded effects now show their Path of Exile 2 1.0 values on the item card.
- Mod tiers, item bases and distilled-emotion jewel mods are updated to 1.0, so tier badges match what the game rolls now.

## 0.69.2 — 2026-12-12

- More Path of Exile 2 1.0 data as the trade site keeps filling in: 464 reworded mods and 162 new bases and uniques are now recognised.
- Checked against real day-one items: Crest Shields, traps, bucklers and the new two-handed swords all price against the right market.

## 0.69.1 — 2026-12-12

- Traps with attack speed or critical hit chance now find their comparables — before this they searched the ring-and-amulet version of the mod and came back empty.
- A second wave of Path of Exile 2 1.0 data: 449 reworded mods and 146 new bases and uniques, including every trap base.

## 0.69.0 — 2026-12-11

- Path of Exile 2 1.0 is here: 168 reworded mods and 38 new bases and uniques (Molten Tenet, The Biting Gale, Horns of Brynden and more) are recognised on day one.
- Traps, the new 1.0 item class, now price against other traps instead of against every item that shares a mod.
- The new critical hit chance suffix on 1.0 weapons is compared with weapons, not with rings and amulets.

## 0.68.0 — 2026-12-11

- The chat-bot rate lookup now works for Path of Exile 1 too: it answers for whichever game the app is set to, priced in chaos for PoE1 and in exalted for PoE2.
- PoE1 rates are the same ones the currency converter shows, so the bot and the app never disagree.

## 0.67.0 — 2026-12-11

- For streamers: a chat bot running on your own PC can now ask the app for live Currency Exchange rates (Divine, Exalted, Chaos and a few more), so `!price divine` in chat answers with the same rate the in-game exchange shows.
- Off by default and reachable from your own computer only — turn it on in Settings if you want it.
- Chat spam cannot cost you anything: answers come from a short cache, at most one exchange read per currency every few minutes.

## 0.66.0 — 2026-12-08

- When a new league starts and you are on Standard or Hardcore, the app now moves to the new league by itself the next time it starts, and tells you it did. No more pricing against Standard on launch day without noticing.
- If you go back to Standard by hand, it stays there — you are only moved once per new league.
- Works for both Path of Exile and Path of Exile 2; a league that has ended is still replaced automatically, as before.

## 0.65.2 — 2026-12-08

- Path of Exile 2 1.0 adds Turkish as a game language: if the game is not in English, the price check now says so in plain words instead of running a meaningless search. Keep the game in English for price checks.
- PoE2 items with fractured modifiers now show the Fractured badge on the card, like PoE1 items do.
- PoE2 1.0 preparation: shields of the three new shield classes and the Shadow's traps are recognised instead of being treated as unknown items.

## 0.65.1 — 2026-12-05

- The challenge search box now sits front and centre at the top of the League Challenges tab, bigger and gold-edged, with the match count inside it and a × to clear.
- The cursor lands in the search box as soon as you open the tab, so you can start typing straight away.

## 0.65.0 — 2026-12-05

- The League Challenges tab has a search box: type "map", "delirium" or "boss" and only the challenges that mention it stay on screen, in the same groups.
- When only some steps of a challenge match, the card shows just those steps and says how many it left out.
- Press Escape in the search box to clear it.

## 0.64.0 — 2026-12-05

- New "Craft base" button for fractured and influenced gear: prices the item as a crafting base — same base, item level, influence and fractured mods, any rarity — so you can see its floor next to its finished-item price
- Influenced white bases (Shaper, Elder, Conqueror) are now priced against every scourable item of the same base and influence, like plain whites

## 0.63.0 — 2026-12-05

- White weapons, armour and jewellery are now priced as crafting bases: the search includes magic, rare and unidentified items of the same base and item level, since one Orb of Scouring makes them the same white — an ilvl-85 Cutlass now reads 2-5 chaos instead of 10-25
- The Item Genome panel stays hidden when the item has nothing to read in it, such as a white base with a fixed implicit

## 0.62.3 — 2026-12-05

- Weapon DPS on the item card now shows the weapon's real number at 20% quality (a white Cutlass reads 62, it showed 61.1)

## 0.62.2 — 2026-12-04

- When you sort the listings, a loading placeholder shows until every result has arrived, then the sorted list appears in one go instead of reshuffling as pages land

## 0.62.1 — 2026-12-04

- Armour pieces with one defence type no longer hide comparable items: the search uses the item's total Armour, Evasion or Energy Shield and stops also requiring each local roll, which was dropping listings worth tens of divines
- Item level 85 gear now compares against item level 83 and up, so the same item at 83–84 shows up in the price
- Sorting the listings now loads every result first, so the dearest item is really at the top

## 0.62.0 — 2026-12-04

- Sort the listings: click Price, iLvl or Listed to order them cheapest or dearest first, highest item level first, or newest first — click again to flip
- Prices in different currencies sort correctly, so 1 divine lands above 150 chaos
- The detailed market view has the same sort buttons above its cards

## 0.61.0 — 2026-12-04

- PoE2: armour pieces with flat Evasion, Energy Shield or Armour, and gloves, helmets, rings and amulets with Accuracy or Attack Speed, now find their real comparables. Before, those mods searched the wrong stat and found nothing, so the price fell back to a much rougher match.
- PoE2: Talismans, Charms, Life and Mana Flasks, Tablets and Relics are now priced against their own kind. A rare Talisman used to be compared with every item carrying the same mods.
- PoE2: Charms with a Duration suffix find comparables again, and Tablets are matched on their remaining uses and their type (Ritual, Breach, ...).
- Ready for the PoE2 1.0 launch: new bases and uniques from the live trade site are picked up the same day.

## 0.60.2 — 2026-11-23

- Uniques no longer show the item insight card: it judged unique rolls against rare-item tiers and could call a perfect roll "low rolls". The roll quality bar under the price is the score to trust.

## 0.60.1 — 2026-11-22

- The Challenges tab is now in English, like the rest of the app, tips included.
- Skipped challenges show their remaining steps directly; the confusing checkbox is gone.

## 0.60.0 — 2026-11-22

- New Challenges tab in the Stash Tracker: your league challenge progress, read straight from your pathofexile.com profile, showing only what is left to do.
- Every remaining step has a short how-to note, and challenges are grouped by when to do them: cheap and quick, while mapping, late game, and skip.
- Press Refresh after finishing something and the list updates on the spot — no ticking things off by hand.

## 0.59.1 — 2026-11-22

- Synthesised items can be price-checked again, identified or not (e.g. a Synthesised Circle of Nostalgia used to find nothing).

## 0.59.0 — 2026-11-22

- Stash Tracker marks what may be worth money by what actually sells: jewels, cluster jewels (magic ones too), minion rings, attack gloves, and gear with two strong stats together.
- Refresh in the Stash Tracker reads your tabs again for real, so items you moved out stop showing up.
- Minion resistances on a ring no longer count as your own resistance when searching, so minion rings find real comparables.
- Pricing a stash item now searches its own item type and includes all its mods, the same way the hotkey does.

## 0.58.0 — 2026-11-22

- Viscera (the Wickerman body parts) can be price-checked now, "Greater" ones included, matched on the bonus they grant.
- Filters for this league's new modifiers are no longer switched off as if they did not exist.

## 0.57.2 — 2026-11-22

- Cluster jewels now search by what they actually are: their small-passive type (e.g. Brand Damage) and exact passive count. Ticking that line used to find nothing.
- Cluster jewels with notables no longer require the minor "also grant" bonuses, so more real comparables come back.
- Vaal skill gems (Vaal Arctic Armour, Vaal Venom Gyre…) are priced as the Vaal gem now, instead of as the plain version of the skill.

## 0.57.0 — 2026-11-19

- **Mercenary Warrants can be price-checked in PoE1.** Before, the check found nothing at all. It
  now finds warrants of the same build (a Reanimator against other Reanimators, Infamous ones apart),
  and the card shows the mercenary, its level and every skill with its supports.
- Level and skills cannot be searched on the trade site, and the card says so. Click the Build line
  to compare against every warrant instead.

## 0.56.11 — 2026-11-15

- **Mods GGG reworded for the new league are read again.** Item Rarity on rings and amulets now
  reads "+11% to Item Rarity", and the app did not recognise it, so you could not search by it.
  It — and about a thousand other mods the trade site now spells differently — can be ticked again.

## 0.56.10 — 2026-11-15

- **Transfigured gems are priced again in PoE1.** Checking a gem like Lacerate of Haemorrhage used
  to fail outright; it now finds the market for that exact transfigured version.

## 0.56.9 — 2026-11-15

- **A new league no longer breaks price checks.** When a league ends, the app now switches to the
  new one by itself the moment it starts — for PoE1 and PoE2 alike. Before, a PoE1 check right
  after a league launch failed with "Invalid query" until you changed the league by hand.

## 0.54.1 — 2026-09-12

- **My market's "under" and "cheaper" figures were too big, and are fixed.** A price of 40 against
  a market of 100 said "150% under" — it is 60% under. The "over" figures were always right.
- **A loose match no longer calls your price wrong on a small gap.** When only a loose set of
  look-alikes can be found, it now needs a much bigger difference before it says "overpriced" or
  "undercut". A gap it cannot call reads "loose match — use hotkey" instead of pretending the
  price is fair.

---

## 0.54.0 — 2026-09-12

- **Rare gear and jewels are priced on the stats that sell them.** The price check now picks your
  item's strongest stats for its slot — movement speed on boots, life and defences on gloves — and
  adds or swaps one at a time until 10 to 100 items like it remain. A line under the price says
  what it picked.
- **My market can judge most of your rares now.** Rows that said "too many look-alikes" get a real
  answer, because they are compared the same way.
- **Jewels are compared with jewels.** They used to be searched against every item that could roll
  the same stats.
- Your own ticks always win: change a filter and nothing re-picks behind your back.

---

## 0.53.2 — 2026-09-12

- **You can read the "What is wrong" column now.** It was cutting its own explanations off
  mid-word. The messages are shorter, the column gets the spare room, and pointing at one shows the
  full sentence.

---

## 0.53.1 — 2026-09-12

- **Fewer of your price checks get blocked by work you never asked for.** The trade site limits how
  many searches can come from your connection, and test copies of the app were quietly using up a
  big share of it — enough to leave you locked out for an hour mid-game. They no longer do.

---

## 0.53.0 — 2026-09-12

- **Your own listing no longer helps decide what your item is worth.** When you price-checked
  something you already have up for sale, your own asking price was counted as one of the
  comparable listings — so it partly voted for itself, and always voted "you're priced about
  right". On a thin market that is worth a lot: on one of your gloves it was the difference
  between 3 divine and 6. Your listing is still in the list, marked **you**, so you can see where
  you sit in the queue — it just doesn't count towards the number any more.

---

## 0.52.0 — 2026-09-12

- **My market remembers what you checked.** Reading your listings and price-checking them costs
  real requests, and switching to the Stash tab and back used to throw all of it away. Now it is
  still there — after a tab switch and after a restart — and it tells you how long ago it was read.
  Market prices are dropped once they are old enough to mislead rather than shown as if current.
- **The drawn tab and the list sit side by side.** Reading one no longer scrolls the other off the
  screen. The item pictures and the text are both a size up.
- **A new "check everything" button.** Prices every listing you have not checked yet, dearest
  first. It skips anything already priced, so pressing it twice costs nothing the second time, and
  it stops itself if Path of Exile starts throttling — what it already found is kept.
- **It no longer calls you overpriced when it cannot tell.** On an item whose look-alikes number in
  the thousands, the comparison was against the whole category rather than your item — which had it
  telling you a 3-divine pair of gloves was "120x over the market" while the price-check overlay,
  asked about the same gloves, said 2-3 divine. Those rows now say so plainly and point you at the
  hotkey. The one thing a crowd like that can still prove — that you are asking less than even the
  cheapest of them — is still reported.

---

## 0.51.0 — 2026-09-12

- **New: "My market" tells you which of your own prices are wrong.** It reads the items you have
  up for sale and flags the ones priced below the market, the ones somebody has undercut, and the
  ones that have been sitting unsold long enough that the price is stale. Open the Stash Tracker
  from the tray and pick the **My market** tab.
- **It draws your stash tab, so you can find the item.** Your listings appear laid out exactly as
  they sit in the tab, each one tinted by what is wrong with its price — so a warning ends at
  "it is that square" instead of sending you back into the game to hunt for it. Point at a square
  to find its row, or at a row to find its square.
- **It works in Path of Exile 2 as well as Path of Exile 1.** The Stash Tracker itself cannot run
  on PoE2 — the game gives us no way to read a stash — so on PoE2 that window used to be a dead
  end. Now it opens straight onto My market instead.
- **Reading your listings costs one request, however many you have.** The price, the stash tab and
  how long the price has been sitting there all come with it, so the "stale" warnings appear for
  free. Checking a listing against the live market is a separate button, and it starts with your
  most expensive items, because those are the ones where being wrong actually costs you.
- **Currency conversion in PoE2 is right now.** Prices you can compare at a glance even when one
  item is priced in chaos, the next in exalted and the next in divine — and the rate for divine
  comes from the in-game Currency Exchange rather than a third-party site that was reading it 45%
  too high.

## 0.50.0 — 2026-09-12

- **Price checks stop queueing behind themselves.** The app was pacing itself to a made-up speed —
  slower than the trade site actually allows, while still firing fast enough in bursts to earn a
  one-minute time-out. Checking two items in a row could leave the third waiting several seconds.
  It now follows the real limits the site reports on every reply.
- **It can no longer walk into an hour-long lockout without seeing it coming.** The trade site also
  caps searches over a three-hour window, and the app was completely blind to that one — it could
  only find out by being locked out. It now counts it, and picks up how much has already been used
  so a restart doesn't start over and blunder into the cap.

---

## 0.49.0 — 2026-09-12

- **Your login keeps itself topped up.** Alongside your account session the trade site issues a
  second pass that only lasts a day, and the app used to collect it once when you signed in and
  then let it go stale for good. It now quietly renews itself in the background — no window, no
  interruption, nothing for you to click.
- **Settings tells you where that pass stands.** A line under your account session says whether it
  is valid and until when. It had been expired for six weeks on a working install and there was no
  way to see that short of digging through files.
- **The login message says who you actually signed in as.** It used to claim a capability nobody
  had ever checked; now it just shows your account name.

---

## 0.48.0 — 2026-09-12

- **The Expedition panel tells you when it is still working.** If prices are being measured, gem
  rows now show a waiting marker and a small counter instead of sitting blank — an empty strip and
  a broken feature looked identical, and they are not the same thing.
- **Prices appear as they are measured, not all at the end.** A full measurement takes minutes; the
  gems already done now show up straight away instead of waiting for the last one.
- **When there are no prices at all, measuring starts almost immediately** rather than after the
  usual polite minute. That minute is for refreshing prices you can already see.

---

## 0.47.1 — 2026-09-12

- **The Expedition badges appear about twice as fast.** They were waiting for a second confirming
  look at the screen before showing anything, which bought nothing — the thing being recognised is
  the reward window's own frame, and nothing in the game world can imitate it.

---

## 0.47.0 — 2026-09-12

- **Expedition prices you were still seeing from before the fixes are now thrown away.** The gem
  prices were corrected twice today, but your machine kept using the table it had already saved —
  it was only hours old, so nothing thought to replace it. The app now notices when a saved table
  was worked out a different way and measures again instead of drawing badges from it.

---

## 0.46.3 — 2026-09-12

- **The stray scrollbar over the game is gone.** A grey scrollbar had been appearing at the bottom of
  the Expedition badge strip. It was ours — the little star on the best badge was poking a pixel
  outside its strip and that was enough to summon one.
- **The badges form a straight column now.** They were following the text the app reads, and that
  reading shifts by a few pixels depending on the letters in a row. They now sit on the reward
  list's own grid, which is what the eye expects.
- **The currency coins are readable.** The badge tile was shading towards its bottom corner, which
  is exactly where the coin sits — so the tile was hiding the one thing on it that needed to stand
  out. The shading is flipped and the coin has a pale disc behind it.

---

## 0.46.2 — 2026-09-12

- **The exchange price is a proper badge now, and says nothing else.** It used to be small, dim,
  and followed by an apology about a price the app cannot read. That number is roughly what the
  item is worth, so it is shown plainly; the only extra word is whether it is what you sell for or
  what it costs to buy.

---

## 0.46.1 — 2026-09-12

- Nothing you can see. Internal: a request that fails to reach the exchange no longer looks like an
  item having no market, so a connection problem can't be mistaken for a price of nothing.

---

## 0.46.0 — 2026-09-12

- **Expedition values are converted at the real in-game rate.** They used to go through poe.ninja,
  which prices a divine about a third too high because it reads asking prices. They now use the
  in-game Currency Exchange's own order book, and every tier was re-measured against it.
- **The badges line up with their rows again.** A long reward list used to pile the bottom few up
  at the end of the strip; a badge is now either in exactly the right place or not drawn at all.
- **The currency coins are brighter**, so they read on the pale tile instead of disappearing into it.

---

## 0.45.2 — 2026-09-12

- **It no longer says "no buyers" when there are plenty.** For currency and similar items the app
  can only see the selling half of the in-game exchange. It used to read that as nobody wanting to
  buy, which was wrong — the exchange had thousands waiting. It now says what it can see, that you
  can buy at this price, and admits the sale price is lower and not something it can read yet.

---

## 0.45.1 — 2026-09-12

- Nothing you can see: this release only fills in the notes for three earlier updates that shipped
  without them, and adds plumbing the next one needs.

---

## 0.45.0 — 2026-09-12

- **The Expedition badges show a value instead of a letter.** A tier letter needed decoding; a
  number does not. Each badge now shows roughly what that reward is worth, next to the game's own
  coin for divine, chaos or exalted — whichever the value actually lands in, so the number always
  stays short.
- **The badges no longer sit on the chat scrollbar.** The bottom of the strip used to reach over
  the little scroll control at the left edge of the chat window; it now stops just above it, and a
  badge on the very last row is nudged up rather than painted over it.

---

## 0.44.1 — 2026-09-12

- **The exchange price is one short line now, and it shows up straight away.** It used to be a
  paragraph of advice, and it only appeared on the second or third time you checked the same
  item. Now it is a single line, and a price you have already seen once comes back instantly.

---

## 0.44.0 — 2026-09-12

- **It tells you what you can SELL something for, not what it costs to buy.** You check prices on
  things you already own, so that is the number you want. Where nobody is standing by to buy —
  which is common — it says so plainly and tells you what sellers are asking instead, so you know
  what to undercut.
- **The currency converter was out by a third, and now is not.** It was using a website's estimate
  of what a divine is worth. It now uses the in-game Currency Exchange, where people actually
  trade, and says at the top which of the two it is using.
- The exchange price moved out of the header, where it was easy to miss, into the results area.

---

## 0.43.0 — 2026-09-12

- **Currency, runes, essences and the rest are priced at last.** Checking a Blazing Flux or an
  essence used to say "no listings found" — the market search simply does not carry that kind of
  item. The app now reads the in-game Currency Exchange, the same order book the NPC shows you,
  which covers about 800 of them.
- **It shows the price people are really trading at, not the cheapest listing.** The exchange is
  full of standing offers at silly prices that nobody ever takes; the app looks for where the
  orders actually pile up.
- **When a market cannot be read, it shows nothing rather than a guess.** Some order books are so
  lopsided that no honest number can be taken from them.

---

## 0.42.0 — 2026-09-12

- **The Expedition badges moved onto the book's spine.** They used to sit over the game world on the
  right, where they washed out against the scenery and you could barely see them. They are now small
  parchment tiles down the dark binding on the left, one per reward row, drawn to match the game's
  own art instead of the app's.
- **Gem prices were badly wrong and are fixed.** The values behind the tiers came from a bad
  calculation and were inflated by up to 27 times — some gems were even in the wrong order. Prices
  now come from the same engine your own price checks use, and only from **Instant Buyout**
  listings: if you can't buy it right now, it isn't a price. Two gems have no instant-buyout market
  at all and now show nothing rather than a number nobody can act on.
- **Gem rewards are read properly.** The reward list writes a gem three different ways — at level
  20, unspecified, or as a support — and they aren't the same reward. Before, every one of those
  rows was skipped entirely and showed no badge at all.
- Trade chat can no longer be mistaken for a reward when the reward list is scrolled down.

---

## 0.41.0 — 2026-09-12

- **Expedition rewards now come with a price.** Click a node, and when the Runeshape Combinations
  window opens each reward gets a small value badge — with a star on the best one in that list — so
  you are not picking what to blow up blind. Turn it on in Settings; it is off by default.
- **It stays quiet when it is not sure.** A reward it cannot identify exactly gets no badge at all,
  and neither do vague entries like "Unique Jewellery" that have no price until they drop. A blank
  line means "we don't know", never a guess.
- **Prices say how old they are.** Expedition gem values are measured from live listings in the
  background, at most once a day, and the panel always shows when that happened — league prices fall
  fast and a number with no date is one you should not trust.
- Settings now tells you whether a screen-watching feature can actually work on your monitor,
  instead of sitting there switched on and silently never firing.

---

## 0.40.2 — 2026-09-11

- **PoE2 skill gems can be searched by name now.** A gem's skill name is pinned (and shown selected),
  and its level comes ticked, so a "Leylines" search finds that gem instead of every active gem in
  the game. Before, the name couldn't be selected and the search had nothing to go on

## 0.40.1 — 2026-09-11

- **Sceptres with "Allies in your Presence" mods price correctly now.** An ally resistance buff was
  being counted as your own resistance and searched as a total the market doesn't recognise, so the
  whole sceptre came back with zero results. It's searched on its real mod now (that one alone went
  from 0 to a couple thousand comparables)

## 0.38.3 — 2026-09-10

- **"Reduced cost" mods find matches now.** A tablet's "costs 26% reduced Tribute" (and any similar
  "reduced …" line where less is better) was searched the wrong way round and came back with zero —
  not even the item itself. It's now searched as "at least this good", so it prices properly
- **No more false "wrong game" warning on Ritual tablets.** The "10 uses remaining" line was being
  mistaken for a modifier that only exists in PoE1, so a real PoE2 tablet was told to switch games.
  It's read as the charge counter it is now

## 0.38.2 — 2026-09-10

- **White (Normal) items are priced by their own base now.** A plain "Dueling Wand" is searched as
  a Dueling Wand instead of against every wand, and its base now shows up ticked as the "this base"
  line. Before, the base couldn't be selected and the price came from the whole category

## 0.38.1 — 2026-09-10

- **Sceptres are priced properly now.** A sceptre shows a **Spirit** line you can tick, and it's
  searched by the total Spirit it grants — the number the market actually shops on — so it finds
  real comparables instead of nothing. Before, it tried to match "% increased Spirit" and came back
  empty
- **Amulets that grant passive skills ("Allocates …") now find matches.** These were coming back
  with zero results; they're looked up correctly now, both allocations are searched at once instead
  of one being quietly dropped, and they no longer get greyed out as "no filter"

## 0.37.1 — 2026-09-06

- Fixed the app quietly losing its own log file. If it could not be opened at startup — a moment's
  bad luck was enough — the app kept working perfectly and never wrote another line, which is
  exactly when you most want it. It now retries, falls back to another file, and says which one

## 0.37.0 — 2026-09-06

- **Nothing is downloaded without asking you.** When a new version turns up you get a proper
  window with three answers: download and restart now, download only and install later, or not now
- The check still happens by itself when you open Settings — only the downloading and the
  installing are yours to decide
- Saying *not now* closes the window without throwing the update away; it stays in Settings and on
  the tray icon whenever you want it

## 0.36.1 — 2026-09-06

- The league list works again for Path of Exile 2. It was arriving from the trade site all along
  and being thrown away before it reached you, which is why the league had to be typed by hand
- Because of that, the "a newer league has started" warning could never fire for PoE2 — it had no
  list to compare against. It can now

## 0.36.0 — 2026-09-06

- **Restart now** means restart now. It no longer refuses because Path of Exile is open, and it no
  longer sits there for several seconds before doing anything — it says *"Installing…"* the moment
  you press it and the app comes back on its own
- Opening Settings checks for a new version by itself, so you are not pressing a button to find out
- The update offer now appears in Settings and on the tray icon menu too, not only on the
  price-check window

## 0.35.2 — 2026-09-06

- Settings now has the **Restart now** button next to the message that tells you an update is
  waiting — before, the only button lived on the price-check window, so it was possible to have a
  downloaded update and nowhere to install it from
- Right-clicking the tray icon offers the same thing

## 0.35.1 — 2026-09-06

- If you are reading this inside the app, it just updated itself — which is the entire point of
  this release
- Every download now carries a checksum, so you can check that the file you got is the file we
  built

## 0.35.0 — 2026-09-05

- The app now installs like a normal Windows program, and updates itself from then on
- It asks before restarting, and never restarts while Path of Exile is running
- If an update can't install itself, it tells you where to get it instead of failing quietly
- It now says so when you price-check a PoE1 item while it is set to PoE2, instead of quietly
  searching the wrong market
- Settings points out when a newer league has started, instead of leaving you pricing against
  last league's economy
