# 🎮 GameVerse

**An offline party game app for adults: team bonding, events and parties.**

Built as a single HTML file. No installation needed. Works on phone, tablet and PC.

---

## 🚀 Quick start

1. Download `index.html` and open it in your browser.
2. Add players on the **Home** page. Tap a player's emoji to change it.
3. Optional: switch on **Team Mode** and auto-assign players.
4. Open **Games** (or **Spin the Bottle**) and play.

**Using `data.json`:** opened straight from your device, the app uses its built-in content. When `index.html` and `data.json` are hosted together online, the app reads `data.json` instead.

---

## 🎲 Games

| Game | How it plays |
|---|---|
| 🎭 Charades | Act out a single word. 586 words |
| 🧩 Hangman | On-screen keyboard on phones, typing on tablet and PC. Four levels |
| 🤥 Truth & Lie | Spot the lie among three statements |
| 🕵️ Who Am I? | Guess the name. 12 categories, chosen at setup |
| 🧠 Kahoot | Multiple-choice quiz, 314 questions |
| 💬 Describe & Guess | Describe It, Rapid Fire, Don't Say It, Hard Mode |
| 🏰 Royal Clash | Chess |
| 📝 Word Clash | Crossword-style word building |
| ❎ Tic-Tac-Toe | Two players or computer |
| 🟡🟢🟣🟠 Four in a Row | Two players or computer, choose your disc colours |
| 🍾 Spin the Bottle | Party mode (18+) and Team mode |

**Hangman hints:** Easy to Hard show the definition. Expert shows the definition and one letter.

A correct answer stops the timer in the timed word and quiz games, except Rapid Fire. Turns are random, and everyone goes once before anyone goes twice. **Select Turn** on the Home page overrides the order.

---

## 🤖 Computer opponents

| Level | Opponent |
|---|---|
| Easy | 👩 Aurora |
| Medium | 👨 Allan |
| Hard | 👨 Allan |
| Extreme | 👩 Aurora |

Available in Royal Clash, Word Clash, Tic-Tac-Toe and Four in a Row.

---

## 🏰 Royal Clash

- Two players, or play White against the computer.
- Standard chess rules, with undo, hint, flip board and four board styles.
- Optional move timer. **House rule:** running out passes the turn, or loses the game if you are in check.
- Extreme uses the Stockfish engine at full skill.

> If your browser or a preview window blocks background "Workers", the computer cannot move and Hint does not work. Download the file and open it in Chrome, Edge or Safari.

## 📝 Word Clash

- 2–4 players, or one player against the computer.
- Standard 15×15 board, adjustable turn timer (the turn passes when it runs out), Shuffle and Swap rack.
- Choose your twists before starting:
  - ✂️ **Points Steal:** extend another player's word to take 5 points.
  - 🥷 **Tile Heist:** once per game, trade a tile with an opponent.
  - 💣 **Bomb Squares:** eight hidden bombs, each costing 10 points.

**Dictionary:** `data.json` holds about 68,900 English words. The file on its own has only **100 built-in words for testing**, so host both together for real games.

## 🍾 Spin the Bottle

- **Party mode:** bold and flirty, nothing explicit. Agree that anyone can skip.
- **Team mode:** work-friendly bonding prompts.
- Types: Truth or Dare, Would You Rather, Challenge, Question.
- Two truths in a row are rare and are always followed by a dare.

---

## ⚡ Scoring

- Leaderboard with a top-3 podium. Point presets: +1, +3, +5, −1.
- Two-player Tic-Tac-Toe and Four in a Row give 1 point per round won.
- Word Clash and Royal Clash give 1 point to the winner of a game between people.
- Games against the computer do not change the leaderboard.

---

## 👑 Game Master

Open **More → Game Master**. Password: `clone1234#`

Tabs cover Charades, Hangman, Truth & Lie, Who Am I, Kahoot, Describe & Guess, Spin the Bottle and the Word Clash Dictionary.

## 🎨 Themes

Open **More → Themes**: Party Pop (default), Dark Professional, Urban Loft, Neumorphism and AMOLED.

---

## 💾 Data

- Players, scores, settings and custom content are saved in your browser.
- Use **Export** and **Import** on the leaderboard page to back up or move data.
- An app update with new word lists can replace your saved lists, including Game Master additions. Export or note them first.

## ⌨️ Keys

| Key | Action |
|---|---|
| `A`–`Z` | Guess a letter in Hangman |
| `Enter` | Confirm |
| `Escape` | Close some pop-ups |

---

## 📄 Credits and licence

- Chess engine: [Stockfish.js](https://github.com/nmrugg/stockfish.js), **GPLv3**.
- Chess rules: [chess.js](https://github.com/jhlywa/chess.js), BSD licence.

Because Stockfish is included, sharing the app means following GPLv3: keep the credit, include the licence and make the source available. Check this before selling or publishing.

### Console Commands (for developers)
```javascript
// Force reload all data from data.json
localStorage.removeItem('arcadeGMData');
localStorage.removeItem('arcadeBGQuestions');
localStorage.removeItem('arcadePlayers');
location.reload(true);

// Reset only players and scores
localStorage.removeItem('arcadePlayers');
location.reload(true);

// Clear all game data
localStorage.clear();
location.reload(true);
