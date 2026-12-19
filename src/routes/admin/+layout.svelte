
<script>
  let { children } = $props();
</script>

<svelte:head>
  <meta name="theme-color" content="#F7F5F0" />
</svelte:head>

<div class="admin-shell">
  {@render children()}
</div>

<style>
  :global(html) {
    background: #F7F5F0;
  }

  :global(body) {
    margin: 0;
    min-height: 100vh;
    background: #F7F5F0;
    color: #252820;
    font-family: 'DM Sans', sans-serif;
  }

  :global(*) {
    box-sizing: border-box;
  }

  .admin-shell {
    min-height: 100vh;
    background: #F7F5F0;
  }
</style>
