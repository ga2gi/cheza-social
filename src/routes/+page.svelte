
<script>
  import { page } from '$app/state';

  let venueCode = $derived(
    page.url.searchParams.get('venue') || ''
  );

  let sessionToken = $derived(
    page.url.searchParams.get('session') || ''
  );

  function gameHref(game) {
    const params = new URLSearchParams();

    if (venueCode) {
      params.set('venue', venueCode);
    }

    if (sessionToken) {
      params.set('session', sessionToken);
    }

    const query = params.toString();

    if (!query) return game.href;

    const separator = game.href.includes('?') ? '&' : '?';

    return `${game.href}${separator}${query}`;
  }

  const games = [
    {
      id: 'murder-mystery',
      occasions: ['Date Night', "Friends' Night", 'Group Fun'],
      number: '01',
      name: 'Murder Mystery',
      description: 'Follow the clues, question the suspects and uncover the truth. Can you solve the case?',
      category: 'STORY & INVESTIGATION',
      art: 'mystery',
      tag: 'THE CASE IS OPEN',
      href: '/games/murder-mystery',
      external: false
    },
    {
      id: 'trivia',
      occasions: ["Friends' Night", 'Group Fun', 'Brain Break'],
      number: '02',
      name: 'Trivia',
      description: 'From everyday knowledge to unexpected facts. Put your knowledge to the test.',
      category: 'QUIZZES & KNOWLEDGE',
      art: 'trivia',
      tag: 'TEST YOUR KNOWLEDGE',
      href: '/games/trivia',
      external: false
    },
    {
      id: 'guess-what',
      occasions: ["Friends' Night", 'Group Fun'],
      number: '03',
      name: 'Guess What?',
      description: 'Describe the prompt or act it out. Get everyone guessing and keep the fun going.',
      category: 'WORD & GUESSING',
      art: 'guesswhat',
      tag: 'DESCRIBE OR ACT IT OUT',
      href: '/games/guess-what',
      external: false
    },
    {
      id: 'between-us',
      occasions: ['Date Night', "Friends' Night"],
      number: '04',
      name: 'Between Us',
      description: 'Playful questions and unexpected conversations for two.',
      category: 'CONVERSATION & CONNECTION',
      art: 'between',
      tag: 'JUST BETWEEN US',
      href: '/games/between-us',
      external: false
    },
    {
      id: 'sudoku',
      occasions: ['Brain Break'],
      number: '05',
      name: 'Sudoku',
      description: 'A little brain break. Solve the grid, one number at a time.',
      category: 'SOLO PUZZLE',
      art: 'sudoku',
      tag: 'THINK IT THROUGH',
      href: '/games/sudoku',
      external: false
    },
    {
      id: 'word-scramble',
      occasions: ["Friends' Night", 'Group Fun', 'Brain Break'],
      number: '06',
      name: 'Word Scramble',
      description: 'Unscramble the letters, beat the clock and see how many words you can solve.',
      category: 'WORD & PUZZLES',
      art: 'wordscramble',
      tag: 'MIX UP THE LETTERS',
      href: '/games/word-scramble',
      external: false
    }
  ];

  const categories = [
    'All Games',
    'Date Night',
    "Friends' Night",
    'Group Fun',
    'Brain Break'
  ];

  let activeCategory = $state('All Games');

  const visibleGames = $derived(
    activeCategory === 'All Games'
      ? games
      : games.filter((game) =>
          game.occasions.includes(activeCategory)
        )
  );
</script>

<svelte:head>
  <title>Cheza Social — Make Room for Good Times</title>
  <meta
    name="description"
    content="Discover games, conversations and interactive experiences at restaurants, bars, cafés, hotels and social spaces. Scan, choose and play."
  />
  <meta name="theme-color" content="#F7F5F0" />
</svelte:head>

<!-- HERO -->
<section class="hero">
  <div class="container hero-grid">
    <div class="hero-copy">
      <div class="eyebrow hero-eyebrow">
        <span class="live-dot"></span>
        A NEW WAY TO PLAY TOGETHER
      </div>

      <h1>
        Make room<br />
        for <em>good</em><br />
        times.
      </h1>

      <p class="hero-description">
        Games, conversations and unexpected experiences
        designed to bring people together. Wherever you're
        spending time, there's something to play.
      </p>

      <div class="hero-actions">
        <a href="#games" class="button button-dark">
          Discover games <span>↗</span>
        </a>

        <a href="#how-it-works" class="button button-outline">
          How it works <span>↓</span>
        </a>
      </div>

      <div class="hero-bottom">
        <span>01 — THE CHEZA EXPERIENCE</span>
        <span>SCAN · CHOOSE · PLAY</span>
      </div>
    </div>

    <div class="hero-visual">
      <div class="visual-header">
        <span>CHEZA SOCIAL</span>
        <span>CS / 001</span>
      </div>

      <div class="visual-stage">
        <div class="orbit orbit-large"></div>
        <div class="orbit orbit-small"></div>

        <div class="visual-card">
          <div class="visual-card-top">
            <span>AN INVITATION TO PLAY</span>
            <span>✳</span>
          </div>

          <div class="visual-card-message">
            A little<br />
            more than<br />
            <em>the usual.</em>
          </div>

          <div class="visual-card-bottom">
            <span>MAKE A MOMENT OF IT.</span>
            <span>EST. 2026</span>
          </div>
        </div>

        <div class="floating-note note-one">
          <span>✳</span> SOMETHING DIFFERENT
        </div>

        <div class="floating-note note-two">
          MADE FOR SHARING
        </div>
      </div>

      <div class="visual-footer">
        <span>GAMES</span>
        <span>PEOPLE</span>
        <span>EXPERIENCES</span>
      </div>
    </div>
  </div>
</section>

<!-- GAME COLLECTION -->
<section class="games-section" id="games">
  <div class="container">
    <div class="section-heading">
      <div>
        <span class="eyebrow">EXPLORE THE COLLECTION</span>
        <h2>What are we playing?</h2>
      </div>

      <p>
        Pick a mood. Find a game.<br />
        Make a moment out of it.
      </p>
    </div>

    <div class="category-filters" aria-label="Filter games by occasion">
      {#each categories as category}
        <button
          type="button"
          class:active={activeCategory === category}
          aria-pressed={activeCategory === category}
          onclick={() => (activeCategory = category)}
        >
          {category}
        </button>
      {/each}
    </div>

    <div class="games-grid">
      {#each visibleGames as game (game.id)}
        <a
          href={gameHref(game)}
          class="game-card"
          aria-label={`Play ${game.name}`}
          target={game.external ? '_blank' : undefined}
          rel={game.external ? 'noopener noreferrer' : undefined}
        >
          <div class={`game-art ${game.art}`}>
            <span class="art-number">{game.number}</span>

            {#if game.art === 'mystery'}
              <div class="mystery-art">
                <div class="mystery-ring"></div>
                <span>?</span>
              </div>

            {:else if game.art === 'trivia'}
              <div class="trivia-art">
                <span>Q</span>
                <span class="trivia-spark">✳</span>
              </div>

            {:else if game.art === 'guesswhat'}
              <div class="guesswhat-art">
                <span>GUESS!</span>
                <div class="guesswhat-underline"></div>
              </div>

            {:else if game.art === 'between'}
              <div class="between-art">
                <span>YOU</span>
                <i>+</i>
                <span>ME</span>
              </div>

            {:else if game.art === 'sudoku'}
              <div class="sudoku-art" aria-hidden="true">
                <div class="sudoku-grid">
                  {#each ['4','', '8','', '2','', '7','','1',
                    '','9','','6','','3','','5','',
                    '2','','5','','','','8','','',
                    '','6','','','8','','','3','',
                    '9','','','4','','7','','','2',
                    '','1','','','5','','','6','',
                    '','','7','','','','3','','9',
                    '','4','','2','','8','','1','',
                    '5','','6','','1','','9','','3'] as number, i}
                    <span class:filled={number !== ''}>{number}</span>
                  {/each}
                </div>
              </div>

            {:else if game.art === 'wordscramble'}
              <div class="wordscramble-art" aria-hidden="true">
                <span class="letter letter-one">W</span>
                <span class="letter letter-two">O</span>
                <span class="letter letter-three">R</span>
                <span class="letter letter-four">D</span>
                <span class="letter letter-five">S</span>
                <span class="scramble-spark">✳</span>
              </div>
            {/if}

            <span class="art-tag">{game.tag}</span>
            <span class="art-arrow">↗</span>
          </div>

          <div class="game-info">
            <div class="game-meta">
              <span>{game.category}</span>
              <span>{game.number} / 06</span>
            </div>

            <div class="game-title">
              <h3>{game.name}</h3>
              <span>↗</span>
            </div>

            <p>{game.description}</p>
          </div>
        </a>
      {/each}
    </div>

    <div class="collection-footer">
      <span>THE COLLECTION IS GROWING.</span>
      <span>MORE EXPERIENCES COMING SOON ✳</span>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="how-section" id="how-it-works">
  <div class="container how-grid">
    <div class="how-intro">
      <span class="eyebrow">NO APP. NO FUSS.</span>

      <h2>
        Three steps.<br />
        <em>One good time.</em>
      </h2>

      <p>
        Getting started is easy. All you need is your phone
        and a little curiosity.
      </p>
    </div>

    <div class="steps">
      <div class="step">
        <span class="step-number">01</span>
        <div class="step-content">
          <h3>Scan</h3>
          <p>Scan the Cheza Social QR code at your venue.</p>
        </div>
        <span class="step-icon">⌗</span>
      </div>

      <div class="step">
        <span class="step-number">02</span>
        <div class="step-content">
          <h3>Choose</h3>
          <p>Browse the collection and pick your experience.</p>
        </div>
        <span class="step-icon">✳</span>
      </div>

      <div class="step">
        <span class="step-number">03</span>
        <div class="step-content">
          <h3>Play</h3>
          <p>Bring everyone in and enjoy the moment together.</p>
        </div>
        <span class="step-icon">↗</span>
      </div>
    </div>
  </div>
</section>

<!-- CLOSING -->
<section class="closing">
  <div class="container closing-inner">
    <span class="eyebrow">YOUR NEXT MOMENT STARTS HERE</span>

    <h2>
      Less scrolling.<br />
      More <em>playing.</em>
    </h2>

    <p>
      Good company deserves good experiences.
    </p>

    <a href="#games" class="button button-light">
      Find your game <span>↗</span>
    </a>

    <div class="closing-decoration">✳</div>
  </div>
</section>

<style>
  :global(html) {
    scroll-behavior: smooth;
    scroll-padding-top: 85px;
  }

  :global(body) {
    margin: 0;
  }

  :global(a) {
    color: inherit;
  }

  .container {
    width: min(1120px, calc(100% - 48px));
    margin-inline: auto;
  }

  .eyebrow {
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 0.17em;
    color: var(--olive);
  }

  /* HERO */

  .hero {
    padding: 82px 0 76px;
    border-bottom: 1px solid var(--border);
  }

  .hero-grid {
    display: grid;
    grid-template-columns: 1.05fr 0.95fr;
    gap: 65px;
    align-items: center;
  }

  .hero-eyebrow {
    display: flex;
    align-items: center;
    gap: 10px;
  }

  .live-dot {
    width: 7px;
    height: 7px;
    background: var(--terracotta);
    border-radius: 50%;
  }

  .hero h1 {
    font-size: clamp(65px, 7.3vw, 94px);
    line-height: 0.94;
    letter-spacing: -5px;
    margin: 28px 0 25px;
  }

  .hero h1 em,
  .how-intro h2 em,
  .closing h2 em {
    color: var(--olive);
    font-weight: 500;
  }

  .hero-description {
    max-width: 410px;
    color: var(--muted);
    font-size: 14px;
    line-height: 1.9;
    margin-bottom: 29px;
  }

  .hero-actions {
    display: flex;
    flex-wrap: wrap;
    gap: 12px;
  }

  /* BUTTONS */

  .button {
    min-height: 49px;
    padding: 0 20px;
    display: inline-flex;
    justify-content: center;
    align-items: center;
    gap: 23px;
    border: 1px solid transparent;
    border-radius: 4px;
    font-size: 11px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.2s ease;
  }

  .button:hover {
    transform: translateY(-3px);
  }

  .button:focus-visible,
  .game-card:focus-visible {
    outline: 3px solid var(--terracotta);
    outline-offset: 4px;
  }

  .button-dark {
    color: white;
    background: var(--ink);
    border-color: var(--ink);
  }

  .button-dark:hover {
    background: var(--olive);
    border-color: var(--olive);
  }

  .button-outline {
    color: var(--ink);
    background: transparent;
    border-color: var(--border);
  }

  .button-outline:hover {
    border-color: var(--olive);
    background: var(--cream);
  }

  .hero-bottom {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    margin-top: 61px;
    color: var(--muted);
    font-size: 8px;
    letter-spacing: 0.13em;
  }

  /* HERO ARTWORK */

  .hero-visual {
    background: var(--cream);
    padding: 17px;
  }

  .visual-header,
  .visual-footer {
    display: flex;
    justify-content: space-between;
    color: var(--muted);
    font-size: 8px;
    letter-spacing: 0.13em;
  }

  .visual-stage {
    min-height: 390px;
    position: relative;
    display: grid;
    place-items: center;
    overflow: hidden;
  }

  .orbit {
    position: absolute;
    border: 1px solid rgba(115, 123, 90, 0.23);
    border-radius: 50%;
  }

  .orbit-large {
    width: 340px;
    height: 340px;
  }

  .orbit-small {
    width: 260px;
    height: 260px;
  }

  .visual-card {
    position: relative;
    z-index: 2;
    width: 225px;
    min-height: 290px;
    padding: 24px;
    box-sizing: border-box;
    background: var(--olive);
    color: white;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    transform: rotate(-4deg);
    box-shadow: 0 22px 50px rgba(37, 40, 33, 0.14);
  }

  .visual-card-top,
  .visual-card-bottom {
    display: flex;
    justify-content: space-between;
    gap: 8px;
    font-size: 8px;
    letter-spacing: 0.13em;
  }

  .visual-card-top span:last-child {
    font-size: 17px;
    color: #E2C18C;
  }

  .visual-card-message {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 43px;
    line-height: 1.03;
    letter-spacing: -1.3px;
  }

  .visual-card-message em {
    color: #E8D8BB;
    font-weight: 500;
  }

  .floating-note {
    position: absolute;
    z-index: 3;
    background: var(--background);
    color: var(--ink);
    padding: 11px 13px;
    font-size: 8px;
    letter-spacing: 0.1em;
    box-shadow: 0 5px 18px rgba(37, 40, 33, 0.07);
  }

  .note-one {
    top: 57px;
    right: 0;
  }

  .note-one span {
    color: var(--terracotta);
    margin-right: 5px;
  }

  .note-two {
    bottom: 57px;
    left: 0;
  }

  .visual-footer {
    padding-top: 3px;
  }

  /* GAME COLLECTION */

  .games-section {
    padding: 90px 0 85px;
  }

  .section-heading {
    display: flex;
    justify-content: space-between;
    align-items: end;
    gap: 20px;
    margin-bottom: 38px;
  }

  .section-heading h2 {
    font-size: clamp(36px, 4.4vw, 50px);
    letter-spacing: -2px;
    margin: 12px 0 0;
  }

  .section-heading > p {
    color: var(--muted);
    font-size: 12px;
    line-height: 1.8;
    text-align: right;
  }

  .category-filters {
    display: flex;
    flex-wrap: wrap;
    gap: 10px;
    margin: 0 0 34px;
  }

  .category-filters button {
    appearance: none;
    border: 1px solid var(--border);
    border-radius: 999px;
    background: transparent;
    color: var(--muted);
    padding: 11px 17px;
    font: inherit;
    font-size: 11px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s ease, color 0.2s ease, border-color 0.2s ease;
  }

  .category-filters button:hover {
    border-color: var(--olive);
    color: var(--ink);
  }

  .category-filters button.active {
    background: var(--ink);
    border-color: var(--ink);
    color: #fff;
  }

  .category-filters button:focus-visible {
    outline: 3px solid var(--terracotta);
    outline-offset: 3px;
  }

  .games-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 43px 25px;
  }

  .game-card {
    display: block;
    min-width: 0;
    text-decoration: none;
  }

  .game-art {
    position: relative;
    aspect-ratio: 1.7;
    display: grid;
    place-items: center;
    overflow: hidden;
    transition: transform 0.3s ease;
  }

  .game-card:hover .game-art {
    transform: translateY(-4px);
  }

  .mystery {
    background: #37392F;
    color: #E8DDC9;
  }

  .trivia {
    background: #E7E8DE;
    color: #667052;
  }

  .guesswhat {
    background: #EBDACF;
    color: #A15F49;
  }

  .between {
    background: #DFE0D5;
    color: #68705A;
  }

  .sudoku {
    background: #E6E4D9;
    color: #687052;
  }

  .wordscramble {
    background: #EADDD2;
    color: #9C634C;
  }

  .art-number {
    position: absolute;
    top: 17px;
    left: 19px;
    font-size: 9px;
    letter-spacing: 0.14em;
    opacity: 0.8;
  }

  .mystery-art {
    width: 135px;
    height: 135px;
    position: relative;
    display: grid;
    place-items: center;
  }

  .mystery-art > span {
    position: relative;
    z-index: 1;
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 115px;
    line-height: 1;
  }

  .mystery-ring {
    position: absolute;
    inset: 0;
    border: 1px solid rgba(232, 221, 201, 0.5);
    border-radius: 50%;
    transform: scaleX(0.65) rotate(35deg);
  }

  .trivia-art {
    position: relative;
  }

  .trivia-art > span:first-child {
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 132px;
    line-height: 1;
  }

  .trivia-spark {
    position: absolute;
    top: 0;
    right: -35px;
    font-size: 31px;
  }

  .guesswhat-art {
    position: relative;
  }

  .guesswhat-art > span {
    display: block;
    font-family: 'Playfair Display', Georgia, serif;
    font-size: clamp(48px, 6vw, 68px);
    letter-spacing: -4px;
    font-style: italic;
    transform: rotate(-7deg);
  }

  .guesswhat-underline {
    position: absolute;
    width: 190px;
    height: 4px;
    background: currentColor;
    bottom: -6px;
    left: 50%;
    transform: translateX(-50%) rotate(-7deg);
  }

  .between-art {
    display: flex;
    align-items: center;
    gap: 15px;
    font-family: 'Playfair Display', Georgia, serif;
    font-size: 37px;
  }

  .between-art i {
    color: var(--terracotta);
    font-size: 24px;
    font-style: normal;
  }

  /* SUDOKU ART */

  .sudoku-art {
    width: 150px;
    max-width: 60%;
    aspect-ratio: 1;
    padding: 8px;
    border: 2px solid rgba(104, 112, 82, 0.55);
    border-radius: 9px;
    background: #F7F5EF;
    box-shadow: 9px 9px 0 rgba(104, 112, 82, 0.12);
    transform: rotate(-5deg);
  }

  .sudoku-grid {
    width: 100%;
    height: 100%;
    display: grid;
    grid-template-columns: repeat(9, 1fr);
    grid-template-rows: repeat(9, 1fr);
    border: 1px solid #92977E;
  }

  .sudoku-grid span {
    display: grid;
    place-items: center;
    border-right: 1px solid #D8D8CC;
    border-bottom: 1px solid #D8D8CC;
    font-family: Georgia, serif;
    font-size: 10px;
    color: #A1A28F;
  }

  .sudoku-grid span:nth-child(3n) {
    border-right: 1.5px solid #92977E;
  }

  .sudoku-grid span:nth-child(9n) {
    border-right: 0;
  }

  .sudoku-grid span:nth-child(n+19):nth-child(-n+27),
  .sudoku-grid span:nth-child(n+46):nth-child(-n+54) {
    border-bottom: 1.5px solid #92977E;
  }

  .sudoku-grid span.filled {
    color: #626B4D;
    font-weight: 800;
  }

  /* WORD SCRAMBLE ART */

  .wordscramble-art {
    position: relative;
    width: 220px;
    height: 150px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .letter {
    position: absolute;
    display: grid;
    place-items: center;
    width: 53px;
    height: 58px;
    border: 1px solid rgba(156, 99, 76, 0.3);
    border-radius: 8px;
    background: #F8F2EB;
    color: #9C634C;
    font-family: Georgia, serif;
    font-size: 30px;
    font-weight: 700;
    box-shadow: 0 5px 0 rgba(156, 99, 76, 0.13);
  }

  .letter-one {
    transform: translate(-70px, -22px) rotate(-12deg);
  }

  .letter-two {
    transform: translate(-22px, 15px) rotate(8deg);
  }

  .letter-three {
    transform: translate(26px, -23px) rotate(-5deg);
  }

  .letter-four {
    transform: translate(75px, 12px) rotate(12deg);
  }

  .letter-five {
    transform: translate(0, -62px) rotate(7deg);
    width: 43px;
    height: 45px;
    font-size: 24px;
  }

  .scramble-spark {
    position: absolute;
    top: 0;
    right: -10px;
    font-size: 25px;
    color: #B96D4E;
  }

  .art-tag {
    position: absolute;
    bottom: 17px;
    left: 19px;
    font-size: 8px;
    letter-spacing: 0.13em;
  }

  .art-arrow {
    position: absolute;
    right: 17px;
    bottom: 12px;
    font-size: 19px;
    transition: transform 0.2s ease;
  }

  .game-card:hover .art-arrow {
    transform: translate(4px, -4px);
  }

  .game-info {
    padding-top: 17px;
  }

  .game-meta {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    color: var(--olive);
    font-size: 8px;
    letter-spacing: 0.12em;
  }

  .game-meta span:last-child {
    color: var(--muted);
  }

  .game-title {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .game-title h3 {
    font-size: 27px;
    letter-spacing: -0.7px;
    margin: 9px 0 5px;
    transition: color 0.2s ease;
  }

  .game-title > span {
    color: var(--olive);
    font-size: 18px;
    transition: transform 0.2s ease;
  }

  .game-card:hover .game-title h3 {
    color: var(--olive);
  }

  .game-card:hover .game-title > span {
    transform: translate(3px, -3px);
  }

  .game-info > p {
    max-width: 390px;
    margin: 0;
    color: var(--muted);
    font-size: 12px;
    line-height: 1.8;
  }

  .collection-footer {
    display: flex;
    justify-content: space-between;
    gap: 15px;
    border-top: 1px solid var(--border);
    margin-top: 48px;
    padding-top: 18px;
    color: var(--muted);
    font-size: 8px;
    letter-spacing: 0.13em;
  }

  /* HOW IT WORKS */

  .how-section {
    background: #EFEDE5;
    padding: 83px 0;
  }

  .how-grid {
    display: grid;
    grid-template-columns: 0.85fr 1.15fr;
    gap: 85px;
    align-items: center;
  }

  .how-intro h2 {
    font-size: clamp(43px, 5vw, 58px);
    line-height: 1.04;
    letter-spacing: -2px;
    margin: 17px 0;
  }

  .how-intro > p {
    color: var(--muted);
    max-width: 300px;
    font-size: 12px;
    line-height: 1.9;
  }

  .steps {
    border-top: 1px solid #D8D5CA;
  }

  .step {
    min-height: 105px;
    display: grid;
    grid-template-columns: 35px 1fr 30px;
    align-items: center;
    gap: 18px;
    border-bottom: 1px solid #D8D5CA;
  }

  .step-number {
    color: var(--terracotta);
    font-size: 10px;
    letter-spacing: 0.1em;
  }

  .step h3 {
    margin: 0 0 5px;
    font-size: 22px;
  }

  .step p {
    color: var(--muted);
    font-size: 11px;
    line-height: 1.7;
    margin: 0;
  }

  .step-icon {
    color: var(--olive);
    font-size: 24px;
    text-align: right;
  }

  /* CLOSING */

  .closing {
    padding: 95px 0;
    text-align: center;
    position: relative;
    overflow: hidden;
  }

  .closing h2 {
    font-size: clamp(55px, 7vw, 78px);
    line-height: 0.99;
    letter-spacing: -3px;
    margin: 22px 0 17px;
  }

  .closing p {
    color: var(--muted);
    font-size: 13px;
    margin-bottom: 27px;
  }

  .button-light {
    color: white;
    background: var(--olive);
    border-color: var(--olive);
  }

  .button-light:hover {
    background: var(--ink);
    border-color: var(--ink);
  }

  .closing-decoration {
    position: absolute;
    right: 12%;
    bottom: 25px;
    color: var(--terracotta);
    font-size: 45px;
    opacity: 0.25;
  }

  /* TABLET */

  @media (max-width: 850px) {
    .hero-grid {
      grid-template-columns: 1fr 0.9fr;
      gap: 30px;
    }

    .hero h1 {
      font-size: clamp(58px, 7vw, 75px);
    }

    .how-grid {
      gap: 40px;
    }

    .visual-stage {
      min-height: 330px;
    }

    .orbit-large {
      width: 290px;
      height: 290px;
    }

    .orbit-small {
      width: 225px;
      height: 225px;
    }

    .visual-card {
      width: 195px;
      min-height: 255px;
    }

    .visual-card-message {
      font-size: 38px;
    }
  }

  /* MOBILE */

  @media (max-width: 650px) {
    .container {
      width: calc(100% - 36px);
    }

    .hero {
      padding: 55px 0 50px;
    }

    .hero-grid {
      grid-template-columns: 1fr;
      gap: 42px;
    }

    .hero h1 {
      font-size: clamp(61px, 13vw, 79px);
      letter-spacing: -3.5px;
    }

    .hero-description {
      font-size: 13px;
    }

    .hero-bottom {
      margin-top: 36px;
    }

    .visual-stage {
      min-height: 335px;
    }

    .games-section {
      padding: 65px 0;
    }

    .section-heading {
      display: block;
    }

    .section-heading > p {
      text-align: left;
      margin-top: 13px;
    }

    .category-filters {
      flex-wrap: nowrap;
      overflow-x: auto;
      padding: 2px 2px 10px;
      margin-right: -2px;
      scrollbar-width: thin;
    }

    .category-filters button {
      flex: 0 0 auto;
    }

    .games-grid {
      grid-template-columns: 1fr;
      gap: 33px;
    }

    .game-art {
      aspect-ratio: 1.55;
    }

    .game-title h3 {
      font-size: 25px;
    }

    .collection-footer {
      flex-direction: column;
      gap: 9px;
    }

    .how-section {
      padding: 65px 0;
    }

    .how-grid {
      grid-template-columns: 1fr;
      gap: 32px;
    }

    .how-intro h2 {
      font-size: 47px;
    }

    .closing {
      padding: 75px 0;
    }

    .closing h2 {
      font-size: 57px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    :global(html) {
      scroll-behavior: auto;
    }

    *,
    *::before,
    *::after {
      transition-duration: 0.01ms !important;
    }
  }
</style>
