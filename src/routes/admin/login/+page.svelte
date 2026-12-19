
<script>
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import { supabase } from '$lib/supabaseClient.js';

  let email = $state('');
  let password = $state('');
  let loading = $state(false);
  let checking = $state(true);
  let error = $state('');

  onMount(async () => {
    const { data: { session } } = await supabase.auth.getSession();

    if (session) {
      const { data, error: adminError } = await supabase.rpc('cs_is_admin');

      if (!adminError && data === true) {
        await goto('/admin');
        return;
      }
    }

    checking = false;
  });

  async function login(event) {
    event.preventDefault();

    if (loading) return;

    loading = true;
    error = '';

    const { error: loginError } = await supabase.auth.signInWithPassword({
      email: email.trim(),
      password
    });

    if (loginError) {
      error = loginError.message;
      loading = false;
      return;
    }

    const { data, error: adminError } = await supabase.rpc('cs_is_admin');

    if (adminError || data !== true) {
      await supabase.auth.signOut();
      error = 'This account is not authorised to access the admin dashboard.';
      loading = false;
      return;
    }

    await goto('/admin');
  }
</script>

<svelte:head>
  <title>Admin Login | Cheza Social</title>
  <meta name="robots" content="noindex, nofollow" />
</svelte:head>

<div class="login-page">
  <div class="login-card">
    <a href="/" class="brand">cheza<span>.</span>social</a>

    <div class="eyebrow">ADMINISTRATION</div>

    <h1>Welcome back.</h1>

    <p class="intro">
      Sign in to manage your venues, subscriptions and platform activity.
    </p>

    {#if checking}
      <div class="loading-message">Checking your session...</div>
    {:else}
      <form onsubmit={login}>
        <label for="email">Email address</label>
        <input
          id="email"
          type="email"
          bind:value={email}
          placeholder="admin@example.com"
          autocomplete="username"
          required
        />

        <label for="password">Password</label>
        <input
          id="password"
          type="password"
          bind:value={password}
          placeholder="Enter your password"
          autocomplete="current-password"
          required
        />

        {#if error}
          <div class="error-message">{error}</div>
        {/if}

        <button type="submit" disabled={loading}>
          {loading ? 'Signing in...' : 'Sign in to dashboard'}
        </button>
      </form>
    {/if}

    <a href="/" class="back-link">← Back to Cheza Social</a>
  </div>

  <div class="login-footer">
    CHEZA SOCIAL · HOSPITALITY ENTERTAINMENT
  </div>
</div>

<style>
  :global(body) {
    margin: 0;
    background: #f7f5f0;
    color: #252820;
    font-family: 'DM Sans', sans-serif;
  }

  .login-page {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 32px 20px;
    box-sizing: border-box;
  }

  .login-card {
    width: 100%;
    max-width: 420px;
    background: #fff;
    padding: 44px;
    box-sizing: border-box;
    border: 1px solid #e9e6dd;
    border-radius: 8px;
  }

  .brand {
    display: inline-block;
    margin-bottom: 48px;
    color: #252820;
    text-decoration: none;
    font-size: 25px;
    font-weight: 700;
    letter-spacing: -1.5px;
  }

  .brand span {
    color: #737b5a;
  }

  .eyebrow {
    color: #737b5a;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 2px;
    margin-bottom: 14px;
  }

  h1 {
    font-family: 'DM Serif Display', Georgia, serif;
    font-size: 38px;
    font-weight: 400;
    margin: 0 0 12px;
  }

  .intro {
    color: #77786f;
    line-height: 1.7;
    font-size: 14px;
    margin: 0 0 32px;
  }

  form {
    display: flex;
    flex-direction: column;
  }

  label {
    font-size: 13px;
    font-weight: 600;
    margin: 0 0 8px;
  }

  input {
    width: 100%;
    box-sizing: border-box;
    padding: 14px;
    margin-bottom: 22px;
    border: 1px solid #deddd5;
    border-radius: 4px;
    background: #fff;
    color: #252820;
    font: inherit;
    font-size: 14px;
  }

  input:focus {
    outline: 2px solid #737b5a;
    outline-offset: 1px;
  }

  button {
    border: 0;
    border-radius: 4px;
    padding: 16px;
    background: #252820;
    color: #fff;
    font: inherit;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    margin-top: 4px;
  }

  button:hover {
    background: #737b5a;
  }

  button:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }

  .error-message {
    background: #f9e9e5;
    color: #a13e2c;
    border-radius: 4px;
    padding: 12px;
    font-size: 13px;
    line-height: 1.5;
    margin-bottom: 18px;
  }

  .loading-message {
    color: #77786f;
    font-size: 14px;
    padding: 20px 0;
  }

  .back-link {
    display: block;
    margin-top: 28px;
    color: #737b5a;
    text-decoration: none;
    font-size: 13px;
  }

  .back-link:hover {
    text-decoration: underline;
  }

  .login-footer {
    margin-top: 35px;
    color: #99998e;
    font-size: 10px;
    letter-spacing: 1.5px;
    text-align: center;
  }

  @media (max-width: 480px) {
    .login-card {
      padding: 30px 24px;
    }
  }
</style>
