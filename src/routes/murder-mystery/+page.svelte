<script>
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseClient.js';

  const venueCode = $derived(
    page.url.searchParams.get('venue') || ''
  );

  const partnerUrl = 'https://murder-mystery-games-ke.vercel.app/';

  const cases = [
    {
      id: 'gardenia',
      number: '01',
      title: 'The Gardenia Slayings',
      difficulty: 'ADVANCED',
      reference: 'RRP-2026-088',
      code: 'GARDENIA',
      description:
        'A researcher is found in River Road Park, the scene meticulously staged to mirror an unsolved 1969 cold case. Investigate the evidence and uncover the truth behind a chilling historical reenactment.',
      accent: 'gardenia'
    },
    {
      id: 'echoes',
      number: '02',
      title: 'Echoes in the Tower',
      difficulty: 'ADVANCED',
      reference: 'RRP-2026-088',
      code: 'TOWER088',
      description:
        'Investigative journalist Salim Juma is found dead in a soundproofed War Room during a Blackout Masquerade. Seven suspects, cyanide poisoning and a system clock drift make this a case where time itself is a suspect.',
      accent: 'echoes'
    },
    {
      id: 'succession',
      number: '03',
      title: 'The Kamau Succession',
      difficulty: 'INTERMEDIATE',
      reference: 'KSD-2026-012',
      code: 'SUCCESSION77',
      description:
        'A billionaire collapses during a family dinner. With the will missing, navigate a web of inheritance, betrayal and hidden fractures beneath a polished public image.',
      accent: 'succession'
    }
  ];

  let revealedCodes = $state([]);
  let copyStatus = $state({});

  function toggleCode(caseId) {
    if (revealedCodes.includes(caseId)) {
      revealedCodes = revealedCodes.filter((id) => id !== caseId);
    } else {
      revealedCodes = [...revealedCodes, caseId];
    }
  }

  async function copyCode(item) {
    try {
      await navigator.clipboard.writeText(item.code);

      copyStatus = {
        ...copyStatus,
        [item.id]: 'Access code copied!'
      };
    } catch (error) {
      copyStatus = {
        ...copyStatus,
        [item.id]: 'Select the code above and copy it manually.'
      };
    }
  }

  async function recordGameStart(item) {
    if (!venueCode) return;

    const { error } = await supabase.rpc('cs_record_game_start', {
      p_venue_code: venueCode,
      p_game_name: `Murder Mystery - ${item.title}`
    });

    if (error) {
      console.error(
        'Could not record Murder Mystery game start:',
        error
      );
    }
  }

  function openCase(item) {
    recordGameStart(item);
  }
</script>

<svelte:head>
  <title>Murder Mystery | Cheza Social</title>
  <meta
    name="description"
    content="Choose your case, uncover the clues and solve the mystery with Cheza Social."
  />
  <meta name="theme-color" content="#F7F5F0" />
</svelte:head>

<div class="mystery-page">

  <!-- HERO -->
  <section class="hero">
    <div class="hero-top">
      <span class="eyebrow">CHEZA SOCIAL PRESENTS</span>
      <span class="hero-number">CASE FILES / 001–003</span>
    </div>

    <div class="hero-content">
      <p class="overline">STORY & INVESTIGATION</p>

      <h1>
        Every clue<br />
        tells a <em>story.</em>
      </h1>

      <p class="hero-description">
        Step into the investigation. Examine the evidence, question the
        suspects and see if your table can solve the case.
      </p>

      <div class="hero-bottom">
        <span>THINK TOGETHER. SOLVE TOGETHER.</span>
        <a href="#cases" class="scroll-indicator">EXPLORE CASES ↓</a>
      </div>
    </div>
  </section>

  <!-- HOW TO PLAY -->
  <section class="instructions">
    <div class="instructions-heading">
      <span class="section-label">YOUR INVESTIGATION STARTS HERE</span>
      <h2>How to play</h2>
    </div>

    <div class="steps">
      <div class="step">
        <span class="step-number">01</span>
        <h3>Choose a case</h3>
        <p>
          Browse the case files and pick the mystery your table wants to solve.
        </p>
      </div>

      <div class="step">
        <span class="step-number">02</span>
        <h3>Get your code</h3>
        <p>
          Reveal the complimentary access code and copy it.
        </p>
      </div>

      <div class="step">
        <span class="step-number">03</span>
        <h3>Open the case</h3>
        <p>
          Continue to Murder Mystery Games KE and select your chosen case.
        </p>
      </div>

      <div class="step">
        <span class="step-number">04</span>
        <h3>Crack the mystery</h3>
        <p>
          Enter your code, examine the evidence and work together to solve it.
        </p>
      </div>
    </div>
  </section>

  <!-- CASE COLLECTION -->
  <section class="case-section" id="cases">
    <div class="case-heading">
      <div>
        <span class="section-label">THE ARCHIVE</span>
        <h2>Choose your case.</h2>
      </div>

      <p class="case-count">03 CASE FILES AVAILABLE</p>
    </div>

    <div class="case-grid">
      {#each cases as item}
        <article class="case-card" key={item.id}>

          <!-- CASE ARTWORK -->
          <div class={`case-art ${item.accent}`}>
            <div class="art-overlay"></div>

            <span class="art-number">{item.number}</span>

            <span class="art-label">
              CONFIDENTIAL / INVESTIGATION
            </span>

            {#if item.id === 'gardenia'}
              <div class="art-symbol">✿</div>
              <span class="art-title">
                THE<br />GARDENIA<br />SLAYINGS
              </span>

            {:else if item.id === 'echoes'}
              <div class="art-symbol">◉</div>
              <span class="art-title">
                ECHOES<br />IN THE<br />TOWER
              </span>

            {:else}
              <div class="art-symbol">♜</div>
              <span class="art-title">
                THE KAMAU<br />SUCCESSION
              </span>
            {/if}

            <span class="art-footer">
              CASE ARCHIVE · CHEZA SOCIAL
            </span>
          </div>

          <!-- CASE DETAILS -->
          <div class="case-details">
            <div class="case-meta">
              <span>{item.difficulty}</span>
              <span>{item.reference}</span>
            </div>

            <h3>{item.title}</h3>

            <p class="case-description">
              {item.description}
            </p>

            <!-- ACCESS CODE -->
            <div class="code-area">
              {#if revealedCodes.includes(item.id)}
                <div class="code-display">
                  <span class="code-label">
                    YOUR COMPLIMENTARY ACCESS CODE
                  </span>

                  <strong>{item.code}</strong>

                  <button
                    type="button"
                    class="copy-button"
                    onclick={() => copyCode(item)}
                  >
                    {copyStatus[item.id] === 'Access code copied!'
                      ? '✓ COPIED'
                      : 'COPY CODE'}
                  </button>
                </div>

                {#if copyStatus[item.id]}
                  <p class="copy-message" aria-live="polite">
                    {copyStatus[item.id]}
                  </p>
                {/if}

              {:else}
                <button
                  type="button"
                  class="reveal-button"
                  onclick={() => {
                    copyStatus = {
                      ...copyStatus,
                      [item.id]: ''
                    };
                    toggleCode(item.id);
                  }}
                >
                  <span>REVEAL ACCESS CODE</span>
                  <span>＋</span>
                </button>
              {/if}
            </div>

            <!-- OPEN PARTNER GAME -->
            <a
              class="open-button"
              href={partnerUrl}
              target="_blank"
              rel="noopener noreferrer"
              onclick={() => openCase(item)}
            >
              OPEN CASE FILE
              <span>↗</span>
            </a>
          </div>
        </article>
      {/each}
    </div>

    <p class="case-note">
      These complimentary access codes are provided through our partnership
      with Murder Mystery Games KE. Please use the code for the corresponding
      case file.
    </p>
  </section>

  <!-- CLOSING -->
  <section class="closing">
    <span class="section-label">THE QUESTION IS...</span>

    <h2>
      Can your table<br />
      <em>crack the case?</em>
    </h2>

    <p>
      Gather your team. Follow the clues. Trust nobody.
    </p>

    <span class="closing-mark">CHEZA SOCIAL</span>
  </section>
</div>

<style>
  :global(body) {
    background: #f7f5f0;
  }

  .mystery-page {
    --ivory: #f7f5f0;
    --olive: #737b5a;
    --ink: #252820;
    --terracotta: #b96d4e;
    --stone: #edebe2;

    color: var(--ink);
    background: var(--ivory);
    min-height: 100vh;
  }

  .hero {
    background: var(--ink);
    color: var(--ivory);
    padding: 28px 7% 38px;
    min-height: 490px;
    display: flex;
    flex-direction: column;
  }

  .hero-top,
  .hero-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
  }

  .eyebrow,
  .hero-number,
  .overline,
  .hero-bottom,
  .section-label,
  .case-count,
  .case-meta,
  .art-label,
  .art-footer,
  .code-label,
  .closing-mark {
    font-family: 'DM Sans', sans-serif;
    font-size: 10px;
    letter-spacing: 1.8px;
    font-weight: 700;
  }

  .eyebrow {
    color: #c8c5b6;
  }

  .hero-number {
    color: #999d87;
  }

  .hero-content {
    max-width: 850px;
    margin: auto 0;
    padding: 65px 0 35px;
  }

  .overline {
    color: #c6a36b;
    margin-bottom: 20px;
  }

  h1,
  h2,
  .case-card h3 {
    font-family: 'DM Serif Display', Georgia, serif;
    font-weight: 400;
  }

  h1 {
    font-size: clamp(58px, 9vw, 108px);
    line-height: .94;
    letter-spacing: -3px;
    margin: 0;
  }

  h1 em,
  .closing h2 em {
    color: #c6a36b;
    font-weight: 400;
  }

  .hero-description {
    max-width: 470px;
    color: #d0d0c7;
    font-size: 15px;
    line-height: 1.8;
    margin: 28px 0 45px;
  }

  .hero-bottom {
    color: #a6aa97;
    font-size: 9px;
  }

  .scroll-indicator {
    color: #c6a36b;
    text-decoration: none;
  }

  .scroll-indicator:hover {
    color: white;
  }

  .instructions,
  .case-section {
    padding: 85px 7%;
  }

  .instructions {
    background: var(--stone);
  }

  .section-label {
    color: var(--olive);
    display: block;
    margin-bottom: 14px;
  }

  .instructions-heading h2,
  .case-heading h2 {
    font-size: clamp(38px, 5vw, 56px);
    margin: 0;
    letter-spacing: -1px;
  }

  .steps {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 30px;
    margin-top: 50px;
  }

  .step {
    border-top: 1px solid #c9c7bc;
    padding-top: 20px;
  }

  .step-number {
    color: var(--terracotta);
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 28px;
  }

  .step h3 {
    font-size: 16px;
    margin: 18px 0 10px;
  }

  .step p {
    color: #65675e;
    font-size: 13px;
    line-height: 1.7;
    margin: 0;
  }

  .case-section {
    padding-top: 95px;
    padding-bottom: 95px;
  }

  .case-heading {
    display: flex;
    justify-content: space-between;
    align-items: end;
    gap: 20px;
    margin-bottom: 42px;
  }

  .case-count {
    color: #888a7e;
    white-space: nowrap;
  }

  .case-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 25px;
    align-items: start;
  }

  .case-card {
    background: #fffefa;
    border: 1px solid #e4e1d7;
    min-width: 0;
  }

  .case-art {
    min-height: 280px;
    padding: 20px;
    position: relative;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    color: #f7f5f0;
  }

  .gardenia {
    background:
      radial-gradient(ellipse at 70% 35%, #82765c 0%, transparent 40%),
      linear-gradient(145deg, #384437, #17251f 70%);
  }

  .echoes {
    background:
      radial-gradient(ellipse at 50% 40%, #686b6a 0%, transparent 38%),
      linear-gradient(145deg, #303b3c, #141c20 75%);
  }

  .succession {
    background:
      radial-gradient(ellipse at 70% 35%, #96734d 0%, transparent 40%),
      linear-gradient(145deg, #4b3830, #211e1b 75%);
  }

  .art-overlay {
    position: absolute;
    inset: 0;
    background: linear-gradient(
      180deg,
      transparent 25%,
      rgba(0, 0, 0, .42)
    );
  }

  .art-number,
  .art-label,
  .art-symbol,
  .art-title,
  .art-footer {
    position: relative;
    z-index: 1;
  }

  .art-number {
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 22px;
  }

  .art-label,
  .art-footer {
    font-size: 8px;
    color: #ded9c8;
  }

  .art-symbol {
    font-family: Georgia, serif;
    font-size: 90px;
    line-height: 1;
    text-align: center;
    opacity: .55;
  }

  .art-title {
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 31px;
    line-height: 1;
    letter-spacing: 1px;
    text-align: center;
    margin: 10px 0;
  }

  .art-footer {
    text-align: right;
  }

  .case-details {
    padding: 24px;
  }

  .case-meta {
    display: flex;
    justify-content: space-between;
    gap: 10px;
    font-size: 8px;
    color: var(--olive);
    letter-spacing: 1px;
  }

  .case-meta span:last-child {
    color: #929187;
    text-align: right;
  }

  .case-card h3 {
    font-size: 27px;
    line-height: 1.1;
    margin: 20px 0 13px;
  }

  .case-description {
    font-size: 13px;
    color: #66675e;
    line-height: 1.75;
    min-height: 140px;
    margin: 0 0 24px;
  }

  .code-area {
    min-height: 85px;
    border-top: 1px solid #e6e3d9;
    padding-top: 17px;
  }

  .reveal-button,
  .copy-button {
    font-family: 'DM Sans', sans-serif;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1px;
    cursor: pointer;
  }

  .reveal-button {
    width: 100%;
    border: 1px solid #c8c9b9;
    background: transparent;
    color: var(--olive);
    padding: 14px;
    display: flex;
    justify-content: space-between;
    align-items: center;
  }

  .reveal-button:hover {
    background: var(--stone);
  }

  .code-display {
    background: var(--stone);
    padding: 12px;
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
  }

  .code-label {
    flex-basis: 100%;
    color: #77796b;
    font-size: 8px;
  }

  .code-display strong {
    font-family: 'DM Sans', sans-serif;
    font-size: 17px;
    letter-spacing: 1px;
    overflow-wrap: anywhere;
  }

  .copy-button {
    background: var(--olive);
    color: white;
    border: 0;
    padding: 10px 12px;
  }

  .copy-button:hover {
    background: var(--ink);
  }

  .copy-message {
    color: var(--olive);
    font-size: 11px;
    line-height: 1.5;
    margin: 8px 0 0;
  }

  .open-button {
    display: flex;
    justify-content: space-between;
    align-items: center;
    text-decoration: none;
    background: var(--ink);
    color: white;
    padding: 16px 18px;
    font-family: 'DM Sans', sans-serif;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.4px;
    margin-top: 12px;
    transition: background .2s ease;
  }

  .open-button:hover {
    background: var(--olive);
  }

  .open-button span {
    font-size: 17px;
  }

  .case-note {
    margin: 30px 0 0;
    color: #77796e;
    font-size: 12px;
    line-height: 1.7;
    max-width: 700px;
  }

  .closing {
    background: var(--olive);
    color: var(--ivory);
    text-align: center;
    padding: 85px 20px;
  }

  .closing .section-label {
    color: #e0d6b9;
  }

  .closing h2 {
    font-family: 'DM Serif Display', Georgia, serif;
    font-weight: 400;
    font-size: clamp(45px, 7vw, 76px);
    line-height: 1;
    margin: 20px 0;
  }

  .closing h2 em {
    color: #e3c18b;
  }

  .closing p {
    color: #e5e5d9;
    font-size: 14px;
  }

  .closing-mark {
    display: block;
    margin-top: 45px;
    color: #e1d8c2;
    font-size: 9px;
  }

  button:focus-visible,
  a:focus-visible {
    outline: 3px solid var(--terracotta);
    outline-offset: 4px;
  }

  @media (max-width: 900px) {
    .case-grid {
      grid-template-columns: repeat(2, minmax(0, 1fr));
    }

    .steps {
      grid-template-columns: repeat(2, 1fr);
    }
  }

  @media (max-width: 600px) {
    .hero {
      min-height: 430px;
      padding: 22px 6%;
    }

    .hero-number {
      font-size: 8px;
    }

    .hero-content {
      padding: 55px 0 25px;
    }

    h1 {
      font-size: 64px;
    }

    .hero-description {
      font-size: 14px;
    }

    .instructions,
    .case-section {
      padding: 65px 6%;
    }

    .steps {
      grid-template-columns: 1fr 1fr;
      gap: 28px 18px;
      margin-top: 35px;
    }

    .case-heading {
      display: block;
    }

    .case-count {
      margin-top: 15px;
    }

    .case-grid {
      grid-template-columns: 1fr;
      gap: 25px;
    }

    .case-art {
      min-height: 250px;
    }

    .case-description {
      min-height: 0;
    }

    .closing {
      padding: 70px 20px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    *,
    *::before,
    *::after {
      scroll-behavior: auto !important;
      transition-duration: .01ms !important;
    }
  }
</style>