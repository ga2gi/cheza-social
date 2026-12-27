<script>
  import { onMount } from 'svelte';
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseClient.js';

  const venueCode = page.url.searchParams.get('venue') || '';
  const sessionToken = page.url.searchParams.get('session') || '';
  const demoMode = page.url.searchParams.get('demo') === '1';

  // ── SESSION GATE (additive only; existing flow untouched) ──
  // Plain `let` — this file is in legacy (non-runes) mode because the
  // existing component uses `$:` reactive statements. Legacy Svelte
  // still tracks plain `let` assignments for reactivity in the template,
  // so these three variables update the UI correctly when flipped in
  // checkSession().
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

  async function recordWordScrambleStart() {
    if (demoMode) return;
    if (!venueCode) return;

    const { error } = await supabase.rpc('cs_record_game_start', {
      p_venue_code: venueCode,
      p_game_name: 'Word Scramble'
    });

    if (error) {
      console.error('Could not record Word Scramble game start:', error);
    }
  }

  // Each entry: [WORD, clue, difficulty]
  const wordBanks = {
    Universal: {
      'Everyday Words': [
        // ── EASY (5–7 letters) ──
        ['WINDOW', 'It has panes but feels no pain', 'easy'],
        ['GARDEN', 'Where you dig your spare time', 'easy'],
        ['POCKET', 'A tiny cave in your clothes', 'easy'],
        ['MIRROR', 'It always agrees with you', 'easy'],
        ['PILLOW', 'A soft landing for your thoughts', 'easy'],
        ['KETTLE', 'It sings when it gets hot', 'easy'],
        ['CANDLE', 'It gets shorter the longer it works', 'easy'],
        ['LADDER', 'A staircase for spiders', 'easy'],
        ['SPOON', 'A tiny shovel for soup', 'easy'],
        ['TOWEL', "The beach's biggest fan", 'easy'],
        ['BRUSH', 'A tiny broom for your hair', 'easy'],
        ['STAMP', 'A sticker that travels the world', 'easy'],
        ['CLOCK', "It's always right, even when you're not", 'easy'],
        ['COOKIE', "A small, delicious lie about 'just one'", 'easy'],
        ['PUDDLE', 'A tiny lake that appears after rain', 'easy'],
        ['SOCKET', 'Where the plug goes to recharge', 'easy'],

        // ── MEDIUM (7–9 letters, trickier) ──
        ['UMBRELLA', "It takes a shower so you don't", 'medium'],
        ['CALENDAR', "It knows what day it is so you don't have to", 'medium'],
        ['BACKPACK', 'A turtle shell for students', 'medium'],
        ['KEYBOARD', 'Home to a lot of clacking', 'medium'],
        ['SUITCASE', 'A wardrobe with wheels', 'medium'],
        ['CURTAIN', 'A door for light', 'medium'],
        ['DOORBELL', 'A button that announces visitors', 'medium'],
        ['MAILBOX', 'Where paper letters go to sleep', 'medium'],
        ['SCISSORS', 'Twins that bite things apart', 'medium'],
        ['NOTEBOOK', 'A paper memory', 'medium'],
        ['BATHROOM', 'The room with the porcelain throne', 'medium'],
        ['ALPHABET', '26 letters in a row, no queue-jumping', 'medium'],
        ['STAIRCASE', 'A mountain in your house', 'medium'],
        ['SPAGHETTI', 'A plate of edible shoelaces', 'medium'],
        ['BOOKSHELF', 'Where stories stand to attention', 'medium'],
        ['TOOTHPASTE', "The minty stuff that guards your smile", 'medium'],

        // ── HARD (11–16 letters, tricky) ──
        ['IMAGINATION', 'The workshop in your head', 'hard'],
        ['CELEBRATION', 'A party with a capital P', 'hard'],
        ['ARCHITECTURE', 'The art of making buildings stand up', 'hard'],
        ['DOCUMENTARY', 'A movie that forgot its fiction', 'hard'],
        ['EXPLORATION', 'The act of getting lost on purpose', 'hard'],
        ['CHOREOGRAPHY', 'Dance moves with a roadmap', 'hard'],
        ['REFRIGERATOR', 'The cold box that never forgets leftovers', 'hard'],
        ['PROCRASTINATION', 'The art of doing it tomorrow', 'hard'],
        ['CONSTELLATION', 'Connect-the-dots in the night sky', 'hard'],
        ['COMMUNICATION', 'Talking, but fancier', 'hard'],
        ['THUNDERSTORM', 'The sky throwing a tantrum', 'hard'],
        ['PHOTOGRAPHY', 'Painting with light', 'hard'],
        ['INDEPENDENCE', 'Doing it yourself, loudly', 'hard'],
        ['ENVIRONMENT', 'The world you borrow from your kids', 'hard'],
        ['NEIGHBOURHOOD', "Your street's extended family", 'hard'],
        ['RESPONSIBILITY', 'The grown-up word for "chores"', 'hard'],
        ['MISUNDERSTANDING', 'A conversation that took a wrong turn', 'hard'],
        ['EXTRAORDINARY', 'Not your average Tuesday', 'hard'],
        ['UNPREDICTABLE', 'The weather forecast\'s favourite word', 'hard'],
        ['CATASTROPHE', 'A very dramatic oops', 'hard'],
        ['PERSEVERANCE', 'Trying again, and again, and again', 'hard'],
        ['ACCOMPLISHMENT', 'The feeling after the to-do list is done', 'hard']
      ],
      'Food & Drinks': [
        // ── EASY ──
        ['PIZZA', 'A pie that decided to be a meal', 'easy'],
        ['BREAD', 'The original toast-to-be', 'easy'],
        ['MANGO', 'A tropical fruit with a sunny attitude', 'easy'],
        ['COFFEE', 'A warm hug in a mug', 'easy'],
        ['BURGER', 'A sandwich that got promoted', 'easy'],
        ['BANANA', 'A fruit with its own carrying case', 'easy'],
        ['BUTTER', 'It makes toast worth the trouble', 'easy'],
        ['CHEESE', "Milk's greatest achievement", 'easy'],
        ['TOMATO', 'A fruit pretending to be a vegetable', 'easy'],
        ['GARLIC', 'The vampire repellent that doubles as seasoning', 'easy'],
        ['NOODLE', 'A wiggly little food', 'easy'],
        ['PEPPER', 'The spice that makes you sneeze', 'easy'],
        ['ONION', 'A vegetable that makes you cry', 'easy'],
        ['HONEY', "The bees' greatest hit", 'easy'],
        ['SUGAR', 'The reason dessert exists', 'easy'],

        // ── MEDIUM ──
        ['PANCAKE', 'A flat breakfast treat that flips', 'medium'],
        ['AVOCADO', 'A green fruit that made toast famous', 'medium'],
        ['LASAGNA', 'An Italian dish made with layers of pasta', 'medium'],
        ['YOGHURT', 'Milk that went sour, proudly', 'medium'],
        ['BISCUIT', "A cookie's British cousin", 'medium'],
        ['CUSTARD', 'The yellow river that follows dessert', 'medium'],
        ['MUSTARD', 'The yellow that bites back', 'medium'],
        ['SAUSAGE', 'A mystery wrapped in a casing', 'medium'],
        ['PINEAPPLE', 'A fruit that fights back with a crown', 'medium'],
        ['CINNAMON', 'The spice that smells like breakfast', 'medium'],
        ['DUMPLING', 'A little dough parcel of joy', 'medium'],
        ['BAGUETTE', 'A loaf that could double as a sword', 'medium'],
        ['LEMONADE', 'A drink that makes lemons proud', 'medium'],
        ['ICE CREAM', 'A cold treat that melts your worries', 'medium'],
        ['CHOCOLATE', 'A sweet that has its own holiday', 'medium'],

        // ── HARD ──
        ['CHEESECAKE', "A cake that can't decide between dessert and cheese board", 'hard'],
        ['CAULIFLOWER', 'A vegetable that looks like a tiny brain', 'hard'],
        ['MARSHMALLOW', 'A cloud that decided to be candy', 'hard'],
        ['POMEGRANATE', 'A fruit packed with tiny jewels', 'hard'],
        ['BUTTERSCOTCH', 'Butter and sugar in a sticky alliance', 'hard'],
        ['WATERMELON', "A fruit that's mostly water but all summer", 'hard'],
        ['CARBOHYDRATE', "The fancy word for 'pasta'", 'hard'],
        ['MOZZARELLA', 'The cheese that stretches for pizza', 'hard'],
        ['PEPPERMINT', 'A flavour that tastes like Christmas', 'hard'],
        ['STRAWBERRY', 'A berry with its own hat', 'hard'],
        ['VEGETARIAN', 'Someone who skips the steak', 'hard'],
        ['CANTALOUPE', 'A melon with a crown of seeds', 'hard'],
        ['DESSERTSPOON', "A spoon that's late to dinner", 'hard'],
        ['BROCCOLI', 'A tiny tree you can eat', 'hard'],
        ['ASPARAGUS', 'The vegetable that makes your pee smell funny', 'hard'],
        ['MACARONI', 'Pasta that got the cheese treatment', 'hard'],
        ['RESTAURANT', 'Where someone else does the cooking', 'hard'],
        ['INGREDIENT', "One line on the recipe's shopping list", 'hard'],
        ['MEDITERRANEAN', 'A diet with a sea named after it', 'hard'],
        ['APPETIZER', 'The warm-up act before the main course', 'hard']
      ],
      'Travel & Places': [
        // ── EASY ──
        ['BEACH', 'A sandy place beside the sea', 'easy'],
        ['HOTEL', 'A place where travellers stay', 'easy'],
        ['TRAIN', 'Transport that travels on railway tracks', 'easy'],
        ['ISLAND', 'Land surrounded by water', 'easy'],
        ['TICKET', "A piece of paper that says 'go'", 'easy'],
        ['MAP', "A flat picture of 'somewhere'", 'easy'],
        ['ROAD', 'A long ribbon for cars', 'easy'],
        ['BOAT', 'A floating vehicle', 'easy'],
        ['TOWN', 'A small city with big opinions', 'easy'],
        ['PARK', 'A green room with no walls', 'easy'],
        ['LAKE', 'A big puddle with ambition', 'easy'],
        ['TENT', 'A house that folds up', 'easy'],

        // ── MEDIUM ──
        ['AIRPORT', 'Where planes take off and land', 'medium'],
        ['MOUNTAIN', 'A very high natural landform', 'medium'],
        ['PASSPORT', 'An important travel document', 'medium'],
        ['LUGGAGE', 'Bags you take on a trip', 'medium'],
        ['COUNTRY', 'A place with its own flag and anthem', 'medium'],
        ['VILLAGE', "A town's quieter sibling", 'medium'],
        ['HARBOUR', 'Where boats go to sleep', 'medium'],
        ['RAILWAY', 'A road with a strict opinion about wheels', 'medium'],
        ['JOURNEY', 'A trip with a story attached', 'medium'],
        ['COMPASS', 'A needle that argues with your sense of direction', 'medium'],
        ['SOUVENIR', "A tiny thing that says 'I went there'", 'medium'],
        ['POSTCARD', 'A paper postcard that travels', 'medium'],
        ['BACKPACK', 'A turtle shell for students', 'medium'],

        // ── HARD ──
        ['DESTINATION', "The place you're travelling to", 'hard'],
        ['ARCHITECTURE', 'The design of buildings', 'hard'],
        ['EXPLORATION', 'The act of discovering new places', 'hard'],
        ['INTERNATIONAL', 'A flight that needs your passport', 'hard'],
        ['ACCOMMODATION', "A fancy word for 'somewhere to sleep'", 'hard'],
        ['METROPOLIS', 'A city with a lot of opinions', 'hard'],
        ['RESERVATION', 'A booking that keeps your spot', 'hard'],
        ['ARCHIPELAGO', 'A group of islands holding hands', 'hard'],
        ['MOUNTAINEER', 'A person who argues with gravity', 'hard'],
        ['EXPEDITION', 'A journey with a mission', 'hard'],
        ['LIGHTHOUSE', 'A tall candle that guides boats', 'hard'],
        ['SIGHTSEEING', 'Tourism with a checklist', 'hard'],
        ['MEDITERRANEAN', 'A sea with a lot of history', 'hard'],
        ['CONGREGATION', 'A crowd that gathered for one reason', 'hard'],
        ['MIGRATION', 'A journey made by a whole flock', 'hard'],
        ['CONTINENT', 'A very big piece of the map', 'hard'],
        ['TOPOGRAPHY', "The map's study of bumps and dips", 'hard'],
        ['HEMISPHERE', 'Half the world, give or take', 'hard'],
        ['PILGRIMAGE', 'A journey with a purpose bigger than sightseeing', 'hard'],
        ['CARAVANSERAI', 'An ancient roadside inn for travellers', 'hard']
      ],
      'Movies & Entertainment': [
        // ── EASY ──
        ['ACTOR', 'Someone who performs in films', 'easy'],
        ['MUSIC', 'Sounds arranged in a creative way', 'easy'],
        ['DANCE', 'Moving your body to a rhythm', 'easy'],
        ['COMEDY', 'A genre designed to make you laugh', 'easy'],
        ['SCENE', 'A part of a movie', 'easy'],
        ['CINEMA', 'Another name for a movie theatre', 'easy'],
        ['SONG', 'A tune with words', 'easy'],
        ['DRAMA', 'A story with feelings', 'easy'],
        ['TICKET', 'A piece of paper that gets you in', 'easy'],
        ['STAGE', 'Where the show happens', 'easy'],
        ['NOVEL', 'A long story in a book', 'easy'],
        ['POEM', 'A story that rhymes, sometimes', 'easy'],

        // ── MEDIUM ──
        ['CONCERT', 'A live musical performance', 'medium'],
        ['DIRECTOR', 'The person who guides a film production', 'medium'],
        ['SINGING', 'Music made with your mouth', 'medium'],
        ['THEATRE', 'A place where stories are performed', 'medium'],
        ['CARTOON', 'A drawing that moves', 'medium'],
        ['FESTIVAL', 'A celebration with a schedule', 'medium'],
        ['BACKSTAGE', "The part of the theatre you don't see", 'medium'],
        ['AUDIENCE', 'The people watching', 'medium'],
        ['CONFETTI', 'Tiny paper celebrations', 'medium'],
        ['FIREWORKS', "The sky's biggest applause", 'medium'],
        ['MAGICIAN', 'Someone who lies with skill', 'medium'],
        ['COMEDIAN', 'A professional laugh-maker', 'medium'],
        ['TRAGEDY', 'A story that ends badly', 'medium'],
        ['ORCHESTRA', 'A musical team with a conductor', 'medium'],

        // ── HARD ──
        ['SOUNDTRACK', 'The music used in a movie', 'hard'],
        ['BLOCKBUSTER', 'A very successful movie', 'hard'],
        ['CHOREOGRAPHY', 'The arrangement of dance movements', 'hard'],
        ['DOCUMENTARY', 'A film about real people or events', 'hard'],
        ['CINEMATOGRAPHY', 'The art of making movies look good', 'hard'],
        ['PERFORMANCE', 'The act of being on stage', 'hard'],
        ['SCREENPLAY', 'A script with directions and dialogue', 'hard'],
        ['ENTERTAINMENT', 'The business of making you smile', 'hard'],
        ['PRODUCTION', 'The behind-the-scenes machine', 'hard'],
        ['INSTRUMENT', 'A tool that makes music', 'hard'],
        ['IMPROVISATION', 'Making it up as you go', 'hard'],
        ['SILHOUETTE', 'A shadow that got fancy', 'hard'],
        ['PROTAGONIST', 'The one the story follows', 'hard'],
        ['ANTAGONIST', "The one who gets in the protagonist's way", 'hard'],
        ['SEQUEL', 'The story that came after the first', 'hard'],
        ['MONOLOGUE', "A speech with only one speaker's voice", 'hard'],
        ['REHEARSAL', 'Practice before the big night', 'hard'],
        ['PHONOGRAPH', 'A machine that played music from a disc', 'hard'],
        ['INTERMISSION', 'The pause that lets you stretch', 'hard'],
        ['ENCORE', "The crowd's favourite word", 'hard']
      ],
      'Nature & Animals': [
        // ── EASY ──
        ['TIGER', 'A large striped wild cat', 'easy'],
        ['ZEBRA', 'An animal with black and white stripes', 'easy'],
        ['OCEAN', 'A very large body of salt water', 'easy'],
        ['EAGLE', 'A large bird of prey', 'easy'],
        ['FLOWER', 'A colourful part of a plant', 'easy'],
        ['LION', 'The king of the jungle', 'easy'],
        ['WHALE', 'A giant of the sea', 'easy'],
        ['PANDA', 'A bear that eats bamboo', 'easy'],
        ['RIVER', 'A long flow of water', 'easy'],
        ['SHARK', 'A fish with a toothy smile', 'easy'],
        ['SNAKE', 'A long animal with no legs', 'easy'],
        ['CAMEL', 'A desert animal with a hump', 'easy'],
        ['ROBIN', 'A bird with a red chest', 'easy'],
        ['CLOUD', 'A floating puff of water', 'easy'],
        ['PLANT', 'A green thing that grows', 'easy'],

        // ── MEDIUM ──
        ['DOLPHIN', 'A clever marine mammal', 'medium'],
        ['GIRAFFE', 'A very tall animal with a long neck', 'medium'],
        ['VOLCANO', 'A mountain that can erupt', 'medium'],
        ['BUTTERFLY', 'An insect with colourful wings', 'medium'],
        ['CHAMELEON', 'A reptile known for changing colour', 'medium'],
        ['PENGUIN', 'A bird in a tuxedo', 'medium'],
        ['OCTOPUS', 'A sea creature with eight arms', 'medium'],
        ['CHEETAH', 'The fastest land animal', 'medium'],
        ['LEOPARD', 'A spotted big cat', 'medium'],
        ['CROCODILE', 'A reptile with a toothy grin', 'medium'],
        ['RAINBOW', "The sky's colourful apology after rain", 'medium'],
        ['SUNFLOWER', 'A flower that follows the sun', 'medium'],
        ['GLACIER', 'A river of ice', 'medium'],
        ['MONSOON', 'A rainy season with an attitude', 'medium'],
        ['ELEPHANT', 'The biggest land animal', 'medium'],

        // ── HARD ──
        ['WILDERNESS', 'An area largely untouched by people', 'hard'],
        ['HIBERNATION', 'A long period of winter inactivity', 'hard'],
        ['PHOTOSYNTHESIS', 'How plants make food from sunlight', 'hard'],
        ['METAMORPHOSIS', "A caterpillar's big transformation", 'hard'],
        ['BIODIVERSITY', 'The variety of life in a place', 'hard'],
        ['ARCHIPELAGO', 'A group of islands holding hands', 'hard'],
        ['THUNDERSTORM', 'The sky throwing a tantrum', 'hard'],
        ['CONSTELLATION', 'Connect-the-dots in the night sky', 'hard'],
        ['POLLINATION', 'The birds and the bees, literally', 'hard'],
        ['TEMPERATURE', 'How hot or cold it is', 'hard'],
        ['EVAPORATION', "Water's sneaky exit", 'hard'],
        ['CAMOUFLAGE', "Nature's hide-and-seek champion", 'hard'],
        ['ATMOSPHERE', "The sky's invisible blanket", 'hard'],
        ['AMPHIBIAN', 'A creature that lives in two worlds', 'hard'],
        ['INVERTEBRATE', 'An animal with no backbone about it', 'hard'],
        ['PRECIPITATION', "The sky's way of giving something back", 'hard'],
        ['GERMINATION', "A seed's big first move", 'hard'],
        ['ECOSYSTEM', 'A neighbourhood of living things', 'hard'],
        ['MIGRATORY', 'A bird that has somewhere else to be', 'hard'],
        ['NOCTURNAL', 'The animal that sleeps while you work', 'hard']
      ]
    },
    Kenyan: {
      'Kenyan Edition': [
        // ── EASY ──
        ['MATATU', 'A minibus with a loud personality', 'easy'],
        ['UGALI', 'A staple food made from maize flour', 'easy'],
        ['NAIROBI', "Kenya's capital city", 'easy'],
        ['TUKTUK', 'A three-wheeled form of transport', 'easy'],
        ['SAFARI', 'A trip to see wildlife', 'easy'],
        ['SAMOSA', 'A triangular savoury pastry', 'easy'],
        ['NYERI', 'A town in central Kenya', 'easy'],
        ['KISUMU', 'A city on the shores of Lake Victoria', 'easy'],
        ['TSAVO', 'A famous national park in Kenya', 'easy'],
        ['KARURA', 'A well-known forest in Nairobi', 'easy'],
        ['KANGAS', 'Colourful pieces of printed fabric', 'easy'],
        ['KENYA', 'The country this edition celebrates', 'easy'],
        ['NAKURU', 'A city in the Rift Valley', 'easy'],
        ['WATAMU', 'A coastal village in Kenya', 'easy'],
        ['KILIFI', 'A coastal town in Kenya', 'easy'],
        ['MASAI', 'A people famous for their jumping dance', 'easy'],
        ['NYAMA', "The Swahili word for 'meat'", 'easy'],
        ['UHURU', "The Swahili word for 'freedom'", 'easy'],
        ['JIKONI', 'A traditional Kenyan cooking pot', 'easy'],
        ['MUKIMO', 'A Kenyan dish of mashed potatoes and greens', 'easy'],
        ['UGANDA', "Kenya's western neighbour", 'easy'],

        // ── MEDIUM ──
        ['GITHURAI', 'A busy neighbourhood in the Nairobi area', 'medium'],
        ['CHAPATI', 'A soft, round flatbread', 'medium'],
        ['MANDAZI', 'A popular fried dough snack', 'medium'],
        ['KIBANDA', 'A small informal food stall', 'medium'],
        ['MOMBASA', 'A coastal city in Kenya', 'medium'],
        ['ELDORET', 'A city in western Kenya', 'medium'],
        ['MALINDI', 'A coastal town in Kenya', 'medium'],
        ['SWAHILI', 'A language spoken in East Africa', 'medium'],
        ['HARAMBEE', 'A Kenyan tradition of pulling together', 'medium'],
        ['BODABODA', 'A motorcycle taxi in Kenya', 'medium'],
        ['GITHERI', 'A Kenyan dish of beans and maize', 'medium'],
        ['KENYATTA', "Kenya's first president", 'medium'],
        ['SERENGETI', 'A famous wildlife park in Tanzania', 'medium'],
        ['WILDLIFE', 'Animals living in their natural home', 'medium'],
        ['JAMHURI', "The Swahili word for 'republic'", 'medium'],
        ['TANZANIA', "Kenya's southern neighbour", 'medium'],

        // ── HARD ──
        ['NYAMA CHOMA', 'Grilled meat, often enjoyed with friends', 'hard'],
        ['MAASAI MARA', 'A famous wildlife reserve in Kenya', 'hard'],
        ['MOUNT KENYA', 'The highest mountain in Kenya', 'hard'],
        ['SUKUMA WIKI', 'A popular leafy green vegetable dish', 'hard'],
        ['LUPITA NYONGO', 'A Kenyan-Mexican award-winning actress', 'hard'],
        ['KILIMANJARO', 'A famous mountain near the Kenyan border', 'hard'],
        ['RIFT VALLEY', 'A dramatic landscape that runs through Kenya', 'hard'],
        ['EAST AFRICA', 'A region that includes Kenya', 'hard'],
        ['CONSERVANCY', 'A protected area for wildlife', 'hard'],
        ['GREAT RIFT VALLEY', 'A dramatic landscape running through Kenya', 'hard'],
        ['TEA PLANTATION', "A farm growing Kenya's favourite export", 'hard'],
        ['INDEPENDENCE', "Kenya's big day in 1963", 'hard'],
        ['CONSTITUTION', "Kenya's supreme law", 'hard'],
        ['KIPCHOGE', 'The marathoner who broke the two-hour barrier', 'hard'],
        ['THIMLICH OHINGA', 'A UNESCO-listed stone-walled settlement in Migori', 'hard'],
        ['ARABUKO SOKOKE', 'A famous coastal forest in Kenya', 'hard'],
        ['KAKAMEGA FOREST', 'A tropical rainforest in western Kenya', 'hard'],
        ['FORT JESUS', 'A historic Portuguese fort in Mombasa', 'hard'],
        ['WANGARI MAATHAI', 'The first African woman to win a Nobel Peace Prize', 'hard'],
        ['MARSABIT', 'A large county in northern Kenya', 'hard']
      ]
    }
  };

  const difficulties = [
    { name: 'Easy', seconds: 75 },
    { name: 'Medium', seconds: 60 },
    { name: 'Hard', seconds: 55 }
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
    const level = difficulty.toLowerCase();

    let source;

    if (category === 'Mixed Words') {
      source = Object.entries(bank).flatMap(([group, words]) =>
        words.map(item => ({
          word: item[0].toUpperCase(),
          clue: item[1],
          level: item[2],
          group
        }))
      );
    } else {
      source = (bank[category] || []).map(item => ({
        word: item[0].toUpperCase(),
        clue: item[1],
        level: item[2],
        group: category
      }));
    }

    const filtered = source.filter(item => item.level === level);

    // Safety fallback: if a level/category combo has fewer than 10 words,
    // pull from the whole category so a round can still start.
    return filtered.length >= 10 ? filtered : source;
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
    // Session gate runs on mount; cleanup still stops timers on unmount.
    checkSession();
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
      <!-- Everything below is the original Word Scramble UI, untouched. -->

      {#if demoMode}
        <div class="demo-banner">
          <strong>DEMO</strong> — this is what your guests see.
          <a href="https://chezasocial.github.io/cheza-social-business/#pricing" target="_blank" rel="noopener noreferrer">Add this to your venue ↗</a>
        </div>
      {/if}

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

  /* SESSION GATE */
  .session-gate {
    max-width: 520px;
    margin: 0 auto;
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
    font-size: .9rem;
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
    font-size: .85rem;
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
    font-size: .78rem;
  }

  /* DEMO BANNER */
  .demo-banner {
    max-width: 650px;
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