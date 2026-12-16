<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f6f5f1">
  <title>Ties — find the connections</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #171717;
      --paper: #f6f5f1;
      --tile: #e8e7e2;
      --line: #c9c8c2;
      --yellow: #f9df75;
      --green: #a4c985;
      --blue: #a0c4e8;
      --purple: #c5a5d7;
      --coral: #e9aaa0;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      background: var(--paper);
      color: var(--ink);
      font-family: "Trebuchet MS", "Gill Sans", sans-serif;
    }

    header {
      height: 66px;
      display: flex;
      align-items: center;
      justify-content: center;
      border-bottom: 1px solid var(--line);
      position: relative;
    }

    .brand {
      font-family: Georgia, "Times New Roman", serif;
      font-size: 30px;
      font-weight: 700;
      letter-spacing: -1.5px;
    }

    .brand span { color: #77766f; }

    .help {
      position: absolute;
      right: max(20px, calc((100vw - 600px) / 2));
      border: 1px solid var(--ink);
      background: transparent;
      width: 28px;
      height: 28px;
      border-radius: 50%;
      font-size: 16px;
      font-weight: 700;
      cursor: pointer;
    }

    main {
      width: min(100% - 32px, 500px);
      margin: 34px auto 48px;
      text-align: center;
    }

    h1 {
      margin: 0 0 9px;
      font-family: Georgia, "Times New Roman", serif;
      font-size: 29px;
      letter-spacing: -.5px;
    }

    .instructions {
      margin: 0 0 22px;
      font-size: 15px;
      line-height: 1.45;
    }

    .level-label {
      margin: 0 0 6px;
      color: #77766f;
      font-size: 12px;
      font-weight: 800;
      letter-spacing: .12em;
    }

    .level-option {
      margin: 0 0 10px;
    }

    .level-option.active {
      background: var(--ink);
      color: white;
    }

    #solved {
      display: grid;
      gap: 8px;
      margin-bottom: 8px;
    }

    .solved-group {
      min-height: 76px;
      border-radius: 5px;
      padding: 12px 8px 10px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      animation: appear .25s ease-out;
    }

    .solved-group strong {
      font-size: 14px;
      line-height: 1.2;
      letter-spacing: .04em;
    }

    .solved-group span {
      margin-top: 5px;
      font-size: 14px;
      text-transform: uppercase;
      letter-spacing: .02em;
    }

    #board {
      display: grid;
      grid-template-columns: repeat(4, minmax(0, 1fr));
      gap: 8px;
    }
    #board.level-four { grid-template-columns: repeat(5, minmax(0, 1fr)); }

    .tile {
      min-width: 0;
      aspect-ratio: 1.12 / 1;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 5px;
      border: 0;
      border-radius: 5px;
      background: var(--tile);
      color: var(--ink);
      font-size: clamp(12px, 3.25vw, 15px);
      font-weight: 700;
      text-transform: uppercase;
      cursor: pointer;
      transition: background .12s, transform .12s;
      overflow-wrap: anywhere;
    }

    .tile:hover { background: #dcdad4; }
    .tile:active { transform: scale(.97); }
    .tile[aria-pressed="true"] { background: #5a5a57; color: white; }
    .tile.shake { animation: shake .38s ease-in-out; }
    .tile.moving { animation: wander .55s ease-in-out infinite alternate; }
    .tile.chromatic { animation: chromatic-wander .275s ease-in-out infinite alternate; }
    .tile.chromatic-level-four { animation: chromatic-wander-level-four .6s ease-in-out infinite alternate; }
    .tile:focus-visible, .action:focus-visible, .help:focus-visible {
      outline: 3px solid #4779a8;
      outline-offset: 3px;
    }

    #message {
      min-height: 26px;
      margin: 17px 0 6px;
      font-size: 14px;
      font-weight: 700;
    }

    .mistakes {
      margin: 0 0 18px;
      font-size: 14px;
    }

    .streak-panel {
      width: min(100%, 340px);
      margin: 0 auto 18px;
      text-align: left;
    }

    .streak-record {
      margin: 0 0 8px;
      color: #55544f;
      font-size: 13px;
    }

    .streak-label {
      display: flex;
      justify-content: space-between;
      margin-bottom: 6px;
      font-size: 14px;
    }

    .streak-track {
      height: 10px;
      overflow: hidden;
      border-radius: 6px;
      background: #deddd7;
    }

    #streak-bar {
      width: 0;
      height: 100%;
      border-radius: inherit;
      background: hsl(120 65% 42%);
      transition: width .1s linear, background-color .1s linear;
    }

    #dots {
      display: inline-flex;
      gap: 5px;
      margin-left: 5px;
      vertical-align: -2px;
    }

    .dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: var(--ink);
    }
    .dot.used { background: #c7c6c1; }

    .actions {
      display: flex;
      justify-content: center;
      gap: 9px;
      flex-wrap: wrap;
    }

    .action {
      min-height: 43px;
      padding: 0 18px;
      border: 1px solid var(--ink);
      border-radius: 24px;
      background: transparent;
      color: var(--ink);
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
    }
    .action:hover:not(:disabled) { background: #e9e7e0; }
    .action:disabled { opacity: .42; cursor: default; }
    .action.primary { background: var(--ink); color: white; }
    .action.primary:hover:not(:disabled) { background: #383838; }

    .modal {
      position: fixed;
      inset: 0;
      z-index: 4;
      display: none;
      place-items: center;
      padding: 20px;
      background: #0007;
    }
    .modal.open { display: grid; }
    #mistake-tint {
      position: fixed;
      inset: 0;
      z-index: 2;
      background: #d71920;
      opacity: 0;
      pointer-events: none;
      transition: opacity .3s ease;
    }
    .modal-card {
      width: min(100%, 360px);
      padding: 26px;
      border-radius: 8px;
      background: var(--paper);
      text-align: left;
      box-shadow: 0 10px 40px #0003;
    }
    .modal-card h2 {
      margin: 0 0 12px;
      font-family: Georgia, "Times New Roman", serif;
    }
    .modal-card p { line-height: 1.5; margin: 0 0 18px; }
    .modal-card .action { width: 100%; }

    .game-over {
      position: fixed;
      inset: 0;
      z-index: 5;
      display: none;
      place-items: center;
      overflow: hidden;
      background: #171717;
      color: white;
      text-align: center;
    }
    .game-over.open { display: grid; }
    body.game-over-active { overflow: hidden; }
    body.game-over-active > header,
    body.game-over-active > main,
    body.game-over-active > .modal { visibility: hidden; }
    .game-over-card {
      z-index: 1;
      padding: 20px;
    }
    .game-over-card h2 {
      margin: 0;
      color: #f9df75;
      font: 900 clamp(28px, 8vw, 46px)/1 "Trebuchet MS", sans-serif;
      text-shadow: 3px 3px #d94d3f;
    }
    .blast {
      position: absolute;
      font-size: clamp(48px, 13vw, 100px);
      animation: cheap-blast .8s steps(2, end) infinite;
      user-select: none;
      pointer-events: none;
    }

    .level-complete {
      position: fixed;
      inset: 0;
      z-index: 4;
      display: none;
      place-items: center;
      padding: 20px;
      background: #171717ef;
      color: white;
      text-align: center;
    }
    .level-complete.open { display: grid; }
    .level-complete-card {
      width: min(100%, 360px);
      padding: 28px;
      border: 2px solid var(--green);
      border-radius: 8px;
      background: #272727;
      box-shadow: 5px 5px 0 #000;
    }
    .level-complete-card h2 {
      margin: 0 0 14px;
      color: var(--green);
      font: 800 30px Georgia, "Times New Roman", serif;
    }
    .level-complete-card p { margin: 8px 0; }

    @keyframes appear {
      from { opacity: 0; transform: translateY(5px); }
      to { opacity: 1; transform: translateY(0); }
    }

    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-7px); }
      40%, 80% { transform: translateX(7px); }
    }

    @keyframes wander {
      from { transform: translate(-4px, -3px) rotate(-2deg); }
      to { transform: translate(4px, 3px) rotate(2deg); }
    }

    @keyframes chromatic-wander {
      from {
        transform: translate(-14px, -10px) rotate(-6deg);
        text-shadow: -2px 0 #ff3158, 2px 0 #24d6ff;
        box-shadow: -2px 0 #ff3158, 2px 0 #24d6ff;
      }
      to {
        transform: translate(14px, 10px) rotate(6deg);
        text-shadow: 2px 0 #ff3158, -2px 0 #24d6ff;
        box-shadow: 2px 0 #ff3158, -2px 0 #24d6ff;
      }
    }

    @keyframes chromatic-wander-level-four {
      from {
        transform: translate(-14px, -10px) rotate(-6deg);
        text-shadow: -5px 0 #ff174d, 5px 0 #00e5ff, 0 0 10px #ff174d;
        box-shadow: -5px 0 #ff174d, 5px 0 #00e5ff, 0 0 14px #ff174d;
      }
      to {
        transform: translate(14px, 10px) rotate(6deg);
        text-shadow: 5px 0 #ff174d, -5px 0 #00e5ff, 0 0 10px #00e5ff;
        box-shadow: 5px 0 #ff174d, -5px 0 #00e5ff, 0 0 14px #00e5ff;
      }
    }

    @keyframes cheap-blast {
      0%, 100% { opacity: .35; transform: scale(.65) rotate(-12deg); }
      50% { opacity: 1; transform: scale(1.15) rotate(12deg); }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: .01ms !important; }
    }

    @media (max-width: 380px) {
      main { width: min(100% - 20px, 500px); margin-top: 26px; }
      #board { gap: 6px; }
      .tile { font-size: 11px; }
      .action { padding: 0 14px; }
    }
  </style>
</head>
<body>
  <header>
    <div class="brand">Ties<span>.</span></div>
    <button class="help" id="help" aria-label="How to play">?</button>
  </header>

  <main>
    <p class="level-label" id="level-label">LEVEL 1</p>
    <h1 id="game-instructions">Make five groups of four</h1>
    <p class="instructions">Find the words that share a connection. Think carefully: some words may seem to fit more than one group.</p>
    <section id="solved" aria-live="polite" aria-label="Found groups"></section>
    <section id="board" aria-label="Word tiles"></section>
    <p id="message" role="status" aria-live="polite"></p>
    <p class="mistakes">Mistakes remaining: <span id="dots" aria-label="Six mistakes remaining"></span></p>
    <p class="streak-record">Highest streak: <strong id="highest-streak">0</strong></p>
    <div class="streak-panel">
      <div class="streak-label"><span>Streak</span><strong id="streak-count">0</strong></div>
      <div class="streak-track" id="streak-track" role="progressbar" aria-label="Streak timer" aria-valuemin="0" aria-valuemax="60" aria-valuenow="0" aria-valuetext="No active streak">
        <div id="streak-bar"></div>
      </div>
    </div>
    <div class="actions">
      <button class="action" id="shuffle" type="button">Shuffle</button>
      <button class="action" id="deselect" type="button">Deselect all</button>
      <button class="action primary" id="submit" disabled>Submit</button>
    </div>
  </main>

  <div class="modal" id="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
    <div class="modal-card">
      <h2 id="modal-title">How to play</h2>
      <p>Sort the words into groups of four. Each group shares a connection. Select four words and submit your guess. You get six mistakes.</p>
      <button class="action primary" id="close-help">Got it</button>
    </div>
  </div>

  <div class="modal" id="level-menu" role="dialog" aria-modal="true" aria-labelledby="level-menu-title" aria-hidden="true">
    <div class="modal-card">
      <h2 id="level-menu-title">Choose a level</h2>
      <p>Pick a level to start a new game.</p>
      <button class="action level-option" type="button" data-level="1" aria-pressed="true">Level 1</button>
      <button class="action level-option" type="button" data-level="2" aria-pressed="false">Level 2</button>
      <button class="action level-option" type="button" data-level="3" aria-pressed="false">Level 3</button>
      <button class="action level-option" type="button" data-level="4" aria-pressed="false">Level 4</button>
      <button class="action primary" id="close-level-menu" type="button">Cancel</button>
    </div>
  </div>

  <div class="game-over" id="game-over" role="dialog" aria-modal="true" aria-labelledby="game-over-title" aria-hidden="true">
    <div id="blasts" aria-hidden="true"></div>
    <div class="game-over-card">
      <h2 id="game-over-title" tabindex="-1">GAME OVER</h2>
    </div>
  </div>

  <div id="mistake-tint" aria-hidden="true"></div>

  <div class="level-complete" id="level-complete" role="dialog" aria-modal="true" aria-labelledby="level-complete-title" aria-hidden="true">
    <div class="level-complete-card">
      <h2 id="level-complete-title" tabindex="-1">Level 3 complete!</h2>
      <p>Highest streak: <strong id="final-highest-streak">0</strong></p>
      <p>Current streak: <strong id="final-current-streak">0</strong></p>
    </div>
  </div>

  <script>
    const levelSets = [
      [
        { title: "FOLLOWING “PAPER”", words: ["CUT", "CLIP", "TRAIL", "WEIGHT"], color: "var(--yellow)" },
        { title: "COMMON NAMES FOR ZODIAC SIGNS", words: ["BULL", "CRAB", "RAM", "TWINS"], color: "var(--green)" },
        { title: "SOUND LIKE LETTERS", words: ["BEE", "JAY", "SEA", "TEA"], color: "var(--blue)" },
        { title: "SPORTS VERBS", words: ["BOWL", "PITCH", "SERVE", "VOLLEY"], color: "var(--purple)" },
        { title: "SYNONYMS FOR ANNOY", words: ["IRK", "NETTLE", "RILE", "VEX"], color: "var(--coral)" }
      ],
      [
        { title: "THINGS THAT CAN BE BROKEN", words: ["PROMISE", "RECORD", "RULE", "SILENCE"], color: "var(--yellow)" },
        { title: "FOLLOWING “SCREEN”", words: ["DOOR", "PLAY", "SHOT", "TIME"], color: "var(--green)" },
        { title: "WORDS WITH A SILENT FIRST LETTER", words: ["GNAT", "KNOB", "PSALM", "WRIST"], color: "var(--blue)" },
        { title: "FOLLOWING “COLD”", words: ["FRONT", "SHOULDER", "SNAP", "WAR"], color: "var(--purple)" },
        { title: "WORDS BEFORE “LIGHT”", words: ["DAY", "GREEN", "HEAD", "SPOT"], color: "var(--coral)" }
      ],
      [
        { title: "WORDS BEFORE “BALL”", words: ["CANNON", "CRYSTAL", "EIGHT", "SNOW"], color: "var(--yellow)" },
        { title: "CAN FOLLOW “OVER”", words: ["BOARD", "COAT", "DUE", "SIGHT"], color: "var(--green)" },
        { title: "WORDS WITH A SILENT “K”", words: ["KNEAD", "KNIGHT", "KNOT", "KNOW"], color: "var(--blue)" },
        { title: "WORDS BEFORE “JACK”", words: ["CAR", "CRACKER", "LUMBER", "UNION"], color: "var(--purple)" },
        { title: "SYNONYMS FOR “LOOK”", words: ["GAZE", "GLANCE", "PEEK", "STARE"], color: "var(--coral)" }
      ],
      [
        { title: "FOLLOWING “FIRE”", words: ["ALARM", "ANT", "ARM", "FLY"], color: "var(--yellow)" },
        { title: "PRECEDING “CASE”", words: ["BOOK", "BRIEF", "SHOW", "SUIT"], color: "var(--green)" },
        { title: "PALINDROMES", words: ["LEVEL", "RADAR", "ROTOR", "TENET"], color: "var(--blue)" },
        { title: "FOLLOWING “GREEN”", words: ["HOUSE", "LIGHT", "ROOM", "THUMB"], color: "var(--purple)" },
        { title: "THINGS WITH KEYS", words: ["KEYBOARD", "LOCK", "MAP", "PIANO"], color: "var(--coral)" },
        { title: "WORDS BEFORE “ACHE”", words: ["HEAD", "HEART", "STOMACH", "TOOTH"], color: "var(--yellow)" }
      ]
    ];
    let level = 1;
    let groups = levelSets[0];
    let highestStreak = 0;

    const board = document.querySelector("#board");
    const solved = document.querySelector("#solved");
    const message = document.querySelector("#message");
    const submit = document.querySelector("#submit");
    const dots = document.querySelector("#dots");
    const gameOver = document.querySelector("#game-over");
    const streakCount = document.querySelector("#streak-count");
    const streakTrack = document.querySelector("#streak-track");
    const streakBar = document.querySelector("#streak-bar");
    let words = [];
    let selected = new Set();
    let found = [];
    let mistakes = 0;
    let finished = false;
    let streak = 0;
    let streakDeadline = 0;
    let streakTimer = null;

    function updateStreakDisplay() {
      const remaining = streakDeadline ? Math.max(0, streakDeadline - Date.now()) : 0;
      const fraction = streak ? remaining / 60000 : 0;
      streakCount.textContent = String(streak);
      streakBar.style.width = `${fraction * 100}%`;
      streakBar.style.backgroundColor = `hsl(${Math.round(fraction * 120)} 65% 42%)`;
      streakTrack.setAttribute("aria-valuenow", String(Math.ceil(remaining / 1000)));
      streakTrack.setAttribute(
        "aria-valuetext",
        streak ? `${streak} in a row; resets in ${Math.ceil(remaining / 1000)} seconds` : "No active streak"
      );
    }

    function setStreak(value) {
      streak = value;
      highestStreak = Math.max(highestStreak, streak);
      document.querySelector("#highest-streak").textContent = String(highestStreak);
      if (streakTimer) clearInterval(streakTimer);
      streakTimer = null;
      streakDeadline = streak ? Date.now() + 60000 : 0;
      updateStreakDisplay();
      if (streak) {
        streakTimer = setInterval(() => {
          if (Date.now() >= streakDeadline) {
            streak = 0;
            streakDeadline = 0;
            clearInterval(streakTimer);
            streakTimer = null;
          }
          updateStreakDisplay();
        }, 100);
      }
    }

    function shuffle(items) {
      for (let i = items.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [items[i], items[j]] = [items[j], items[i]];
      }
      return items;
    }

    function render() {
      board.classList.toggle("level-four", level === 4);
      board.replaceChildren();
      words.forEach((word, index) => {
        const tile = document.createElement("button");
        tile.className = level === 4
          ? "tile chromatic-level-four"
          : level === 3
            ? "tile chromatic"
            : level === 2
              ? "tile moving"
              : "tile";
        if (level >= 2) tile.style.animationDelay = `${index * 55}ms`;
        tile.type = "button";
        tile.textContent = word;
        tile.setAttribute("aria-pressed", selected.has(word));
        tile.disabled = finished;
        tile.addEventListener("click", () => toggle(word));
        board.append(tile);
      });

      solved.replaceChildren();
      found.forEach((groupIndex) => {
        const group = groups[groupIndex];
        const row = document.createElement("div");
        row.className = "solved-group";
        row.style.background = group.color;
        const title = document.createElement("strong");
        title.textContent = group.title;
        const members = document.createElement("span");
        members.textContent = group.words.join(", ");
        row.append(title, members);
        solved.append(row);
      });

      dots.replaceChildren();
      for (let i = 0; i < 6; i++) {
        const dot = document.createElement("span");
        dot.className = `dot${i < mistakes ? " used" : ""}`;
        dot.setAttribute("aria-hidden", "true");
        dots.append(dot);
      }
      dots.setAttribute("aria-label", `${6 - mistakes} mistakes remaining`);
      document.querySelector("#mistake-tint").style.opacity = String(mistakes * 0.075);
      submit.disabled = selected.size !== 4 || finished;
      document.querySelector("#shuffle").disabled = finished;
      document.querySelector("#deselect").disabled = finished;
      document.querySelector("#help").disabled = finished;
    }

    function toggle(word) {
      if (finished) return;
      message.textContent = "";
      if (selected.has(word)) selected.delete(word);
      else if (selected.size < 4) selected.add(word);
      const tile = [...board.querySelectorAll(".tile")].find((item) => item.textContent === word);
      tile?.setAttribute("aria-pressed", String(selected.has(word)));
      submit.disabled = selected.size !== 4 || finished;
    }

    function checkGuess() {
      const groupIndex = groups.findIndex((group, index) =>
        !found.includes(index) && group.words.every((word) => selected.has(word))
      );

      if (groupIndex !== -1) {
        found.push(groupIndex);
        words = words.filter((word) => !selected.has(word));
        selected.clear();
        setStreak(streak + 1);
        if (found.length === groups.length && level < 3) {
          mistakes = Math.max(0, mistakes - 2);
          level++;
          groups = levelSets[level - 1];
          document.querySelector("#level-label").textContent = `LEVEL ${level}`;
          updateLevelMenu();
          startGame(
            `Level ${level} — new words!`,
            false,
            false
          );
          return;
        }
        if (found.length === groups.length && level === 3 && streak >= 15) {
          mistakes = Math.max(0, mistakes - 2);
          level = 4;
          groups = levelSets[3];
          document.querySelector("#level-label").textContent = "LEVEL 4";
          document.querySelector("#game-instructions").textContent = "Make six groups of four";
          updateLevelMenu();
          startGame("Level 4 unlocked — new words!", false, false);
          return;
        }
        if (found.length === groups.length) {
          finished = true;
          message.textContent = `You completed Level ${level}!`;
          document.querySelector("#level-complete-title").textContent = `Level ${level} complete!`;
          document.querySelector("#final-highest-streak").textContent = String(highestStreak);
          document.querySelector("#final-current-streak").textContent = String(streak);
          const levelComplete = document.querySelector("#level-complete");
          levelComplete.classList.add("open");
          levelComplete.setAttribute("aria-hidden", "false");
          document.querySelector("#level-complete-title").focus();
        } else {
          message.textContent = "That's a tie!";
        }
      } else {
        const incorrectWords = [...selected];
        const bestMatch = groups.some((group, index) =>
          !found.includes(index) && group.words.filter((word) => selected.has(word)).length === 3
        );
        mistakes++;
        setStreak(0);
        message.textContent = bestMatch ? "One away..." : "Not quite. Try again.";
        selected.clear();
        if (mistakes === 6) {
          finished = true;
          message.textContent = "Out of mistakes. Give it another go!";
        }
        render();
        if (mistakes === 6) {
          document.body.classList.add("game-over-active");
          const positions = [
            [4, 6], [24, 5], [48, 7], [72, 4], [91, 8],
            [13, 27], [36, 25], [62, 28], [84, 26],
            [3, 49], [21, 48], [45, 50], [69, 47], [94, 52],
            [12, 72], [34, 75], [59, 73], [82, 77],
            [5, 92], [29, 94], [53, 91], [76, 94], [94, 89]
          ];
          positions.forEach(([left, top], index) => {
            const blast = document.createElement("span");
            blast.className = "blast";
            blast.textContent = "💥";
            blast.style.left = `${left}%`;
            blast.style.top = `${top}%`;
            blast.style.animationDelay = `${-(index % 8) * 0.1}s`;
            document.querySelector("#blasts").append(blast);
          });
          gameOver.classList.add("open");
          gameOver.setAttribute("aria-hidden", "false");
          document.querySelector("#game-over-title").focus();
        }
        incorrectWords.forEach((word) => {
          const tile = [...board.querySelectorAll(".tile")].find((item) => item.textContent === word);
          if (!tile) return;
          tile.classList.add("shake");
          tile.addEventListener("animationend", () => tile.classList.remove("shake"), { once: true });
        });
        return;
      }
      render();
    }

    function startGame(announcement = "", resetStreak = false, resetMistakes = true) {
      words = shuffle(groups.flatMap((group) => group.words));
      selected.clear();
      found = [];
      if (resetMistakes) mistakes = 0;
      finished = false;
      if (resetStreak) setStreak(0);
      message.textContent = announcement;
      render();
    }

    function goToLevel(targetLevel) {
      if (targetLevel < 1 || targetLevel > levelSets.length) return;

      level = targetLevel;
      groups = levelSets[level - 1];
      document.querySelector("#level-label").textContent = `LEVEL ${level}`;
      document.querySelector("#game-instructions").textContent =
        level === 4 ? "Make six groups of four" : "Make five groups of four";

      document.body.classList.remove("game-over-active");
      gameOver.classList.remove("open");
      gameOver.setAttribute("aria-hidden", "true");
      document.querySelector("#blasts").replaceChildren();
      document.querySelector("#level-complete").classList.remove("open");
      document.querySelector("#level-complete").setAttribute("aria-hidden", "true");
      document.querySelector("#modal").classList.remove("open");
      closeLevelMenu(false);
      updateLevelMenu();

      startGame(
        `Level ${level} — new words!`,
        true,
        true
      );
    }

    function updateLevelMenu() {
      document.querySelectorAll(".level-option").forEach((button) => {
        const isCurrentLevel = Number(button.dataset.level) === level;
        button.classList.toggle("active", isCurrentLevel);
        button.setAttribute("aria-pressed", String(isCurrentLevel));
      });
    }

    const levelMenu = document.querySelector("#level-menu");
    const heldLevelKeys = new Set();
    let levelMenuChordTriggered = false;

    function openLevelMenu() {
      document.body.classList.remove("game-over-active");
      gameOver.classList.remove("open");
      gameOver.setAttribute("aria-hidden", "true");
      document.querySelector("#blasts").replaceChildren();
      const levelComplete = document.querySelector("#level-complete");
      levelComplete.classList.remove("open");
      levelComplete.setAttribute("aria-hidden", "true");
      document.querySelector("#modal").classList.remove("open");
      updateLevelMenu();
      levelMenu.classList.add("open");
      levelMenu.setAttribute("aria-hidden", "false");
      levelMenu.querySelector(".level-option").focus();
    }

    document.addEventListener("keydown", (event) => {
      const key = event.key.toLowerCase();
      if (!["z", "w", "c"].includes(key)) return;
      heldLevelKeys.add(key);
      if (
        !levelMenuChordTriggered &&
        heldLevelKeys.has("z") &&
        heldLevelKeys.has("w") &&
        heldLevelKeys.has("c")
      ) {
        levelMenuChordTriggered = true;
        event.preventDefault();
        openLevelMenu();
      }
    });
    document.addEventListener("keyup", (event) => {
      heldLevelKeys.delete(event.key.toLowerCase());
      if (heldLevelKeys.size === 0) levelMenuChordTriggered = false;
    });
    window.addEventListener("blur", () => {
      heldLevelKeys.clear();
      levelMenuChordTriggered = false;
    });

    function closeLevelMenu(restoreFocus = true) {
      levelMenu.classList.remove("open");
      levelMenu.setAttribute("aria-hidden", "true");
      if (restoreFocus) board.querySelector(".tile")?.focus();
    }

    document.querySelectorAll(".level-option").forEach((button) => {
      button.addEventListener("click", () => goToLevel(Number(button.dataset.level)));
    });
    document.querySelector("#close-level-menu").addEventListener("click", () => closeLevelMenu());
    levelMenu.addEventListener("click", (event) => {
      if (event.target === levelMenu) closeLevelMenu();
    });
    document.addEventListener("keydown", (event) => {
      if (event.key === "Escape" && levelMenu.classList.contains("open")) closeLevelMenu();
    });

    document.querySelector("#shuffle").addEventListener("click", () => {
      if (finished) return;
      words = shuffle([...words]);
      render();
    });
    document.querySelector("#deselect").addEventListener("click", () => {
      if (finished) return;
      selected.clear();
      message.textContent = "";
      render();
    });
    submit.addEventListener("click", checkGuess);
    document.querySelector("#help").addEventListener("click", () => document.querySelector("#modal").classList.add("open"));
    document.querySelector("#close-help").addEventListener("click", () => document.querySelector("#modal").classList.remove("open"));
    document.querySelector("#modal").addEventListener("click", (event) => {
      if (event.target.id === "modal") event.currentTarget.classList.remove("open");
    });

    startGame("", true);
  </script>
</body>
</html>
