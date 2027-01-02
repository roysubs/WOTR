# War of the Ring: Java Client

**Isengard Edition.** The Java client this community has played on for over 15 years,
continued from the original source code by Sean McCarthy and Andrew Poulter. The Isengard
Edition is a nod to Rafamir: the first edition with his *Treason of Isengard*.

**For players who own the physical game.** Friendly games for now.

## Download

### ➜ **[Download the latest version](../../releases/latest)**

Unzip and run: **Java is included** (Windows, macOS 11 or later on Intel and Apple Silicon, Linux x64),
nothing else to install. One download, works on every system. (An older Intel Mac, macOS 10.12 to 10.15, needs one free extra: see `War of the Ring (Mac) - Catalina.txt` in the download.) Your old logs and saved games
load exactly as before.

**Download once, then it updates itself.** The game checks for a new version when it starts (and once a day while it is open) and offers it in a small window, never in the middle of a network game. Most updates are a **quick update of a few MB**: digitally signed, checked before use, and one click to restart onto the new version, with small card-text, picture and sound fixes riding along. Only when a version changes a lot of the game's pictures or sounds will it ask you for the full download again. It keeps its own built-in Java up to date too (**Help → Update bundled Java**), so security fixes such as the recent Java 21 one reach you without a new download.

*Releases marked "quick update" are the small automatic ones; new players should take the latest **Full** release (the button above).*

---

## Getting it started on a new computer

- **If it will not start, open START HERE - if the game will not start.html** in the game folder. It has the steps for your computer, with commands already filled in with your folder, ready to copy and paste
- **macOS may block it the first time** ("Apple could not verify"): the download is not signed by Apple. That page shows the way past it
- **Mac and Linux downloads keep the launchers runnable,** and the launchers say why when the game cannot start

## Play online with no VPN: the lobby

- **The lobby is the front door.** **Multiplayer > Play or Watch Online** lists every public game, 2-player games and 3-4 player tables alike, with **Join** and **Watch** on each line, who is hosting, the game and expansions, the seats filled and how many are watching
- **One button to find a game:** **Join any waiting game, or host one and wait** puts you in an open game, or hosts one for you if nobody is waiting
- **Nothing to install and no router settings.** No ZeroTier, Hamachi or port forwarding: both clients connect out to a relay, as ordinary secure web traffic, so it also works from offices and hotels. A game you host is public unless you tick **Private game**; a private game gives a short room code to send to your opponent
- **Watching is easy.** Press **Watch** on a game in the list. The host decides whether spectators are welcome and is asked to let each one in. A watcher sees the board, the dice and the chat, never a hand, and cannot move anything. Each battle opens in a **Battle view** of its own: both Armies with losses as they are marked, the Combat cards once revealed, both sides' rolls and whose move it is. The Hunt box shows too, to look at only. The gold dice in that view are the hits, with the Combat cards counted.
- **Older Macs:** a new file in the game folder, `War of the Ring (Mac) - Catalina.txt`, shows how to play on macOS 10.12 to 10.15.
- **Read your cards while you choose who starts at home:** that Lords of Middle-earth window, and three more at the start of a game, stay in front and no longer block the game.
- **The Battle box opens again:** in 11.2.2017 to 11.2.2019 it could not open in any kind of game. Please update if you have one of those. A refused attack now also says why.
- **Faster browser version:** it starts in about half the time, and zooming the map is much quicker. In the full client, an open battle uses about half the processor time.
- **Guide, Fellowship, Mordor and Elven Ring questions no longer block the game:** they stay on top while you look at the map and your cards, then answer
- **Card questions no longer block the game:** they stay on top while you read the map, your hand and the Preview Pane, then answer
- **Smoother play in the browser:** the Reference pages (the Hunt, Combat, What's New and the rest) open in 2 to 3 seconds instead of about 25, and dragging an Army no longer stutters
- **3-4 player tables:** the Battle box now works as in a 2-player game. Exact hits, Great Host, the cards that ask a player to choose, and casualties with nothing to choose are all handled there too. Everybody at a table needs 11.2.2019 or newer
- **The right game opens for you.** Each expansion and variant has its own colour in the list. Join or watch a game that is not the one you have open, and the client offers to open it first
- **A lost connection does not end a game.** In a 2-player room-code game both clients reconnect by themselves, and the game waits until you are both back. At a 3-4 player table, a player whose line drops goes back to their own seat while the others play on. After a crash, **Restore and rejoin**, or **Rejoin** in the lobby, brings back your game and your opponent; the seat is kept for them for a day
- **If the two boards ever differ,** the client notices and offers to copy one to the other in the middle of the game; each hand stays with its owner
- **3-4 player team tables** are hosted and joined from the same window, with one room code for the whole table
- **Encrypted end to end.** The two clients agree a key between themselves, so the relay only carries what it cannot read: moves, chat and voice. Both screens show the same short safety code. Dice and hidden hands are protected between the two clients as in any direct game
- **Direct connections are still there:** **VPN and other connection options** opens the address, ZeroTier, Tailscale, Hamachi, Radmin VPN and home network choices as before

## Help where you type, and a calmer screen

- **Type ? in the chat** and the log says where to start: **c?** lists the combat commands, **h?** the Hunt commands and **??** every command. They are never sent to your opponent
- **A menu for the log,** beside Search or with a right-click: copy all of it or just this turn, open it in a text editor, change its font and colours
- **Banners when the game is about to be decided,** on both screens: the Ring-bearers on the last step of Mordor, the Shadow at 10 Victory Points or the Free Peoples at 4, and what has to happen next
- **One box at a time for a card's Hunt tile:** the card's own window for the draw, then the Hunt box with the tile filled in, and a **Card rules** button to go back
- **A Companion who leaves the Fellowship in a Hunt may move at once,** with the regions he can reach lit up on the map
- **A horn for every Nation:** each Nation goes to war with its own sounds
- **Just let me play** (Help → Getting Started) switches off every window that opens by itself when a game starts. The buttons over your hand are off unless you want them, and **battlebox** and **huntbox** in the chat switch those boxes off and on
- **Smoother and steadier:** less work for the computer over a long session, shorter waits when an opponent's connection drops, Undo takes back a victory, and Java updates now work on a Mac

## The Wastes of the Witch-king (beta)

- **Vanali's fan expansion, new in the client:** Eriador comes alive, with Círdan, Halbarad, a new Strider, Dúnadan, the Witch-king, King of Angmar, Sharkey and the Last Prince, new Event cards, and Barrows. Find it under **New Game → Variants**, just above Treason of Isengard, with Lords, Warriors, Kings, Sieges, Cities and Éowyn each optional
- **Two new Factions on the Factions window:** the Rangers of the North and the Barrow-wights, with their own figures, Event and Call to Battle cards, entry conditions and recruiting (with Warriors of Middle-earth). Their card effects are carried out by hand for now
- **Angmar rises on the map** when its King is recruited, and a **Wastes** window holds every card and the rules, so you can read them during play

## War of the Dwarves and Orcs (beta)

- **A new game on its own New Game tile,** a fan expansion for the Battle of the Five Armies: the wars of 2793 to 2799 on a tall hex map, with the tunnels and caves inside the mountains
- **A playable table:** the starting set-up on the map, the generals as figures, both Tactical decks and the Event deck, the Fate and Year tracks, and the rules in the **?** menu. The rules are not enforced yet

## Battles you can put right

- **Both Armies in the Battle box:** a row of figures for each side shows who is left, and updates as casualties come off, so a covered Stronghold is no longer a mystery
- **Take casualties with a click:** click the figures you lose in the Battle box, then **Casualties taken**. A red cross marks those that will all be gone, and a right-click takes one back. Your opponent sees the marks as you make them. The **Take Casualties** window is still there if you prefer it. All of this works at 3-4 player tables too, where everyone needs version 11.2.2008 or newer
- **Combat cards are worked out for you.** The box applies what each card does to the dice, the number to hit, the Leadership and the hits, for both cards together, and says why: Cruel as Death, for example, makes the Combat roll hit on 4+. Where a card gives a choice (Words of Power, Out of the High Airs, Dread and Despair and others) it asks with buttons; the few effects it cannot settle are named, for you to apply
- **Casualties with nothing to choose come off by themselves:** an Army of Regulars of one Nation takes certain hits without a click. Correct the roll and the figures are put right too
- **Eliminate the Army in one click:** when the hits are enough for every unit, a flashing button takes the whole Army off the board, with its Leaders and whatever falls with it. Heroic Death and Fierce Folk are counted as you mark who you give up
- **Borne up on the Wind asks which units it brings:** up to two from the adjacent regions, for one Corsairs figure, and the round waits for your answer
- **A faster Battle box,** and a battle that survives a lost connection: after reconnecting, both boxes pick up the round where it was
- **No illegal Combat cards:** a card whose "Play if" condition is not met is grey, and the refusal says why. The Leader re-roll never offers more dice than you rolled
- **Onslaught and Relentless Assault:** choose the hits on your own Army, and the box offers the right dice. **Dreadful Spells** and **The Spirit of Mordor** ask the player who was hit for the losses
- **Fewer clicks:** closing a battle also ends the action, a besieged defender stands and fights without being asked, and a siege offers Continue only when you can pay for it
- **Fix last roll** corrects a roll with the wrong number of dice. Dice you drop are set aside and come back unchanged if you add them again
- **Exit the box**, at its top right, closes it for both players and leaves the board as it is
- **Casualties in order:** Pre-Combat and Post-Combat losses come off as they happen, the defender's attack first, and only the side that was hit is asked
- **Faramir's Rangers and Rangers of the North** roll their three dice on screen, then the Shadow picks the casualties
- **Treason of Isengard and The Wastes of the Witch-king:** many more cards and special rules now work on the table

## All the cards, during play

- **See every card an expansion adds** from its floating window: Treason of Isengard, The Fate of Erebor and The Wastes of the Witch-king

## Treason of Isengard on the map

- **29 new animations for the Treason cards and figures,** on both screens: Mighty Shot's falling Nazgûl, the Riders of the Mark, Baruk Khazâd!, Samwise, the Silent Watchers, Laid Bare, the Gathering of Wolves and Orcs, Gríma's Whisperings, Éowyn, Faramir, Treebeard, Saruman striding into Orthanc and more
- **Some stay while their card is on the table:** Where the Grey Ships Lie draws sea lanes round the coast from the Grey Havens, Feeding the Fires hangs smoke over Fangorn, and under Many Guises selecting Saruman rings every region he can reach
- **Gollum, Gangrel Creature slinks** with a trail of creeping eyes. Type **anim toi all** to watch every one
- **Faramir and Éowyn:** Faramir now counts as a Level 2 Companion while with the Fellowship, so he can be Guide or casualty and Gollum waits until the Companions have really gone. Éowyn adds her Leadership to her Army. When Faramir joins while Gollum is the Guide, Faramir takes over as Guide
- **Network games:** the Hunt box now always opens on both screens (it could fail in Mordor after a casualty changed the Guide). On a Mac, the launcher now makes the bundled Java runnable after a fresh download

## War of the Jewels: a huge update (beta)

- **hekmo's revised cards:** all 128 Event cards and the 23 champion and minion cards, with new titles in the hand
- **New figures from hekmo,** used with their kind permission: champions, minions and armies each have their own miniatures, the armies on bases in their nation's colour. **View → War of the Jewels** brings back the War of the Ring figures
- **A tidier, clearer board:** card slots like the War of the Ring ones, larger Strongholds, an Angband box, tracks and Political boxes that take only their own markers, and see-through Fate, Shadow, Guide and Quest boxes
- **Easier to follow:** click an Army or a region and its border lights up, and units slide from the region they leave to the one they enter
- **The Quest for the Silmarils:** Fate Tiles with their own Quest window (click the word **Silmaril** on its track to show or hide it), Silmaril tokens and Silmaril dice, and the three Silmarils set in the Iron Crown beside Angband. Beren starts on the Quest
- **Champions:** the Champion deck reveals from **F5** or at Draw Cards, Champion tokens wait on the tracks, every character has a Details card, and the champion texts match the new cards
- **The Hidden Kingdoms** start on the table with a soft glow round each realm, and the **Oath of Fëanor** has its own box: click it and read either side
- **It explains itself:** hover the boxes, decks, tracks and dice for the rules, **Shift+hover** for the lore, and the help window and welcome tabs cover how the game plays
- **Closer to hekmo's set-up:** armies named for their houses, set-up from hekmo's own layout, 7 Shadow dice, and no Maneuver Dice or terrain superiority



- **Try changes without touching the game's files.** Put a changed card, board or set-up file in **woj/sandbox**, under the same folders and name as in **woj**, and it lies over the original. Type **woj reload** to see it, **woj sandbox** to list it, **woj sandbox off** to go back to the standard game
- **Two players stay in step:** on connecting, the two sandboxes are compared and both screens name any difference. **woj push** offers yours to your opponent, who sees the file list and chooses
- **Never mistaken for the real thing:** SANDBOX in the window title, a notice on both screens and a line in the game log

## 3 and 4 player team games

- **Two players a side, or one against two.** **Multiplayer → Host a Team Table (3-4p)** gives you a table code; the others choose **Join a Team Table** and type it. Gondor and Rohan against the Witch-king and Saruman, each with their own Nations
- **The client keeps the table:** the Leading Player and the order of play, each player's own hand (your partner's cards face down to you, a coloured dot on every card), fair dice answered by the other team, and who may move what
- **Come back any time:** drop out and join again to take your own seat back; load a saved team game and host it, and the others are switched to the right game as they join
- **Choose your seat, or just watch:** the Join form has a Seat box for the seat you agreed on, and **Watch only** asks the host to let you follow the game (watchers see the board and chat, never a hand)
- **Voice for the whole table:** with voice on, everyone at the table hears everyone, as round a real table
- **Shared hands sorted by player:** your partner's cards and yours each sit together, Gondor's before Rohan's, the Witch-king's before Saruman's
- **Lords of Middle-earth and Kings of Middle-earth at a table:** the Gondor player chooses the Elven Ring as the Lords rules say, and in a Kings Corruption attempt the Shadow player taking the action draws the tiles
- **New tutorial, 3 and 4 Player Games** (Help → Tutorials): everything you need for a team game in three minutes
- **New, so tell us what goes wrong:** report it at [Issues](../../issues) with what happened and a **File → Save Now** log

## Warriors of Middle-earth: Factions, Ships and Spiders

- **Bring your Factions into play and recruit them** from the Factions window, the figures in reinforcements or Strider, with the die checked for you; the Dead Men are raised with their Companions, and the Stone of Erech figures count
- **Each Faction speaks as it enters play,** and a card that adds to a Faction's starting setup holds the figures until it does
- **Ships of Great Draught, planned on the map:** choose two moves or a move and attack; reach rings, routes and targets are drawn in red and yellow, a Corsair ship sails each route before the Army moves, and both players see the route until End Action
- **The Craft of Shelob, Evil Things and Children of Ungoliant** open a window before the card is played, so you see what it will do
- **Paths of the Dead** are traced as a dotted line through the mountains to Erech, and the Faction counts on the map are easier to read
- **The Hunt window counts Sméagol** as a casualty you may take
- **Advance and Retreat know the Factions:** Dead Men, Ents and Eagles stay (shown greyed); Dunlendings and Spiders may advance and must retreat with their Army, and fall with it; Corsairs may go or stay, only where they may sail. At most 5 Corsairs or 3 Dunlendings in a region
- **Special dice recruit:** a Muster on a Keeper, Lesser Minion or Kings Ruler die opens the recruit menus like an Action die, brings a Faction into play and triggers The Stone of Erech

## Tidier moves and tours

- **Track counters stay on their tracks,** and Army pieces stay off them
- **French and Dutch tours fully translated,** the tutorials window follows your tutorial language, you can change it inside a lesson, and Left / Right page through the tour
- **See the Treason of Isengard option cards** from the (i) buttons in the New Game window

---

## The big ones

Everything below is new in the Isengard Edition. Take the illustrated **Welcome Tour** (it opens from What's New, or **Help → New Features Tour**) for a walk through it.

- **A smaller download, languages on demand.** The download is about 280 MB smaller. Every language's menus, tour and tutorials are included; the translated board and cards of German, Italian, Russian and Spanish are fetched once, signed and checked, the first time you choose **Full board & cards** for that language in **View > Language**.
- **It updates itself.** The game checks for a new version at startup and once a day and offers it in a small window, never in the middle of a network game. Most updates are a **quick update of a few MB**, digitally signed and checked before use, with card-text, picture and sound fixes riding along; **Restart now** brings you straight back on the new version. The built-in Java keeps itself patched too, and double-clicking **wotr.jar** now works even if your computer's own Java is old: it reopens the game on its built-in Java.
- **Four victory endings.** A Military Victory raises a painting of Barad-dûr (or, for the Free Peoples, Théoden facing the Witch-king's fell beast) out of the map while war-map arrows creep out to every Settlement that won it. A Ring Victory replays the whole journey: the Ring-bearers walk from the Shire to Rivendell and on along the way they really went to the Cracks of Doom. A Shadow Ring Victory ends with the Eye of Sauron. Each comes with about 17 seconds of music. Type **anim spmv**, **anim sprv**, **anim fpmv** or **anim fprv** to see them.
- **The story so far, as a film.** Type **anim history** (or **anim replay**) and the board goes back to the start of the game, then every move slides along at a steady pace: crossed swords over each battle, banners as Nations go to war, the Eye on the Ring-bearers. Click the map to stop.
- **The map moves.** Every Companion, Minion, Nazgûl and Eagle moved in an action leaves a trace until the action ends: flight arcs for Nazgûl and Eagles, walking routes with a circled step count that turns red past their Level, and a STOP sign on any Shadow Stronghold the route enters. A Nation going At War raises its banner over its lands; an Eye tile brings the red Eye to search over the Ring-bearers. **Separate...** in the Preview Pane shows where Companions may go. All of it can be turned off (View › Options › Map animations).
- **The Fellowship's route, shown.** A reveal or a declaration logs the exact route ("Reveal: Hollin -> Moria -> Dimrill Dale") and draws it on both screens, with the Ring-bearers walking it; when routes touch different places, the Free Peoples choose, so the Stronghold and Balrog tiles are exact.
- **Agreed Play: Comfortable or Strict.** Agree at the start how much the client helps (optional-ability prompts such as the White Rider, the Sorcerer and Gandalf's Guide draw); illegal plays are blocked in both, and the choice is logged.
- **The Current Action tray.** When the map is zoomed in and the Current Action strip is off screen, a copy slides into the corner with the Hunt Box and both sides' VP, and works like the real one.
- **Cards that do their own work.** Servants of Sauron, His Will and His Malice, Her Own Offspring, A Great Fleet, Craft of Shelob, By Chance or by Foresight, The Union of All Our Strength and more pick and place for you; Challenge of the King and Premonition of Danger draw their tiles one by one onto the table. The Hunt panel knows all eight special Hunt tiles.
- **Solo just flows, and starts in one click.** On a fresh game, turning Solo on (Game › Solo Game, or saying yes when DRAW CARDS offers it) offers a **quick start**: both sides draw their turn 1 cards, Gandalf is the Guide, one Eye goes in the Hunt Box, both sides roll, and the Free Peoples act first (Lords of Middle-earth uses every variant Companion; the Battle of Five Armies gets its draws). Type **quick-solo** for the same. From then on the client hands the table to whichever side acts next: after END ACTION, PASS or Esc, after the Action Roll, whenever one side is waiting on the other, and through every step of a battle and a Hunt. A small fading note says when it switched; Act as still lets you switch by hand.
- **Gandalf the White and Aragorn in one click.** With a Will of the West die being played, click Gandalf the Grey in the casualties to bring in Gandalf the White (only the legal places are offered: Fangorn or an unconquered Elven Stronghold), or click Strider in Minas Tirith, Dol Amroth or Pelargir to crown Aragorn, Gondor activated with him.
- **Point things out.** Type **pointer** and click places on the map to draw a route both players see; **pointer flying** draws a flight arc; **pointer bofa** (also **range-bofa**) measures the Battle of Five Armies range finder from an exact point to a region and says In range or Out of range. End Action clears them.
- **More cards and rules handled.** The Grey Company, House of the Stewards, Fathers of Trees, The Dead Men of Dunharrow (with its attack roll), Swords in Eriador, Rangers of the North, Éomer, the Musterings and the Elven musters place their units; Tom Bombadil and A Power Too Great keep Shadow Armies out; Wormtongue holds Rohan passive; a card reveal through a Shadow Stronghold such as Moria opens the Hunt panel for just its Stronghold tiles; Gandalf the Grey Wanderer's Guide draw is offered even after a card that draws.
- **More life on the map.** The Elven Rings drift and burn when used (and a spent Dark Ring sinks off the board in a rising flame), Corruption slides, a portcullis drops on a siege, the Balrog breathes fire, Gandalf the White shines and Aragorn is crowned, a fallen Companion fades, over-stacked regions flash red, and each new turn gets a banner. The history film draws trails and routes, with pause and speed keys.
- **Help level: Normal or Expert.** Expert keeps every rule enforced but drops the explanations: no pop-ups for things the client has already done and logged, shorter Hunt steps. Normal explains each step for players still learning.
- **"Not done" notes, not pop-ups.** When your own client refuses something (a card with no die to play it, Choose with nothing selected, Esc during an unfinished Hunt or battle), an amber note appears over your hand for a few seconds instead of a window to click away.
- **Characters speak.** New voice lines for Gandalf (the Grey, Keeper of Narya, the White), Strider, Aragorn, Saruman, the Witch-king and the Mouth of Sauron as they enter play or become the Guide.
- **Reference sheets in the box.** The updated **War of the Ring Almanac** and **Almanac, Expansions**, plus the **Warriors of Middle-earth One-page Summary** and **All Companions and Minions** (by roysubs), ready in the Almanacs folder, the Bookshelf and the "?" menu.
- **Quick Save, your name.** File → Quick Save proposes a name you can change, and never overwrites a different save by accident.
- **Play online, step by step.** Play on Network now walks you through it in order: your game, then pick a way to connect (ZeroTier, Hamachi, Radmin VPN or the same home network, with what is installed and an Install button for what is not), then host or join. Hosting copies your IP and the waiting box shows it big, so you can always give it out.
- **Voice chat built in.** Push-to-talk on F6 or open mic, each player's own choice; the mic turns green only once voice really connects, and hovering it shows your opponent's mode.
- **Your shortcuts, by mouse.** The Preview Pane offers buttons where they apply: Upgrade / Downgrade, Flip, Random Companion, WWSAT discard and Use Ring (click the Elven Ring label to see the rings together). The turn button reads END ACTION while your die is in play, and a Palantír beside the mic opens the Event Cards.
- **Hear a card.** A small ♪ button in the Card View plays the card's sound clips in order, only on your computer.
- **Any character in one click.** Ctrl+Shift+click a Companion or Minion in the Preview Pane for their Level, Leadership, Action die and a short summary of their abilities.
- **Character musters by the rules.** Saruman, both Witch-kings, both Mouths of Sauron, the Balrog, Gothmog, Gandalf the White, Elrond and Galadriel are checked the moment they enter play, with a one-click Take him back or Move him. Strider, Dúnadan's Guide die goes to the Fellowship Box as the card says.
- **The Fellowship phase, guided.** The FELLOWSHIP button declares the Fellowship and applies the healing and Nation activation for you, marks the farthest regions it can reach (or healing places, or the way to Mordor) as dots, borders or whole regions, offers **Enter Mordor** at Morannon or Minas Morgul, and on turn 1 lets you choose the turn 1 Guide.
- **The Guide is always right.** Whenever the Fellowship is left without a Guide, a picker shows each Companion with their Level and only the highest Level can be chosen. Gollum steps in by himself, Sméagol is always the Guide as his card says, and **We Shall Get It** enters play whenever he leaves, except when Gollum replaces him. AD ROLL waits until the Guide is right.
- **Reveal the Fellowship, step by step.** A Reveal tile offers **Reveal the Fellowship?**; the reveal window opens on both screens, greys the regions it cannot enter and refuses an illegal move. A Hunt can be **hidden and resumed later**, like a paused battle, and on the Mordor Track every move draws a tile, even with no dice in the Hunt Box.
- **The Random Companion is the Shadow's pick,** as the rules say: the Free Peoples ask, the Shadow chooses from a list that hides Lords of Middle-earth versions, and the casualty is shown on the table for both players.
- **Elven Rings enforced.** One ring per player per turn (the Keepers' own abilities apart), the used ring flips and passes to the Shadow, and the rule shows only to you.
- **Political Track buttons.** Advance a Nation or move it to At War from the Preview Pane, and the Shadow's **Stormcrow** button appears only when the card is on the table and the Nation is not At War. Upgrade and Downgrade refuse when the replacements have run out.
- **Lords of Middle-earth, in order.** Special dice after the Action roll (an Eye goes to the Hunt Box, two or more open a picker), the Balrog's political advance and his optional Sauron unit, the starting Guide after the Council of Rivendell, and the Almanac's order of play after a declaration or reveal, with Worn with Sorrow and Toil discarded for you.
- **The rulebooks come with the game.** War of the Ring, Lords, Warriors, Kings and Sieges of Middle-earth, The Battle of Five Armies, both Rules References and The Breaking of the Fellowship all open from Books (Ctrl+/), with the updated War of the Ring Almanac.
- **New Game tells you everything.** Hover any expansion, extra or scenario for a full tip that stays up while you read: every Faction by name, the card counts, the new dice, who made each scenario, its story and how to win.
- **Dark Chieftain forfeits in the Battle box:** the Shadow picks the forfeit in the box, a button for each Dark Chieftain in this battle plus No forfeit.
- **The Free Peoples' battle-stoppers.** Play **Scouts** as a field defender and the Battle box offers **Scouts: retreat** (or **into siege** at a Stronghold) before the Combat roll; play **The Forest Is Rising** or **The Terror of the Dead** and it offers to end the battle at round end. Never when the card was cancelled (Swarm of Bats, Lord of the Bats, either Brand), and a cancelled card is struck through with what cancelled it.
- **The rules that bite, enforced exactly.** **Captain of Despair** works as the card says: from the action after it is played, every Shadow Character die goes to the Hunt Box; it can only be played with the Witch-king in play and Gollum not the Guide; and both players are told the moment it must be discarded. **The Black Captain waits for war**, and `att` refuses an Army that is not At War, like the Preview Pane.
- **No die, no card.** Double-click a card with no Action die in Current Action and nothing happens, with a private note only you see, so an off-turn slip never shows your opponent a card.
- **Over 50 ways to play, from one New Game window.** Every expansion alone or together, the official scenarios and the fan-made variants: over 50 unique game combinations, and over 100 with the optional extras such as Cities.
- **Solo plays like the real thing.** In a Kings of Middle-earth solo game, Act as the Free Peoples and the Hunt Pool shows only tile backs; Act as the Shadow and you see the faces, exactly as each side sees it online.
- **Type anywhere, and Ctrl+Space.** The chat line is a command line: `find fang` flashes Fangorn on the map, `att lorien` starts a battle, `#valinor` opens an Event card with its Almanac notes, `!valour` shows a Combat card's ruling. **Ctrl+Space** opens a palette of every command; **View → Chat Commands** has a Getting Started page.
- **One button for the whole turn.** **NEW TURN** recovers your dice and draws your cards, then becomes **AD ROLL** (rolls your Action dice; the Shadow's Eyes go straight to the Hunt Box), then **PASS** whenever you hold fewer unused dice than your opponent. Tiny **C / S / F / F+** buttons draw a card in one click.
- **Your dice, right every turn.** The extra dice for Gandalf the White, Aragorn, Saruman, the Witch-king and the Mouth of Sauron join by themselves, and a popup explains every die you have and why, with the Hunt Allocation minimum and maximum for the Shadow.
- **The rules people forget, handled.** Empty Event decks are skipped (never reshuffled), an empty Faction deck is reshuffled, and in Mordor the Ring-bearers take their Corruption if the Fellowship did not try to move or hide (it asks first).
- **Battle Resolution, rebuilt.** One click rolls the current step, the Leader re-roll offers 0 to 5, a Post-Combat roll waits its turn, and White Rider, the Sorcerer, Brand and the Mouth of Sauron sit with the Combat cards, lit only at their moment. A Dark Chieftain's synergy forfeit glows gold.
- **The Hunt Resolution helper (Ctrl+M).** Hunt Level, the number to hit and re-rolls worked out from the board, damage in rulebook order. The Fellowship-move die now follows the rules: it goes into the Hunt Box at Esc, after the move.
- **Attack and Hunt buttons** in the Preview Pane: pick a neighbouring enemy Army to attack, with both sides' strength shown.
- **Cards only go where they belong.** Hands and decks refuse the wrong pieces, with the reason; the Faction Cards Temporary Hand takes only Faction cards.
- **Sound.** A clash of swords as battle opens, a Grond roar, character voices, and a volume slider for each kind of sound.
- **Make it yours.** Responsive Options in columns, a regrouped View menu, and Gandalf the White standing or on Shadowfax, whatever the game.
- **All three expansions, one system.** Play LOME, WOME and KOME alone, in pairs, or all three at once, with every special die handled for you, each in a floating overlay that stays out of your way.
- **End a game the right way.** When the game is over, both players agree the result and the clients swap hand keys automatically, so each side keeps a log that replays with every card showing, and the result goes into the statistics. Perfect for tournaments and reviews.
- **No Java to install, on every system.** Built in, for Windows, macOS 11 or later (Intel and Apple Silicon) and Linux. Download, unzip, run.
- **Watch it, and tell its story.** Replays with a replay bar and Ira mode, the Chronicle written for you turn by turn, full statistics, and one Reference window for every rule and card (Ctrl+/).
- **Fair play, locked down.** Both serious exploits from V8 are closed, and a tampered client still can't cheat you: dice and draws can't be steered, forged Corruption tiles are caught, your hand is sealed with a key only you hold, and anything a dishonest copy sends is refused and logged.

---

## Move, attack and click: the mouse does it all

- **Drag to move.** Press on your Army and drag it: the region under the mouse lights up along its border, and letting go moves it there with every check a move makes.
- **Drag onto the enemy to attack.** Drop your Army on an adjacent enemy Army and the battle opens; your Army stays put.
- **Or click, then right-click.** Click your Army and every enemy Army it can attack flashes; right-click one to attack.
- **Click anything for what it can do.** A Will of the West die lists every use open to it; a die changes face or rolls; an Elven Ring is used; Saruman with a Muster die offers the Voice of Saruman; a character shows its details and actions; a Political counter advances. Only what is legal is offered.
- **The New Features Tour** (Help menu) opens with these, and the Keyboard First and Playing Solo tutorials cover them too.
- **Click the die in Current Action** on the map for the same menu as in the Preview Pane: a Will of the West leads with everything it can do.

## Tutorials for experienced players

- **New: The Battle and Hunt Boxes.** How the two boxes run a battle or a Hunt in a few clicks: they open themselves, work out the dice, the number to hit and the re-rolls, step both players through in order, tidy the cards away and label every roll for your statistics.
- **Every tutorial in your language:** all eighteen are now in Chinese, Deutsch, Dutch, French, Italiano, Russian and Spanish.
- **Pick the tutorials' language** at the top of the Tutorials window: play on an English board and learn in your own language. Buttons are named as you see them, with the translation alongside, in the tutorials and the New Features Tour alike.
- **Help › Tutorials...** is now the first item in the Help menu: the visual tutorials on the live board are the best way in.

## Play from the keyboard, or click: both work

- **Battles from the chat line.** `att osg` starts a battle; `cc` lists your Combat cards and `cc2` chooses one; `c5`, `l3` and `p3` roll the Combat roll, Leader re-roll and a card's extra roll; `rt pel` retreats (or `rt` for a picker of the legal places); `adv` advances the whole Army (type it early and it waits, only on your screen, until the region is free); `advp` opens the Advance picker. Every word works the same with the Battle box open or with keyboard-first play.
- **Rolls that count their hits.** Add the number to hit, `c5-5` or `l3-4`, and the client counts and logs the hits; with the Battle box open it colours that roll's dice by your number, on both screens.
- **The Hunt in one word.** `h` makes the whole Hunt roll from the board (the dice, the number to hit, the re-rolls, Uglúk included), re-rolls the misses, and on a success draws the Hunt tile. `h32-5` sets it yourself.
- **Keyboard-first play.** What used to be "old-school play" is now **View › Toggle keyboard-first play**: no boxes or animations, the chat words for everything.

## Effective luck

- **How much your luck mattered.** A new **Effective luck** tab in Statistics: in battles a hit only counts if the enemy Army could still take it (a Regular one hit, an Elite two), so five 6s against one Regular are one useful hit; in the Hunt only success counts. Each side's figure is what its rolls achieved against what the same rolls achieve on average, worked out from the exact odds.
- **Every roll in the right bucket.** Rolls made with the Battle and Hunt boxes or the chat words are labelled Combat (by phase) or Hunt, so the luck charts split them correctly; Combat cards with a fixed effect (Valour, Desperate Battle, Advantageous Position and more) set the number to hit by themselves.

## Luck you can see

- **Luck so far, any time.** Type `luck-rolls` for a banner with each side's battle and Hunt luck this game: every battle die against the average, and the hits that really counted. It stays until you click it, and the same summary opens when a game ends, with buttons to watch the game back or open the full Statistics.
- **The Action Dice banner tells the whole story.** Dice already used are faded, and the dice the Shadow put in the Hunt Box before the roll are shown first.

## Rules the client now checks

- **Leader re-rolls have the right number of dice,** also when you roll with Ctrl+1 to 5: the log says how many you may re-roll, and a roll with too many is refused before the dice are thrown
- **Denethor's Folly in Kings of Middle-earth:** no Free Peoples Combat cards where Denethor is, unless he is Awakened
- **Politics at the end of the action,** as the rules say: an attacked Nation moves on the Political Track once the action ends, so a battle is decided before a Nation goes to war.
- **Armies and Characters move by the rules.** An Army moved with a Character die needs a Leader, Nazgûl or Character with it; Nazgûl and Minions flying alone never enter a Free Peoples Stronghold that is not besieged. Each gets a notice with Back out, or Keep it when a card allows.
- **The Hunt Allocation by hand** keeps to the maximum (one die per Companion), and a Lesser Minion, Faction or Ruler die is always rolled, never allocated.
- **Wormtongue** lets any appropriate Companion activate Rohan, Merry and Pippin included, and a real attack on Edoras or Helm's Deep activates it too (walking into an empty one does not).
- **Lure of the Ring** counts Sméagol at the highest Level in the Fellowship, and a Back out's return is never flagged again on the opponent's screen.
- **Dice stay on their own side,** an Elven Ring changing a die is asked for (or not), and **Worn with Sorrow and Toil** offers the Shadow its choice of discard in Comfortable rules.

## The Will of the West, in one menu

- **Click a Will of the West die on Current Action** and a menu lists what it can do right now, in every expansion: bring in Gandalf the White or Aragorn, discard The Palantír of Orthanc, Denethor's Folly, The Lore of the Elven Rings, Huge and Horrible or Treason's Misty Passes Shut, or make the Lords Balrog inactive. What cannot be done yet is greyed out with the reason.
- **Click an Elven Ring on the map** to use it, the Keeper's ability or the base ring as you choose.

## History, bookmarks and saves

- **Replay > Watch this game so far.** At any point, the current game plays back on the map with its Chronicle; Esc returns you to your board.
- **Click a Chronicle line** in Statistics to see that moment on the board, or to open the full log replay paused right there: ideal for a judge or a game review.
- **Bookmarks.** Name the moments that matter; they live in a small file beside the log, never in the log itself. **Zip with bookmarks** puts a game, its bookmarks and its stats in one file to send, and Load Game opens it directly.
- **One Load Game, one Save Game** in the File menu (Ctrl+L, Ctrl+S), the old file dialogs a button away.
- **Bookmarks stay on their line** even when earlier Chronicle lines are folded away, and a zip is never written over an older one.

## Online and on the map

- **Board check.** At the end of every action the two clients quietly compare their boards and offer Synchronize if they ever differ.
- **Point and plan.** `ping dale` flashes Dale on both screens; `plan` draws a route only you can see.
- **Fallen heroes, one at a time.** Each "has fallen" scene plays in turn, and a figure that brought a die shows it greyed and crossed out: not recovered next turn.
- **Smooth floating cards:** dragging the Kings, Isengard, Factions and other cards, and Whisperings, is silky again (about ten times less work per frame).
- **The Hunt Box always shows every die,** even when several are moved in at once.
- **New since you last played.** After an update, What's New shows only what is new since the version you last ran.

## Treason of Isengard 3.1

- **Rafamir's latest cards,** the corrected Turn Zero cards and the Kings Gríma tableau; Saruman brings the **Orthanc Die**, the **Gollum tile** works as its own tile, and the Isengard card has rows for the Orthanc Die and Gollum Tile reference cards.
- **Many Guises** is discarded with a Character die when Gandalf the White finds Saruman, as the card says.
- **Click the Orthanc Die or Gollum Tile row** for its reference card in the Preview Pane, with a formatted text version under Details.
- **North and South Dunland start empty,** as Rafamir intends; their Isengard Regulars wait in the Reinforcements.
- **Faramir, Treebeard and Éowyn** sit at the top of the Force Pool, just after the dice.
- **The character cards show at a sensible size** in the Preview Pane, the same as the Kings of Middle-earth cards.
- **Gríma's Whisperings floats with the cards:** click it or a Kings / Isengard card to bring that one to the front, drag it by its title bar, or pop it out into its own window (a second screen too).
- **Clearer thumbnails** for I Walked in This Land, Misty Passes Shut and Wormtongue: just the title, larger.

## Tutorials for every player

- **Two lessons for experienced players.** **Keyboard First** (for longtime Java client players: every battle and Hunt word, and why they keep your statistics right) and **Playing Solo** (both sides yourself, the quick start, the client switching sides for you). Both point new players to Your First Game.
- **The side panel, shown.** Using This Client now covers the hand tabs, your hand of cards, the turn button and the controls row, with a ring on each part as the lesson talks about it.
- **Lesson to lesson.** Leaving a lesson returns you to the list with the next one highlighted, and the arrow keys carry on into the next (or previous) lesson.

## More small things

- **Toggle Board Tooltips** (View menu) turns off the tips over map regions and Armies; Shift+hover lore keeps working.
- **The base game's Elven Rings** have their Shift+hover lore too: they are Vilya, Nenya and Narya.
- **The Almanac view toggles**: click the big card (or its Palantír) again to close it; the arrow keys always flip cards, even with the Almanac open.

## The Treason of Isengard v3.0

- **Rafamir's v3.0 beta, in full.** The new and revised Event cards, the three Turn Zero cards on the table, the Gollum tile in the Hunt Pool, the reworked Saruman, Treebeard and Gollum, and the newcomers Gríma, Éowyn and Faramir, all with their v3 character cards.
- **Gríma, False Counsellor, on his tableau.** After the Shadow's roll a picker puts Gríma on Meduseld, Edoras or Orthanc; his figure sits on the card's circle, and his influence is enforced: Rohan's political advance held, Event recruits in Edoras refused, the round 1 Combat card barred, until Rohan goes to war.
- **The Orthanc Die.** Saruman brings it in with a golden moment; it is refused in the Hunt Box unless Saruman's Ambition sends it there on its Eye, and Many Eyes in His Service raises the Hunt minimum to two.
- **Every new card checked and played.** Each card's play condition is checked, and the effects are handled: Argonath to the Sea's protection, Gathering of Wolves and Orcs, The Silent Watchers, Laid Bare to the Enemy, We Could Help Ourselfs, A Mighty Shot and more, with the Turn Zero cards discarded at the right moment.
- **The characters' abilities.** Saruman enters Orthanc with an Isengard Elite, Gollum, Gangrel Creature brings his tile and his Slinker and Stinker sides, Treebeard rolls his Ra-hoom-rah! dice, and with Kings, Lords or Warriors the combined rules apply.
- **Both optional rules, as New Game boxes.** Saruman's Many Guises, and **What Has It Got In Its Pocketses?**: each side draws one regular Character card and two of the new ones, keeps one, removes one and shuffles one back, all sealed online like every draw.
- **Lore and rules on the Isengard card.** A **?** shows the Treason rules with this game's other expansions, and Shift+hover gives the lore of every row and of 15 new cards.

## Nearly every card does its own work

- **Free Peoples cards.** The healing cards, Athelas, the Mirror of Galadriel, the Political steps, The Eagles Are Coming!, The Ents Awake, Help Unlooked For in the Battle box, Spirit of Mordor and more, each with a banner on both screens saying what happened.
- **Shadow cards.** Morgul Wound, Candles of Corpses, Return to Valinor, Nazgûl Search and Strike, Denethor's Folly, Grond, Dreadful Spells, Flocks of Crebain, A New Power Is Rising and The Lore of the Elven Rings.
- **The Lidless Eye, your choice.** Your unused Action dice appear by face: click up to three and they turn to Eyes and fly into the Hunt Box, and the log says which faces you gave up.

## New moments on the map

- **A new die, shown.** When Gandalf the White, Aragorn, the Witch-king, the Mouth of Sauron, Saruman, the Balrog or Gothmog brings a die, it floats up over him in a golden glow, and the first Ruler and Faction dice get their own moment.
- **The Day Without Dawn** sends an ash cloud from Mount Doom over the Will of the West dice it takes, and dice flying onto the table land before they appear.
- **The Mark of the White Hand.** When Helm's Deep becomes an Isengard Stronghold, it takes Isengard's yellow border and its Stronghold frame turns Shadow red.

## Small things that make a difference

- **Click the big card for the Almanac.** A click on the card in the Preview Pane, or the Palantír under the card zoom, opens it in the Almanac; click again to close it.
- **Pop out the floating cards.** A button on each floating card (Characters, Kings, Factions, Isengard...) moves it into its own window that can sit outside the game: ideal on an ultrawide or second screen, and remembered.
- **Banners out of the way.** Click the big centre banner (Both sides have rolled, event banners) to send it away.

## One click for everything

- **Click it, and the menu shows what you can do.** A character, or a row on the Kings, Lords, Factions, Treason or War of the Jewels window, opens a small menu: **Details for ...** (a short summary, laid out like the printed card with coloured ability names) plus whatever is legal right now. **Shift+hover** shows the Tolkien lore. No right-clicks and no hidden key combinations

- **Click a die to change it.** In the Preview Pane a plain click on a die opens its menu: its name and the face it shows, every face as a picture, and Roll this die. Select several dice of one kind and **Change Results** sets them all at once. A double-click still plays the die

## Kings of Middle-earth, played for you

- **Every Kings action lives on the Kings window.** Click a Sovereign for Awaken, a Corruption attempt, Corrupt, and the tile actions; click a Dark Chieftain to recruit him, with his card's conditions checked. A **?** button lists the Kings rules for this game's mix of expansions, and each side sees only its own actions
- **Corruption the moment it happens.** When the tile the Shadow places brings a Sovereign to his Shadow Resistance, the Corrupt step opens at once, as the rules require
- **Tile piles.** A Sovereign's Corruption tiles stack as a small pile with a count; hover it to fan them out
- **The spare figures step aside.** Once a Sovereign is Awakened, Corrupted or eliminated, his other two figures go to the Casualties, and unused Sovereign figures sit at the bottom of the Force Pools
- **New figures.** Dáin is a grey figure like the other Sovereigns, Awakened Sovereigns glow gold and Corrupted ones carry a dark, shadowy aura, so both stand out on the map

## Recruit straight from the Force Pool

- **Click a unit or character in the Force Pool** while a Muster die (or the Free Peoples' Will of the West) is being played, and pick from the legal places: Armies, Settlements, each character's own rules (Saruman, both Witch-kings, both Mouths, Gothmog, the Balrog, Elrond, Galadriel, the Dark Chieftains). **Rage of the Dunlendings** gets a picker of its own

## Lore everywhere

- **Every Event card has its lore** on Shift+hover, now including the Warriors replacements, Fate of Erebor and Treason of Isengard
- **The Three Rings, the One Ring and the Eye.** Shift+hover Vilya, Nenya or Narya (on the map, in the ring dialog, in the Preview Pane), the Fellowship counter (the One Ring while hidden, the Eye of Sauron once revealed) and the Corruption counter

## Dice you can read

- **The roll in pictures and words.** When both sides have rolled, a banner shows every die face; type **ad-rolls** to see it again, or **ad-rolls 3** for turn 3. Under the familiar letter line, the log says the roll in words: "= 2x Eye, 1x Muster/Army, 1x Event"
- **Faces by name.** Die changes are logged in words ("changes a Shadow Action Die from Eye to Muster/Army"), the line under the Preview Pane names a die's face (Free Faction Die (Play/Recruit)), and the Heroic Feat dice faces are named

## Tutorials, rebuilt

- **Every lesson rewritten**, plus a new First Game lesson. The expansion lessons put the real pieces on the map (Siege Towers, Catapults, Elrond, Galadriel, the Balrog, the Faction figures) in any game, and put them all away after. Drag-select any tutorial text to copy it

## Battles and the Hunt

- **The Mouth of Sauron** turns a Muster die into an Army die when he is used; **Gwaihir** carries a Companion as far as his card says
- **Take Someone You Can Trust, Axe and Bow and the Horn of Gondor** apply themselves when played during the Hunt
- **Smoother and tidier:** the Battle box and Hunt panel drag smoothly and never open together, Esc closes a finished battle and ends the action in one press, and the attacker can Advance after a retreat into a siege

## Your settings, safe

- **Settings survive a full update:** a new install starts with your volumes, layout, zoom and options. **View > Reset All Settings to Defaults** puts everything back, keeping your old settings to undo
- **Quick updates reach older copies:** one in-game update now brings along the pictures and sounds changed over several full releases

## The Chronicle

- **Rewind the film** with a timeline strip and arrow keys, and the timeline stays hidden behind a button so it never spoils how long a game ran

---

## New card moments on the map

- **Flocks of Crebain** are now real crows: solid black birds with broad flapping wings, splayed feathers, a wedge tail and a heavy beak
- **Orc Patrol**: a band of hunched orcs, spears up and one torch flaring, tramps in and circles the Fellowship, then moves off
- **Morgul Wound**: a pale Morgul-blade stabs down into the Fellowship, sticks there quivering in a cold green glow with frost cracking outwards, then melts away
- **The Dark Door** (Warriors): while it is on the table, the mountain border between Erech and Helm's Deep, Westemnet and Edoras glows the pale green of the Dead Men, breathing slowly
- **Hill-trolls** now goes to the table after its upgrades, like Olog-hai. Try them with **anim crebain**, **anim orcpatrol**, **anim morgul**

## Retreat and Advance, moved for you

- **Retreat** in the Battle box shows the Army and one button per legal adjacent region (no enemy Army, no enemy-controlled Settlement, even an empty one; a friendly Nation's region is fine even if not At War). The whole Army goes, Characters too; with WOME, Dunlendings and Spiders go with it, Free Peoples Factions stay, Corsairs are yours to move if the region allows. Then the attacker's **Advance** picker: everyone selected, Enter advances them all, untick any to leave behind. No Advance after a siege
- **Hill-trolls** and the other muster cards fire again when played as their Event

## Steadier over a long session

- **New Game no longer leaks memory.** Every New Game kept the whole previous game in memory (about 20 MB, far more after a long game) until the client could run out; now each old game is released. The **Game Clock** is opt-in: it times and writes its log lines only when you show it or choose a timed game

## Kings rules under Agreed Play

- The Kings of Middle-earth optional rules (Visible Corruption tiles, Sequential draw, No Ruler tokens, Dismay tokens) are official and tournament rules, not house rules, so they are now agreed under **Game > Agreed Play settings**, with a button that ticks the tournament set. The window title shows them as KINGS RULES

## More cards played for you

- **Stormcrow**: refused unless the Fellowship or a Companion is inside a Free Peoples Nation that is not At War. The Shadow picks the Nation (only those that qualify) and moves it back a step; then the Free Peoples pick the Army and the Regular, Elite or Leader of that Nation to eliminate. The Shadow's Esc waits for that pick
- **Three Rings for the Elven-Kings**: a Roll 3 dice button, then each 5+ takes back one Elven Ring, those out of play first, then those the Shadow holds (a Ring goes back to its own slot)
- **Faramir's Rangers** now counts its hits, and its three dice no longer hang in Solo
- **The Day Without Dawn**: the Free Peoples' Will of the West dice move to their card slot (gone at End Action), with a banner on both screens saying how many

## Corsairs of Umbar, played for you

- When the Shadow plays **Corsairs of Umbar**, moving dotted lines run from Umbar to the Corsair ship in the bay and on to the four Gondor coastal regions: grey to move, red where a Free Peoples Army waits. A picker shows the Umbar Army in a row (click a figure to leave it behind) and four buttons. A move sails straight there; an attack stages the Army beside the card as **Corsairs**, red lines lead to the target and the Battle box opens as *Corsairs attacks Dol Amroth*, with no Cease in a field battle and the retreat into a siege still offered (old school: no box). Whatever is still staged lands in the region at End Action

## Heads-ups

- **Both sides have rolled.** Once both sides have rolled their Action Dice in a turn, a banner on both screens says so and lists each side's faces, so nobody wonders whether they rolled
- **Separated Companions.** When a Companion separated with his Guide ability during a Hunt, closing the Hunt reminds the Free Peoples they may move him
- **Battle box Leader re-roll:** offers no more dice than the side's Leadership at the start of the round

## Faster menus

- **Every right-click and board menu is now much faster.** Menus open in their own small window, so moving the mouse over them no longer redraws the map underneath (the Political Track menu was the worst). The Political Track menu also shows each Nation's name in its colour

## Sieges

- **Downgrade to continue a siege.** When the besieger presses Continue, a window offers **Downgrade <Nation> Elite** for each Nation with an Elite in the besieging Army, **Continue without downgrade** (for Grond, Hammer of the Underworld, the Mouth, a Black Númenórean...) or **Cease the attack**. The defender's Stand & fight waits for that choice

## The Hunt

- **Esc finishes a resolved Hunt.** When only Done is left in the Hunt panel, Esc asks once ("Close the Hunt Resolution and end the action?", Yes by default) and does both: closes the Hunt and ends the action, moving the die into the Hunt Box
- **Gollum's Guide abilities in the Hunt panel.** With Gollum as the Guide, two buttons: **ignore the Reveal icon** (standard numbered tiles; an Eye or a red Shadow Special tile still reveals) and **reveal, damage −1** (any tile, unless the Fellowship is already revealed or the tile reveals it, never in an unconquered Free Peoples City or Stronghold). The damage sum counts it, and both screens follow

## Lore

- **Event cards tell their story.** Hold **Shift** over an Event card in your hand, or over a card shown big in the Preview Pane, for its Tolkien lore: where the title or the moment comes from in the books, and why it matters in the War of the Ring. 172 cards, every expansion and the promos

## Combat and the Political Track

- **Online play, put right in seven places** (found by playing both seats of real network games). An attacked Nation now really moves on the Political Track online (before, it only flipped active and a puzzling "no longer supported" line appeared); the same fix covers Hunt tiles returned to the pool and the automatic muster moves. Pressing **No card** after the attacker has chosen a card no longer warns that your action "did not arrive correctly". When both sides play no card, both Battle boxes go on to the rolls (the attacker's used to wait at Reveal). A new round discards the old Combat cards once, not twice. The NEW TURN button can no longer be missed when the opponent finishes the turn very fast. At the End Game, the player who agrees now keeps a log with BOTH hands too. And the Bidding window no longer pops up when you load a game already under way
- **The Mordor Track, told right.** Moving onto the last step no longer announces the Ring destroyed before the Hunt tile is drawn: the win waits until the Hunt is fully resolved. A red **Stop** tile now steps the Fellowship back when the Hunt is closed (or keep it there if a card cancelled the Stop). And only a **Character** or **Will of the West** die moves the Fellowship (Ctrl+M or Move Fellowship); the Event die that played *There Is Another Way*, *Swift Boats* or *Lifted up and Borne Far Away* is accepted, with a note at the play that it does not go to the Hunt Box
- **A Nation going to war announces itself.** When an attack, a capture, or a Companion or Shadow Army reaching a Nation's lands moves it on the Political Track, a banner across the middle of the screen says which Nation moved and why (*The North goes to war: its Army was attacked in Old Forest Road*), its regions light up, and the counter is then deselected so the Preview Pane does not sit on it
- **No leadership, no leader re-roll.** In the Battle helper, a side with zero Leadership no longer shows the Leadership re-roll step, which was only ever an empty click
- **The Black Captain's Sorcerer, spelled out.** When the Sorcerer draw is owed, its button now reads **Cease / Continue + Sorcerer draw** (or **Stand / Retreat + Sorcerer draw** on the defence), because it both makes your round-end decision and draws the card. Press it instead of the plain Cease / Continue, or you make the decision and lose the draw
- **Click a hand tab, see its pool.** Clicking the Free Peoples or Shadow hand tab also shows that side's Force Pool in the Preview Pane; clicking **The Hunt** shows the hunt tiles that have come out of the pool (the used tiles, or the removed tiles / the pool itself when none are used). Off via *View › Options › "Clicking a hand tab shows its pool"*
- **Active-pool underline.** The Force Pool / Casualties buttons (both sides) and the Hunt Pool / Used / Removed buttons now get a blue underline on whichever one is showing in the Preview Pane, just like the hand tabs
- **Ladder replay: download logs in bulk.** Replay a Ladder Game now has a tick box on each row and a **Download ticked** button that saves the chosen games' logs to a folder. Right-click one row then another ticks the range between them; **Tick shown** ticks everything your search leaves visible

## A guided tour

- **The Welcome Tour, rebuilt.** Twenty-eight illustrated pages on the things you will use every game: the View menu and Options, themes, every expansion and variant and their Helpers, chat commands and the Ctrl+Space palette, a whole battle typed from the chat box, the rules the client enforces, online play, the Game Clock, self-updating, the one-button turn, the Battle and Hunt helpers, cards and the Almanac, solo play, replays and more, most with a **Try it** button that opens the real feature. It opens from the What's New window (**Take the tour**), or any time from Help › New Features Tour.

## Start each turn in one click

- **NEW TURN button.** Beside Casualties on each side's tab. It lights up once every Action die on both sides has been used, then one click recovers that side's Action dice (any die gained or lost is handled for you), draws a Character and a Strategy card (and a Faction card with Warriors of Middle-earth), and shows which Action dice you now have, and why. For the Shadow it also states the Hunt Allocation minimum and maximum for this turn (with the Keeper-die exception in Lords of Middle-earth). Its tooltip lists all six phases of the turn.
- **One button for the whole turn: NEW TURN, AD ROLL, PASS.** After NEW TURN the button becomes **AD ROLL** and rolls your Action dice (never the Hunt Box; the Shadow's Eyes go straight to the Hunt Box). During Action Resolution it becomes **PASS** whenever you hold fewer unused Action dice than your opponent and no die is in Current Action. Dwarven and Hunt tokens are never counted as dice.
- **The extra Action dice arrive by themselves.** Recovering your dice now tops up the plain dice to what the rules give: one more each for Gandalf the White, Aragorn, Saruman (the Treason of Isengard Saruman too), the Witch-king and the Mouth of Sauron, taken from the Reinforcements; a die whose Character has gone goes back. The dice that count this turn are shown in your side's colour.
- **Forgotten rules, handled at the turn start.** An empty Character or Strategy deck is skipped, as spent decks are never reshuffled; an empty Faction deck is reshuffled from its discards. In Mordor, if the Free Peoples did not try to move or hide the Fellowship, NEW TURN adds the 1 Corruption (it asks first).
- **One-click draw buttons.** Tiny **C** and **S** buttons (and **F** and **F+** with Warriors of Middle-earth) beside NEW TURN draw a Character, Strategy or Faction card, exactly like the F-keys. A draw still waiting on your opponent is never silently lost.
- **Act as switches your hand too.** In a solo game, Act as FP or SP now also opens that side's hand.
- **One tidy row.** In a narrow side panel the Force Pool and Casualties pictures shrink a little, so NEW TURN and the draw buttons stay on the same line beside them.

## Sound comes to the board

- **Battle and card sound.** A sword-clash as a battle opens and a Grond roar on the Grond card, plus a voice line as a major Character comes into play or takes the Guide (Galadriel, Elrond, the Mouth of Sauron, the Witch-king, Saruman, Gothmog, the Balrog, Gandalf the White, Sméagol and more). Card plays have their own sounds across base game and every expansion, the same on both clients, and it all ships as MP3 at a tenth of the old size.
- **A mixer for every kind of sound.** View › Options has a volume slider each for board effects, Free Peoples cards, Shadow cards and character voices, from off to full.
- **More moments with sound:** a Nation going to War, a siege, the Fellowship revealed, Corruption rising, an Eye tile, the special Hunt tiles, Sovereigns awakening or falling to corruption, Dark Chieftains arriving, and a fanfare for each kind of victory.

## The Hunt Resolution helper

- **Ctrl+M opens it.** Moving the Fellowship raises the Hunt Resolution panel (when there are dice in the Hunt Box), with the Hunt Level, the success number and the re-rolls all worked out from the board. Roll from the panel or with Ctrl+1 to 5, correct the hit count if a factor is off, and draw the tile.
- **Rules, never advice.** It walks the mechanical spine of a Hunt and states the rules in order: resolve the damage first (take a casualty, the Guide or a random Companion that the Shadow draws, then Use the Ring to advance the Corruption counter on the Fellowship Track), and the reveal happens last (move the Ring-bearers figure, then reset the Fellowship Progress counter). It never tells you which card or ability to play: that knowledge is your own, and part of the game.
- **Draw another tile** for the reveal, Stronghold and Balrog extra tiles; a free move with no dice in the Hunt Box just says so instead of opening the panel; and Sméagol becoming the Guide is offered, and now plays his voice.

## Muster cards place the troops

- **Recruit Event cards muster for you.** Over twenty muster cards, Free Peoples and Shadow (A New Power Is Rising, the Elven cards, Grimbeorn, Guards of the Citadel, Imrahil, Dáin's Guard, The Red Arrow, King Brand's Men, Riders of Théoden, Éomer, Orcs Multiplying Again, Monsters Roused, Musterings of Long-planned War, The King is Revealed, Shadows on the Misty Mountains, Horde from the East, Half-orcs, Olog-hai, Great Winged Creatures and more), show exactly what they will place before anything moves: every mix of Elites and Regulars the Force Pool allows, a warning when the best muster is not there, Back out on every screen. Regions held by the enemy are skipped, Stronghold recruits join a besieged Army in its box, the card's own conditions (At War, Aragorn in play, Gondor active) are checked, and the Strategy card or Rohan's Political step happens where the card says. The Kings of Middle-earth versions offer their Sovereign alternative, and the few cards not yet automated show their text and let you place by hand.

## Richer board tooltips

- **Army tooltips in Nation colours.** Hover an Army and each Nation's forces show in its own colour, greyed if that Nation is not yet at War, as a single clean line or a full breakdown, in a lightweight tip tied to the board.

## Battle Resolution

- **A full, opt-in combat helper** that walks both sides through a battle in rulebook order: the rearguard, the Combat cards (the attacker declares first), the Pre / Combat / Leader / Post rolls, retreat into a siege or to an adjacent region, and the advance. The to-hit number and the leader re-rolls are worked out for you each round.
- **Every expansion ability at the moment it matters:** White Rider, the Dark Chieftain forfeits (Lord of the Bats, Red Wrath, I Command) and Brand's (Heir of Bard, Shadows in the North), the Black Captain's Sorcerer draw, the Mouth of Sauron's Evil Knowledge, the Champions and the Balrog's extra dice. Each shows its text, its initiative and the Almanac notes.
- **Drive it any way you like:** the buttons, the keyboard (Ctrl+1..5 to roll), or short words typed anywhere in the chat line. A pause word (`xx`) stops all dice rolling so both players can stop and talk.
- **Combat card conditions are applied for you.** Daring Defiance cancels the Shadow card and takes the Companions' Leadership off the re-roll; It is a Gift and One for the Dark Lord need the defending Army to be in the Fellowship's region; Balrog of Moria is playable from the table; the Pre-Combat roll has a 0.
- **It blocks the genuinely illegal plays** and explains why (a Shadow card that needs Nazgûl Leadership while White Rider negates it), but never a merely weak one. End-of-action and Clear-cards are held while the box is open, so a battle is never left half-finished, and an undo rolls the box back together with the board.
- **Faster rolls.** One click rolls the current step. The Leader re-roll offers 0 to 5, with a yellow 0 when you have no leadership, so there is no more "No more rolls" step, and a Post-Combat roll waits for the other side to catch up.
- **Abilities sit with the cards.** White Rider, the Sorcerer, Brand and the Mouth appear under the Combat cards like cards on the table: grey until their moment, amber when you can use them, with the full text on hover. A Dark Chieftain's synergy forfeit is picked out in gold. The Black Captain's **Sorcerer** lights with the Shadow's round-end decision and asks for it first, then draws, in the Almanac's order.
- **Tall battles scroll** instead of running off the bottom of the screen.
- **A one-line battle summary** written into the log, so a replay always shows what each battle was, plus a per-round Battle Stats tracker.

## Type anywhere

- **The chat line is a command surface.** A plain letter typed over the board jumps there, and Up / Down recall what you last sent, like a terminal. The game-log pane can no longer steal your focus, and you can still select and copy from it.
- **`att <region>`** opens a battle from an adjacent Army, matched by part of the name or its initials (`att mt` = Minas Tirith).
- **The command palette: Ctrl+Space.** Every chat command in one list (map, reference, Battle box and Hunt panel words). Type to filter, Up / Down to choose, and Enter puts the command in the chat line, ready to finish and send. Ctrl+Shift+Space works too, View › Chat Commands has the palette and a Getting Started page, and typing `cmds` opens it too.
- **Find any region.** Type `find fang`, `show fang` or `where fang` and the map scrolls to Fangorn and flashes it blue for a few seconds. Several matches all flash, and `att` flashes its target too.
- **Reference at a keystroke:** `alm` / `almex` open the Almanacs, `init` / `rulers` / `hunt` and more open that page, `#<title>` pops an event card with its Almanac, and `!<name>` shows a combat card's text, initiative and rulings. Type `cmds` for the list.

## The Chronicle, reconstructed from the log

- **The whole game told back to you** (View › Statistics, now at the top of the menu). Every line is worked out from the log, so it is identical on both clients and in a replay.
- **Each turn's opening roll,** one line per side in plain letters, “Free Peoples rolled W P W P”, “Shadow put 1 Eye to the Hunt Box, and then rolled C P E H H E C P (2 more Eyes to the Hunt Box)”
- **Place names everywhere:** “Gandalf came into play in Fangorn”, “Aragorn crowned in Minas Tirith”, and an Army retreating under siege reads “Free Peoples Army besieged in Woodland Realm”
- **The whole battle on one line:** who attacked and where (“Shadow attacks Lórien Stronghold”), each round's card pair attacker-first (“Deadly Strife vs Sudden Strike; No Card vs Elven Cloaks”), and both sides' casualties as Regulars/Elites/Leaders with named Characters, including the Shadow's losses, which go back to the Force Pool to regenerate
- **The Fellowship in Mordor,** told in full: “The Fellowship reached Step 1, Morgai/Udún, an Eye was drawn, and Strider was eliminated. Legolas is the new Guide”
- **Cards that matter:** an Elven Ring passing to the Shadow, Athelas and Candles of Corpses with the Guide state and the dice they rolled, and a card that seeds its own special Hunt tile folded into one line

## Victory points, done properly

- **Captured by occupation, not just by a marker:** a Stronghold or City held by an enemy Army with no defender left counts for its Victory points even when no control marker was dropped, matching how real games are played
- **Capture is sticky, with recapture:** a side keeps a place (and the points) after its Army marches on, until the other side's Army actually moves back on. A besieged garrison still holding out in its box is never mis-counted as lost. Captures and recaptures are announced with their value (“Lórien captured for 2 VP”)
- **Control markers kept honest:** at the end of each action the client drops or lifts the physical markers to match what the armies hold, an enemy Army on a City or Town, or on a Stronghold with an empty siege box, is marked captured; a marker comes off the moment the owner retakes the place. Both directions, Towns included (they block the enemy mustering), a log line each time. It only tidies the board; the points are still the sticky occupation count

## More rules handled, so lazy tables stay legal

- **Nothing lost in a card pile.** Card decks and discard piles take only cards, and each pile only its own kind (no Strategy card in the Faction discard); the Faction temporary hands, F+ and S+, take only Faction cards. A wrong drop is stopped, with the reason.
- **Special Hunt tiles placed for you:** play the Event card that brings one of the eight special tiles into play and the client offers to put the tile where it belongs, the Hunt Pool if the Fellowship is in Mordor, else set aside until it gets there. Entering Mordor offers the “Create a new Hunt Pool” step, returning every set-aside special and Eye tile at once
- **The Hunt panel knows the table:** it lists every Play-on-the-table card bearing on this Hunt, Flocks of Crebain, We Shall Get It, We Won't Go Back, The Gates are Closed, Worn with Sorrow and Toil; Wizard's Staff, Mithril Coat and Sting, Axe and Bow, Horn of Gondor, Fool of a Took!, each tagged with the side that may use it and when. Uglúk (KOME) now correctly gives +1 to hit on re-rolls, the opening roll and every re-roll show together, you can correct the hit count, and a **Mis-roll?** button fixes a wrong dice count
- **The Black Captain musters them to war:** when the Witch-king, the Black Captain enters play, the Shadow is offered to activate every passive Free Peoples Nation on the Political Track, except Rohan while Wormtongue is on the table
- **Spear of Terror (LOME):** when the Chief of the Ringwraiths is with the Fellowship and the Shadow plays a Character card, the Shadow is offered to draw a Character card at once, with the Palántir of Orthanc one-or-the-other reminder
- **Captain of Despair** sends a used Shadow Character die to the Hunt Box (kept as a Character, so KOME tells it from a Corruption die), while the card is on the table and the right Witch-king is in play
- **Gandalf the Grey Wanderer** draws a matching card: play a Free Peoples Event card with Gandalf the Grey as the Guide and he draws to match, Character, Strategy, or (under WOME) Faction, checked at the end of the action (so a mid-action separation that makes him the Guide still counts), the base Grey Wanderer only, and it stays quiet if you already drew it (or warns if you drew the wrong type)
- **The Palantír of Orthanc** (Saruman): at the end of the action, if Saruman is still in play, he may draw one card from **any** deck, a button for Character, Strategy, and Faction under WOME. Skipped if the Shadow already drew that action, so it is the Palantír or Spear of Terror, never both

## Replays, much better

- **Always from the start:** loading a replay drops you cleanly at the beginning, never on top of the last game
- **Skip the setup** and land where play begins, at a watchable speed; **truly fast** fast-forward (1000x now flies); and **Replay a Ladder Game** saves each one with a readable name
- **Old and foreign logs play too,** with the cards shown on the table even when their seals cannot be checked, and translated menus for every language
- **Space to play/pause from anywhere:** pressing **Space** (play/pause) or **Left/Right** (speed) during a replay now works regardless of whether you clicked the board, the game log, an empty chat box, or a floating card preview

## Board helpers

- **Event cards tell their story:** hold Shift over an Event card in your hand, over a card shown big in the Preview Pane, or over a card in the New Game add-on previews for its Tolkien lore: where the title or moment comes from in the books, and why it matters. All 174 cards, every expansion and the promos
- **Region tooltips** (View › Hover tips): hover any region and a tooltip shows its name and Nation, a teaching aid, exact at every zoom. Over a City, Town or Stronghold it also shows the **type and VP value** (e.g. “Minas Tirith (Gondor - Stronghold, 2 VP)”)
- **Keepers & Minions, rebuilt**: the LOME strip is now a vertical card like the Kings card, a row per character under a Free Peoples / Shadow heading with its **Level & Leadership** and its die, and now including **Strider (the Dúnadan)** and the **Witch-king (Chief of the Ringwraiths)**
- **Compact card popup** (**Ctrl+[** Free, **Ctrl+]** Shadow): a tall list of the card names, **click or Enter pops a card out into its own small, always-on-top window** you can leave over the game to check a wording ◀▶ / wheel to spin through, Esc closes. The Toolkit way; Ctrl+/ still opens the full Reference. KOME cards now follow the list convention, Name (type), Combat card (initiative)
- **Colour-blind control markers** (View › Letter the control markers): bakes a bold **F** / **S** onto the Free / Shadow control markers, so the two sides read by letter, not just blue-vs-red. Off by default
- **Keyboard Shortcuts popup** (**Ctrl+K**): an instant, small, flexible list of every hotkey, grouped by menu, built live from the menu bar, so it is always up to date, plus the handy board keys (drag to pan, Ctrl+wheel zoom, flip, Esc). Ctrl+K or Esc closes it
- **Dice-face hover help:** hover an Action die in either dice bar and the tooltip names its face and what it does, Character, Army, Muster, Army/Muster, Event, Will of the West, and the Shadow Eye. For the special dice (Gothmog, the Balrog, the Faction and Ruler dice, the Rings’ dice) it also tells you **why it is in the pool this turn**. Same toggle as the region tips
- **VP markers move themselves** (View › Move VP markers on End turn, on by default): when you press ESC to end your action, the two Victory-point markers slide to match the total the client works out from the control markers. Only the side ending the turn moves them, so there is no tug-of-war, and it is a normal logged move, so it syncs and replays. There is still a manual **Snap VP markers** if you want it
- **Cleaner VP readout:** the on-board total is now just two bold coloured numbers, **blue** Free Peoples over **red** Shadow, no labels. When a side reaches its winning score (4 for the Free Peoples, 10 for the Shadow) its own action-die symbol **flashes** after the number, the **Will of the West** for the Free Peoples, the **Eye** for the Shadow: a thematic reminder they are ahead on points but still have to *hold* it to the end of the turn
- **Shadow past 10:** if the Shadow total runs over 10 the marker flips to its **+10** side and sits on slot 1 or 2 (11 or 12), exactly as on the real board
- **Auto-Fit Layout fixed:** “Optimize Layout” now fills the map to your actual window (it binary-searches the largest zoom that fits) instead of snapping to a coarse size, and it no longer shrinks a maximised window
- **Side-aware Army selection:** left-clicking a region that holds both sides now selects only your own pieces, so the Shadow will no longer accidentally drag the Fellowship or Free Peoples Companions when moving an Army, and the Free Peoples will not pick up Shadow units

## Timed games: an optional chess clock

- **A floating Game Clock** (View › Game Clock), styled like the Kings card: drag it, or fold it to a slim bar that still shows whose time is running, **blue** for the Free Peoples, **red** for the Shadow
- **Time-control models** (None / Sudden death / Fischer, base + increment), with remaining time and a flag when a side runs out, a friendly warning by default, an opt-in loss for rated games
- **Pause** both clocks for a break (button, Pause key or Ctrl+Shift+P), an **F1 battle hold** that freezes both clocks for a combat, and **Adjust** to hand time back after a forgotten pause, all synced to your online opponent
- It is a **proposal**, not a ruling: the whole design, and the open question of what “running out” should mean for a 6–25-turn game, is in the Ctrl+/ *Timed Games* page for the community to argue over

## A sharper board and tidier table

- **Pin-sharp map text at any resolution:** the board is now drawn at your display's real pixel resolution, so the region names stay crisp instead of being blurred by Windows / Retina display scaling, a big difference on 4K and high-DPI screens, and it keeps zooming fast
- **Faster high zoom (400–600%):** at those zooms the crisp overlay already covers the whole board, so the client no longer decodes the 43-megapixel master just to hide it, the hidden base is scaled the light, fast way instead. Same picture, much less lag when you zoom right in
- **Piece size, Auto fine-tune:** nudge the Auto figure size 50–150% to taste, and the strength numbers (and faction counts) now sit under the figures and grow with them, so they stay readable at any size
- **Card preview tidied:** the big card sits flush under the title with no wasted margin, and the scrollbar only shows when a card is genuinely zoomed past the pane
- **Quieter and cleaner:** removed two old debug lines that printed hashing details to the launch console

## Talk while you play

- **Voice chat, built in:** talk to your opponent inside the client, no Discord, no extra app
- **Push-to-talk, mute, or always-on;** the mic is off until you turn it on
- **A mic button in the hand-tab strip** that shows its state: grey off, orange armed, green live, red muted
- Turn the mic on **mid-game**, even if you had none plugged in when the game started

## Playing online, made easier

- **Online play, put right in many places** (found by playing both seats of real network games): an attacked Nation really advances on the Political Track, No card no longer raises a false warning, both Battle boxes move on together, cards are discarded once, NEW TURN can no longer be missed, Synchronize only from a fresh game, and both players' End Game logs hold both hands
- **The Play-on-Network dialog, redrawn:** your client version, game type and voice state shown at a glance
- **A copyable virtual-LAN IP box,** and a foldable *Direct connection* section for router-forwarders
- **ZeroTier / Hamachi install status** shown, with a clickable link to set one up
- **A red warning if a commercial VPN** (Surfshark, NordVPN and the like) is running and could block the connection
- Enter hosts or joins, Esc closes; a voice log is kept for troubleshooting

## Make the table your own (View menu)

- **Options that fit your window.** View › Options re-flows into two or three columns as you widen it, and the descriptions re-wrap to fit.
- **Choose your Gandalf the White.** View › Theme lets you always show the standing figure or the one on Shadowfax (or match the game, the default), each with its shining side for White Rider.
- **Full Screen (Alt+Enter):** borderless, covers the taskbar; every shortcut (Ctrl+1–5, Ctrl+Z/Y…) keeps working in it, and Esc stays a game key
- **Side panel on left:** put the side panel on whichever side you like
- **Dice below the map:** move the Free Peoples / Shadow dice under the board, at normal size
- **Language:** pick the client's language from the View menu, with a first-run picker

## Smoother, sharper, bigger

- **Zooming is much faster**, the board no longer re-crunches a 43-megapixel image on every zoom, so it stays snappy even on older laptops
- **Extra crisp zoom levels** filled in at 160 / 170 / 180 / 190%
- **View › Piece size:** draw the army and character figures bigger, up to Giant, or **Auto**, so they scale with the board zoom, handy on big, high-resolution screens and at high zoom
- **Crisper enlarged figures:** when pieces are drawn bigger they now render from hi-res art instead of blowing up the little token, so they stay sharp instead of going blocky
- **Everything scales together:** the tokens too, Elven Ring and Sovereign counters, Dwarven Rings, control & leadership markers, and the Political / Fate / Fellowship tracks, VP markers, action dice and the table slots now all grow and sharpen with Piece size / Auto, not just the figures
- **German, Italian and Russian maps** updated to the 16-slot table, keeping every translated place-name

## Updates, the safe way

- **Jar-only auto-update:** fetch just the new program, verified by SHA-256 and only with your say-so, then relaunch
- **Full updates install themselves:** one click downloads the new version into its own folder beside the old one, carries your settings, logs and saved games across, and restarts into it
- Help goes amber when a newer version is out; **Check for updates at startup** is yours to switch off

## The client watches the rules for you

- **A new Reference page, “Rules the client checks”,** listing every check as it ships
- **Reminders that never block you:** moving into a nation not yet at War, and *Worn with Sorrow and Toil*
- **Enforced:** a used Elven Ring always passes to the Shadow's ring slots, never to casualties
- **Book-keeping:** Victory points tallied on the board; the Faction die comes and goes by itself
- **Explain the Action dice** (Help menu): how many dice each side has this turn, and why each one is there

## More to play

- **Second Breakfast** scenario: fold in the big expansions' Event cards, including the Kings of Middle-earth promo cards, without their figures
- **Mix a scenario with Treason of Isengard:** the Erebor, Smaug Lives! and Return of the King set-ups now combine with the variant
- **Kings of Middle-earth Event cards** are now in the Reference card library, browsable like all the rest

## Reference window, reorganised

- **Event Cards moved up,** right under What's New
- **Two drill-down tabs, Expansions and Variants & Scenarios,** gather the many pages behind a tidy menu; Esc steps back

## Watching your rolls

- **Battle Stats** round tracker: your rolls captured per round, tagged by phase
- **Roll statistics** gathered to a CSV as you play, for the dice-luck sceptics
- **Launchers named for your system:** *War of the Ring (Win).cmd*, *(Mac).command*, *(Linux).sh*

## Kings, Warriors and Lords of Middle-earth
- **Kings of Middle-earth, simpler:** an Awakened Sovereign's real Ruler token sits in his space on the Kings card; hover it for the rules, click to use it, and it flips to its Dismay side for the Shadow when Dismay tokens are agreed. *It Is Not So Dark Here* and *Wisdom of Elrond* play themselves, and every Sovereign's tooltip says how to take Corruption off him or remove him once Corrupted
- **Rules with other expansions, rewritten:** short and plain, every combination listed, the optional rules explained with what is on in your game
- **Read the rules** buttons beside each expansion in the New Game window open its official rulebook
- Every expansion has a floating overlay that never gets in your way, with everything you need to manage it, alone or together
- Expansion cards in small windows: drag anywhere, fold, resize; all 16 table slots stay free (up from 14)
- Kings card: Sovereigns' Level and Resistance, awakened silver, corrupted black, a square per Corruption tile
- Factions card: each Faction asleep, ready, in play (with its figures) or out, from the board
- Keepers and Minions strip: each special die and Elven Ring as it lies
- Click a name on any card for its rules and state in the side panel
- Every special die comes and goes by itself: Faction, Ruler, Keeper and Lesser Minion dice
- A Helper for each expansion when a game starts (one window, a tab each)
- KOME: Corruption tiles really hidden from the Free Peoples; every draw a secure roll
- KOME: both tournament rules
- KOME: Ctrl+F swaps a Sovereign's figure: ordinary, awakened, corrupted
- KOME: draw onto a Sovereign with Ctrl+Shift+H, double-click the tile to keep
- KOME: "He is corrupted" and "It Is Not So Dark Here" in one click
- KOME: the Sovereign view: his tiles and summary
- KOME: Kings tiles go into the Hunt Pool with LOME or WOME too
- KOME: Reference › Kings: In this client, for every awkward rule
- WOME: follows the rulebook exactly, Call to Battle cards set aside until battle time
- WOME: right-click your Faction to pick up its Call to Battle cards; Esc puts them back
- WOME: Faction figures on the map with their count, red over the stacking limit
- WOME: Factions entering play and leaving in the chronicle
- LOME: the Council of Rivendell at the start; each Elven Ring has its own menu item
- LOME: a Keeper's die stays to the end of the turn after he leaves play, as the rules say

## Promos, scenarios and variants
- New Game window: every game in one place, with the rulebook covers of the expansions you tick
- Each scenario with its own cover
- Official scenarios: The Breaking of the Fellowship, The Fall and Fate of Erebor (+KOME)
- Fan-made: Treason of Isengard, Second Breakfast, The Ring of Doom, Smaug Lives!, Return of the King
- Fan-made variants credit their authors
- Scenarios can carry their own rules, shown in the game
- Éowyn promo card (My Name Is Dernhelm), in any Second Edition game
- Treebeard promo card
- Return of the King scenario (Ituralde): the first turn's dice set, Aragorn crowned

## Replays
- Replay bar: play / pause, step, next turn, speed, when the last action ended
- Drag the replay bar anywhere; make it see-through; close it
- Armies at a glance: each nation's Regulars, Elites, Leaders on the board, in the pool, lost
- **Ira mode** (View menu or the replay bar), after Ira's War of the Ring videos: the dice large above the map (double-click one to play it) and big army numbers, for watching, videos or playing; the side panel's dice fold away
- Space play / pause, Tab one step, ← / → slower / faster (AltGr too)
- Real times in the log: every end of an action and every turn
- Loading a log into the wrong kind of game is caught, with the right one offered
- A log that cannot fully replay loads as far as it can and says what it skipped

## The Chronicle and Statistics
- The Chronicle: the story of your game, turn by turn
- Battles and the combat cards played, Companions leaving and lost
- Characters entering play, nations falling, overrun, rallying and liberated
- Strongholds and Settlements taken; the Fellowship into Mordor and how the Quest ends
- Copy chronicle: a game report in one click
- Dice against expectation: was it really that unlucky?
- Cards drawn, played and discarded, with each side's discard pile
- The Hunt turn by turn
- Time per action and per side, in the title and across sittings and computers
- Statistics say which game and which client a log is from
- A .stats file with all of it next to every log

## Saving, logs and ending a game
- File › Save suggests a name with the date and both players
- **Game › End Game:** agree the result, swap hand keys, and both players get the log saved so it replays with every card showing, plus the result in the .stats
- File › Add Passwords to a Log, for tournament games afterwards
- Logs record which game they belong to

## The Reference window (Ctrl+/)
- One window, pages down the left; Tab changes page, Esc closes
- What's New, also when a new version first starts
- Keys: every shortcut, in the WOTR Toolkit's layout
- Rules refreshers: the Hunt, Combat, the turn
- Almanac sheets: combat cards by initiative, Companions, KOME Rulers, Dark Chieftains, WOME Factions
- Every event card, by what it does or A to Z, shown large (Ctrl+[ and Ctrl+])
- The War of the Ring Almanac and Expansion Almanac, kept up to date
- Your Ares rulebooks opened from the game folder
- Tournaments: Dwarven Rings bidding, Muster Points
- Ctrl+scroll zooms every page, pictures included

## Fair play
- A sealed hand stays sealed: the hand-limit window never shows cards before the hand is opened, and a Combat card can only be chosen from your hand
- All known exploits fixed
- Dice and card draws cannot be steered by a tampered copy
- Every command from the other side is checked; anything an honest client never sends is refused and recorded
- Forged Corruption tiles caught
- Your hand is protected by a strong key the game makes: nothing to type
- Every game's key is remembered and found again by itself when you reload it, however many games you have going; Game › My Hand Key to continue on another computer
- Observers can chat, not play (unless you allow it)
- When you connect, the chat says which client your opponent uses

## Looks and comfort
- Light, Dark (the default) and the original Classic theme
- Classic or new action-dice art
- Fonts change live: board and chat size, font, bold
- Draggable dividers, all remembered
- Fit Map to Window; board and pieces line up at every zoom
- Card zoom: use the − / + to zoom a viewed card from 50% to 300%
- Hand tabs on one row, in their side's colour; red over the hand limit

## The same on Windows, macOS and Linux
- No more Java Hell: no hunting for the right Java version: it is built in, so it just works, every time
- Also playable in German, Italian, Russian, Spanish and Chinese menus, with more language support on the way
- Sharp on high-resolution screens and Windows display scaling
- Full macOS support: Mac menu bar, Dock name and icon, Mac keys
- Linux: a launcher and an applications-menu entry
- The same card keys on every system
- Help › Check for Updates

## Quality
- Hundreds of bug fixes, including long-standing freezes
- Tested on Windows, macOS and Linux; 217 saved games replayed after every change

## Coming soon
A taste of what is next, built and being finished, not playable in this build yet:
- **War of the Jewels (beta).** hekmo's original fan scenario: the War of the Ring system taken back to the First Age, the wars of the Silmarils across Beleriand. The board, the armies, the Champions and Shadow Minions with their cards, and the four event decks are all in; still beta.
- **Treason of Isengard 3.0 (pre-release).** Rafamir's expansion, with Gríma, his Whisperings, the new cards and the on-table tableau already in the client; the last details are being settled with Rafamir.

---

*A fan-made client for a game published by Ares Games. Ownership of the original board game is
required. Images and card texts are © Ares Games Srl, Sophisticated Games. Characters, names and
events are © Middle-earth Enterprises. Not for sale.*
