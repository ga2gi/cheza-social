
<script>
  import { onMount } from 'svelte';
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseClient.js';

  let loading = $state(true);
  let error = $state('');
  let venue = $state(null);
  let sessionToken = $state('');
  let sessionExpiresAt = $state('');

  onMount(async () => {
    const venueCode = page.params.venue_code;

    if (!venueCode) {
      error = 'The venue code is missing. Please scan the venue QR code again.';
      loading = false;
      return;
    }

    try {
      const { data, error: sessionError } = await supabase.rpc(
        'cs_start_player_session',
        { p_venue_code: venueCode }
      );

      if (sessionError) {
        console.error('Session creation error:', sessionError);
        error = 'We could not verify this venue right now. Please try again.';
        loading = false;
        return;
      }

      if (!data?.found) {
        error = 'We could not find this venue. Please check the QR code.';
        loading = false;
        return;
      }

      venue = {
        venue_name: data.venue_name,
        venue_code: data.venue_code,
        access_allowed: data.access_allowed,
        access_status: data.access_status
      };

      if (!data.success || !data.access_allowed) {
        loading = false;
        return;
      }

      sessionToken = data.session_token;
      sessionExpiresAt = data.expires_at;

      // Save the session for this venue in this browser.
      localStorage.setItem(
        `cheza_session_${venueCode.toUpperCase()}`,
        sessionToken
      );

      localStorage.setItem(
        `cheza_session_expiry_${venueCode.toUpperCase()}`,
        sessionExpiresAt
      );

      loading = false;

    } catch (err) {
      console.error('Unexpected error:', err);
      error = 'Something went wrong while connecting. Please try again.';
      loading = false;
    }
  });

  const gamesUrl = $derived(
    venue && sessionToken
      ? `/?venue=${encodeURIComponent(venue.venue_code)}&session=${encodeURIComponent(sessionToken)}`
      : '/'
  );
</script>

<svelte:head>
  <title>
    {venue?.venue_name ? `${venue.venue_name} | Cheza Social` : 'Cheza Social'}
  </title>
  <meta name="robots" content="noindex, nofollow" />
  <meta
    name="description"
    content="Discover games and entertainment with Cheza Social."
  />
</svelte:head>

<div class="play-page">
  <main>
    {#if loading}
      <section class="state-card">
        <div class="loader"></div>
        <p>Connecting you to Cheza Social...</p>
        <small>Preparing your four-hour play session.</small>
      </section>

    {:else if error}
      <section class="state-card">
        <div class="state-icon">!</div>
        <div class="eyebrow">SOMETHING WENT WRONG</div>
        <h1>We couldn't connect.</h1>
        <p>{error}</p>
        <button onclick={() => window.location.reload()}>
          Try again
        </button>
      </section>

    {:else if venue && !venue.access_allowed}
      <section class="state-card">
        <div class="state-icon">▦</div>
        <div class="eyebrow">CHEZA SOCIAL ACCESS</div>

        {#if venue.access_status === 'not_activated'}
          <h1>Coming soon.</h1>
          <p>
            Cheza Social entertainment has not yet been activated
            at {venue.venue_name}.
          </p>

        {:else if venue.access_status === 'suspended'}
          <h1>Access temporarily unavailable.</h1>
          <p>
            Cheza Social access at {venue.venue_name} is currently
            unavailable. Please speak to the restaurant team.
          </p>

        {:else}
          <h1>We'll be back soon.</h1>
          <p>
            The Cheza Social subscription at {venue.venue_name}
            has expired. Please speak to the restaurant team
            about renewing access.
          </p>
        {/if}

        <div class="venue-reference">
          VENUE CODE: {venue.venue_code}
        </div>
      </section>

    {:else if venue && sessionToken}
      <section class="welcome-section">
        <div class="eyebrow">WELCOME TO CHEZA SOCIAL</div>

        <h1>
          Good times<br />
          start <em>here.</em>
        </h1>

        <p class="welcome-copy">
          Your table just got more interesting. Choose a game,
          bring everyone in and make the most of your time together.
        </p>

        <div class="venue-card">
          <span>YOU'RE PLAYING AT</span>
          <strong>{venue.venue_name}</strong>
          <small>{venue.venue_code}</small>
        </div>

        {#if venue.access_status === 'grace_period'}
          <div class="grace-notice">
            This venue is currently in its subscription renewal grace period.
          </div>
        {/if}

        <div class="session-notice">
          <span class="session-dot"></span>
          YOUR PLAY SESSION IS ACTIVE
          <strong>4 HOURS</strong>
        </div>

        <a href={gamesUrl} class="play-button">
          Explore games <span>→</span>
        </a>

        <p class="instruction">
          Choose a game and invite your table to join in.
        </p>
      </section>
    {/if}
  </main>
</div>

<style>
  :global(body) {
    background: #f7f5f0;
    color: #252820;
    font-family: 'DM Sans', sans-serif;
  }

  :global(*) {
    box-sizing: border-box;
  }

  .play-page {
    min-height: 75vh;
    display: flex;
    flex-direction: column;
  }

  main {
    flex: 1;
    display: grid;
    place-items: center;
    padding: 60px 20px;
  }

  .welcome-section {
    width: 100%;
    max-width: 620px;
    text-align: center;
    padding: 30px 15px;
  }

  .eyebrow {
    color: #737b5a;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 2px;
  }

  h1 {
    font-family: 'DM Serif Display', Georgia, serif;
    font-weight: 400;
    font-size: clamp(52px, 9vw, 82px);
    line-height: 1.03;
    letter-spacing: -2px;
    margin: 25px 0;
  }

  h1 em {
    color: #737b5a;
    font-weight: 400;
  }

  .welcome-copy {
    max-width: 430px;
    margin: 0 auto 30px;
    color: #77786f;
    font-size: 15px;
    line-height: 1.8;
  }

  .venue-card {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 8px;
    padding: 23px;
    max-width: 350px;
    margin: 0 auto 20px;
    background: #edece4;
    border: 1px solid #e5e2d9;
  }

  .venue-card span {
    color: #77786f;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1.5px;
  }

  .venue-card strong {
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 24px;
    font-weight: 400;
  }

  .venue-card small {
    color: #737b5a;
    font-size: 10px;
    letter-spacing: 1.5px;
    font-weight: 700;
  }

  .grace-notice {
    max-width: 400px;
    margin: 0 auto 20px;
    padding: 12px;
    background: #f8efdb;
    color: #80601d;
    font-size: 11px;
    line-height: 1.6;
  }

  .session-notice {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 9px;
    margin: 0 auto 23px;
    color: #737b5a;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1.2px;
  }

  .session-notice strong {
    padding: 5px 8px;
    background: #e9ebdf;
    border-radius: 2px;
    font-size: 10px;
  }

  .session-dot {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #737b5a;
  }

  .play-button {
    display: inline-flex;
    justify-content: center;
    align-items: center;
    gap: 25px;
    min-width: 230px;
    padding: 17px 25px;
    background: #252820;
    color: #fff;
    text-decoration: none;
    font-size: 13px;
    font-weight: 600;
    border-radius: 3px;
    transition: background 0.2s;
  }

  .play-button:hover {
    background: #737b5a;
  }

  .play-button span {
    font-size: 19px;
  }

  .instruction {
    margin-top: 20px;
    color: #99998e;
    font-size: 11px;
  }

  .state-card {
    width: 100%;
    max-width: 480px;
    text-align: center;
    padding: 50px 30px;
    background: #fff;
    border: 1px solid #e9e6dd;
  }

  .state-icon {
    width: 54px;
    height: 54px;
    display: grid;
    place-items: center;
    margin: 0 auto 25px;
    border-radius: 50%;
    background: #edece4;
    color: #737b5a;
    font-size: 25px;
  }

  .state-card h1 {
    font-size: 42px;
    letter-spacing: 0;
    margin: 18px 0;
  }

  .state-card p {
    color: #77786f;
    font-size: 13px;
    line-height: 1.8;
  }

  .state-card small {
    color: #99998e;
    font-size: 11px;
  }

  .state-card button {
    margin-top: 20px;
    padding: 13px 22px;
    border: 0;
    border-radius: 3px;
    background: #252820;
    color: #fff;
    font: inherit;
    font-size: 12px;
    cursor: pointer;
  }

  .venue-reference {
    margin-top: 25px;
    color: #99998e;
    font-size: 10px;
    letter-spacing: 1.5px;
  }

  .loader {
    width: 35px;
    height: 35px;
    border: 3px solid #e5e2d9;
    border-top-color: #737b5a;
    border-radius: 50%;
    animation: spin 0.8s linear infinite;
    margin: 0 auto 20px;
  }

  @keyframes spin {
    to {
      transform: rotate(360deg);
    }
  }

  @media (max-width: 600px) {
    main {
      padding: 35px 18px;
    }
  }
</style>
