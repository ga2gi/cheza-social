<script>
  import { onMount } from 'svelte';
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseClient.js';

  const venueCode = page.url.searchParams.get('venue') || '';
  const sessionToken = page.url.searchParams.get('session') || '';
  const demoMode = page.url.searchParams.get('demo') === '1';

  // ── SESSION GATE (additive only; existing flow untouched) ──
  // Plain `let` — this file is in legacy (non-runes) mode because the
  // existing component uses `$:` reactive statements.
  let sessionChecked = false;
  let sessionValid = false;
  let sessionError = '';

  function sessionReasonMessage(reason) {
    switch (reason) {
      case 'session_not_found':
      case 'session_expired':
        return 'Your play session has ended. Please scan the venue QR code again to keep playing.';
      case 'suspended':
        return 'Cheza Social is temporarily unavailable at this venue. Please speak to the team.';
      case 'not_activated':
        return 'Cheza Social has not been activated at this venue yet.';
      case 'expired':
        return "This venue's Cheza Social subscription has expired. Please speak to the team.";
      default:
        return 'We could not verify your play session. Please scan the venue QR code again.';
    }
  }

  async function checkSession() {
    sessionChecked = false;
    sessionValid = false;
    sessionError = '';

    // Demo mode: skip validation entirely
    if (demoMode) {
      sessionValid = true;
      sessionChecked = true;
      return;
    }

    if (!sessionToken) {
      sessionError = 'Please scan the venue QR code to start a play session.';
      sessionChecked = true;
      return;
    }

    try {
      const { data, error } = await supabase.rpc(
        'cs_validate_player_session',
        { p_session_token: sessionToken }
      );

      if (error) {
        console.error('Session validation error:', error);
        sessionError = 'We could not verify your play session. Please scan the venue QR code again.';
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
      console.error('Unexpected session validation error:', err);
      sessionError = 'We could not verify your play session. Please scan the venue QR code again.';
      sessionChecked = true;
    }
  }

  async function recordBetweenUsStart() {
    if (demoMode) return;
    if (!venueCode) return;

    const { error } = await supabase.rpc('cs_record_game_start', {
      p_venue_code: venueCode,
      p_game_name: 'Between Us'
    });

    if (error) {
      console.error('Could not record Between Us game start:', error);
    }
  }

  const categories = [
    {
      id: 'first-date',
      name: 'First Date',
      description: 'Light, curious questions for the early days — get to know each other without the awkwardness.',
      icon: '✿',
      questions: [
        'What made you smile today?',
        'What is something you are really excited about right now?',
        'What is the best meal you have had recently?',
        'What is one thing you could talk about for hours?',
        'What is a place you have been meaning to try in town?',
        'What is something you are weirdly passionate about?',
        'What is your idea of a perfect first date?',
        'What is one thing you wish more people would ask you?',
        'What is a small thing someone can do that instantly makes you like them?',
        'What is your favourite way to spend a lazy afternoon?',
        'What is a song you have had on repeat lately?',
        'What is a hobby you would love to pick up?',
        'What is something you have always wanted to learn?',
        'What is the most spontaneous thing you have done recently?',
        'What is your go-to karaoke song?',
        'What is a small win you are proud of this week?',
        'What is your favourite kind of evening — quiet, busy, or somewhere in between?',
        'What is one thing you have changed your mind about recently?',
        'What is a skill you think everyone should have?',
        'What is something you are looking forward to in the next few months?',
        'What is the best piece of advice you have ever received?',
        'What is a film or show you would recommend without hesitation?',
        'What is something you would do if you were not afraid?',
        'What is one thing that always makes you laugh?',
        'What is your favourite thing about your hometown?',
        'What is a project you are working on right now?',
        'What is a smell that instantly makes you happy?',
        'What is one thing you wish you had more time for?',
        'What is something you are proud of that you rarely mention?',
        'What is a compliment you have never forgotten?'
      ]
    },
    {
      id: 'getting-to-know-you',
      name: 'Getting to Know You',
      description: 'Discover the little things that make each other who you are.',
      icon: '✦',
      questions: [
        'What is your ideal way to spend a free day?',
        'What is one thing that always puts you in a good mood?',
        'Which place would you love to visit?',
        'What is your favourite childhood memory?',
        'Are you more of a morning person or a night person?',
        'What is one skill you would love to learn?',
        'What kind of music do you enjoy most?',
        'What is your favourite comfort food?',
        'What is something people often misunderstand about you?',
        'Would you rather live in a busy city or somewhere quiet?',
        'What is one thing you cannot leave home without?',
        'What is your dream weekend getaway?',
        'What is something you have always wanted to try?',
        'What is your favourite way to celebrate good news?',
        'What is one small thing that makes your day better?',
        'Which movie could you watch more than once?',
        'What is your favourite season of the year?',
        'What is something you are surprisingly good at?',
        'What is your favourite kind of weather?',
        'What is one thing on your bucket list?',
        'What is something that always makes you laugh?',
        'What is your favourite way to spend time with people you love?',
        'What is a habit you have that you want to change?',
        'What is one thing you have learned about yourself recently?',
        'What is a gift you have given that you were proud of?',
        'What is something you think you are good at but are shy to admit?',
        'What is a thing you would happily save up for?',
        'What is your favourite childhood game?',
        'What is one place that feels like home to you?',
        'What is a thing you want your future self to remember about today?'
      ]
    },
    {
      id: 'how-well',
      name: 'How Well Do You Know Me?',
      description: 'Make a guess, then find out how well you know your partner.',
      icon: '♡',
      questions: [
        'What is my biggest pet peeve?',
        'What food could I eat every week?',
        'What is my dream holiday destination?',
        'What is my favourite way to relax?',
        'Would I rather go out or stay in?',
        'What is one thing that makes me nervous?',
        'What is my favourite type of music?',
        'What would I buy first if I won a lot of money?',
        'What is my biggest strength?',
        'What is one thing I would never spend money on?',
        'Which household chore do I dislike most?',
        'What is my favourite time of day?',
        'What is something I am afraid of?',
        'What is my favourite kind of gift?',
        'What is one thing I always procrastinate on?',
        'Would I rather travel by road, train or plane?',
        'What is my favourite type of restaurant?',
        'What makes me feel appreciated?',
        'What is one thing I am currently working towards?',
        'What is my ideal way to spend a Sunday?',
        'What is the first thing I notice about a person?',
        'What is a compliment I would love to hear more often?',
        'What is one thing that always makes me laugh?',
        'What is a drink I would order at a bar?',
        'What is a place I would love to take you to?',
        'What is a movie I would rewatch?',
        'What is one thing I could never do, no matter how much you dared me?',
        'What is the best gift I have ever received?',
        'What is one hobby I would pick up if I had the time?',
        'What is my favourite thing about you?',
        'What is my idea of a perfect date with you?',
        'What is a small thing you do that I love?'
      ]
    },
    {
      id: 'would-you-rather',
      name: 'Couples Would You Rather',
      description: 'Choose between two options and see where you agree.',
      icon: '↔',
      questions: [
        'Would you rather take a spontaneous road trip or plan a perfect holiday?',
        'Would you rather have a fancy dinner date or a cosy movie night?',
        'Would you rather live by the beach or in the mountains?',
        'Would you rather cook together or order your favourite food?',
        'Would you rather receive a surprise gift or a handwritten letter?',
        'Would you rather travel every month or have one big annual holiday?',
        'Would you rather dance together or sing together?',
        'Would you rather have a double date or a date just for two?',
        'Would you rather spend a day with no phones or no television?',
        'Would you rather go camping or stay in a luxury hotel?',
        'Would you rather share a hobby or have separate hobbies?',
        'Would you rather watch a comedy or a thriller?',
        'Would you rather have breakfast in bed or dinner by candlelight?',
        'Would you rather explore a new city or revisit a favourite place?',
        'Would you rather be early everywhere or always just on time?',
        'Would you rather adopt a pet or grow a garden?',
        'Would you rather take photos or collect souvenirs?',
        'Would you rather have a quiet celebration or a big party?',
        'Would you rather spend money on experiences or things?',
        'Would you rather plan every detail or see where the day goes?',
        'Would you rather hold hands in public or keep it private?',
        'Would you rather get a surprise kiss on the cheek or a long hug?',
        'Would you rather dance in the rain or stargaze on a rooftop?',
        'Would you rather have a partner who is an amazing cook or an amazing dancer?',
        'Would you rather have a partner who plans every surprise or one who is full of surprises?',
        'Would you rather be the first to say "I love you" or the first to hear it?',
        'Would you rather cuddle on the couch or go out for drinks?',
        'Would you rather get flowers or chocolates?',
        'Would you rather have a slow morning with them or a busy day with them?',
        'Would you rather have a secret admirer or a bold flirt?',
        'Would you rather kiss in the rain or on a rooftop?',
        'Would you rather be serenaded or told a poem?'
      ]
    },
    {
      id: 'deep-conversations',
      name: 'Deep Conversations',
      description: 'Go beyond small talk and have a meaningful conversation.',
      icon: '◎',
      questions: [
        'What does a fulfilling life look like to you?',
        'What experience has changed the way you see the world?',
        'What does feeling understood mean to you?',
        'What is something you are learning about yourself?',
        'What quality do you value most in a friendship?',
        'When do you feel most confident?',
        'What is one belief you have changed your mind about?',
        'What does success mean to you personally?',
        'What is something you wish you had more time for?',
        'What kind of legacy would you like to leave?',
        'What makes you feel truly at peace?',
        'What is a challenge that taught you something important?',
        'What is one thing you want to be more intentional about?',
        'What does a healthy relationship look like to you?',
        'What is something you find difficult to express?',
        'What do you hope your future self will thank you for?',
        'What is one value you would never compromise?',
        'What does being supported look like to you?',
        'What is something you want to experience at least once?',
        'What is one thing you wish more people understood?',
        'What is a fear you want to work through?',
        'What does love look like in everyday life for you?',
        'What is a relationship lesson you learned the hard way?',
        'What is a small thing someone does that makes you feel safe?',
        'What is a memory that still makes you smile?',
        'What is something you want to be better at?',
        'What is a truth you have been avoiding?',
        'When do you feel most yourself?',
        'What is one thing you have learned from past relationships?',
        'What is a boundary that matters most to you?',
        'What do you need more of in your life right now?',
        'What is something you are ready to let go of?'
      ]
    },
    {
      id: 'fun-flirty',
      name: 'Fun & Flirty',
      description: 'Keep things light, playful and a little romantic.',
      icon: '♡',
      questions: [
        'What was your first impression of me?',
        'What is one thing I do that makes you smile?',
        'Who is more likely to plan a surprise date?',
        'What song reminds you of us?',
        'What would our perfect date look like?',
        'Who is more likely to start dancing in public?',
        'What is one compliment you think I deserve more often?',
        'What would be our couple nickname?',
        'Who takes longer to get ready?',
        'What is one activity we should try together?',
        'Who is more likely to get lost on a road trip?',
        'What is your favourite thing about spending time together?',
        'If we had a signature cocktail or mocktail, what would it be called?',
        'Who is more likely to laugh at the wrong moment?',
        'What would our dream home have?',
        'Who is more likely to suggest a spontaneous adventure?',
        'What is one little tradition we should start?',
        'What three words describe our dynamic?',
        'What would you choose for our next date?',
        'What is something new you would like us to experience together?',
        'What is the cheesiest thing you would do for me?',
        'What is a couple activity you have always wanted to try?',
        'What is the most romantic thing anyone has ever done for you?',
        'What is a date you would plan if money were no object?',
        'What is your favourite kind of kiss?',
        'What is something I do that you find cute?',
        'What is a compliment you would love to hear from me?',
        'What is a fun challenge we should try together?',
        'What is a song you would love to slow dance to with me?',
        'What is a thing you would do if you were sure I would say yes?',
        'What would you pick for a couples bucket list?',
        'What is the most attractive thing about me?'
      ]
    },
    {
      id: 'spicy-18',
      name: 'Spicy & Juicy',
      description: 'Bold, flirty and a little suggestive. 18+ only — play at your own comfort.',
      icon: '🌶',
      spicy: true,
      questions: [
        'What is the most attractive thing someone can do without saying a word?',
        'What is a small gesture that makes you melt?',
        'What is your idea of a perfect kiss?',
        'What is something you find unexpectedly sexy?',
        'What is a line that actually worked on you?',
        'What is the boldest thing you have ever done for love?',
        'What is your favourite kind of compliment to receive?',
        'What is a scent that instantly does something for you?',
        'What is a look that makes you weak?',
        'What is the most romantic thing you have ever done?',
        'What is something you would like more of in a relationship?',
        'What is your love language, and why?',
        'What is something that makes you feel desired?',
        'What is a memory that still makes you blush?',
        'What is the most daring thing you have ever done on a date?',
        'What is a fantasy date you would love to live out?',
        'What is something you find irresistible in a partner?',
        'What is a compliment that always gets you?',
        'What is the sexiest thing a partner has ever done for you?',
        'What is a touch that instantly relaxes you?',
        'What is a moment you felt most wanted?',
        'What is a thing you find romantic but secretly very sexy?',
        'What is something you would like to try together one day?',
        'What is a thing you would do if you were sure no one would find out?',
        'What is the most flirtatious thing you have ever said?',
        'What is a thing you find way more attractive than you should?',
        'What is a part of your personality that comes out when you are attracted to someone?',
        'What is something that makes you feel confident?',
        'What is a thing you want your partner to know without saying it?',
        'What is a kiss that you still remember?',
        'What is the boldest thing you would do if the night was perfect?',
        'What is a thing you would like to hear more often?',
        'What is a thing that makes you feel appreciated in a romantic way?',
        'What is a thing you would love to do on a date but have been too shy to ask?',
        'What is a place you would love to sneak away to with someone?',
        'What is a rule you would break for the right person?',
        'What is something that makes you feel powerful?',
        'What is a thing that makes you feel beautiful or handsome?',
        'What is the most flirtatious thing you have ever done?',
        'What is a thing you would do if you were the boldest version of yourself?'
      ]
    }
  ];

  let selectedCategory = categories[0];
  let questionCount = 10;
  let stage = 'setup';
  let questions = [];
  let questionIndex = 0;
  let playerOneAnswer = '';
  let playerTwoAnswer = '';
  let currentAnswer = '';
  let currentPlayer = 1;
  let guessAnswer = '';
  let actualAnswer = '';
  let answers = [];
  let showExitConfirm = false;
  let showSpicyConfirm = false;

  $: currentQuestion = questions[questionIndex];
  $: progress = questions.length
    ? ((questionIndex + (stage === 'reveal' ? 1 : 0)) / questions.length) * 100
    : 0;

  function shuffle(array) {
    const copy = [...array];
    for (let i = copy.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [copy[i], copy[j]] = [copy[j], copy[i]];
    }
    return copy;
  }

  function startGame() {
    // 18+ confirmation gate for the spicy category only.
    if (selectedCategory.spicy) {
      showSpicyConfirm = true;
      return;
    }
    actuallyStartGame();
  }

  function actuallyStartGame() {
    showSpicyConfirm = false;
    questions = shuffle(selectedCategory.questions).slice(0, questionCount);
    questionIndex = 0;
    playerOneAnswer = '';
    playerTwoAnswer = '';
    currentAnswer = '';
    currentPlayer = 1;
    guessAnswer = '';
    actualAnswer = '';
    answers = [];
    stage = 'player-one';

    recordBetweenUsStart();
  }

  function submitFirstAnswer() {
    if (!currentAnswer.trim()) return;

    if (selectedCategory.id === 'would-you-rather') {
      playerOneAnswer = currentAnswer;
    } else {
      playerOneAnswer = currentAnswer.trim();
    }

    currentAnswer = '';
    stage = 'handoff-two';
  }

  function submitSecondAnswer() {
    if (!currentAnswer.trim()) return;
    playerTwoAnswer = currentAnswer.trim();
    currentAnswer = '';
    stage = 'reveal';
  }

  function submitWouldYouRatherFirst() {
    if (!currentAnswer) return;
    playerOneAnswer = currentAnswer;
    currentAnswer = '';
    stage = 'handoff-two';
  }

  function submitWouldYouRatherSecond() {
    if (!currentAnswer) return;
    playerTwoAnswer = currentAnswer;
    currentAnswer = '';
    stage = 'reveal';
  }

  function nextQuestion() {
    answers = [
      ...answers,
      {
        question: currentQuestion,
        first: playerOneAnswer,
        second: playerTwoAnswer
      }
    ];

    if (questionIndex + 1 >= questions.length) {
      stage = 'finished';
    } else {
      questionIndex += 1;
      playerOneAnswer = '';
      playerTwoAnswer = '';
      currentAnswer = '';
      stage = 'player-one';
    }
  }

  function restart() {
    stage = 'setup';
    questions = [];
    answers = [];
    questionIndex = 0;
    currentAnswer = '';
    playerOneAnswer = '';
    playerTwoAnswer = '';
  }

  function chooseCategory(category) {
    selectedCategory = category;
  }

  function isWouldYouRather() {
    return selectedCategory.id === 'would-you-rather';
  }

  function isHowWell() {
    return selectedCategory.id === 'how-well';
  }

  function submitFirst() {
    if (isWouldYouRather()) {
      submitWouldYouRatherFirst();
    } else {
      submitFirstAnswer();
    }
  }

  function submitSecond() {
    if (isWouldYouRather()) {
      submitWouldYouRatherSecond();
    } else {
      submitSecondAnswer();
    }
  }

  onMount(() => {
    checkSession();
  });
</script>

<svelte:head>
  <title>Between Us | Cheza Social</title>
  <meta name="description" content="A little game for two. Get to know each other, laugh and connect." />
</svelte:head>

<div class="game-shell">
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
    {#if demoMode}
      <div class="demo-banner">
        <strong>DEMO</strong> — this is what your guests see.
        <a href="https://chezasocial.github.io/cheza-social-business/#pricing" target="_blank" rel="noopener noreferrer">Add this to your venue ↗</a>
      </div>
    {/if}

    <div class="game-top">
      <a href="/" class="back-link">← Cheza Social</a>
      {#if stage !== 'setup' && stage !== 'finished'}
        <button class="exit-link" onclick={() => showExitConfirm = true}>Exit game</button>
      {/if}
    </div>

    {#if stage === 'setup'}
      <section class="intro">
        <p class="eyebrow">A GAME FOR TWO</p>
        <h1>Between <span>Us.</span></h1>
        <p class="intro-copy">A little game to get closer, share a laugh and discover something new about each other.</p>
      </section>

      <section class="setup-section">
        <div class="section-heading">
          <span class="step-number">01</span>
          <div>
            <h2>Choose your conversation</h2>
            <p>Pick the mood for your time together.</p>
          </div>
        </div>

        <div class="category-grid">
          {#each categories as category}
            <button
              class:active={selectedCategory.id === category.id}
              class="category-card"
              onclick={() => chooseCategory(category)}
            >
              <span class="category-icon">{category.icon}</span>
              {#if category.spicy}
                <span class="spicy-badge">18+</span>
              {/if}
              <span class="category-name">{category.name}</span>
              <span class="category-description">{category.description}</span>
              <span class="category-check">{selectedCategory.id === category.id ? '✓' : '+'}</span>
            </button>
          {/each}
        </div>
      </section>

      <section class="setup-section length-section">
        <div class="section-heading">
          <span class="step-number">02</span>
          <div>
            <h2>How long are we playing?</h2>
            <p>Choose how many questions you want.</p>
          </div>
        </div>

        <div class="length-options">
          {#each [5, 10, 20] as count}
            <button
              class:active={questionCount === count}
              class="length-option"
              onclick={() => questionCount = count}
            >
              <strong>{count}</strong>
              <span>Questions</span>
            </button>
          {/each}
        </div>
      </section>

      <div class="selected-summary">
        <div>
          <span class="summary-label">YOUR SESSION</span>
          <strong>{selectedCategory.name}{#if selectedCategory.spicy} <span class="summary-spicy">18+</span>{/if}</strong>
          <p>{questionCount} questions · 2 players · 1 phone</p>
        </div>
        <button class="primary-button" onclick={startGame}>Let's play <span>→</span></button>
      </div>

      <p class="setup-note">No scores. No pressure. Just the two of you.</p>

    {:else if stage === 'player-one' || stage === 'player-two'}
      <div class="play-header">
        <div>
          <p class="eyebrow">{selectedCategory.name}{#if selectedCategory.spicy} · 18+{/if}</p>
          <h1>Question <span>{questionIndex + 1}</span> of {questions.length}</h1>
        </div>
        <div class="progress-count">{questionIndex + 1}/{questions.length}</div>
      </div>

      <div class="progress-track"><div class="progress-fill" style={`width: ${progress}%`}></div></div>

      <section class="question-area">
        <div class="turn-label">
          <span class="turn-dot"></span>
          PLAYER {stage === 'player-one' ? 'ONE' : 'TWO'}'S TURN
        </div>
        <h2>{currentQuestion}</h2>

        {#if isWouldYouRather()}
          <p class="answer-hint">Choose the option you would prefer.</p>
          <div class="choice-options">
            <button class:chosen={currentAnswer === 'A'} onclick={() => currentAnswer = 'A'}>
              <span>A</span>
              <strong>{currentQuestion.split(' or ')[0].replace('Would you rather ', '')}</strong>
            </button>
            <button class:chosen={currentAnswer === 'B'} onclick={() => currentAnswer = 'B'}>
              <span>B</span>
              <strong>{currentQuestion.split(' or ')[1]?.replace('?', '')}</strong>
            </button>
          </div>
        {:else}
          {#if isHowWell() && stage === 'player-one'}
            <p class="answer-hint">Player One: guess what Player Two would say.</p>
          {:else if isHowWell() && stage === 'player-two'}
            <p class="answer-hint">Player Two: enter your actual answer. Keep it private!</p>
          {:else}
            <p class="answer-hint">Share your answer below. Be as brief or detailed as you like.</p>
          {/if}
          <textarea
            bind:value={currentAnswer}
            placeholder={isHowWell() && stage === 'player-one' ? 'Your guess...' : 'Type your answer here...'}
            rows="4"
          ></textarea>
        {/if}

        <button class="primary-button submit-button" disabled={!currentAnswer.trim()} onclick={stage === 'player-one' ? submitFirst : submitSecond}>
          Submit answer <span>→</span>
        </button>
      </section>

      <p class="privacy-note">♡ Your answer stays hidden until both players have answered.</p>

    {:else if stage === 'handoff-two'}
      <section class="handoff-screen">
        <div class="handoff-icon">↗</div>
        <p class="eyebrow">PASS THE PHONE</p>
        <h1>Player Two,<br /><span>you're up.</span></h1>
        <p>Player One has answered. Take the phone and answer the same question without looking at their response.</p>
        <div class="handoff-question">
          <span>YOUR QUESTION</span>
          <strong>{currentQuestion}</strong>
        </div>
        <button class="primary-button" onclick={() => stage = 'player-two'}>I'm ready <span>→</span></button>
      </section>

    {:else if stage === 'reveal'}
      <section class="reveal-screen">
        <p class="eyebrow">THE REVEAL</p>
        <h1>Let's see <span>what you said.</span></h1>
        <p class="reveal-question">{currentQuestion}</p>

        <div class="answer-comparison">
          <div class="answer-card">
            <span>PLAYER ONE</span>
            <p>{playerOneAnswer}</p>
          </div>
          <div class="answer-card">
            <span>PLAYER TWO</span>
            <p>{playerTwoAnswer}</p>
          </div>
        </div>

        {#if isWouldYouRather()}
          <div class="match-message">
            {#if playerOneAnswer === playerTwoAnswer}
              <strong>You're on the same page!</strong>
              <p>You both chose option {playerOneAnswer}.</p>
            {:else}
              <strong>Different choices!</strong>
              <p>That's what makes the conversation interesting.</p>
            {/if}
          </div>
        {:else if isHowWell()}
          <div class="match-message">
            <strong>How close was the guess?</strong>
            <p>Player One guessed Player Two's answer. Talk about how close you got!</p>
          </div>
        {:else}
          <div class="match-message">
            <strong>Two perspectives, one conversation.</strong>
            <p>Take a moment to talk about your answers before moving on.</p>
          </div>
        {/if}

        <button class="primary-button next-button" onclick={nextQuestion}>
          {questionIndex + 1 === questions.length ? 'See your session' : 'Next question'} <span>→</span>
        </button>
      </section>

    {:else if stage === 'finished'}
      <section class="finished-screen">
        <div class="finish-icon">♡</div>
        <p class="eyebrow">THAT'S BETWEEN YOU</p>
        <h1>Good conversations<br /><span>make good memories.</span></h1>
        <p class="finish-copy">You made it through {answers.length} questions together. Hopefully you learned something new, laughed a little, or started a conversation worth continuing.</p>

        <div class="finish-summary">
          <div><strong>{answers.length}</strong><span>Questions</span></div>
          <div><strong>2</strong><span>Players</span></div>
          <div><strong>{selectedCategory.name}</strong><span>Category</span></div>
        </div>

        <div class="recap-list">
          <h3>Your conversation recap</h3>
          {#each answers as answer, i}
            <div class="recap-item">
              <span>{String(i + 1).padStart(2, '0')}</span>
              <p>{answer.question}</p>
            </div>
          {/each}
        </div>

        <button class="primary-button" onclick={startGame}>Play another round <span>↻</span></button>
        <button class="secondary-button" onclick={restart}>Back to game setup</button>
      </section>
    {/if}

    {#if showExitConfirm}
      <div class="modal-backdrop">
        <div class="exit-modal">
          <p class="eyebrow">LEAVE GAME?</p>
          <h2>End this session?</h2>
          <p>Your current progress will be lost.</p>
          <div class="modal-actions">
            <button class="secondary-button" onclick={() => showExitConfirm = false}>Keep playing</button>
            <button class="primary-button" onclick={() => { showExitConfirm = false; restart(); }}>Exit game</button>
          </div>
        </div>
      </div>
    {/if}

    {#if showSpicyConfirm}
      <div class="modal-backdrop">
        <div class="exit-modal spicy-modal">
          <p class="eyebrow">18+ CONTENT</p>
          <h2>Just checking.</h2>
          <p>
            You've selected <strong>Spicy &amp; Juicy</strong> — a set of bold, flirty and suggestive
            questions intended for adults. Only continue if both players are 18 or over and
            comfortable with the tone.
          </p>
          <div class="modal-actions">
            <button class="secondary-button" onclick={() => showSpicyConfirm = false}>Go back</button>
            <button class="primary-button" onclick={actuallyStartGame}>I'm 18+ · Start</button>
          </div>
        </div>
      </div>
    {/if}
  {/if}
</div>

<style>
  :global(body) {
    background: #F7F5F0;
    color: #252820;
  }

  .game-shell {
    width: min(100% - 40px, 900px);
    margin: 0 auto;
    padding: 32px 0 80px;
    min-height: 75vh;
  }

  .game-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 55px;
  }

  .back-link, .exit-link {
    color: #737B5A;
    text-decoration: none;
    font-size: 13px;
    font-weight: 600;
  }

  .exit-link {
    background: none;
    border: none;
    cursor: pointer;
    font: inherit;
  }

  .intro {
    max-width: 650px;
    margin-bottom: 65px;
  }

  .eyebrow {
    color: #B96D4E;
    font-size: 10px;
    letter-spacing: 2.5px;
    font-weight: 800;
    margin: 0 0 16px;
  }

  h1 {
    font-family: Georgia, serif;
    font-size: clamp(44px, 8vw, 76px);
    line-height: 1.02;
    letter-spacing: -2.5px;
    font-weight: 400;
    margin: 0;
  }

  h1 span {
    color: #737B5A;
    font-style: italic;
  }

  .intro-copy {
    max-width: 450px;
    font-size: 16px;
    line-height: 1.8;
    color: #73766D;
    margin-top: 22px;
  }

  .setup-section {
    margin-bottom: 55px;
  }

  .section-heading {
    display: flex;
    gap: 18px;
    align-items: flex-start;
    margin-bottom: 24px;
  }

  .step-number {
    color: #B96D4E;
    font-family: Georgia, serif;
    font-size: 23px;
  }

  .section-heading h2 {
    font-family: Georgia, serif;
    font-weight: 400;
    font-size: 25px;
    margin: 0 0 6px;
  }

  .section-heading p {
    color: #85877F;
    font-size: 13px;
    margin: 0;
  }

  .category-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 12px;
  }

  .category-card {
    text-align: left;
    position: relative;
    min-height: 150px;
    padding: 21px;
    background: #fff;
    border: 1px solid #E9E6DE;
    border-radius: 5px;
    cursor: pointer;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    transition: .2s;
  }

  .category-card.active {
    border-color: #737B5A;
    background: #F0F1E9;
  }

  .category-icon {
    color: #B96D4E;
    font-size: 23px;
    margin-bottom: 13px;
  }

  .category-name {
    font-family: Georgia, serif;
    font-size: 19px;
    margin-bottom: 7px;
  }

  .category-description {
    color: #81837A;
    font-size: 12px;
    line-height: 1.5;
    max-width: 90%;
  }

  .category-check {
    position: absolute;
    top: 18px;
    right: 18px;
    color: #737B5A;
    font-size: 18px;
  }

  .spicy-badge {
    position: absolute;
    top: 18px;
    right: 40px;
    background: #B96D4E;
    color: white;
    font-size: 9px;
    font-weight: 800;
    letter-spacing: 1px;
    padding: 4px 8px;
    border-radius: 3px;
  }

  .length-options {
    display: flex;
    gap: 12px;
  }

  .length-option {
    flex: 1;
    padding: 18px;
    background: white;
    border: 1px solid #E9E6DE;
    border-radius: 5px;
    cursor: pointer;
    color: #252820;
    display: flex;
    flex-direction: column;
    gap: 5px;
    align-items: center;
  }

  .length-option.active {
    border-color: #737B5A;
    background: #F0F1E9;
  }

  .length-option strong {
    font-family: Georgia, serif;
    font-size: 30px;
    font-weight: 400;
  }

  .length-option span {
    color: #85877F;
    font-size: 11px;
  }

  .selected-summary {
    background: #EDEBE2;
    padding: 25px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
  }

  .summary-label {
    display: block;
    color: #85877F;
    font-size: 9px;
    letter-spacing: 2px;
    margin-bottom: 8px;
  }

  .selected-summary strong {
    font-family: Georgia, serif;
    font-size: 21px;
    font-weight: 400;
  }

  .summary-spicy {
    display: inline-block;
    font-family: inherit;
    font-size: 10px;
    font-weight: 800;
    background: #B96D4E;
    color: white;
    padding: 3px 7px;
    border-radius: 3px;
    vertical-align: middle;
    letter-spacing: 1px;
    margin-left: 4px;
  }

  .selected-summary p {
    font-size: 12px;
    color: #85877F;
    margin: 6px 0 0;
  }

  .primary-button {
    background: #737B5A;
    color: white;
    border: 1px solid #737B5A;
    border-radius: 3px;
    padding: 15px 22px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
    transition: .2s;
  }

  .primary-button:hover {
    background: #5F6749;
  }

  .primary-button:disabled {
    opacity: .4;
    cursor: not-allowed;
  }

  .primary-button span {
    margin-left: 14px;
  }

  .setup-note {
    text-align: center;
    color: #9A9B93;
    font-size: 12px;
    margin-top: 22px;
  }

  .play-header {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    margin-bottom: 20px;
  }

  .play-header h1 {
    font-size: clamp(35px, 6vw, 52px);
  }

  .play-header .eyebrow {
    margin-bottom: 12px;
  }

  .progress-count {
    color: #737B5A;
    font-size: 13px;
    font-weight: 700;
  }

  .progress-track {
    height: 4px;
    background: #E6E3DA;
    margin-bottom: 65px;
  }

  .progress-fill {
    height: 100%;
    background: #737B5A;
    transition: width .3s;
  }

  .question-area {
    max-width: 650px;
    margin: 0 auto;
  }

  .turn-label {
    color: #B96D4E;
    letter-spacing: 2px;
    font-size: 10px;
    font-weight: 800;
    margin-bottom: 25px;
  }

  .turn-dot {
    display: inline-block;
    width: 7px;
    height: 7px;
    background: #B96D4E;
    border-radius: 50%;
    margin-right: 8px;
  }

  .question-area h2 {
    font-family: Georgia, serif;
    font-size: clamp(28px, 5vw, 43px);
    font-weight: 400;
    line-height: 1.25;
    margin: 0 0 17px;
  }

  .answer-hint {
    color: #85877F;
    font-size: 13px;
    line-height: 1.6;
    margin-bottom: 22px;
  }

  textarea {
    display: block;
    width: 100%;
    box-sizing: border-box;
    background: white;
    border: 1px solid #E5E2D9;
    border-radius: 4px;
    padding: 18px;
    font: inherit;
    font-size: 14px;
    resize: vertical;
    color: #252820;
    outline: none;
  }

  textarea:focus {
    border-color: #737B5A;
  }

  .submit-button {
    margin-top: 20px;
    width: 100%;
  }

  .privacy-note {
    text-align: center;
    color: #9A9B93;
    font-size: 11px;
    margin-top: 28px;
  }

  .choice-options {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .choice-options button {
    text-align: left;
    background: white;
    border: 1px solid #E5E2D9;
    padding: 20px;
    min-height: 120px;
    cursor: pointer;
    border-radius: 4px;
    color: #252820;
  }

  .choice-options button.chosen {
    border: 2px solid #737B5A;
    background: #F0F1E9;
  }

  .choice-options button span {
    display: block;
    color: #B96D4E;
    font-size: 11px;
    font-weight: 800;
    margin-bottom: 14px;
  }

  .choice-options button strong {
    font-family: Georgia, serif;
    font-size: 17px;
    font-weight: 400;
    line-height: 1.4;
  }

  .handoff-screen, .reveal-screen, .finished-screen {
    max-width: 650px;
    margin: 0 auto;
    padding-top: 30px;
  }

  .handoff-icon, .finish-icon {
    font-size: 42px;
    color: #B96D4E;
    margin-bottom: 35px;
  }

  .handoff-screen h1, .reveal-screen h1, .finished-screen h1 {
    font-size: clamp(42px, 7vw, 65px);
  }

  .handoff-screen > p:not(.eyebrow) {
    max-width: 480px;
    color: #85877F;
    font-size: 14px;
    line-height: 1.8;
    margin: 22px 0 30px;
  }

  .handoff-question {
    background: #EDEBE2;
    padding: 22px;
    margin-bottom: 25px;
  }

  .handoff-question span, .answer-card span {
    display: block;
    font-size: 9px;
    letter-spacing: 2px;
    color: #85877F;
    margin-bottom: 12px;
    font-weight: 800;
  }

  .handoff-question strong {
    font-family: Georgia, serif;
    font-size: 20px;
    font-weight: 400;
    line-height: 1.5;
  }

  .reveal-screen > h1 {
    font-size: clamp(40px, 7vw, 60px);
  }

  .reveal-question {
    font-family: Georgia, serif;
    font-size: 21px;
    line-height: 1.5;
    margin: 25px 0;
  }

  .answer-comparison {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }

  .answer-card {
    background: white;
    border: 1px solid #E9E6DE;
    padding: 20px;
    min-height: 120px;
  }

  .answer-card p {
    font-family: Georgia, serif;
    font-size: 17px;
    line-height: 1.5;
    overflow-wrap: anywhere;
  }

  .match-message {
    background: #EDEBE2;
    padding: 20px;
    margin-top: 18px;
  }

  .match-message strong {
    font-family: Georgia, serif;
    font-size: 19px;
    font-weight: 400;
  }

  .match-message p {
    color: #777A70;
    font-size: 12px;
    line-height: 1.6;
    margin-bottom: 0;
  }

  .next-button {
    width: 100%;
    margin-top: 25px;
  }

  .finish-icon {
    font-size: 50px;
  }

  .finished-screen h1 {
    font-size: clamp(40px, 7vw, 60px);
  }

  .finish-copy {
    color: #85877F;
    font-size: 14px;
    line-height: 1.8;
    max-width: 520px;
    margin: 22px 0 30px;
  }

  .finish-summary {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    background: #EDEBE2;
    padding: 22px 12px;
    margin-bottom: 35px;
    gap: 10px;
  }

  .finish-summary div {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 7px;
    text-align: center;
    min-width: 0;
  }

  .finish-summary strong {
    font-family: Georgia, serif;
    font-size: 25px;
    font-weight: 400;
    overflow-wrap: anywhere;
  }

  .finish-summary span {
    color: #85877F;
    font-size: 10px;
  }

  .recap-list {
    margin-bottom: 30px;
  }

  .recap-list h3 {
    font-family: Georgia, serif;
    font-weight: 400;
    font-size: 22px;
    margin-bottom: 15px;
  }

  .recap-item {
    display: flex;
    gap: 16px;
    padding: 14px 0;
    border-bottom: 1px solid #E5E2D9;
    align-items: flex-start;
  }

  .recap-item span {
    color: #B96D4E;
    font-size: 11px;
    padding-top: 3px;
  }

  .recap-item p {
    margin: 0;
    font-size: 13px;
    line-height: 1.6;
  }

  .secondary-button {
    background: transparent;
    color: #737B5A;
    border: 1px solid #BFC3B1;
    border-radius: 3px;
    padding: 14px 20px;
    font-size: 12px;
    font-weight: 700;
    cursor: pointer;
  }

  .finished-screen > .secondary-button {
    display: block;
    width: 100%;
    margin-top: 12px;
  }

  .modal-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(30, 32, 27, .55);
    display: grid;
    place-items: center;
    padding: 20px;
    z-index: 1000;
  }

  .exit-modal {
    background: #F7F5F0;
    padding: 35px;
    width: min(100%, 400px);
  }

  .exit-modal h2 {
    font-family: Georgia, serif;
    font-weight: 400;
    font-size: 30px;
    margin: 0 0 10px;
  }

  .exit-modal > p:not(.eyebrow) {
    color: #85877F;
    font-size: 13px;
    margin-bottom: 25px;
    line-height: 1.6;
  }

  .spicy-modal {
    width: min(100%, 460px);
  }

  .spicy-modal .eyebrow {
    color: #B96D4E;
  }

  .modal-actions {
    display: flex;
    gap: 10px;
  }

  .modal-actions button {
    flex: 1;
  }

  /* SESSION GATE */
  .session-gate {
    max-width: 520px;
    margin: 40px auto;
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
    max-width: 900px;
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
    .game-shell {
      width: min(100% - 30px, 900px);
      padding-top: 22px;
    }

    .game-top {
      margin-bottom: 40px;
    }

    .intro {
      margin-bottom: 45px;
    }

    .category-grid {
      grid-template-columns: 1fr;
    }

    .category-card {
      min-height: 125px;
    }

    .selected-summary {
      align-items: stretch;
      flex-direction: column;
    }

    .selected-summary .primary-button {
      width: 100%;
    }

    .progress-track {
      margin-bottom: 45px;
    }

    .answer-comparison {
      grid-template-columns: 1fr;
    }

    .finish-summary {
      padding: 18px 8px;
    }

    .finish-summary strong {
      font-size: 20px;
    }

    .modal-actions {
      flex-direction: column;
    }
  }
</style>