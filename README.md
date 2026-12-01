# Iron Arena

An original online tank battle that runs entirely in the browser.

- Open the page and pick a name. The main page lists every open room with its player count: press **Join** on one, or **Create a new room**.
- Anyone, anywhere on the internet, sees the same list. Up to 10 rooms at once, 16 players per room. You can also send a friend the invite link from inside a room.
- Players connect directly (WebRTC via PeerJS and its free public matchmaking server). One player's browser runs the match; if that player leaves, the next player takes over automatically and scores carry on.

Controls: W/S or Up/Down drive, A/D or Left/Right turn, mouse aims, click or Space fires. On phones and tablets: left thumb drives, right thumb drags to aim and fire (tap to fire).

It is one static file (`index.html`), so any static host works (GitHub Pages, Netlify, Cloudflare Pages).

Comeback missile: get destroyed 3 times in a row without a kill and you earn a missile (up to 3 stored). Press M or the red button: your tank lifts off and can't be hit, then click or tap where to drop it. Everything within the blast circle is destroyed. If you don't pick within 6 seconds it drops where your turret points.

Play vs computer: pick 1 to 7 computer tanks and a difficulty (Easy, Normal, Hard) on the main page. Bots steer around walls, aim (harder bots lead moving targets), and use missiles too. Use the Leave button to return to the main page.

Arenas: Crossroads, Maze, Open Field, Fortress and Canyons (or Random). Pick one before creating a room or a vs-computer match; the room list shows each room's arena.

Card mode: pick **Card mode** at the top of the main page, then create a card room (2 players) or play cards vs computer. The two tanks don't move. Each player sees only their own hand of 5 cards; play one on your turn and you draw a new one. Rarer cards are stronger and show up less often. Attacks: Attack 10, Double Shot 18, Missile 25, Bomb 35, Nuke 55, Airstrike 40 (ignores shields), Life Drain (15 damage and heal 15). Defense: Repair +15, Med Kit +35, Shield (cancels the opponent's next card), Mirror (bounces the opponent's next card back at them: attacks hit them, heals heal you, Freeze gives you an extra turn; Airstrike and shop specials ignore both); Shield and Mirror are secret: the opponent only sees "played a card" and no barrier. Tricks: Peek (see their cards; doesn't use your turn), Freeze (they skip a turn), Scramble (replaces their whole hand). Both start at 100 health; first to 0 loses. Tune the cards in the `CARDS` table in `index.html`.

Gold coins and shop: win a card game for up to 25 coins (25 if you won in 5 or fewer cards, then 2 fewer for each extra card, at least 5), and get 5 coins for every tank you destroy in battle mode. Spend them in the Shop on the main page: tank skins (Stealth, Ice, Camo, Gold, Lava, Galaxy, Rainbow) and one-use special cards for card mode (Jackpot, Royal Flush, Heist, Time Stop, Phoenix, Overdrive, Force Field, Meteor Storm, Black Hole, Dragon, Life Swap, Time Bomb). Special cards sit outside your 5-card hand and can be played any time, even on your opponent's turn (one special between regular plays). Coins, skins and specials are saved in each browser (localStorage).

XP and levels: destroying a tank in battle gives 20 XP, winning a card game gives 100 XP. Your level, XP bar and coin multiplier show on the main page. Total XP for level L is 50·L·(L−1) (level 2 = 100, 3 = 300, 4 = 600, 5 = 1,000, 6 = 1,500, 7 = 2,100, 8 = 2,800, 10 = 4,500). Coins earned are multiplied by 1 + 0.5·(level − 1) (level 2 ×1.5, level 3 ×2, ...). Locked shop items unlock at a level: skins Neon (3), Ghost (5), Royal (7), Cyber (10); specials Time Bomb (2), Thunderstorm (2, 75 damage), Vortex (3, swap hands), Vampire Lord (4, steal 40 health), Second Life (5, come back with 50 health once), Copycat (6, use their best card), Oracle (7, see their cards all game), Armageddon (8, 60 to them / 30 to you), No Luck (9, 850 coins: their hand becomes Attacks and they only draw Attacks for the rest of the game), Doom (10, halve their health, no more healing). XP is saved in localStorage like coins.
