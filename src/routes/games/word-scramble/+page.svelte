
<script>
  import { onMount } from 'svelte';
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseClient.js';

  const venueCode = page.url.searchParams.get('venue') || '';

  async function recordWordScrambleStart() {
    if (!venueCode) return;

    const { error } = await supabase.rpc('cs_record_game_start', {
      p_venue_code: venueCode,
      p_game_name: 'Word Scramble'
    });

    if (error) {
      console.error('Could not record Word Scramble game start:', error);
    }
  }

  const wordBanks = {
    Universal: {
      'Everyday Words': [
        ['WINDOW', 'A glass opening in a wall'],
        ['GARDEN', 'A place where flowers grow'],
        ['POCKET', 'A small pouch in clothing'],
        ['MIRROR', 'You use this to see your reflection'],
        ['PILLOW', 'You rest your head on this'],
        ['UMBRELLA', 'You use this when it rains'],
        ['CALENDAR', 'It helps you keep track of dates'],
        ['BACKPACK', 'A bag carried on your back'],
        ['KEYBOARD', 'You use this to type'],
        ['ADVENTURE', 'An exciting experience'],
        ['CELEBRATION', 'A special event or party'],
        ['IMAGINATION', 'The ability to create ideas in your mind']
      ],
      'Food & Drinks': [
        ['PIZZA', 'A popular Italian dish'],
        ['BREAD', 'A common breakfast food'],
        ['MANGO', 'A sweet tropical fruit'],
        ['COFFEE', 'A popular morning drink'],
        ['BURGER', 'A sandwich with a patty inside'],
        ['PANCAKE', 'A flat breakfast treat'],
        ['AVOCADO', 'A green fruit often used in toast'],
        ['LASAGNA', 'An Italian dish made with layers of pasta'],
        ['LEMONADE', 'A refreshing drink made with lemons'],
        ['SPAGHETTI', 'A long, thin type of pasta'],
        ['CHEESECAKE', 'A dessert made with soft cheese'],
        ['CROISSANT', 'A flaky, crescent-shaped pastry']
      ],
      'Travel & Places': [
        ['BEACH', 'A sandy place beside the sea'],
        ['HOTEL', 'A place where travellers stay'],
        ['TRAIN', 'Transport that travels on railway tracks'],
        ['ISLAND', 'Land surrounded by water'],
        ['TICKET', 'You need this to board a flight'],
        ['AIRPORT', 'Where planes take off and land'],
        ['MOUNTAIN', 'A very high natural landform'],
        ['PASSPORT', 'An important travel document'],
        ['LUGGAGE', 'Bags you take on a trip'],
        ['DESTINATION', 'The place you are travelling to'],
        ['ARCHITECTURE', 'The design of buildings'],
        ['EXPLORATION', 'The act of discovering new places']
      ],
      'Movies & Entertainment': [
        ['ACTOR', 'Someone who performs in films'],
        ['MUSIC', 'Sounds arranged in a creative way'],
        ['DANCE', 'Moving your body to a rhythm'],
        ['COMEDY', 'A genre designed to make you laugh'],
        ['SCENE', 'A part of a movie'],
        ['CINEMA', 'Another name for a movie theatre'],
        ['CONCERT', 'A live musical performance'],
        ['DIRECTOR', 'The person who guides a film production'],
        ['SOUNDTRACK', 'The music used in a movie'],
        ['BLOCKBUSTER', 'A very successful movie'],
        ['CHOREOGRAPHY', 'The arrangement of dance movements'],
        ['DOCUMENTARY', 'A film about real people or events']
      ],
      'Nature & Animals': [
        ['TIGER', 'A large striped wild cat'],
        ['ZEBRA', 'An animal with black and white stripes'],
        ['OCEAN', 'A very large body of salt water'],
        ['EAGLE', 'A large bird of prey'],
        ['FLOWER', 'A colourful part of a plant'],
        ['DOLPHIN', 'A clever marine mammal'],
        ['GIRAFFE', 'A very tall animal with a long neck'],
        ['VOLCANO', 'A mountain that can erupt'],
        ['BUTTERFLY', 'An insect with colourful wings'],
        ['CHAMELEON', 'A reptile known for changing colour'],
        ['WILDERNESS', 'An area largely untouched by people'],
        ['HIBERNATION', 'A long period of winter inactivity']
      ]
    },
    Kenyan: {
      'Kenyan Edition': [
        ['MATATU', 'A popular form of public transport in Kenya'],
        ['UGALI', 'A staple food made from maize flour'],
        ['NYAMA CHOMA', 'Grilled meat, often enjoyed with friends'],
        ['CHAPATI', 'A soft, round flatbread'],
        ['MANDAZI', 'A popular fried dough snack'],
        ['NAIROBI', 'Kenya’s capital city'],
        ['TUKTUK', 'A three-wheeled form of transport'],
        ['KANGAS', 'Colourful pieces of printed fabric'],
        ['SAFARI', 'A trip to see wildlife'],
        ['MAASAI MARA', 'A famous wildlife reserve in Kenya'],
        ['MOUNT KENYA', 'The highest mountain in Kenya'],
        ['LUPITA NYONGO', 'A Kenyan-Mexican award-winning actress'],
        ['SAMOSA', 'A triangular savoury pastry'],
        ['SUKUMA WIKI', 'A popular leafy green vegetable dish'],
        ['KIBANDA', 'A small informal food stall or eatery'],
        ['KARURA', 'A well-known forest in Nairobi'],
        ['GITHURAI', 'A busy neighbourhood in the Nairobi area'],
        ['NYERI', 'A town in central Kenya'],
        ['KISUMU', 'A city on the shores of Lake Victoria'],
        ['TSAVO', 'A famous national park in Kenya']
      ]
    }
  };

  const difficulties = [
    { name: 'Easy', seconds: 60 },
    { name: 'Medium', seconds: 45 },
    { name: 'Hard', seconds: 30 }
  ];

  let screen = 'setup';
  let edition = 'Universal';
  let category = 'Mixed Words';
  let difficulty = 'Easy';

  let questions = [];
  let activeQuestion = null;
  let questionIndex = 0;

  let tiles = [];
  let selectedTiles = [];

  let secondsLeft = 60;
  let score = 0;
  let correctCount = 0;
  let skippedCount = 0;

  let showHint = false;
  let feedback = '';
  let feedbackType = '';

  let timer = null;
  let nextTimeout = null;

  $: answerLetters = activeQuestion
    ? activeQuestion.word.replace(/\s/g, '').split('')
    : [];

  $: currentAnswer = selectedTiles
    .map(id => tiles.find(tile => tile.id === id)?.letter || '')
    .join('');

  $: progress = questions.length
    ? ((questionIndex + 1) / questions.length) * 100
    : 0;

  $: selectedDifficulty = difficulties.find(d => d.name === difficulty);

  function shuffleArray(array) {
    const copy = [...array];

    for (let i = copy.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [copy[i], copy[j]] = [copy[j], copy[i]];
    }

    return copy;
  }

  function getAvailableWords() {
    const bank = wordBanks[edition];

    if (category === 'Mixed Words') {
      return Object.entries(bank).flatMap(([group, words]) =>
        words.map(item => ({
          word: item[0].toUpperCase(),
          clue: item[1],
          group
        }))
      );
    }

    return (bank[category] || []).map(item => ({
      word: item[0].toUpperCase(),
      clue: item[1],
      group: category
    }));
  }

  function scrambleWord(word) {
    const letters = word.replace(/\s/g, '').split('');
    let scrambled = [...letters];

    if (letters.length > 1) {
      let attempts = 0;

      while (
        scrambled.join('') === letters.join('') &&
        attempts < 30
      ) {
        scrambled = shuffleArray(letters);
        attempts++;
      }

      if (scrambled.join('') === letters.join('')) {
        scrambled = [...letters].reverse();
      }
    }

    return scrambled.map((letter, index) => ({
      id: index,
      letter
    }));
  }

  function startGame() {
    const available = getAvailableWords();

    if (available.length < 10) {
      alert('There are not enough words in this category.');
      return;
    }

    stopTimers();

    questions = shuffleArray(available).slice(0, 10);
    questionIndex = 0;
    score = 0;
    correctCount = 0;
    skippedCount = 0;

    screen = 'playing';
    recordWordScrambleStart();

    // Pass the actual question directly to avoid reactive timing issues.
    loadQuestion(questions[0]);
  }

  function loadQuestion(question) {
    stopTimers();

    activeQuestion = question;
    selectedTiles = [];
    feedback = '';
    feedbackType = '';
    showHint = false;

    secondsLeft = selectedDifficulty.seconds;

    // Create the letter tiles directly from this question.
    tiles = scrambleWord(question.word);

    timer = setInterval(() => {
      if (secondsLeft <= 1) {
        secondsLeft = 0;
        timeUp();
      } else {
        secondsLeft -= 1;
      }
    }, 1000);
  }

  function stopTimers() {
    if (timer) clearInterval(timer);
    if (nextTimeout) clearTimeout(nextTimeout);

    timer = null;
    nextTimeout = null;
  }

  function chooseTile(id) {
    if (feedback) return;
    if (selectedTiles.includes(id)) return;

    selectedTiles = [...selectedTiles, id];
  }

  function removeTile(id) {
    if (feedback) return;

    selectedTiles = selectedTiles.filter(tileId => tileId !== id);
  }

  function clearAnswer() {
    if (feedback) return;
    selectedTiles = [];
  }

  function shuffleTiles() {
    if (feedback) return;

    tiles = shuffleArray(tiles);
    selectedTiles = [];
  }

  function checkAnswer() {
    if (feedback) return;
    if (selectedTiles.length !== answerLetters.length) return;

    const correct = activeQuestion.word.replace(/\s/g, '');

    if (currentAnswer === correct) {
      stopTimers();

      correctCount += 1;
      score += 10 + Math.floor(secondsLeft / 5);

      feedback = 'Correct! Well done.';
      feedbackType = 'success';

      nextTimeout = setTimeout(nextQuestion, 1000);
    } else {
      feedback = 'Not quite! Try again.';
      feedbackType = 'error';

      nextTimeout = setTimeout(() => {
        feedback = '';
        feedbackType = '';
        nextTimeout = null;
      }, 900);
    }
  }

  function timeUp() {
    if (feedback || screen !== 'playing') return;

    stopTimers();

    feedback = `Time's up! The answer was ${activeQuestion.word}.`;
    feedbackType = 'error';

    nextTimeout = setTimeout(nextQuestion, 1700);
  }

  function skipWord() {
    if (feedback) return;

    stopTimers();

    skippedCount += 1;
    feedback = `Skipped! The answer was ${activeQuestion.word}.`;
    feedbackType = 'neutral';

    nextTimeout = setTimeout(nextQuestion, 1400);
  }

  function nextQuestion() {
    stopTimers();

    if (questionIndex >= questions.length - 1) {
      screen = 'finished';
      return;
    }

    questionIndex += 1;
    loadQuestion(questions[questionIndex]);
  }

  function changeEdition(value) {
    edition = value;
    category = value === 'Kenyan' ? 'Kenyan Edition' : 'Mixed Words';
  }

  function restartGame() {
    stopTimers();

    screen = 'setup';
    questions = [];
    activeQuestion = null;
    tiles = [];
    selectedTiles = [];
    questionIndex = 0;
  }

  onMount(() => {
    return () => stopTimers();
  });
</script>

<svelte:head>
  <title>Word Scramble | Cheza Social</title>
  <meta name="description" content="Unscramble words, beat the clock and play Word Scramble on Cheza Social." />
</svelte:head>

<div class="game-page">
  <main class="game-shell">
    <a href="/" class="back-link">← Back to games</a>

    {#if screen === 'setup'}
      <section class="intro">
        <div class="eyebrow">CHEZA SOCIAL · SOLO GAME</div>
        <div class="game-icon">Aa</div>
        <h1>Word <span>Scramble</span></h1>
        <p class="intro-text">
          The letters are all mixed up. Can you put them back in the right order?
        </p>
      </section>

      <section class="setup-card">
        <div class="section-heading">
          <h2>Set up your game</h2>
          <p>Choose your edition, category and difficulty.</p>
        </div>

        <div class="field-group">
          <label>Choose your edition</label>
          <div class="choice-grid">
            <button
              type="button"
              class:active={edition === 'Universal'}
              onclick={() => changeEdition('Universal')}
            >
              🌍 Universal
            </button>

            <button
              type="button"
              class:active={edition === 'Kenyan'}
              onclick={() => changeEdition('Kenyan')}
            >
              🇰🇪 Kenyan
            </button>
          </div>
        </div>

        <div class="field-group">
          <label for="category">Choose a category</label>
          <select id="category" bind:value={category}>
            {#if edition === 'Universal'}
              <option value="Mixed Words">Mixed Words</option>
              <option value="Everyday Words">Everyday Words</option>
              <option value="Food & Drinks">Food & Drinks</option>
              <option value="Travel & Places">Travel & Places</option>
              <option value="Movies & Entertainment">Movies & Entertainment</option>
              <option value="Nature & Animals">Nature & Animals</option>
            {:else}
              <option value="Kenyan Edition">Kenyan Edition</option>
            {/if}
          </select>
        </div>

        <div class="field-group">
          <label>Choose difficulty</label>
          <div class="difficulty-grid">
            {#each difficulties as level}
              <button
                type="button"
                class="difficulty-option"
                class:active={difficulty === level.name}
                onclick={() => difficulty = level.name}
              >
                <strong>{level.name}</strong>
                <small>{level.seconds} sec / word</small>
              </button>
            {/each}
          </div>
        </div>

        <div class="round-info">
          <div>
            <strong>10 words</strong>
            <span>Per round</span>
          </div>
          <div>
            <strong>10+ points</strong>
            <span>Per correct answer</span>
          </div>
          <div>
            <strong>Solo play</strong>
            <span>One player</span>
          </div>
        </div>

        <button class="primary-button" onclick={startGame}>
          Start playing →
        </button>
      </section>

      <section class="how-to">
        <h2>How to play</h2>
        <div class="instruction">
          <span>01</span>
          <p>Look at the scrambled letters and read the clue.</p>
        </div>
        <div class="instruction">
          <span>02</span>
          <p>Tap the letters in the correct order to form the word.</p>
        </div>
        <div class="instruction">
          <span>03</span>
          <p>Submit your answer before the timer runs out.</p>
        </div>
        <div class="instruction">
          <span>04</span>
          <p>Use hints, shuffle the letters or skip a word if you're stuck.</p>
        </div>
      </section>

    {:else if screen === 'playing' && activeQuestion}
      <section class="play-header">
        <div>
          <div class="eyebrow">WORD SCRAMBLE</div>
          <h1>Find the word.</h1>
        </div>

        <div class="score-pill">
          <span>YOUR SCORE</span>
          <strong>{score}</strong>
        </div>
      </section>

      <div class="progress-area">
        <div class="progress-label">
          <span>WORD {questionIndex + 1} OF 10</span>
          <span>{Math.round(progress)}% complete</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" style={`width: ${progress}%`}></div>
        </div>
      </div>

      <section class="puzzle-card">
        <div class="puzzle-top">
          <span class="category-tag">{activeQuestion.group}</span>
          <span class:urgent={secondsLeft <= 10} class="timer">
            ◷ {secondsLeft} sec
          </span>
        </div>

        <div class="clue-area">
          <div class="clue-label">YOUR CLUE</div>
          <p>{activeQuestion.clue}</p>
        </div>

        {#if showHint}
          <div class="hint-box">
            {answerLetters.length} letters. Starts with "{answerLetters[0]}".
          </div>
        {/if}

        <div class="answer-area">
          <div class="answer-label">YOUR ANSWER</div>

          <div class="answer-slots">
            {#each answerLetters as letter, i}
              <button
                type="button"
                class="answer-slot"
                class:filled={selectedTiles[i] !== undefined}
                onclick={() => {
                  if (selectedTiles[i] !== undefined) {
                    removeTile(selectedTiles[i]);
                  }
                }}
                aria-label={`Answer position ${i + 1}`}
              >
                {selectedTiles[i] !== undefined
                  ? tiles.find(tile => tile.id === selectedTiles[i])?.letter
                  : '_'}
              </button>
            {/each}
          </div>

          <p class="answer-help">
            Tap letters below to build your answer. Tap a selected letter to remove it.
          </p>
        </div>

        <div class="letter-bank">
          {#each tiles as tile (tile.id)}
            <button
              type="button"
              class="letter-tile"
              class:used={selectedTiles.includes(tile.id)}
              disabled={selectedTiles.includes(tile.id) || !!feedback}
              onclick={() => chooseTile(tile.id)}
            >
              {tile.letter}
            </button>
          {/each}
        </div>

        {#if feedback}
          <div
            class="feedback"
            class:success={feedbackType === 'success'}
            class:error={feedbackType === 'error'}
            class:neutral={feedbackType === 'neutral'}
          >
            {feedback}
          </div>
        {/if}

        <div class="game-actions">
          <button class="secondary-button" onclick={clearAnswer} disabled={!!feedback}>
            Clear
          </button>
          <button class="secondary-button" onclick={shuffleTiles} disabled={!!feedback}>
            ↻ Shuffle
          </button>
          <button
            class="secondary-button"
            onclick={() => showHint = !showHint}
            disabled={!!feedback}
          >
            {showHint ? 'Hide hint' : 'Hint'}
          </button>
        </div>

        <button
          class="primary-button submit-button"
          onclick={checkAnswer}
          disabled={selectedTiles.length !== answerLetters.length || !!feedback}
        >
          Submit answer
        </button>

        <button class="skip-button" onclick={skipWord} disabled={!!feedback}>
          Skip this word →
        </button>
      </section>

    {:else if screen === 'finished'}
      <section class="results-card">
        <div class="eyebrow">ROUND COMPLETE</div>
        <div class="result-icon">🎉</div>
        <h1>Well played!</h1>
        <p class="result-subtitle">
          You've completed your Word Scramble round.
        </p>

        <div class="final-score">
          <span>YOUR FINAL SCORE</span>
          <strong>{score}</strong>
          <small>points</small>
        </div>

        <div class="result-stats">
          <div>
            <strong>{correctCount}</strong>
            <span>Correct</span>
          </div>
          <div>
            <strong>{skippedCount}</strong>
            <span>Skipped</span>
          </div>
          <div>
            <strong>{10 - correctCount - skippedCount}</strong>
            <span>Timed out</span>
          </div>
        </div>

        <p class="result-message">
          {#if correctCount === 10}
            Perfect round! You're a word master.
          {:else if correctCount >= 7}
            Great work! You've got a way with words.
          {:else if correctCount >= 4}
            Nice effort! Ready for another round?
          {:else}
            Keep practising. You'll get even better!
          {/if}
        </p>

        <button class="primary-button" onclick={startGame}>
          Play another round →
        </button>

        <button class="secondary-button full-button" onclick={restartGame}>
          Change game settings
        </button>
      </section>
    {/if}
  </main>
</div>

<style>
  :global(body) {
    background: #f7f5f0;
  }

  .game-page {
    min-height: 80vh;
    padding: 30px 18px 70px;
    background: #f7f5f0;
    color: #252820;
  }

  .game-shell {
    width: 100%;
    max-width: 650px;
    margin: 0 auto;
  }

  button, select {
    font: inherit;
  }

  button {
    -webkit-tap-highlight-color: transparent;
  }

  .back-link {
    display: inline-block;
    margin-bottom: 35px;
    color: #737b5a;
    text-decoration: none;
    font-size: .9rem;
    font-weight: 600;
  }

  .intro {
    text-align: center;
    margin-bottom: 30px;
  }

  .eyebrow {
    color: #737b5a;
    font-size: .72rem;
    letter-spacing: 2px;
    font-weight: 800;
  }

  .game-icon {
    display: grid;
    place-items: center;
    width: 72px;
    height: 72px;
    margin: 22px auto 15px;
    border-radius: 22px;
    background: #e9eadf;
    color: #737b5a;
    font-size: 2rem;
    font-weight: 900;
  }

  h1 {
    margin: 0;
    font-size: clamp(2.2rem, 7vw, 3.4rem);
    letter-spacing: -2px;
    line-height: 1.05;
    font-weight: 850;
  }

  h1 span {
    color: #737b5a;
  }

  .intro-text {
    max-width: 390px;
    margin: 15px auto 0;
    color: #77786f;
    line-height: 1.6;
  }

  .setup-card, .puzzle-card, .results-card {
    padding: 27px;
    border: 1px solid #e9e6dc;
    border-radius: 22px;
    background: #fffefa;
    box-shadow: 0 10px 35px rgba(37, 40, 32, .04);
  }

  .section-heading {
    margin-bottom: 27px;
  }

  .section-heading h2, .how-to h2 {
    margin: 0 0 6px;
    font-size: 1.25rem;
  }

  .section-heading p {
    margin: 0;
    color: #85857c;
    font-size: .9rem;
  }

  .field-group {
    margin-bottom: 24px;
  }

  .field-group label {
    display: block;
    margin-bottom: 11px;
    font-size: .88rem;
    font-weight: 750;
  }

  .choice-grid, .difficulty-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 10px;
  }

  .choice-grid button, .difficulty-option {
    padding: 14px;
    border: 1px solid #e8e6dc;
    border-radius: 13px;
    background: #fffefa;
    color: #34372f;
    cursor: pointer;
    text-align: center;
  }

  .choice-grid button.active, .difficulty-option.active {
    border-color: #737b5a;
    background: #eff0e8;
    box-shadow: inset 0 0 0 1px #737b5a;
  }

  .difficulty-grid {
    grid-template-columns: repeat(3, 1fr);
  }

  .difficulty-option {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }

  .difficulty-option strong {
    font-size: .9rem;
  }

  .difficulty-option small {
    color: #85857c;
    font-size: .72rem;
  }

  select {
    width: 100%;
    padding: 14px;
    border: 1px solid #e8e6dc;
    border-radius: 12px;
    background: #fffefa;
    color: #34372f;
    font-size: .9rem;
    outline-color: #737b5a;
  }

  .round-info {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 6px;
    margin: 27px 0;
    padding: 17px 10px;
    border-radius: 14px;
    background: #f4f3ed;
    text-align: center;
  }

  .round-info div {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }

  .round-info strong {
    font-size: .88rem;
  }

  .round-info span {
    color: #85857c;
    font-size: .7rem;
  }

  .primary-button {
    width: 100%;
    padding: 16px 20px;
    border: none;
    border-radius: 13px;
    background: #737b5a;
    color: white;
    font-size: .95rem;
    font-weight: 750;
    cursor: pointer;
    transition: .2s;
  }

  .primary-button:hover:not(:disabled) {
    background: #5f6848;
    transform: translateY(-1px);
  }

  .primary-button:disabled {
    opacity: .45;
    cursor: not-allowed;
  }

  .how-to {
    margin-top: 35px;
  }

  .how-to h2 {
    margin-bottom: 18px;
  }

  .instruction {
    display: flex;
    gap: 15px;
    padding: 13px 0;
    border-bottom: 1px solid #e8e6dc;
  }

  .instruction span {
    color: #b96d4e;
    font-size: .8rem;
    font-weight: 850;
  }

  .instruction p {
    margin: 0;
    color: #6f7068;
    font-size: .88rem;
    line-height: 1.5;
  }

  .play-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 15px;
    margin-bottom: 28px;
  }

  .play-header h1 {
    margin-top: 8px;
    font-size: 2.2rem;
  }

  .score-pill {
    min-width: 90px;
    padding: 11px 16px;
    border-radius: 13px;
    background: #e9eadf;
    text-align: center;
  }

  .score-pill span, .score-pill strong {
    display: block;
  }

  .score-pill span {
    color: #737b5a;
    font-size: .62rem;
    font-weight: 800;
    letter-spacing: 1px;
  }

  .score-pill strong {
    margin-top: 3px;
    font-size: 1.45rem;
  }

  .progress-area {
    margin-bottom: 20px;
  }

  .progress-label {
    display: flex;
    justify-content: space-between;
    margin-bottom: 9px;
    color: #77786f;
    font-size: .72rem;
    font-weight: 750;
  }

  .progress-track {
    height: 7px;
    overflow: hidden;
    border-radius: 10px;
    background: #e6e4da;
  }

  .progress-fill {
    height: 100%;
    border-radius: 10px;
    background: #b96d4e;
    transition: width .3s;
  }

  .puzzle-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 28px;
  }

  .category-tag {
    padding: 7px 11px;
    border-radius: 30px;
    background: #eff0e8;
    color: #737b5a;
    font-size: .72rem;
    font-weight: 750;
  }

  .timer {
    color: #737b5a;
    font-size: 1.15rem;
    font-weight: 850;
    font-variant-numeric: tabular-nums;
  }

  .timer.urgent {
    color: #b96d4e;
  }

  .clue-area {
    padding: 19px;
    border-radius: 15px;
    background: #f5f3ec;
    text-align: center;
  }

  .clue-label, .answer-label {
    color: #99988e;
    font-size: .66rem;
    font-weight: 850;
    letter-spacing: 1.5px;
  }

  .clue-area p {
    margin: 10px 0 0;
    font-size: 1rem;
    font-weight: 650;
    line-height: 1.5;
  }

  .hint-box {
    margin-top: 12px;
    padding: 11px 14px;
    border-radius: 10px;
    background: #f8eee8;
    color: #a15e43;
    font-size: .84rem;
    text-align: center;
  }

  .answer-area {
    margin: 30px 0 25px;
    text-align: center;
  }

  .answer-slots {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 6px;
    margin: 16px 0 10px;
  }

  .answer-slot {
    display: grid;
    place-items: center;
    width: 36px;
    height: 43px;
    padding: 0;
    border: none;
    border-bottom: 2px solid #c9c8bd;
    border-radius: 7px 7px 0 0;
    background: transparent;
    color: #252820;
    font-size: 1.2rem;
    font-weight: 850;
    cursor: pointer;
  }

  .answer-slot.filled {
    border-bottom-color: #737b5a;
    background: #eff0e8;
  }

  .answer-help {
    color: #96958b;
    font-size: .72rem;
    line-height: 1.4;
  }

  .letter-bank {
    display: flex;
    min-height: 70px;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 10px;
    margin: 20px 0 25px;
    padding: 14px;
    border-radius: 14px;
    background: #f4f3ed;
  }

  .letter-tile {
    display: grid;
    flex: 0 0 43px;
    place-items: center;
    width: 43px;
    height: 47px;
    padding: 0;
    border: 1px solid #dcdace;
    border-radius: 10px;
    background: #fffefa;
    color: #252820;
    font-size: 1.2rem;
    font-weight: 850;
    cursor: pointer;
    box-shadow: 0 3px 0 #e4e1d6;
    opacity: 1;
    visibility: visible;
  }

  .letter-tile.used {
    visibility: hidden;
  }

  .letter-tile:disabled {
    cursor: default;
  }

  .feedback {
    margin-bottom: 16px;
    padding: 13px;
    border-radius: 10px;
    font-size: .88rem;
    font-weight: 750;
    text-align: center;
  }

  .feedback.success {
    background: #eaf1e6;
    color: #4d7047;
  }

  .feedback.error {
    background: #f8eae4;
    color: #a3543b;
  }

  .feedback.neutral {
    background: #f1efe8;
    color: #77786f;
  }

  .game-actions {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin-bottom: 13px;
  }

  .secondary-button {
    padding: 12px 8px;
    border: 1px solid #e5e2d7;
    border-radius: 10px;
    background: #fffefa;
    color: #626657;
    font-size: .8rem;
    font-weight: 700;
    cursor: pointer;
  }

  .secondary-button:disabled,
  .skip-button:disabled {
    opacity: .45;
    cursor: not-allowed;
  }

  .submit-button {
    margin-top: 3px;
  }

  .skip-button {
    display: block;
    margin: 15px auto 0;
    border: none;
    background: none;
    color: #99958a;
    font-size: .82rem;
    cursor: pointer;
  }

  .results-card {
    padding: 38px 27px;
    text-align: center;
  }

  .result-icon {
    margin: 20px 0 12px;
    font-size: 3rem;
  }

  .results-card h1 {
    font-size: 2.7rem;
  }

  .result-subtitle {
    color: #85857c;
    font-size: .9rem;
  }

  .final-score {
    margin: 28px 0 20px;
    padding: 25px;
    border-radius: 18px;
    background: #eff0e8;
  }

  .final-score span,
  .final-score strong,
  .final-score small {
    display: block;
  }

  .final-score span {
    color: #737b5a;
    font-size: .68rem;
    font-weight: 850;
    letter-spacing: 1.5px;
  }

  .final-score strong {
    margin-top: 7px;
    font-size: 3.7rem;
    line-height: 1.2;
  }

  .final-score small {
    color: #85857c;
  }

  .result-stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 8px;
    margin-bottom: 24px;
  }

  .result-stats div {
    display: flex;
    flex-direction: column;
    gap: 5px;
    padding: 15px 5px;
    border-radius: 12px;
    background: #f7f5f0;
  }

  .result-stats strong {
    font-size: 1.4rem;
  }

  .result-stats span {
    color: #85857c;
    font-size: .72rem;
  }

  .result-message {
    margin: 22px 0;
    color: #737b5a;
    font-size: .92rem;
    font-weight: 700;
  }

  .full-button {
    width: 100%;
    margin-top: 10px;
    padding: 15px;
  }

  @media (max-width: 480px) {
    .game-page {
      padding: 20px 13px 50px;
    }

    .setup-card, .puzzle-card, .results-card {
      padding: 20px 15px;
      border-radius: 17px;
    }

    .play-header h1 {
      font-size: 1.8rem;
    }

    .answer-slot {
      width: 29px;
      height: 39px;
      font-size: 1rem;
    }

    .letter-tile {
      flex-basis: 38px;
      width: 38px;
      height: 43px;
    }

    .round-info {
      padding: 14px 5px;
    }

    .round-info strong {
      font-size: .76rem;
    }

    .round-info span {
      font-size: .64rem;
    }
  }
</style>
