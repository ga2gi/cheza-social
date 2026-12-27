<script>
  import '../app.css';
  import { page } from '$app/state';

  let { children } = $props();
  let isAdminRoute = $derived(page.url.pathname.startsWith('/admin'));

  // Preserve venue + session query params across header navigation,
  // so a customer who is mid-session never loses their place by clicking
  // a nav link. If the params aren't present, links stay as-is.
  let venueCode = $derived(page.url.searchParams.get('venue') || '');
  let sessionToken = $derived(page.url.searchParams.get('session') || '');

  function withParams(path) {
    // Split off any #hash first — the query string must come before it.
    const [base, hash] = path.split('#');

    const params = new URLSearchParams();
    if (venueCode) params.set('venue', venueCode);
    if (sessionToken) params.set('session', sessionToken);

    const qs = params.toString();
    const withQuery = qs ? `${base}?${qs}` : base;

    return hash ? `${withQuery}#${hash}` : withQuery;
  }
</script>

<svelte:head>
  <title>Cheza Social — Digital Social Experiences</title>
  <meta
    name="description"
    content="Discover games, conversations and interactive experiences designed to bring people together."
  />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <meta name="theme-color" content="#F7F5F0" />
</svelte:head>

<div class="site-shell">
  {#if !isAdminRoute}
    <header class="header">
      <div class="header-inner">
        <a href={withParams('/')} class="logo" aria-label="Cheza Social home">
          cheza<span>social.</span>
        </a>

        <nav class="desktop-nav" aria-label="Main navigation">
          <a href={withParams('/#games')}>Explore games</a>
          <a href={withParams('/#how-it-works')}>How it works</a>
          <a href={withParams('/#about')}>About</a>
        </nav>

        <a href={withParams('/#games')} class="header-button">
          Start exploring <span>↗</span>
        </a>
      </div>
    </header>
  {/if}

  <main>
    {@render children()}
  </main>

  {#if !isAdminRoute}
    <footer class="footer" id="about">
      <div class="container footer-main">
        <div class="footer-brand">
          <a href={withParams('/')} class="footer-logo">
            cheza<span>social.</span>
          </a>
          <p>Games, conversations and experiences worth sharing.</p>
        </div>

        <div class="footer-message">
          <span class="eyebrow">THE CHEZA EXPERIENCE</span>
          <p>Scan. Choose. Play.</p>
        </div>
      </div>

      <div class="container footer-bottom">
        <span>© 2026 Cheza Social</span>
        <nav class="footer-links" aria-label="Legal links">
          <a href="/privacy">Privacy Policy</a>
          <a href="/terms">Terms of Use</a>
        </nav>
        <span>Made for good times.</span>
      </div>
    </footer>
  {/if}
</div>

<style>
  .site-shell {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
  }

  .header {
    position: sticky;
    top: 0;
    z-index: 100;
    background: rgba(247, 245, 240, 0.96);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--border);
  }

  .header-inner {
    width: min(1120px, calc(100% - 40px));
    height: 76px;
    margin: auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 25px;
  }

  .logo,
  .footer-logo {
    color: var(--ink);
    font-size: 27px;
    font-weight: 700;
    letter-spacing: -1.8px;
    white-space: nowrap;
    text-decoration: none;
  }

  .logo span,
  .footer-logo span {
    color: var(--olive);
    font-weight: 400;
  }

  .desktop-nav {
    display: flex;
    align-items: center;
    gap: 32px;
  }

  .desktop-nav a {
    color: var(--muted);
    font-size: 12px;
    font-weight: 500;
    text-decoration: none;
    transition: color 0.2s ease;
  }

  .desktop-nav a:hover {
    color: var(--olive);
  }

  .header-button {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 20px;
    padding: 13px 18px;
    background: var(--ink);
    color: white;
    border: 1px solid var(--ink);
    border-radius: 4px;
    font-size: 11px;
    font-weight: 600;
    text-decoration: none;
    transition: all 0.2s ease;
  }

  .header-button:hover {
    background: var(--olive);
    border-color: var(--olive);
    transform: translateY(-2px);
  }

  .header-button span {
    font-size: 15px;
  }

  main {
    flex: 1;
    width: 100%;
  }

  .footer {
    border-top: 1px solid var(--border);
    padding: 42px 0 20px;
    background: var(--background);
  }

  .footer-main {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 25px;
    padding-bottom: 32px;
  }

  .footer-logo {
    font-size: 23px;
  }

  .footer-brand p {
    color: var(--muted);
    font-size: 12px;
    margin: 9px 0 0;
  }

  .footer-message {
    text-align: right;
  }

  .footer-message p {
    font-family: 'Playfair Display', serif;
    color: var(--ink);
    font-size: 21px;
    margin: 8px 0 0;
  }

  .footer-bottom {
    border-top: 1px solid var(--border);
    padding-top: 17px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    color: var(--muted);
    font-size: 10px;
  }

  .footer-links {
    display: flex;
    align-items: center;
    gap: 20px;
  }

  .footer-links a {
    color: var(--muted);
    text-decoration: none;
    transition: color 0.2s ease;
  }

  .footer-links a:hover {
    color: var(--olive);
  }

  @media (max-width: 700px) {
    .header-inner {
      width: calc(100% - 32px);
      height: 68px;
    }

    .logo {
      font-size: 24px;
    }

    .desktop-nav {
      display: none;
    }

    .header-button {
      padding: 11px 13px;
      gap: 10px;
      font-size: 10px;
    }

    .footer-main {
      align-items: flex-start;
      flex-direction: column;
    }

    .footer-message {
      text-align: left;
    }

    .footer-bottom {
      font-size: 9px;
      align-items: flex-start;
    }

    .footer-links {
      width: 100%;
      order: 3;
      padding-top: 5px;
    }
  }
</style>