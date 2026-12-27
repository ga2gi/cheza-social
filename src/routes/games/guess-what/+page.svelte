<script>
  import { onMount, onDestroy } from "svelte";
  import { page } from "$app/state";
  import { supabase } from "$lib/supabaseClient.js";

  const venueCode = page.url.searchParams.get("venue") || "";
  const sessionToken = page.url.searchParams.get("session") || "";
  const demoMode = page.url.searchParams.get("demo") === "1";

  // ── SESSION GATE (additive only; existing flow untouched) ──
  // Plain `let` — this file is in legacy (non-runes) mode because the
  // existing component uses `$:` reactive statements.
  let sessionChecked = false;
  let sessionValid = false;
  let sessionError = "";

  function sessionReasonMessage(reason) {
    switch (reason) {
      case "session_not_found":
      case "session_expired":
        return "Your play session has ended. Please scan the venue QR code again to keep playing.";
      case "suspended":
        return "Cheza Social is temporarily unavailable at this venue. Please speak to the team.";
      case "not_activated":
        return "Cheza Social has not been activated at this venue yet.";
      case "expired":
        return "This venue's Cheza Social subscription has expired. Please speak to the team.";
      default:
        return "We could not verify your play session. Please scan the venue QR code again.";
    }
  }

  async function checkSession() {
    sessionChecked = false;
    sessionValid = false;
    sessionError = "";

    // Demo mode: skip validation entirely
    if (demoMode) {
      sessionValid = true;
      sessionChecked = true;
      return;
    }

    if (!sessionToken) {
      sessionError = "Please scan the venue QR code to start a play session.";
      sessionChecked = true;
      return;
    }

    try {
      const { data, error } = await supabase.rpc(
        "cs_validate_player_session",
        { p_session_token: sessionToken }
      );

      if (error) {
        console.error("Session validation error:", error);
        sessionError = "We could not verify your play session. Please scan the venue QR code again.";
        sessionChecked = true;
        return;
      }

      if (!data?.valid) {
        sessionError = sessionReasonMessage(data?.reason);
        sessionChecked = true;
        return;
      }

      sessionValid = true;
      sessionChecked = true;
    } catch (err) {
      console.error("Unexpected session validation error:", err);
      sessionError = "We could not verify your play session. Please scan the venue QR code again.";
      sessionChecked = true;
    }
  }

  async function recordGuessWhatStart() {
    if (demoMode) return;
    if (!venueCode) return;

    const { error } = await supabase.rpc("cs_record_game_start", {
      p_venue_code: venueCode,
      p_game_name: "Guess What?"
    });

    if (error) {
      console.error("Could not record Guess What game start:", error);
    }
  }

  const ROUND_LENGTH = 10;
  const WORD_TIME = 60;

  const universalWords = [
    // ── Classic (original 50) ──
    "Astronaut", "Penguin", "Dentist", "Mermaid", "Popcorn",
    "Dinosaur", "Passport", "Kangaroo", "Beyoncé", "Football",
    "Elephant", "Pirate", "Guitar", "Wedding", "Rainbow",
    "Chocolate", "Superhero", "Vampire", "Detective", "Butterfly",
    "Princess", "Robot", "Volcano", "Airplane", "Photographer",
    "Crocodile", "Basketball", "Cinderella", "Barber", "Firefighter",
    "Pizza", "Octopus", "Zebra", "Snowman", "Doctor",
    "Dracula", "Tennis", "Cactus", "Sunglasses", "Helicopter",
    "Monkey", "Popstar", "Nurse", "Unicorn", "Shark",
    "Juggler", "Ballerina", "Chef", "Tornado", "Giraffe",

    // ── New: everyday & familiar ──
    "Umbrella", "Bicycle", "Sandwich", "Toothbrush", "Mirror",
    "Wallet", "Rucksack", "Shopping Cart", "Suitcase", "Alarm Clock",
    "Sock Puppet", "Birthday Cake", "Ice Cream", "Pancake", "Spoon",
    "Fork", "Kettle", "Remote Control", "Smartphone", "Charger",
    "Paperclip", "Stapler", "Sticky Note", "Marker Pen", "Crayon",
    "Beach Ball", "Water Bottle", "Umbrella Stand", "Doorbell", "Hairbrush",

    // ── New: funny / quirky / actable ──
    "Bad Hair Day", "Tiny Spoon", "Oversharing", "Mosquito", "Dramatic Sneeze",
    "Wifi Password", "Selfie Stick", "Crying at a Wedding", "Lost Remote", "Overthinking",
    "Snoring", "Food Coma", "Traffic Jam", "Crying Baby", "Tight Hug",
    "Spicy Food", "Mic Drop", "Dance Off", "Gym Bro", "Meme Lord",
    "Cardboard Box", "Rollercoaster", "Time Out", "Group Photo", "Cringe",
    "Dramatic Faint", "Sarcastic Clap", "Awkward Handshake", "Stubbed Toe", "Alarm Snooze",
    "Paper Cut", "Brain Freeze", "Shopping Trolley", "Tiny Umbrella", "Big Yawn",
    "Plot Twist", "Free Refill", "Sneaky Snack", "Last Slice", "Cold Coffee"
  ];

  const kenyanWords = [
    // ── Classic (original 50) ──
    "Matatu", "Ugali", "Mandazi", "Chapo", "Mutura",
    "Harambee", "M-Pesa", "Nyashinski", "Boda", "Mokimo",
    "Githeri", "Pilau", "Sukuma", "Mala", "Kachumbari",
    "Kanga", "Kikoy", "Maasai", "Samburu", "Kenyatta",
    "Raila", "Sauti", "Gengetone", "Sheng", "Mugithi",
    "Nyama", "Chai", "Smokie", "Mayai", "Mahamri",
    "Mombasa", "Nairobi", "Kisumu", "Nakuru", "Lamu",
    "Turkana", "Tsavo", "Kilimani", "Westlands", "Kibanda",
    "Mkokoteni", "Fundi", "Kibaki", "Kiondo", "Kibera",
    "Moran", "Kitenge", "Chapati", "Mursik", "Kikuyu",

    // ── New: everyday Kenyan ──
    "Nyama Choma", "Smokie Pasua", "Kuku Kienyeji", "Sukuma Wiki", "Maziwa",
    "Kahawa", "Maandazi", "Ndengu", "Managu", "Minji",
    "Nduma", "Ngwaci", "Mbaazi", "Nyanya", "Hoho",
    "Karoti", "Cabbage", "Pilipili", "Kitunguu", "Tafadhali",
    "Asante", "Karibu", "Kwaheri", "Pole Pole", "Sawa Sawa",
    "Hakuna Matata", "Twende", "Tuko Pamoja", "Sasa Hivi", "Maji",

    // ── New: funny / quirky / actable ──
    "Matatu Tout", "Mkokoteni Race", "Stima", "Shagz", "Mtaa",
    "Chama", "Sherehe", "Kutembea", "Mtoi", "Fala",
    "Mrembo", "Kipande", "Tafakari", "Rongai", "Jikoni",
    "Kibanda Vibes", "Buda", "Kanyaga", "Kiburi", "Mikono",
    "Kichwa", "Machoz", "Kikombe", "Sahani", "Kisu",
    "Mzee", "Mama Fua", "Fundi Wa Stima", "Dereva", "Makanga",
    "Konda", "Mwanafunzi", "Mwalimu", "Daktari", "Polisi",
    "Mlinzi", "Mkulima", "Mvuvi", "Mchungaji", "Mhasibu"
  ];

  let edition = "universal";
  let mode = "describe";
  let screen = "setup";

  let roundWords = [];
  let currentIndex = 0;
  let correct = 0;
  let passed = 0;
  let secondsLeft = WORD_TIME;
  let timer = null;
  let roundNumber = 1;
  let showPrompt = true;
  let bankRefreshed = false;

  // Separate word histories for each edition.
  let usedWords = {
    universal: [],
    kenyan: []
  };

  $: words = edition === "universal" ? universalWords : kenyanWords;
  $: currentWord = roundWords[currentIndex] || "";
  $: progress = (currentIndex / ROUND_LENGTH) * 100;
  $: timerPercent = (secondsLeft / WORD_TIME) * 100;
  $: editionName =
    edition === "universal" ? "Universal Edition" : "Kenyan Edition";
  $: modeName = mode === "describe" ? "Describe It" : "Act It Out";
  $: usedCount = usedWords[edition].length;
  $: totalWords = words.length;
  $: roundsLeft = Math.max(0, Math.floor((totalWords - usedCount) / ROUND_LENGTH));

  function shuffle(items) {
    const result = [...items];

    for (let i = result.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [result[i], result[j]] = [result[j], result[i]];
    }

    return result;
  }

  function clearWordTimer() {
    if (timer) {
      clearInterval(timer);
      timer = null;
    }
  }

  function startRound() {
    clearWordTimer();

    let availableWords = words.filter(
      word => !usedWords[edition].includes(word)
    );

    // Start a fresh cycle only after all words have been used.
    bankRefreshed = false;
    if (availableWords.length < ROUND_LENGTH) {
      usedWords[edition] = [];
      availableWords = [...words];
      bankRefreshed = true;
    }

    roundWords = shuffle(availableWords).slice(0, ROUND_LENGTH);

    // Mark selected words as used immediately.
    usedWords[edition] = [
      ...usedWords[edition],
      ...roundWords
    ];

    currentIndex = 0;
    correct = 0;
    passed = 0;
    secondsLeft = WORD_TIME;
    showPrompt = true;
    screen = "playing";

    // Record one game start for each round launched from a venue QR code.
    recordGuessWhatStart();

    startWordTimer();
  }

  function startWordTimer() {
    clearWordTimer();
    secondsLeft = WORD_TIME;

    timer = setInterval(() => {
      if (secondsLeft <= 1) {
        secondsLeft = 0;
        answer(false);
      } else {
        secondsLeft -= 1;
      }
    }, 1000);
  }

  function answer(isCorrect) {
    if (screen !== "playing") return;

    clearWordTimer();

    if (isCorrect) {
      correct += 1;
    } else {
      passed += 1;
    }

    if (currentIndex >= ROUND_LENGTH - 1) {
      finishRound();
      return;
    }

    currentIndex += 1;
    showPrompt = true;

    // Every new word receives a fresh 60 seconds.
    startWordTimer();
  }

  function finishRound() {
    clearWordTimer();
    screen = "results";
  }

  function startNextRound() {
    roundNumber += 1;
    startRound();
  }

  function playAgain() {
    usedWords[edition] = [];
    roundNumber = 1;
    startRound();
  }

  function backToSetup() {
    clearWordTimer();
    screen = "setup";
    roundNumber = 1;
  }

  onMount(() => {
    checkSession();
  });

  onDestroy(() => {
    clearWordTimer();
  });
</script>

<svelte:head>
  <title>Guess What? | Cheza Social</title>
  <meta
    name="description"
    content="Describe it or act it out in this timed guessing game from Cheza Social."
  />
</svelte:head>

<div class="game-page">

  {#if !sessionChecked}
    <section class="session-gate">
      <div class="gate-spinner"></div>
      <p>Checking your play session…</p>
    </section>

  {:else if !sessionValid}
    <section class="session-gate">
      <div class="gate-icon">!</div>
      <div class="eyebrow">CHEZA SOCIAL ACCESS</div>
      <h1>You can't play <em>just yet.</em></h1>
      <p class="gate-copy">{sessionError}</p>
      <button class="gate-button" onclick={() => window.location.reload()}>
        Try again
      </button>
      <p class="gate-hint">
        Tip: scan the venue QR code again to start a fresh play session.
      </p>
    </section>

  {:else}
    <!-- Everything below is the original Guess What UI, untouched. -->

    {#if demoMode}
      <div class="demo-banner">
        <strong>DEMO</strong> — this is what your guests see.
        <a href="https://chezasocial.github.io/cheza-social-business/#pricing" target="_blank" rel="noopener noreferrer">Add this to your venue ↗</a>
      </div>
    {/if}

    {#if screen === "setup"}
      <section class="intro">
        <a href="/" class="back-link">← Back to games</a>

        <div class="eyebrow">CHEZA SOCIAL PRESENTS</div>

        <h1>Guess <span>What?</span></h1>

        <p class="intro-copy">
          Get your friends guessing! Describe the word or act it out.
          Score as many correct answers as you can before time runs out.
        </p>

        <div class="setup-card">
          <div class="section-heading">
            <span class="step-number">01</span>
            <div>
              <h2>Choose your edition</h2>
              <p>Pick your collection of words.</p>
            </div>
          </div>

          <div class="choice-grid">
            <button
              class:chosen={edition === "universal"}
              class="choice-card"
              onclick={() => (edition = "universal")}
            >
              <span class="choice-icon">🌍</span>
              <strong>Universal</strong>
              <small>People, animals, food, objects and entertainment.</small>
              <span class="choice-check">
                {edition === "universal" ? "✓ Selected" : "Select edition"}
              </span>
            </button>

            <button
              class:chosen={edition === "kenyan"}
              class="choice-card"
              onclick={() => (edition = "kenyan")}
            >
              <span class="choice-icon">🇰🇪</span>
              <strong>Kenyan Edition</strong>
              <small>Kenyan food, culture, places and familiar names.</small>
              <span class="choice-check">
                {edition === "kenyan" ? "✓ Selected" : "Select edition"}
              </span>
            </button>
          </div>

          <div class="section-heading second-heading">
            <span class="step-number">02</span>
            <div>
              <h2>Choose your style</h2>
              <p>How will you give the clues?</p>
            </div>
          </div>

          <div class="mode-grid">
            <button
              class:chosen={mode === "describe"}
              class="mode-card"
              onclick={() => (mode = "describe")}
            >
              <span class="mode-icon">💬</span>
              <strong>Describe It</strong>
              <small>Describe the word without saying it.</small>
            </button>

            <button
              class:chosen={mode === "act"}
              class="mode-card"
              onclick={() => (mode = "act")}
            >
              <span class="mode-icon">🎭</span>
              <strong>Act It Out</strong>
              <small>Use gestures and movements without speaking.</small>
            </button>
          </div>

          <!-- HOW TO PLAY -->
          <div class="how-to-play">
            <h3>How to play</h3>

            <div class="how-step">
              <span>1</span>
              <p>Choose a word edition and your playing style.</p>
            </div>

            <div class="how-step">
              <span>2</span>
              <p>Take turns guessing the word on the screen.</p>
            </div>

            <div class="how-step">
              <span>3</span>
              <p>
                Describe it or act it out without saying the word.
              </p>
            </div>

            <div class="how-step">
              <span>4</span>
              <p>
                Tap <strong>Correct</strong> if guessed, or
                <strong>Pass</strong> to move on.
              </p>
            </div>

            <div class="how-note">
              You have 60 seconds per word. Get as many correct as possible
              in 10 words!
            </div>
          </div>

          <div class="round-info">
            <div>
              <strong>10 words</strong>
              <span>Every round</span>
            </div>
            <div>
              <strong>60 seconds</strong>
              <span>Per word</span>
            </div>
            <div>
              <strong>{totalWords} words</strong>
              <span>Per edition</span>
            </div>
          </div>

          <div class="bank-status">
            {usedCount} / {totalWords} words used
            {#if roundsLeft > 0}
              · {roundsLeft} {roundsLeft === 1 ? "round" : "rounds"} before refresh
            {:else}
              · bank refreshes on next round
            {/if}
          </div>

          <button class="start-button" onclick={startRound}>
            Start playing <span>→</span>
          </button>
        </div>
      </section>

    {:else if screen === "playing"}
      <section class="playing">
        <div class="play-top">
          <button class="back-link" onclick={backToSetup}>
            ← Exit game
          </button>
          <div class="round-label">ROUND {roundNumber}</div>
        </div>

        <div class="game-meta">
          <span>{editionName}</span>
          <span class="meta-dot">•</span>
          <span>{modeName}</span>
        </div>

        <div class:urgent={secondsLeft <= 10} class="timer-card">
          <div class="timer-heading">
            <span>TIME LEFT FOR THIS WORD</span>
            <strong>{secondsLeft}s</strong>
          </div>
          <div class="timer-track">
            <div
              class="timer-fill"
              style={`width: ${timerPercent}%`}
            ></div>
          </div>
        </div>

        <div class="word-progress">
          <span>WORD {currentIndex + 1} OF {ROUND_LENGTH}</span>
          <span>{correct} correct</span>
        </div>

        <div class="progress-track">
          <div
            class="progress-fill"
            style={`width: ${progress}%`}
          ></div>
        </div>

        <div class="prompt-card">
          <div class="prompt-label">YOUR WORD</div>

          {#if showPrompt}
            <h1 class="prompt-word">{currentWord}</h1>
          {:else}
            <div class="hidden-prompt">
              <span>🙈</span>
              <p>Word hidden</p>
            </div>
          {/if}

          <button
            class="reveal-button"
            onclick={() => (showPrompt = !showPrompt)}
          >
            {showPrompt ? "Hide word" : "Show word"}
          </button>
        </div>

        <div class="playing-instructions">
          {#if mode === "describe"}
            <span>💬</span>
            <div>
              <strong>Describe the word!</strong>
              <p>Give clues without saying the word itself.</p>
            </div>
          {:else}
            <span>🎭</span>
            <div>
              <strong>Act it out!</strong>
              <p>Use gestures and movements. No speaking!</p>
            </div>
          {/if}
        </div>

        <div class="answer-buttons">
          <button class="pass-button" onclick={() => answer(false)}>
            <span>↪</span>
            Pass
          </button>

          <button class="correct-button" onclick={() => answer(true)}>
            <span>✓</span>
            Correct
          </button>
        </div>

        <div class="live-score">
          <div>
            <strong>{correct}</strong>
            <span>Correct</span>
          </div>
          <div>
            <strong>{passed}</strong>
            <span>Passed</span>
          </div>
          <div>
            <strong>{ROUND_LENGTH - currentIndex}</strong>
            <span>Remaining</span>
          </div>
        </div>

        <p class="play-note">
          Each word has its own 60-second countdown. Get as many as you can!
        </p>
      </section>

    {:else if screen === "results"}
      <section class="results">
        <div class="eyebrow">ROUND {roundNumber} COMPLETE</div>

        <div class="result-icon">🎉</div>
        <h1>Well <span>played!</span></h1>
        <p class="result-copy">Here's how your round went.</p>

        {#if bankRefreshed}
          <div class="refresh-note">
            🔄 Word bank refreshed — new words are waiting!
          </div>
        {/if}

        <div class="score-card">
          <span class="score-label">YOUR SCORE</span>
          <div class="big-score">
            {correct}<span>/{ROUND_LENGTH}</span>
          </div>
          <p>Correct answers</p>

          <div class="score-divider"></div>

          <div class="result-stats">
            <div>
              <strong>{correct}</strong>
              <span>Correct</span>
            </div>
            <div>
              <strong>{passed}</strong>
              <span>Passed</span>
            </div>
            <div>
              <strong>{ROUND_LENGTH - correct - passed}</strong>
              <span>Unanswered</span>
            </div>
          </div>
        </div>

        <p class="result-message">
          {#if correct === 10}
            Perfect round! You got every word!
          {:else if correct >= 7}
            Fantastic round! Your guessing skills are impressive.
          {:else if correct >= 4}
            Good effort! Ready for another round?
          {:else}
            There's always another chance. Give it another go!
          {/if}
        </p>

        <button class="start-button" onclick={startNextRound}>
          Play another round <span>→</span>
        </button>

        <button class="secondary-button" onclick={playAgain}>
          Restart from round one
        </button>

        <button class="exit-button" onclick={backToSetup}>
          Change edition or mode
        </button>
      </section>
    {/if}
  {/if}

</div>

<style>
  :global(body) {
    background: #f7f5f0;
  }

  .game-page {
    min-height: 75vh;
    padding: 44px 20px 80px;
    color: #252820;
  }

  .intro,
  .playing,
  .results {
    max-width: 700px;
    margin: 0 auto;
  }

  .back-link {
    display: inline-block;
    border: none;
    background: transparent;
    color: #737b5a;
    text-decoration: none;
    font-size: 0.9rem;
    font-weight: 600;
    cursor: pointer;
    padding: 0;
  }

  .eyebrow {
    margin-top: 48px;
    color: #b96d4e;
    font-size: 0.72rem;
    font-weight: 800;
    letter-spacing: 0.17em;
  }

  h1 {
    font-size: clamp(3.5rem, 9vw, 5.8rem);
    line-height: 0.98;
    letter-spacing: -0.075em;
    margin: 16px 0;
    font-weight: 800;
  }

  h1 span {
    color: #737b5a;
  }

  .intro-copy,
  .result-copy {
    color: #73746c;
    line-height: 1.7;
    font-size: 1rem;
    max-width: 520px;
    margin-bottom: 30px;
  }

  .setup-card {
    background: #fff;
    border: 1px solid #e9e6dc;
    border-radius: 22px;
    padding: 28px;
    box-shadow: 0 12px 35px rgba(37, 40, 32, 0.04);
  }

  .section-heading {
    display: flex;
    align-items: flex-start;
    gap: 14px;
    margin-bottom: 18px;
  }

  .step-number {
    background: #edece4;
    color: #737b5a;
    width: 34px;
    height: 34px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    font-size: 0.8rem;
    font-weight: 800;
    flex-shrink: 0;
  }

  .section-heading h2 {
    font-size: 1.08rem;
    margin: 0 0 5px;
  }

  .section-heading p {
    margin: 0;
    color: #88887f;
    font-size: 0.85rem;
  }

  .choice-grid,
  .mode-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }

  .choice-card,
  .mode-card {
    text-align: left;
    padding: 18px;
    border-radius: 15px;
    border: 1.5px solid #e8e6dd;
    background: #fff;
    color: #252820;
    cursor: pointer;
    transition: 0.2s ease;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
  }

  .choice-card:hover,
  .mode-card:hover {
    border-color: #a7aa91;
    transform: translateY(-2px);
  }

  .choice-card.chosen,
  .mode-card.chosen {
    border-color: #737b5a;
    background: #f5f5ef;
    box-shadow: inset 0 0 0 1px #737b5a;
  }

  .choice-icon,
  .mode-icon {
    font-size: 1.8rem;
    margin-bottom: 12px;
  }

  .choice-card strong,
  .mode-card strong {
    font-size: 0.98rem;
    margin-bottom: 7px;
  }

  .choice-card small,
  .mode-card small {
    color: #77776f;
    font-size: 0.82rem;
    line-height: 1.5;
  }

  .choice-check {
    margin-top: 15px;
    color: #737b5a;
    font-size: 0.75rem;
    font-weight: 800;
  }

  .second-heading {
    margin-top: 32px;
  }

  /* How to play */

  .how-to-play {
    margin-top: 28px;
    padding: 21px;
    background: #f7f5f0;
    border: 1px solid #e9e6dc;
    border-radius: 15px;
  }

  .how-to-play h3 {
    margin: 0 0 17px;
    font-size: 1rem;
    color: #252820;
  }

  .how-step {
    display: flex;
    align-items: flex-start;
    gap: 12px;
    margin-bottom: 13px;
  }

  .how-step > span {
    width: 24px;
    height: 24px;
    flex-shrink: 0;
    display: grid;
    place-items: center;
    background: #edece4;
    color: #737b5a;
    border-radius: 50%;
    font-size: 0.75rem;
    font-weight: 800;
  }

  .how-step p {
    margin: 2px 0 0;
    color: #6f7067;
    font-size: 0.84rem;
    line-height: 1.5;
  }

  .how-note {
    margin-top: 17px;
    padding-top: 15px;
    border-top: 1px solid #e3e1d7;
    color: #737b5a;
    font-size: 0.8rem;
    font-weight: 700;
    line-height: 1.5;
  }

  .round-info {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    background: #f7f5f0;
    border-radius: 13px;
    padding: 16px 8px;
    margin-top: 27px;
    text-align: center;
  }

  .round-info div {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }

  .round-info strong {
    font-size: 0.95rem;
    color: #737b5a;
  }

  .round-info span {
    font-size: 0.7rem;
    color: #898980;
  }

  .bank-status {
    margin-top: 12px;
    text-align: center;
    color: #898980;
    font-size: 0.75rem;
    font-weight: 600;
  }

  .start-button {
    width: 100%;
    margin-top: 25px;
    border: none;
    background: #737b5a;
    color: white;
    padding: 17px 22px;
    border-radius: 12px;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    transition: 0.2s ease;
  }

  .start-button:hover,
  .correct-button:hover {
    background: #596347;
  }

  .start-button span {
    float: right;
  }

  /* Playing screen */

  .play-top {
    display: flex;
    align-items: center;
    justify-content: space-between;
  }

  .round-label {
    color: #b96d4e;
    font-size: 0.75rem;
    font-weight: 800;
    letter-spacing: 0.12em;
  }

  .game-meta {
    margin-top: 35px;
    text-align: center;
    color: #737b5a;
    font-size: 0.8rem;
    font-weight: 700;
  }

  .meta-dot {
    margin: 0 8px;
    color: #b96d4e;
  }

  .timer-card {
    margin-top: 23px;
    padding: 19px 20px;
    background: white;
    border: 1px solid #e9e6dc;
    border-radius: 15px;
  }

  .timer-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
  }

  .timer-heading span {
    color: #898980;
    font-size: 0.72rem;
    font-weight: 800;
    letter-spacing: 0.1em;
  }

  .timer-heading strong {
    color: #737b5a;
    font-size: 1.4rem;
    font-variant-numeric: tabular-nums;
  }

  .timer-card.urgent .timer-heading strong {
    color: #b96d4e;
  }

  .timer-track,
  .progress-track {
    height: 7px;
    background: #eeece4;
    border-radius: 20px;
    overflow: hidden;
  }

  .timer-fill {
    height: 100%;
    background: #737b5a;
    border-radius: 20px;
    transition: width 1s linear;
  }

  .urgent .timer-fill {
    background: #b96d4e;
  }

  .word-progress {
    display: flex;
    justify-content: space-between;
    color: #898980;
    font-size: 0.75rem;
    font-weight: 700;
    margin: 27px 0 10px;
  }

  .progress-fill {
    height: 100%;
    background: #b96d4e;
    border-radius: 20px;
    transition: width 0.2s ease;
  }

  .prompt-card {
    margin-top: 22px;
    padding: 45px 20px 32px;
    border-radius: 23px;
    background: #edece4;
    text-align: center;
    min-height: 260px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
  }

  .prompt-label {
    color: #898b78;
    font-size: 0.7rem;
    font-weight: 800;
    letter-spacing: 0.16em;
  }

  .prompt-word {
    font-size: clamp(2.8rem, 9vw, 5rem);
    line-height: 1.05;
    letter-spacing: -0.06em;
    margin: 30px 0;
    overflow-wrap: anywhere;
  }

  .hidden-prompt {
    margin: 25px 0;
  }

  .hidden-prompt span {
    font-size: 3rem;
  }

  .hidden-prompt p {
    color: #77776f;
    font-weight: 600;
  }

  .reveal-button {
    border: 1px solid #d1d0c4;
    color: #596347;
    background: transparent;
    border-radius: 30px;
    padding: 9px 18px;
    font-size: 0.8rem;
    font-weight: 700;
    cursor: pointer;
  }

  .playing-instructions {
    display: flex;
    gap: 14px;
    align-items: flex-start;
    margin-top: 19px;
    padding: 17px;
    border: 1px solid #e9e6dc;
    background: white;
    border-radius: 14px;
  }

  .playing-instructions > span {
    font-size: 1.5rem;
  }

  .playing-instructions strong {
    font-size: 0.9rem;
  }

  .playing-instructions p {
    margin: 5px 0 0;
    color: #77776f;
    font-size: 0.82rem;
    line-height: 1.5;
  }

  .answer-buttons {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-top: 23px;
  }

  .answer-buttons button {
    border: none;
    border-radius: 13px;
    padding: 19px 12px;
    font-size: 1rem;
    font-weight: 800;
    cursor: pointer;
    transition: 0.2s ease;
  }

  .answer-buttons button span {
    margin-right: 7px;
  }

  .pass-button {
    background: #edece4;
    color: #66685d;
  }

  .pass-button:hover {
    background: #deddd3;
  }

  .correct-button {
    background: #737b5a;
    color: white;
  }

  .live-score {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    text-align: center;
    margin-top: 27px;
  }

  .live-score div {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }

  .live-score strong {
    color: #737b5a;
    font-size: 1.35rem;
  }

  .live-score span {
    color: #929188;
    font-size: 0.72rem;
  }

  .play-note {
    text-align: center;
    margin-top: 25px;
    color: #929188;
    font-size: 0.78rem;
    line-height: 1.5;
  }

  /* Results screen */

  .results {
    text-align: center;
    padding-top: 30px;
  }

  .results .eyebrow {
    margin-top: 0;
  }

  .refresh-note {
    display: inline-block;
    margin: 0 auto 18px;
    padding: 9px 16px;
    background: #e9ebdf;
    color: #596347;
    font-size: 0.8rem;
    font-weight: 700;
    border-radius: 20px;
  }

  .result-icon {
    font-size: 3.5rem;
    margin-top: 25px;
  }

  .results h1 {
    font-size: clamp(3rem, 8vw, 5rem);
  }

  .result-copy {
    margin: 0 auto 30px;
  }

  .score-card {
    background: white;
    border: 1px solid #e9e6dc;
    border-radius: 23px;
    padding: 35px 25px;
    box-shadow: 0 12px 35px rgba(37, 40, 32, 0.04);
  }

  .score-label {
    color: #898980;
    font-size: 0.72rem;
    font-weight: 800;
    letter-spacing: 0.13em;
  }

  .big-score {
    color: #737b5a;
    font-size: 5rem;
    font-weight: 800;
    line-height: 1.2;
    letter-spacing: -0.07em;
    margin-top: 8px;
  }

  .big-score span {
    font-size: 2rem;
    color: #b5b5a9;
  }

  .score-card > p {
    color: #77776f;
    margin: 0;
    font-size: 0.9rem;
  }

  .score-divider {
    height: 1px;
    background: #eeece4;
    margin: 28px 0;
  }

  .result-stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
  }

  .result-stats div {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }

  .result-stats strong {
    font-size: 1.5rem;
    color: #737b5a;
  }

  .result-stats span {
    font-size: 0.75rem;
    color: #929188;
  }

  .result-message {
    margin: 25px auto 5px;
    color: #73746c;
    line-height: 1.6;
  }

  .secondary-button,
  .exit-button {
    width: 100%;
    border-radius: 12px;
    padding: 15px;
    font-size: 0.9rem;
    font-weight: 700;
    cursor: pointer;
  }

  .secondary-button {
    margin-top: 12px;
    background: #edece4;
    border: none;
    color: #596347;
  }

  .exit-button {
    margin-top: 10px;
    background: transparent;
    border: 1px solid #deddd3;
    color: #77776f;
  }

  /* SESSION GATE */
  .session-gate {
    max-width: 520px;
    margin: 0 auto;
    padding: 40px 15px;
    text-align: center;
  }

  .gate-spinner {
    width: 34px;
    height: 34px;
    margin: 0 auto 20px;
    border: 3px solid #e6e4da;
    border-top-color: #737b5a;
    border-radius: 50%;
    animation: gate-spin .8s linear infinite;
  }

  @keyframes gate-spin {
    to { transform: rotate(360deg); }
  }

  .session-gate p {
    color: #77786f;
    font-size: 0.9rem;
    line-height: 1.6;
  }

  .gate-icon {
    width: 52px;
    height: 52px;
    display: grid;
    place-items: center;
    margin: 0 auto 20px;
    border-radius: 50%;
    background: #f8eae4;
    color: #a3543b;
    font-size: 22px;
    font-weight: 800;
  }

  .session-gate h1 {
    margin: 16px 0 12px;
    font-size: clamp(1.9rem, 5.5vw, 2.6rem);
  }

  .gate-copy {
    max-width: 360px;
    margin: 0 auto 22px;
  }

  .gate-button {
    display: inline-block;
    min-width: 170px;
    padding: 14px 20px;
    border: none;
    border-radius: 12px;
    background: #252820;
    color: #fff;
    font-size: 0.85rem;
    font-weight: 750;
    cursor: pointer;
    transition: background .2s;
  }

  .gate-button:hover {
    background: #737b5a;
  }

  .gate-hint {
    margin-top: 18px;
    color: #99958a;
    font-size: 0.78rem;
  }

  /* DEMO BANNER */
  .demo-banner {
    max-width: 700px;
    margin: 0 auto 20px;
    padding: 12px 16px;
    background: #f8efdb;
    border: 1px solid #e0c6a0;
    border-radius: 4px;
    color: #80601d;
    font-size: 13px;
    line-height: 1.5;
    text-align: center;
  }

  .demo-banner strong {
    color: #5f440f;
    letter-spacing: 1px;
  }

  .demo-banner a {
    color: #80601d;
    font-weight: 700;
    text-decoration: underline;
    margin-left: 6px;
  }

  @media (max-width: 600px) {
    .game-page {
      padding: 28px 15px 55px;
    }

    .eyebrow {
      margin-top: 38px;
    }

    .setup-card {
      padding: 20px 16px;
    }

    .choice-grid,
    .mode-grid {
      gap: 9px;
    }

    .choice-card,
    .mode-card {
      padding: 14px 11px;
    }

    .choice-card small,
    .mode-card small {
      font-size: 0.76rem;
    }

    .round-info {
      padding: 14px 5px;
    }

    .round-info strong {
      font-size: 0.82rem;
    }

    .round-info span {
      font-size: 0.65rem;
    }

    .how-to-play {
      padding: 17px;
    }

    .prompt-card {
      min-height: 230px;
      padding: 30px 15px;
    }

    .answer-buttons button {
      padding: 17px 8px;
      font-size: 0.92rem;
    }
  }
</style>