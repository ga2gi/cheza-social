<script>
  import { page } from '$app/state';

  const games = [
    {
      id: 'trivia',
      name: 'Trivia',
      description: 'Ten questions. Two categories. Single-player or up to 10 players in one room.',
      href: '/games/trivia'
    },
    {
      id: 'word-scramble',
      name: 'Word Scramble',
      description: 'Unscramble words before the timer runs out. Easy, medium, hard.',
      href: '/games/word-scramble'
    },
    {
      id: 'guess-what',
      name: 'Guess What?',
      description: 'Describe the word without saying it. 100 words per edition.',
      href: '/games/guess-what'
    },
    {
      id: 'between-us',
      name: 'Between Us',
      description: 'A conversation game for two. Seven categories, including an 18+ tier.',
      href: '/games/between-us'
    },
    {
      id: 'sudoku',
      name: 'Sudoku',
      description: 'A classic number puzzle. Easy, medium, hard.',
      href: '/games/sudoku'
    },
    {
      id: 'murder-mystery',
      name: 'Murder Mystery',
      description: 'A new case every Monday. Solve it this week or wait for the next.',
      href: '/games/murder-mystery'
    }
  ];

  function demoHref(href) {
    return `${href}?demo=1`;
  }
</script>

<svelte:head>
  <title>Try Cheza Social — Live Demo</title>
  <meta name="robots" content="noindex, nofollow" />
  <meta name="description" content="Try any Cheza Social game — live, no signup, no QR code required." />
</svelte:head>

<div class="demo-page">
  <header class="demo-header">
    <a href="/" class="demo-back">← Cheza Social</a>
    <div class="eyebrow">CHEZA SOCIAL · LIVE DEMO</div>
  </header>

  <main class="demo-main">
    <h1>Try it <em>right now.</em></h1>
    <p class="demo-lead">
      This is exactly what your guests see when they scan the QR code at your venue.
      Pick a game, play a round — no signup, no app, no code required.
    </p>

    <div class="demo-grid">
      {#each games as game (game.id)}
        <a class="demo-card" href={demoHref(game.href)}>
          <h2>{game.name}</h2>
          <p>{game.description}</p>
          <span class="demo-cta">Play demo <span aria-hidden="true">↗</span></span>
        </a>
      {/each}
    </div>

    <p class="demo-footnote">
      <span aria-hidden="true">✳</span>
      Ready to bring this to your venue? <a href="https://chezasocial.github.io/cheza-social-site/#pricing" target="_blank" rel="noopener noreferrer">See partnership options</a>
    </p>
  </main>
</div>

<style>
  :global(body) {
    background: #f7f5f0;
  }

  .demo-page {
    min-height: 100vh;
    min-height: 100dvh;
    padding: 36px 22px 80px;
    color: #252820;
    font-family: 'DM Sans', sans-serif;
  }

  .demo-header {
    max-width: 960px;
    margin: 0 auto 60px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 16px;
  }

  .demo-back {
    color: #737b5a;
    text-decoration: none;
    font-size: 14px;
    font-weight: 600;
  }

  .eyebrow {
    color: #737b5a;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 2px;
  }

  .demo-main {
    max-width: 960px;
    margin: 0 auto;
  }

  h1 {
    font-family: 'DM Serif Display', Georgia, serif;
    font-weight: 400;
    font-size: clamp(46px, 8vw, 72px);
    line-height: 1;
    letter-spacing: -2px;
    margin: 0 0 20px;
  }

  h1 em {
    color: #737b5a;
    font-style: italic;
  }

  .demo-lead {
    max-width: 560px;
    color: #66675e;
    font-size: 15px;
    line-height: 1.7;
    margin: 0 0 44px;
  }

  .demo-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 18px;
  }

  .demo-card {
    display: flex;
    flex-direction: column;
    padding: 24px 22px 20px;
    background: #fffefa;
    border: 1px solid #e4e1d7;
    border-radius: 6px;
    text-decoration: none;
    color: inherit;
    transition: transform .2s ease, box-shadow .2s ease, border-color .2s ease;
  }

  .demo-card:hover {
    border-color: #737b5a;
    transform: translateY(-3px);
    box-shadow: 0 10px 30px rgba(37, 40, 32, .08);
  }

  .demo-card h2 {
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 24px;
    font-weight: 400;
    margin: 0 0 10px;
  }

  .demo-card p {
    color: #66675e;
    font-size: 13px;
    line-height: 1.7;
    margin: 0 0 22px;
    flex: 1;
  }

  .demo-cta {
    color: #b96d4e;
    font-size: 11px;
    font-weight: 800;
    letter-spacing: 1px;
  }

  .demo-cta span {
    margin-left: 4px;
  }

  .demo-footnote {
    margin: 48px 0 0;
    color: #66675e;
    font-size: 13px;
    text-align: center;
    line-height: 1.7;
  }

  .demo-footnote span {
    color: #b96d4e;
    font-size: 16px;
    margin-right: 6px;
  }

  .demo-footnote a {
    color: #737b5a;
    font-weight: 700;
    text-decoration: underline;
  }

  @media (max-width: 640px) {
    .demo-page {
      padding: 24px 16px 60px;
    }

    .demo-header {
      margin-bottom: 40px;
      flex-direction: column;
      align-items: flex-start;
      gap: 8px;
    }

    .demo-grid {
      grid-template-columns: 1fr;
    }
  }
</style>