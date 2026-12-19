<script>
  import { onMount } from 'svelte';
  import { goto } from '$app/navigation';
  import { supabase } from '$lib/supabaseclient.js';
  import QRCode from 'qrcode';

  let loading = $state(true);
  let saving = $state(false);
  let paymentSaving = $state(false);
  let generatingQr = $state(false);
  let error = $state('');
  let success = $state('');

  let venues = $state([]);
  let payments = $state([]);
  let venueName = $state('');
  let contactName = $state('');
  let contactPhone = $state('');
  let selectedVenue = $state(null);
  let qrImage = $state('');
  let qrSvg = $state('');

  let paymentVenue = $state(null);
  let mpesaReceipt = $state('');
  let paymentAmount = $state('2000');
  let paymentNotes = $state('');

  // MONTHLY USAGE REPORT
  let reportVenueId = $state('');
  let reportMonth = $state(currentMonthValue());
  let usageEvents = $state([]);
  let reportLoading = $state(false);
  let reportError = $state('');
  let reportLoaded = $state(false);

  function currentMonthValue() {
    const now = new Date();
    return `${now.getFullYear()}-${String(now.getMonth() + 1).padStart(2, '0')}`;
  }

  let reportVenue = $derived(
    venues.find((venue) => venue.id === reportVenueId) || null
  );

  let reportMonthLabel = $derived.by(() => {
    if (!reportMonth) return '';
    const [year, month] = reportMonth.split('-').map(Number);
    if (!year || !month) return reportMonth;
    return new Date(year, month - 1, 1).toLocaleDateString('en-KE', {
      month: 'long',
      year: 'numeric'
    });
  });

  let qrScanCount = $derived(
    usageEvents.filter((event) => event.event_type === 'qr_scan').length
  );

  let gamePlayCount = $derived(
    usageEvents.filter((event) => event.event_type === 'game_start').length
  );

  let gameBreakdown = $derived.by(() => {
    const counts = {};
    for (const event of usageEvents) {
      if (event.event_type !== 'game_start') continue;
      const name = event.game_name || 'Other';
      counts[name] = (counts[name] || 0) + 1;
    }
    return Object.entries(counts)
      .map(([name, count]) => ({ name, count }))
      .sort((a, b) => b.count - a.count || a.name.localeCompare(b.name));
  });

  let mostPlayedGame = $derived(gameBreakdown[0] || null);

  onMount(async () => {
    await checkAdmin();
  });

  async function checkAdmin() {
    loading = true;
    const {
      data: { session },
      error: sessionError
    } = await supabase.auth.getSession();

    if (sessionError || !session) {
      await goto('/admin/login');
      return;
    }

    const { data, error: adminError } = await supabase.rpc('cs_is_admin');
    if (adminError || data !== true) {
      await supabase.auth.signOut();
      await goto('/admin/login');
      return;
    }

    await Promise.all([loadVenues(), loadPayments()]);
    reportVenueId = venues[0]?.id || '';

    if (reportVenueId) await loadUsageReport();
    loading = false;
  }

  async function loadVenues() {
    const { data, error: fetchError } = await supabase
      .from('cs_venues')
      .select('*')
      .order('created_at', { ascending: false });

    if (fetchError) {
      error = fetchError.message;
      return;
    }
    venues = data || [];
  }

  async function loadPayments() {
    const { data, error: fetchError } = await supabase
      .from('cs_payments')
      .select('*')
      .order('paid_at', { ascending: false });

    if (fetchError) {
      error = fetchError.message;
      return;
    }
    payments = data || [];
  }

  async function refreshDashboard() {
    error = '';
    await Promise.all([loadVenues(), loadPayments()]);
    if (reportVenueId) await loadUsageReport();
  }

  async function loadUsageReport() {
    if (!reportVenueId || !reportMonth) {
      reportError = 'Select a restaurant and month.';
      reportLoaded = false;
      return;
    }

    reportLoading = true;
    reportError = '';
    reportLoaded = false;

    const [year, month] = reportMonth.split('-').map(Number);
    if (!year || !month || month < 1 || month > 12) {
      reportError = 'Select a valid reporting month.';
      reportLoading = false;
      return;
    }

    const startDate = new Date(year, month - 1, 1);
    const endDate = new Date(year, month, 1);

    const { data, error: fetchError } = await supabase
      .from('cs_usage_events')
      .select('event_type, game_name, venue_id, created_at')
      .eq('venue_id', reportVenueId)
      .gte('created_at', startDate.toISOString())
      .lt('created_at', endDate.toISOString())
      .order('created_at', { ascending: false });

    if (fetchError) {
      reportError = fetchError.message;
      usageEvents = [];
      reportLoading = false;
      return;
    }

    usageEvents = data || [];
    reportLoaded = true;
    reportLoading = false;
  }

  function downloadMonthlyReport() {
    if (!reportLoaded || !reportVenue || reportLoading) return;
    window.print();
  }

  async function createVenue(event) {
    event.preventDefault();
    if (saving) return;

    saving = true;
    error = '';
    success = '';

    const { data, error: insertError } = await supabase
      .from('cs_venues')
      .insert({
        venue_name: venueName.trim(),
        contact_name: contactName.trim() || null,
        contact_phone: contactPhone.trim() || null,
        monthly_fee: 2000
      })
      .select()
      .single();

    if (insertError) {
      error = insertError.message;
      saving = false;
      return;
    }

    venues = [data, ...venues];
    venueName = '';
    contactName = '';
    contactPhone = '';
    success = `${data.venue_name} has been registered successfully.`;
    reportVenueId = data.id;
    usageEvents = [];
    reportLoaded = false;

    await generateQr(data);
    saving = false;
  }

  async function generateQr(venue) {
    if (!venue?.venue_code) {
      error = 'This venue does not have a venue code.';
      return;
    }

    generatingQr = true;
    error = '';

    try {
      const playUrl = `${window.location.origin}/play/${encodeURIComponent(venue.venue_code)}`;

      const png = await QRCode.toDataURL(playUrl, {
        width: 700,
        margin: 3,
        errorCorrectionLevel: 'H',
        color: { dark: '#252820', light: '#FFFFFF' }
      });

      const svg = await QRCode.toString(playUrl, {
        type: 'svg',
        width: 700,
        margin: 3,
        errorCorrectionLevel: 'H',
        color: { dark: '#252820', light: '#FFFFFF' }
      });

      selectedVenue = venue;
      qrImage = png;
      qrSvg = svg;
    } catch (err) {
      error = 'Could not generate the QR code. Please try again.';
      console.error(err);
    }

    generatingQr = false;
  }

  function downloadPng() {
    if (!qrImage || !selectedVenue) return;
    const link = document.createElement('a');
    link.href = qrImage;
    link.download = `${selectedVenue.venue_code}-cheza-social.png`;
    link.click();
  }

  function downloadSvg() {
    if (!qrSvg || !selectedVenue) return;
    const blob = new Blob([qrSvg], { type: 'image/svg+xml;charset=utf-8' });
    const url = URL.createObjectURL(blob);
    const link = document.createElement('a');
    link.href = url;
    link.download = `${selectedVenue.venue_code}-cheza-social.svg`;
    link.click();
    URL.revokeObjectURL(url);
  }

  function openPaymentForm(venue) {
    paymentVenue = venue;
    mpesaReceipt = '';
    paymentAmount = String(venue.monthly_fee || 2000);
    paymentNotes = '';
    error = '';
    success = '';
  }

  function closePaymentForm() {
    paymentVenue = null;
    mpesaReceipt = '';
    paymentAmount = '2000';
    paymentNotes = '';
  }

  async function recordPayment(event) {
    event.preventDefault();
    if (paymentSaving || !paymentVenue) return;

    error = '';
    success = '';
    const receipt = mpesaReceipt.trim().toUpperCase();
    const amount = Number(paymentAmount);

    if (!receipt) {
      error = 'Enter the M-Pesa receipt number.';
      return;
    }
    if (!Number.isFinite(amount) || amount <= 0) {
      error = 'Enter a valid payment amount.';
      return;
    }

    paymentSaving = true;
    const { error: paymentError } = await supabase.rpc('cs_record_payment', {
      p_venue_id: paymentVenue.id,
      p_mpesa_receipt: receipt,
      p_amount: amount,
      p_notes: paymentNotes.trim() || null
    });

    if (paymentError) {
      error = paymentError.code === '23505'
        ? 'This M-Pesa receipt number has already been recorded.'
        : paymentError.message;
      paymentSaving = false;
      return;
    }

    const paidVenueName = paymentVenue.venue_name;
    closePaymentForm();
    await Promise.all([loadVenues(), loadPayments()]);
    success = `Payment confirmed. ${paidVenueName}'s subscription has been activated or renewed.`;
    paymentSaving = false;
  }

  function subscriptionStatus(venue) {
    if (!venue.manually_enabled) return 'Suspended';
    if (!venue.subscription_ends_at) return 'Not activated';

    const now = new Date();
    const end = new Date(venue.subscription_ends_at);
    const graceEnd = new Date(end);
    graceEnd.setDate(graceEnd.getDate() + 3);

    if (end >= now) return 'Active';
    if (graceEnd >= now) return 'Grace period';
    return 'Expired';
  }

  function formatDate(date) {
    if (!date) return '—';
    return new Date(date).toLocaleDateString('en-KE', {
      day: 'numeric', month: 'short', year: 'numeric'
    });
  }

  function formatDateTime(date) {
    if (!date) return '—';
    return new Date(date).toLocaleString('en-KE', {
      day: 'numeric', month: 'short', year: 'numeric',
      hour: '2-digit', minute: '2-digit'
    });
  }

  function formatMoney(amount) {
    return new Intl.NumberFormat('en-KE', {
      style: 'currency', currency: 'KES', maximumFractionDigits: 0
    }).format(amount || 0);
  }

  function venueNameFor(venueId) {
    return venues.find((venue) => venue.id === venueId)?.venue_name || 'Unknown venue';
  }

  async function logout() {
    await supabase.auth.signOut();
    await goto('/admin/login');
  }
</script>

<svelte:head>
  <title>Admin Dashboard | Cheza Social</title>
  <meta name="robots" content="noindex, nofollow" />
</svelte:head>

{#if loading}
  <div class="loading-screen"><p>Loading Cheza Social dashboard...</p></div>
{:else}
  <div class="admin-page">
    <header class="admin-header">
      <a href="/admin" class="brand">cheza<span>.</span>social</a>
      <div class="header-right">
        <span class="admin-label">ADMIN DASHBOARD</span>
        <button class="logout-button" onclick={logout}>Sign out</button>
      </div>
    </header>

    <main class="dashboard">
      <section class="page-heading">
        <div>
          <div class="eyebrow">CHEZA SOCIAL · OPERATIONS</div>
          <h1>Dashboard</h1>
          <p>Manage your hospitality partners, subscriptions and payments.</p>
        </div>
      </section>

      {#if error}<div class="alert error-alert">{error}</div>{/if}
      {#if success}<div class="alert success-alert">{success}</div>{/if}

      <section class="stats-grid">
        <div class="stat-card"><span>Total venues</span><strong>{venues.length}</strong></div>
        <div class="stat-card">
          <span>Active subscriptions</span>
          <strong>{venues.filter((venue) => subscriptionStatus(venue) === 'Active').length}</strong>
        </div>
        <div class="stat-card"><span>Total payments recorded</span><strong>{payments.length}</strong></div>
      </section>

      <section class="report-section" id="monthly-report">
        <div class="report-heading">
          <div class="eyebrow">PARTNER ANALYTICS</div>
          <h2>Monthly usage reports</h2>
          <p>Review QR scans and game activity for each restaurant.</p>
        </div>

        <div class="report-filters no-print">
          <div>
            <label for="report-venue">Select restaurant</label>
            <select
              id="report-venue"
              bind:value={reportVenueId}
              onchange={() => { reportLoaded = false; usageEvents = []; }}
            >
              <option value="">Select a restaurant</option>
              {#each venues as venue (venue.id)}
                <option value={venue.id}>{venue.venue_name}</option>
              {/each}
            </select>
          </div>

          <div>
            <label for="report-month">Select month</label>
            <input
              id="report-month"
              type="month"
              bind:value={reportMonth}
              onchange={() => { reportLoaded = false; usageEvents = []; }}
            />
          </div>

          <button
            class="primary-button report-button"
            onclick={loadUsageReport}
            disabled={reportLoading || !reportVenueId}
          >
            {reportLoading ? 'Loading...' : 'View report'}
          </button>
        </div>

        {#if reportError}<div class="alert error-alert no-print">{reportError}</div>{/if}

        {#if reportVenueId}
          <div class="report-results">
            <div class="print-report-header">
              <div class="print-brand">cheza<span>.</span>social</div>
              <div class="eyebrow">MONTHLY PARTNER USAGE REPORT</div>
              <h2>{reportVenue?.venue_name || 'Restaurant'}</h2>
              <p>{reportMonthLabel}</p>
              <div class="print-meta">
                <span>Venue code: {reportVenue?.venue_code || '—'}</span>
                <span>Report generated: {formatDateTime(new Date())}</span>
              </div>
            </div>

            {#if reportLoading}
              <p class="report-empty">Loading usage records...</p>
            {:else if reportLoaded}
              <div class="report-summary">
                <div class="report-stat">
                  <span>Total QR scans</span>
                  <strong>{qrScanCount}</strong>
                  <small>Recorded visits to the venue QR entry page</small>
                </div>
                <div class="report-stat">
                  <span>Total game plays</span>
                  <strong>{gamePlayCount}</strong>
                  <small>Recorded game starts</small>
                </div>
              </div>

              <div class="report-highlight">
                <span>Most-played game</span>
                <strong>{mostPlayedGame ? mostPlayedGame.name : 'No games recorded'}</strong>
                {#if mostPlayedGame}
                  <small>{mostPlayedGame.count} {mostPlayedGame.count === 1 ? 'play' : 'plays'}</small>
                {/if}
              </div>

              <div class="report-games">
                <div class="report-games-heading">
                  <h3>Games played</h3>
                  <span>{gamePlayCount} total plays</span>
                </div>
                {#if gameBreakdown.length > 0}
                  {#each gameBreakdown as game}
                    <div class="game-report-row">
                      <span>{game.name}</span>
                      <strong>{game.count}</strong>
                    </div>
                  {/each}
                {:else}
                  <p class="report-empty">No game plays recorded for this month.</p>
                {/if}
              </div>

              {#if qrScanCount === 0 && gamePlayCount === 0}
                <p class="report-empty">
                  No QR scans or game plays have been recorded for this restaurant during the selected month.
                </p>
              {/if}

              <p class="report-note">
                Reporting note: These figures represent recorded QR scans and game starts. They do not represent verified unique individuals. A customer may scan or play more than once.
              </p>
              <div class="report-footer">
                <span>CHEZA SOCIAL · Scan. Choose. Play.</span>
                <span>Prepared for {reportVenue?.venue_name || 'partner venue'}</span>
              </div>
            {:else}
              <p class="report-empty">Select a restaurant and month, then choose “View report” to load its usage records.</p>
            {/if}
          </div>

          <div class="report-actions no-print">
            <button
              class="primary-button download-report-button"
              onclick={downloadMonthlyReport}
              disabled={!reportLoaded || reportLoading}
            >
              Download monthly report (PDF)
            </button>
            <p>Opens the print window. Select “Save as PDF” as the destination to save a copy.</p>
          </div>
        {/if}
      </section>

      <section class="content-grid">
        <div class="panel">
          <div class="panel-heading">
            <div class="eyebrow">NEW PARTNER</div>
            <h2>Register a venue</h2>
            <p>Add a restaurant brand to the Cheza Social platform.</p>
          </div>

          <form onsubmit={createVenue}>
            <label for="venue-name">Restaurant / venue name *</label>
            <input id="venue-name" bind:value={venueName} placeholder="e.g. The Garden Restaurant" required />
            <label for="contact-name">Contact person</label>
            <input id="contact-name" bind:value={contactName} placeholder="Full name" />
            <label for="contact-phone">Phone number</label>
            <input id="contact-phone" bind:value={contactPhone} placeholder="e.g. 0712345678" />
            <div class="fee-note"><span>Monthly subscription</span><strong>KES 2,000</strong></div>
            <button class="primary-button" type="submit" disabled={saving}>
              {saving ? 'Registering...' : 'Register venue'}
            </button>
          </form>
        </div>

        <div class="panel">
          <div class="eyebrow">VENUE QR CODE</div>
          <h2>Generate & download</h2>
          <p class="panel-description">
            Each restaurant brand receives one QR code that can be used across all its branches.
          </p>

          {#if selectedVenue && qrImage}
            <div class="qr-result">
              <div class="qr-preview"><img src={qrImage} alt="Venue QR code" /></div>
              <h3>{selectedVenue.venue_name}</h3>
              <div class="venue-code">{selectedVenue.venue_code}</div>
              <div class="download-actions">
                <button class="primary-button" onclick={downloadPng}>Download PNG</button>
                <button class="secondary-button" onclick={downloadSvg}>Download SVG</button>
              </div>
              <button class="text-button" onclick={() => { selectedVenue = null; qrImage = ''; qrSvg = ''; }}>
                Close QR preview
              </button>
            </div>
          {:else}
            <div class="qr-placeholder">
              <div class="qr-placeholder-icon">▦</div>
              <strong>Your QR code will appear here</strong>
              <span>Register a venue or select an existing venue below.</span>
            </div>
          {/if}
          {#if generatingQr}<p class="generating-message">Generating QR code...</p>{/if}
        </div>
      </section>

      <section class="venues-section">
        <div class="venues-heading">
          <div><div class="eyebrow">PARTNER DIRECTORY</div><h2>Registered venues</h2></div>
          <button class="refresh-button" onclick={refreshDashboard}>↻ Refresh</button>
        </div>

        {#if venues.length === 0}
          <div class="empty-state"><strong>No venues registered yet.</strong><p>Register your first restaurant using the form above.</p></div>
        {:else}
          <div class="table-wrap">
            <table>
              <thead>
                <tr><th>Venue</th><th>Venue code</th><th>Subscription status</th><th>Subscription ends</th><th>Actions</th></tr>
              </thead>
              <tbody>
                {#each venues as venue (venue.id)}
                  <tr>
                    <td><strong>{venue.venue_name}</strong><small>{venue.contact_name || 'No contact added'}</small></td>
                    <td><span class="code-tag">{venue.venue_code}</span></td>
                    <td>
                      <span
                        class="status"
                        class:active={subscriptionStatus(venue) === 'Active'}
                        class:grace={subscriptionStatus(venue) === 'Grace period'}
                        class:expired={subscriptionStatus(venue) === 'Expired' || subscriptionStatus(venue) === 'Suspended'}
                      >{subscriptionStatus(venue)}</span>
                    </td>
                    <td>{formatDate(venue.subscription_ends_at)}</td>
                    <td>
                      <div class="table-actions">
                        <button class="table-action" onclick={() => openPaymentForm(venue)}>Record payment</button>
                        <button class="table-action" onclick={() => generateQr(venue)}>Generate QR</button>
                      </div>
                    </td>
                  </tr>
                {/each}
              </tbody>
            </table>
          </div>
        {/if}
      </section>

      <section class="payments-section">
        <div class="venues-heading">
          <div><div class="eyebrow">TRANSACTION RECORDS</div><h2>Payment history</h2><p>All manually confirmed M-Pesa payments.</p></div>
        </div>
        {#if payments.length === 0}
          <div class="empty-state"><strong>No payments recorded yet.</strong><p>Confirmed payments will appear here.</p></div>
        {:else}
          <div class="table-wrap">
            <table>
              <thead>
                <tr><th>Venue</th><th>M-Pesa receipt</th><th>Amount</th><th>Payment date</th><th>Period covered</th></tr>
              </thead>
              <tbody>
                {#each payments as payment (payment.id)}
                  <tr>
                    <td><strong>{venueNameFor(payment.venue_id)}</strong></td>
                    <td><span class="code-tag">{payment.mpesa_receipt}</span></td>
                    <td>{formatMoney(payment.amount)}</td>
                    <td>{formatDateTime(payment.paid_at)}</td>
                    <td>{formatDate(payment.period_start)} – {formatDate(payment.period_end)}</td>
                  </tr>
                {/each}
              </tbody>
            </table>
          </div>
        {/if}
      </section>

      <footer class="dashboard-footer">CHEZA SOCIAL · INTERNAL ADMINISTRATION</footer>
    </main>
  </div>
{/if}

{#if paymentVenue}
  <div
    class="modal-backdrop"
    role="presentation"
    onclick={(event) => {
      if (event.target === event.currentTarget && !paymentSaving) closePaymentForm();
    }}
  >
    <section class="payment-modal" role="dialog" aria-modal="true" aria-labelledby="payment-title">
      <button class="modal-close" aria-label="Close payment form" onclick={closePaymentForm} disabled={paymentSaving}>×</button>
      <div class="eyebrow">SUBSCRIPTION MANAGEMENT</div>
      <h2 id="payment-title">Record payment</h2>
      <p class="modal-intro">Confirm an M-Pesa payment received from this restaurant.</p>
      <div class="payment-venue">
        <span>Restaurant</span><strong>{paymentVenue.venue_name}</strong><small>{paymentVenue.venue_code}</small>
      </div>
      <form onsubmit={recordPayment}>
        <label for="mpesa-receipt">M-Pesa receipt number *</label>
        <input id="mpesa-receipt" bind:value={mpesaReceipt} placeholder="e.g. QAB123XYZ" autocomplete="off" required />
        <label for="payment-amount">Amount received (KES) *</label>
        <input id="payment-amount" type="number" min="1" step="1" bind:value={paymentAmount} required />
        <label for="payment-notes">Notes (optional)</label>
        <textarea id="payment-notes" bind:value={paymentNotes} placeholder="Additional payment details..." rows="3"></textarea>
        <div class="payment-warning">
          Confirm the M-Pesa receipt against your payment statement before submitting. This action activates or renews the subscription.
        </div>
        <button class="primary-button" type="submit" disabled={paymentSaving}>
          {paymentSaving ? 'Confirming payment...' : 'Confirm payment & activate'}
        </button>
        <button class="cancel-button" type="button" onclick={closePaymentForm} disabled={paymentSaving}>Cancel</button>
      </form>
    </section>
  </div>
{/if}

<style>
  :global(body) { margin: 0; background: #f7f5f0; color: #252820; font-family: 'DM Sans', sans-serif; }
  :global(*) { box-sizing: border-box; }
  button { font: inherit; cursor: pointer; }
  button:disabled { opacity: .6; cursor: not-allowed; }
  .loading-screen { min-height: 100vh; display: grid; place-items: center; color: #737b5a; }
  .admin-page { min-height: 100vh; }
  .admin-header { height: 76px; padding: 0 6%; display: flex; align-items: center; justify-content: space-between; background: #fff; border-bottom: 1px solid #e9e6dd; }
  .brand { color: #252820; text-decoration: none; font-size: 25px; font-weight: 700; letter-spacing: -1.5px; }
  .brand span, .print-brand span { color: #737b5a; }
  .header-right { display: flex; align-items: center; gap: 24px; }
  .admin-label, .eyebrow { color: #737b5a; font-size: 10px; font-weight: 700; letter-spacing: 1.8px; }
  .logout-button, .refresh-button { border: 1px solid #deddd5; background: transparent; color: #252820; padding: 10px 16px; border-radius: 4px; font-size: 12px; }
  .logout-button:hover, .refresh-button:hover { border-color: #737b5a; color: #737b5a; }
  .dashboard { max-width: 1280px; padding: 54px 32px; margin: auto; }
  .page-heading { margin-bottom: 34px; }
  h1, h2, h3 { font-family: 'DM Serif Display', Georgia, serif; font-weight: 400; }
  h1 { font-size: 42px; margin: 10px 0; }
  .page-heading p, .panel-heading p, .venues-heading p, .panel-description { color: #77786f; font-size: 14px; line-height: 1.7; }
  .stats-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; margin-bottom: 28px; }
  .stat-card { padding: 24px; background: #fff; border: 1px solid #e9e6dd; border-radius: 5px; }
  .stat-card span { display: block; color: #77786f; font-size: 12px; margin-bottom: 12px; }
  .stat-card strong { font-family: 'DM Serif Display', Georgia, serif; font-size: 27px; font-weight: 400; }
  .content-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; align-items: stretch; }
  .panel { background: #fff; border: 1px solid #e9e6dd; border-radius: 5px; padding: 28px; }
  .panel h2, .venues-heading h2 { font-size: 27px; margin: 9px 0; }
  .panel-heading { margin-bottom: 26px; }
  form { display: flex; flex-direction: column; }
  label { font-size: 12px; font-weight: 600; margin-bottom: 8px; }
  input, textarea, select { width: 100%; padding: 13px; margin-bottom: 19px; border: 1px solid #deddd5; border-radius: 4px; background: #fff; font: inherit; font-size: 13px; color: #252820; }
  textarea { resize: vertical; }
  input:focus, textarea:focus, select:focus { outline: 2px solid #737b5a; outline-offset: 1px; }
  .fee-note { display: flex; justify-content: space-between; padding: 16px 0; margin-bottom: 16px; border-top: 1px solid #e9e6dd; font-size: 13px; }
  .fee-note span { color: #77786f; }
  .primary-button { width: 100%; border: 0; border-radius: 4px; background: #252820; color: #fff; padding: 15px 18px; font-size: 13px; font-weight: 600; }
  .primary-button:hover { background: #737b5a; }
  .panel-description { margin-bottom: 25px; }
  .qr-placeholder { min-height: 280px; border: 1px dashed #d7d5ca; background: #f7f5f0; display: flex; flex-direction: column; justify-content: center; align-items: center; text-align: center; padding: 24px; gap: 10px; }
  .qr-placeholder-icon { font-size: 58px; color: #737b5a; line-height: 1; margin-bottom: 10px; }
  .qr-placeholder strong { font-size: 14px; }
  .qr-placeholder span { max-width: 250px; color: #77786f; font-size: 12px; line-height: 1.6; }
  .qr-result { display: flex; flex-direction: column; align-items: center; text-align: center; padding: 12px 0; }
  .qr-preview { width: 220px; height: 220px; padding: 10px; background: #fff; border: 1px solid #e9e6dd; }
  .qr-preview img { display: block; width: 100%; height: 100%; }
  .qr-result h3 { font-size: 23px; margin: 18px 0 5px; }
  .venue-code, .code-tag { display: inline-block; color: #737b5a; background: #f1f1e9; padding: 6px 9px; border-radius: 3px; font-size: 11px; font-weight: 700; letter-spacing: 1px; }
  .download-actions { display: flex; gap: 10px; width: 100%; margin-top: 22px; }
  .download-actions button { flex: 1; font-size: 12px; padding: 13px 8px; }
  .secondary-button { border: 1px solid #252820; border-radius: 4px; background: #fff; color: #252820; }
  .secondary-button:hover { background: #f7f5f0; }
  .text-button { border: 0; background: transparent; color: #737b5a; margin-top: 16px; font-size: 12px; }
  .generating-message { color: #737b5a; font-size: 12px; text-align: center; }

  /* MONTHLY REPORT */
  .report-section { margin: 30px 0 45px; padding: 28px; background: #fff; border: 1px solid #e9e6dd; border-radius: 5px; }
  .report-heading h2 { font-family: 'DM Serif Display', Georgia, serif; font-size: 27px; font-weight: 400; margin: 9px 0; }
  .report-heading p { color: #77786f; font-size: 13px; line-height: 1.6; }
  .report-filters { display: grid; grid-template-columns: 1fr 1fr 180px; gap: 15px; align-items: end; margin: 25px 0; }
  .report-filters > div { display: flex; flex-direction: column; }
  .report-filters input, .report-filters select { width: 100%; padding: 13px; border: 1px solid #deddd5; border-radius: 4px; background: #fff; font: inherit; font-size: 13px; color: #252820; }
  .report-button { margin-bottom: 19px; }
  .report-summary { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 18px; }
  .report-stat { background: #f7f5f0; padding: 22px; border: 1px solid #e9e6dd; }
  .report-stat span, .report-highlight span { display: block; color: #77786f; font-size: 12px; margin-bottom: 10px; }
  .report-stat strong { display: block; font-family: 'DM Serif Display', Georgia, serif; font-size: 32px; font-weight: 400; }
  .report-stat small { display: block; color: #88897f; font-size: 11px; margin-top: 8px; }
  .report-highlight { display: flex; align-items: center; gap: 12px; flex-wrap: wrap; padding: 17px 20px; margin-bottom: 18px; background: #f1f1e9; }
  .report-highlight span { margin: 0; }
  .report-highlight strong { font-size: 13px; }
  .report-highlight small { color: #77786f; font-size: 11px; }
  .report-games { border: 1px solid #e9e6dd; padding: 20px; }
  .report-games-heading { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .report-games-heading h3 { font-size: 21px; margin: 0; }
  .report-games-heading span { color: #77786f; font-size: 11px; }
  .game-report-row { display: flex; justify-content: space-between; padding: 14px 0; border-top: 1px solid #eeece5; font-size: 13px; }
  .game-report-row strong { color: #737b5a; }
  .report-empty { color: #77786f; font-size: 13px; line-height: 1.6; padding: 12px 0; }
  .report-note { color: #88897f; font-size: 11px; line-height: 1.6; margin-top: 18px; }
  .report-actions { margin-top: 18px; max-width: 300px; }
  .report-actions p { color: #88897f; font-size: 11px; line-height: 1.5; }
  .download-report-button { background: #737b5a; }
  .download-report-button:hover { background: #252820; }
  .print-report-header, .report-footer { display: none; }

  .venues-section, .payments-section { margin-top: 54px; }
  .venues-heading { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
  .venues-heading p { margin: 5px 0; }
  .table-wrap { overflow-x: auto; background: #fff; border: 1px solid #e9e6dd; border-radius: 5px; }
  table { width: 100%; border-collapse: collapse; text-align: left; min-width: 760px; }
  th { color: #77786f; background: #f1f0e9; font-size: 10px; letter-spacing: 1px; text-transform: uppercase; padding: 15px; }
  td { padding: 17px 15px; border-top: 1px solid #eeece5; font-size: 12px; white-space: nowrap; }
  td strong, td small { display: block; }
  td small { color: #88897f; margin-top: 5px; }
  .table-actions { display: flex; gap: 12px; align-items: center; }
  .status { display: inline-block; border-radius: 20px; padding: 6px 10px; background: #eee; color: #555; font-size: 10px; font-weight: 700; }
  .status.active { background: #e8efe5; color: #42643d; }
  .status.grace { background: #f8efdb; color: #8b671d; }
  .status.expired { background: #f7e7e2; color: #a13e2c; }
  .table-action { border: 0; background: transparent; color: #737b5a; font-size: 12px; font-weight: 700; padding: 0; }
  .table-action:hover { text-decoration: underline; }
  .empty-state { background: #fff; border: 1px solid #e9e6dd; padding: 35px; text-align: center; }
  .empty-state p { color: #77786f; font-size: 13px; }
  .alert { padding: 13px 16px; margin-bottom: 20px; border-radius: 4px; font-size: 13px; line-height: 1.5; }
  .error-alert { background: #f9e9e5; color: #a13e2c; }
  .success-alert { background: #e8efe5; color: #42643d; }
  .dashboard-footer { margin-top: 60px; padding-top: 20px; border-top: 1px solid #e5e2d9; color: #99998e; font-size: 10px; letter-spacing: 1.5px; }

  /* PAYMENT MODAL */
  .modal-backdrop { position: fixed; inset: 0; z-index: 100; background: rgba(37, 40, 32, .55); display: grid; place-items: center; padding: 20px; overflow-y: auto; }
  .payment-modal { position: relative; width: 100%; max-width: 460px; max-height: calc(100vh - 40px); overflow-y: auto; background: #fff; padding: 34px; border-radius: 6px; }
  .payment-modal h2 { font-family: 'DM Serif Display', Georgia, serif; font-size: 30px; font-weight: 400; margin: 10px 0; }
  .modal-intro { color: #77786f; font-size: 13px; line-height: 1.6; margin-bottom: 22px; }
  .modal-close { position: absolute; top: 15px; right: 17px; border: 0; background: transparent; color: #77786f; font-size: 26px; }
  .payment-venue { background: #f7f5f0; padding: 15px; margin-bottom: 22px; display: flex; flex-direction: column; gap: 6px; }
  .payment-venue span { color: #77786f; font-size: 11px; }
  .payment-venue strong { font-size: 15px; }
  .payment-venue small { color: #737b5a; font-size: 11px; font-weight: 700; }
  .payment-warning { background: #f8efdb; color: #80601d; padding: 13px; margin-bottom: 18px; border-radius: 4px; font-size: 11px; line-height: 1.6; }
  .cancel-button { width: 100%; border: 0; background: transparent; color: #737b5a; padding: 14px; margin-top: 8px; font-size: 12px; }

  @media (max-width: 800px) {
    .content-grid { grid-template-columns: 1fr; }
    .stats-grid { grid-template-columns: 1fr; }
    .dashboard { padding: 35px 18px; }
    .admin-header { padding: 0 18px; }
    .admin-label { display: none; }
  }
  @media (max-width: 700px) {
    .report-filters { grid-template-columns: 1fr; }
    .report-button { margin-bottom: 0; }
    .report-summary { grid-template-columns: 1fr 1fr; }
    .report-games-heading { align-items: flex-start; gap: 10px; }
  }
  @media (max-width: 480px) {
    .download-actions { flex-direction: column; }
    .venues-heading { align-items: flex-start; gap: 12px; }
    .payment-modal { padding: 28px 22px; }
    .table-actions { flex-direction: column; align-items: flex-start; }
  }

  /* PRINT ONLY THE MONTHLY REPORT WHEN THE ADMIN CHOOSES DOWNLOAD PDF */
  @media print {
    @page { size: A4; margin: 18mm; }
    body { background: #fff !important; color: #252820 !important; }
    body * { visibility: hidden !important; }
    #monthly-report, #monthly-report * { visibility: visible !important; }
    #monthly-report {
      position: absolute !important;
      left: 0 !important;
      top: 0 !important;
      width: 100% !important;
      margin: 0 !important;
      padding: 0 !important;
      border: 0 !important;
      box-shadow: none !important;
      background: #fff !important;
    }
    #monthly-report .no-print { display: none !important; }
    #monthly-report .print-report-header {
      display: block !important;
      padding-bottom: 22px;
      margin-bottom: 24px;
      border-bottom: 2px solid #737b5a;
    }
    .print-brand { font-size: 25px; font-weight: 700; letter-spacing: -1.5px; margin-bottom: 28px; }
    .print-report-header h2 { font-family: Georgia, serif; font-size: 30px; margin: 9px 0 4px; }
    .print-report-header p { color: #737b5a; font-size: 16px; margin: 0 0 15px; }
    .print-meta { display: flex; justify-content: space-between; gap: 12px; color: #77786f; font-size: 10px; }
    .report-summary { grid-template-columns: 1fr 1fr !important; }
    .report-stat, .report-highlight, .report-games { break-inside: avoid; }
    .report-stat { background: #f7f5f0 !important; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
    .report-highlight { background: #f1f1e9 !important; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
    .report-games { margin-top: 12px; }
    .report-footer { display: flex !important; justify-content: space-between; gap: 12px; margin-top: 35px; padding-top: 12px; border-top: 1px solid #e9e6dd; color: #88897f; font-size: 9px; }
    .report-note { margin-top: 22px; }
  }
</style>
