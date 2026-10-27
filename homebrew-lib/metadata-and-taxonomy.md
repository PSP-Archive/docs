
# Metadata and Taxonomy

A few notes on how metadata is structured on the PSP Homebrew Library. This is how we keep uploads consistent and classify homebrew so catalogues and downloader apps can make use of the metadata.

## File and folder structure

- All items are zipped in ZIP format with a 32 KB dictionary size. No other formats such as `.7z` or `.rar` are used.
- The most recent version of a given homebrew is at the root of its item.
- When older versions are available, they are uploaded into a folder that is always called `Old Versions`.
- When a homebrew is updated, the old version is moved into `Old Versions`. The most recent version is kept at the root.
- If a homebrew has related downloads that don't warrant a separate upload, they are uploaded to an `Extra` folder. For example, PSP Revolution skins: [pspr.-7z](https://archive.org/download/pspr.-7z).

## Top-level categories

Every single homebrew has these top-level category tags. They describe what kind of upload it is, rather than its specific game genre.

- `game`
- `application`
- `emulator`
- `demo`
- `demoscene prod` — visual demos and scene intros, distinguished from simple compiled coding samples

## Additional tags

These tags may also be useful for a catalogue or downloader app:

- `IrDA` — apps that make use of the IR port on the PSP-1000 in some way
- `ad-hoc support` — homebrews with ad hoc functionality, including local multiplayer and apps such as PSP Adhoc Messenger
- `1.50 FW only` — apps and games that won't launch on modern firmware, even with LEDA
- `PSP-2000+ only` — games and apps that don't support the PSP-1000
- `Go!Cam` — games and apps that depend on the Go!Cam
- `Go!Explore` — similar to the Go!Cam category
- `Neo Motion Kit` — a handful of homebrews support this device
- `NSFW` — explicit homebrews that should carry an age warning
- `game data required` — ports that won't launch without external data; this excludes ports that provide shareware data, such as Doom

## Game taxonomy

For games, use the following categories and subgenres. The category is the broad grouping; the subgenre gives a more specific description. Where a game doesn't fit a more specific entry, use the relevant `n.e.s.` option where one is available.

On the Internet Archive, the subgenre is formatted as `subgenre:foo`, where `foo` is the subgenre name converted to lowercase. For example, `15-tile puzzle` is stored as `subgenre:15-tile puzzle`.

### Puzzle

- 15-tile puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%2215-tile%20puzzle%22))
- Sokoban — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Sokoban%22))
- 2048-style puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%222048-style%20puzzle%22))
- Tetris clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Tetris%20clone%22))
- Falling-block puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Falling-block%20puzzle%22))
- Match-3 puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Match-3%20puzzle%22))
- Minesweeper clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Minesweeper%20clone%22))
- Sudoku — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Sudoku%22))
- Rubik's Cube puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Rubik's%20Cube%20puzzle%22))
- Spot-the-difference puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Spot-the-difference%20puzzle%22))
- Word scramble — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Word%20scramble%22))
- Hangman — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Hangman%22))
- Matching puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Matching%20puzzle%22))
- Memory-pair puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Memory-pair%20puzzle%22))
- Sequence-recall puzzle — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Sequence-recall%20puzzle%22))
- Riddle game — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Riddle%20game%22))
- Puzzle game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Puzzle%20game%20n.e.s.%22))

### Arcade

- Pong clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Pong%20clone%22))
- Snake clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Snake%20clone%22))
- Breakout clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Breakout%20clone%22))
- Pac-Man clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Pac-Man%20clone%22))
- Asteroids clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Asteroids%20clone%22))
- Bomberman clone — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Bomberman%20clone%22))
- Flappy-style obstacle flyer — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Flappy-style%20obstacle%20flyer%22))
- Vertical jumping climber — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Vertical%20jumping%20climber%22))
- Falling-object catcher — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Falling-object%20catcher%22))
- Obstacle-dodging game — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Obstacle-dodging%20game%22))
- Button-mashing challenge — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Button-mashing%20challenge%22))
- Reflex-speed test — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Reflex-speed%20test%22))
- Tron light-cycle game — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Tron%20light-cycle%20game%22))
- Maze-navigation game — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Maze-navigation%20game%22))
- Arcade game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Arcade%20game%20n.e.s.%22))

### Shooter

- Formation shooter — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Formation%20shooter%22))
- Shoot-em-up — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Shoot-em-up%22))
- First-person shooter — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22First-person%20shooter%22))
- 2D tactical shooter — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%222D%20tactical%20shooter%22))
- Arena deathmatch shooter — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Arena%20deathmatch%20shooter%22))
- Run-and-gun shooter — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Run-and-gun%20shooter%22))
- Target-shooting gallery — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Target-shooting%20gallery%22))
- Bullet-hell shooter — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Bullet-hell%20shooter%22))
- Shooter game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Shooter%20game%20n.e.s.%22))

### Platformer

- 2D side-scrolling platformer — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%222D%20side-scrolling%20platformer%22))
- Exploration platformer — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Exploration%20platformer%22))
- 3D platformer — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%223D%20platformer%22))
- Platformer game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Platformer%20game%20n.e.s.%22))

### Fighting

- One-on-one fighting game — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22One-on-one%20fighting%20game%22))
- Side-scrolling beat-em-up — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Side-scrolling%20beat-em-up%22))
- Fighting game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Fighting%20game%20n.e.s.%22))

### Adventure

- Point-and-click adventure — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Point-and-click%20adventure%22))
- 3D exploration adventure — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%223D%20exploration%20adventure%22))
- Horror escape — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Horror%20escape%22))
- Adventure game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Adventure%20game%20n.e.s.%22))

### Visual novel

- Visual novel — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Visual%20novel%22))

### Role-playing

- Roguelike — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Roguelike%22))
- MMORPG — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22MMORPG%22))
- Turn-based RPG — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Turn-based%20RPG%22))
- Monster-collecting RPG — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Monster-collecting%20RPG%22))
- Role-playing game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Role-playing%20game%20n.e.s.%22))

### Strategy

- Tower defense — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Tower%20defense%22))
- Turn-based tactics — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Turn-based%20tactics%22))
- Real-time strategy — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Real-time%20strategy%22))
- Strategy game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Strategy%20game%20n.e.s.%22))

### Racing

- 2D racing — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%222D%20racing%22))
- 3D racing — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%223D%20racing%22))
- Top-down racing — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Top-down%20racing%22))
- Racing game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Racing%20game%20n.e.s.%22))

### Sports

- Soccer — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Soccer%22))
- Volleyball — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Volleyball%22))
- Golf — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Golf%22))
- Billiards — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Billiards%22))
- Sports game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Sports%20game%20n.e.s.%22))

### Board games

- Chess — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Chess%22))
- Tic-tac-toe — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Tic-tac-toe%22))
- Connect Four — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Connect%20Four%22))
- Battleship — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Battleship%22))
- Rock-paper-scissors — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Rock-paper-scissors%22))
- Board game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Board%20game%20n.e.s.%22))

### Card games

- Blackjack — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Blackjack%22))
- Poker — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Poker%22))
- Solitaire — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Solitaire%22))
- Triple Triad — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Triple%20Triad%22))
- Card battler — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Card%20battler%22))
- Card game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Card%20game%20n.e.s.%22))

### Rhythm

- Guitar rhythm game — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Guitar%20rhythm%20game%22))
- Rhythm game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Rhythm%20game%20n.e.s.%22))

### Quiz and party games

- Trivia quiz — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Trivia%20quiz%22))
- Televised quiz-show format — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Televised%20quiz-show%20format%22))
- Quiz and party game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Quiz%20and%20party%20game%20n.e.s.%22))

### Simulation

- Virtual pet — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Virtual%20pet%22))
- Gambling simulator — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Gambling%20simulator%22))
- Simulation game n.e.s. — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Simulation%20game%20n.e.s.%22))

### Sandbox

- Minecraft-style sandbox — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Minecraft-style%20sandbox%22))
- Physics sandbox — ([link](https://archive.org/search?query=collection%3Apsp-homebrew-library%20AND%20subgenre%3A%22Physics%20sandbox%22))
