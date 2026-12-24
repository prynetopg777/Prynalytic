<p align="center"><img src="docs/banner.png" alt="Prynalytic: League fundamentals, taught through stats" width="820"></p>

# Prynalytic

<img src="docs/logo.png" alt="The Prynalytic fox" width="88" align="right">

**League of Legends fundamentals, taught through stats.** Prynalytic shows you how safe a blind pick is, who counters whom,
which teammates pair well and how a draft is likely to play out. Everything is worked out from hundreds of thousands of
ranked solo queue games and explained in plain words, so you don't need a stats background to use it.

<p align="center"><a href="docs/tour.mp4"><img src="docs/preview.gif" alt="Prynalytic in motion: Today, Draft, a map puzzle, the Champion page, the champ select overlay and the themes" width="820"></a></p>

<p align="center"><b><a href="docs/tour.mp4">Watch the 75-second tour (MP4)</a></b>, which also shows how the numbers are worked out.</p>

![The Champion page](docs/champion.png)

## Download

**[Get the latest installer](https://github.com/prynetopg777/Prynalytic/releases/latest)** (Windows 10 and 11, about 50 MB).

1. Download `Prynalytic-Setup-<version>-release.exe` from the latest release.
2. Run it. Because the installer isn't code-signed, Windows may show **"Windows protected your PC"**. Click **More info**,
   then **Run anyway**. Each release lists the file's SHA-256 hash if you'd like to check your download first.
3. Open Prynalytic from the Start menu.

Prynalytic tells you when a newer version is out. You can also watch this repository's Releases.

## What's inside

- **Today**: what you need now, one step at a time over a living map: a warm-up puzzle, one goal, and your last game or one
  moment from it.
- **Champion pages**: win rate, how much matchups matter, how often a champion gets countered when picked blind, counters,
  allies, builds and a guide, each with a short explanation of what the number means.
- **Draft**: walk through champ select in pick order, for practice or alongside a real game, with enemies on top, your team
  below and one champion in the middle, with bars that show what makes its score. It gives pick ideas, ban ideas, a read on
  which team's draft looks better and what your team still needs.
- **Pool, Role overview, Synergy and Champion Archetypes**: plan a champion pool, compare a role, and see which champions
  and play styles work together.
- **Drill**: 60 map puzzles. Choose on the map, and the answer tells you why the better play beats the one you picked, then
  shows it paying off. There's also a map of 26 common game patterns and real ranked drafts to call.
- **Rift Theater**: watch your own ranked game on a 3D map. The camera follows the fights, and the game stops at moments
  where you choose again. Places are saved once a minute, so the ways between them are marked as estimated.
- **Explainers**: 14 short animated lessons on waves, backs, objectives and the jungle, each with a step list, a timeline
  you can scrub, a try it mode and the facts it uses.
- **Settings**: one menu for theme, animations (on, off or follow Windows), reading level, champ select mode, language,
  usage stats and help.
- **Short or Full detail**: one switch for less reading or the whole explanation.
- **Languages**: English, plus Korean, Vietnamese, Filipino and Thai as machine translations.

<details>
<summary><b>A closer look at the Champion page</b></summary>

<br>

Pick a role and a champion, and the page answers one question first: **can you lock this champion early, or will someone
punish it?**

**The four headline numbers**

- **Games**: how many games the champion has in that role. More games means every number below it is more settled.
- **Win rate**: how often it wins in that role, shown against the role's typical result and with how strong the champion is
  on its own.
- **How much matchups matter** (true spread): how far the champion's results swing with the lane opponent, after the part
  that is only luck is taken out. A small spread means you can pick it into almost anything; a large one means when you pick
  it matters.
- **Countered if picked blind**: if you lock it first, the chance the enemy team can still answer it, counting all five
  enemies and the champions players in each role tend to have ready. Lower is safer early. Higher isn't worse, it usually
  suits a late pick.

**The tabs**

- **Overview**: a short summary in plain words, then every lane opponent on one chart: how each matchup goes compared with
  what you'd expect, with a likely range around it, and which ones cross the line into a real counter.
- **Build**: runes, spells, starting items, core items, boots and skill order from games of that champion, plus situational
  items that answer a particular enemy team. Items that players buy but that haven't paid off are marked as such.
- **Guide**: strengths and weaknesses, early, mid and late game, abilities, combos, tips and easy, medium and hard matchups,
  paraphrased from public guide videos and credited to their creators.
- **Counters**: every lane matchup in one sortable table, separating confirmed counters from leads to keep an eye on.
- **Allies**: the teammates the champion does best and worst with, and which of those pairings are clear rather than noise.
- **Details**: how settled the numbers are, how the champion's role compares with the others, and how things change by rank.

**How the numbers are worked out, in words**

- **Luck is taken out before anything is called a pattern.** A handful of lucky games never makes a counter: results from
  small samples are pulled toward what's expected until there are enough games to say otherwise.
- **A strong opponent isn't the same as a counter.** Losing to a champion that beats everyone is separated from losing to one
  that beats *you*.
- **Every number says how sure it is.** Ranges come with the results, and a counter is only called one when the games are
  there and the gap is clear.
- **The draft read was checked against drafts it had never seen**, and the page says where a result is still provisional.

</details>

![The Draft simulator](docs/draft.png)

## Prynalytic Live and the champ select overlay (optional)

Choose **Prynalytic Live** while installing to follow your real champ select. Live reads your draft from the League client
on your own PC and shows the read beside it: in the page's Live tab, and in an overlay over the client. The overlay shows
champion names and numbers only, never player names.

**The overlay frames the League client**: who the draft favors on top, a champion picture beside every player's card, damage
and runes under them, your best pick at the lower right, and your game plan against theirs along the bottom. It stays up while
you edit your runes. If there's no room around the client, you get a smaller overlay instead.

![The champ select overlay in three themes](docs/overlay.jpg)

After each game, Live opens a **post-game card** made for learning: a splash hero with your key stats against their
typical ranges, one habit to focus on (kept for up to 10 games and shown again in champ select), one thing that went well,
and three moments with a map picture each. Every other number,
measured against the typical range for your champion, role and rank, sits under "All numbers". **Your progress** shows a
habit card for each habit: how many of your last 20 saved games met it, game by game, plus your roles. Short lessons and small interactive explainers
cover fundamentals such as wave timing and slow pushes, and you can copy the card as a picture. Saved cards stay on your PC.

**Your fights** sorts every saved fight you were near by whether you had fewer, as many or more allies there than enemies.

**Watch** (experimental) opens your own replay at one of those moments. The first time, Prynalytic turns on League's replay
setting for you. It works for games finished while Live was running.

**Phone remote** (off until you turn it on in Settings): scan a code, then accept the queue, ban, pick, set spells, edit runes
and choose a skin from your phone, with Prynalytic's pick and ban ideas beside you. The phone and the PC must be on the same
router. The link is plain HTTP on your home network, so anyone on it who holds the code could use it; "New code" unpairs
every phone.

## Thirteen themes

Broadcast, Slate, Synthwave, Sakura, Gamer Girl, Forest, LeBron, Glass, High Contrast, Jinxed, and new in 1.3.0: **Main
Stage**, a finals arena; **Locker Room**, a clubhouse between games; and **Game Night**, a fantasy tabletop. Each one is its
own world on the page, in the graphs and on the overlay, with its own fox. High Contrast keeps every word at 7:1 contrast, and
every theme stops its animations when Windows asks for reduced motion.

![Main Stage, Locker Room, Game Night and Sakura](docs/themes.png)

## Privacy

- Prynalytic Live reads the League client on your own PC. It asks the client to do something only when you press a
  button, and never during a game: **Watch** opens your own replay, and the phone remote, off until you turn it on, can accept
  the queue, ban, pick, and set spells, runes and a skin. Your games, post-game cards and share pictures stay on your PC.
- Since 1.1.0, Prynalytic Live sends **anonymous usage stats** to the developer, to see whether Prynalytic helps people
  keep playing and learning: a random install ID, which tabs you open, when champ select starts and a game ends (queue and
  win), your assigned role and your own rank tier, and whether you opened the post-game card, answered a drill right,
  opened Your progress or made a share picture. Never your name, Riot ID or anything about other players, and location
  lookup is off. It is **on by default**; turn it off with the **Usage stats** button in Settings, at the top of the page.
- The page on its own, without Live, sends no usage stats.
- The page loads champion icons and art from Riot's Data Dragon, and once a day asks GitHub whether a newer version is out.
  Neither request carries anything about you.

## Data

Games are ranked solo queue from the SEA server, Emerald and above, with a Korea and a Master+ view. Each release says how
many games and which patches it holds. An installed copy doesn't update its numbers on its own: a newer installer brings
newer games.

## Problems and ideas

Open an [issue](https://github.com/prynetopg777/Prynalytic/issues).

## The fox

Prynalytic's mark is a fox with five tails, one for each of the five play-style colours the app sorts champions and team
comps into.

## Credits

- The blind-pick method is inspired by MachineLoLing's "The math behind champion blindability".
- Champion guide tips are paraphrased from public guide videos and credited to their creators on each champion's Guide tab.
- Fonts: Audiowide (as "Night Drive Display"), Fredoka, Stardos Stencil, Gilda Display, Bebas Neue, League Gothic, Graduate,
  Grenze Gotisch and Alegreya SC under the SIL Open Font License 1.1, and Permanent Marker under the Apache License 2.0.

Prynalytic isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved
in producing or managing Riot Games properties. Riot Games, League of Legends and all associated properties are trademarks
or registered trademarks of Riot Games, Inc.

## Licence

Copyright (c) 2026 Pryne Arteche. All rights reserved. Free for your own personal, non-commercial use; see [LICENSE](LICENSE).
