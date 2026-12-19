
<script>
  import { onMount, onDestroy } from 'svelte';
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseclient.js';

  const venueCode = page.url.searchParams.get('venue') || '';

  async function recordTriviaStart() {
    if (!venueCode) return;

    const { error } = await supabase.rpc('cs_record_game_start', {
      p_venue_code: venueCode,
      p_game_name: 'Trivia'
    });

    if (error) {
      console.error('Could not record Trivia game start:', error);
    }
  }

  const QUESTION_COUNT = 10;
  const QUESTION_TIME = 5;
  const FEEDBACK_TIME = 1500;
  const STORAGE_KEY = 'cheza-trivia-used-v2';

  const questionBank = {
    universal: [
      // EASY
      { id:'u1', difficulty:'Easy', question:'Which planet is known as the Red Planet?', options:['Venus','Mars','Jupiter','Mercury'], answer:1, explanation:'Mars looks reddish because of iron oxide on its surface.' },
      { id:'u2', difficulty:'Easy', question:'How many sides does a hexagon have?', options:['Five','Six','Seven','Eight'], answer:1, explanation:'A hexagon has six sides.' },
      { id:'u3', difficulty:'Easy', question:'Which animal is known as the King of the Jungle?', options:['Tiger','Elephant','Lion','Leopard'], answer:2, explanation:'The lion is popularly known as the King of the Jungle.' },
      { id:'u4', difficulty:'Easy', question:'What is the capital city of Japan?', options:['Seoul','Beijing','Bangkok','Tokyo'], answer:3, explanation:'Tokyo is the capital of Japan.' },
      { id:'u5', difficulty:'Easy', question:'Which ocean is the largest?', options:['Atlantic','Indian','Pacific','Arctic'], answer:2, explanation:'The Pacific Ocean is the largest ocean.' },
      { id:'u6', difficulty:'Easy', question:'How many colours are traditionally in a rainbow?', options:['Five','Six','Seven','Eight'], answer:2, explanation:'The traditional count is seven colours.' },
      { id:'u7', difficulty:'Easy', question:'Which instrument has black and white keys?', options:['Guitar','Piano','Violin','Drums'], answer:1, explanation:'A piano has a keyboard of black and white keys.' },
      { id:'u8', difficulty:'Easy', question:'What is the largest land animal?', options:['Giraffe','Hippopotamus','Rhinoceros','African elephant'], answer:3, explanation:'The African elephant is the largest living land animal.' },
      { id:'u9', difficulty:'Easy', question:'Which language is primarily spoken in Brazil?', options:['Spanish','Portuguese','French','Italian'], answer:1, explanation:'Portuguese is the official language of Brazil.' },
      { id:'u10', difficulty:'Easy', question:'How many days are in a leap year?', options:['364','365','366','367'], answer:2, explanation:'A leap year has 366 days.' },
      { id:'u11', difficulty:'Easy', question:'Which of these is a fruit?', options:['Carrot','Potato','Mango','Onion'], answer:2, explanation:'A mango is a tropical fruit.' },
      { id:'u12', difficulty:'Easy', question:'How many legs does a spider have?', options:['Six','Eight','Ten','Twelve'], answer:1, explanation:'Spiders are arachnids and have eight legs.' },
      { id:'u13', difficulty:'Easy', question:'Which day comes after Friday?', options:['Thursday','Saturday','Sunday','Monday'], answer:1, explanation:'Saturday comes after Friday.' },
      { id:'u14', difficulty:'Easy', question:'What do bees make?', options:['Milk','Honey','Silk','Wax paper'], answer:1, explanation:'Bees produce honey from flower nectar.' },
      { id:'u15', difficulty:'Easy', question:'Which shape has three sides?', options:['Square','Triangle','Circle','Rectangle'], answer:1, explanation:'A triangle has three sides.' },

      // MEDIUM
      { id:'u16', difficulty:'Medium', question:'Which country gifted the Statue of Liberty to the United States?', options:['United Kingdom','France','Italy','Germany'], answer:1, explanation:'France gifted the statue to the United States.' },
      { id:'u17', difficulty:'Medium', question:'What is the smallest prime number?', options:['0','1','2','3'], answer:2, explanation:'Two is the smallest prime number and the only even prime.' },
      { id:'u18', difficulty:'Medium', question:'Which element has the chemical symbol Au?', options:['Silver','Gold','Aluminium','Copper'], answer:1, explanation:'Au comes from the Latin word aurum, meaning gold.' },
      { id:'u19', difficulty:'Medium', question:'Who wrote the novel 1984?', options:['Aldous Huxley','George Orwell','J.R.R. Tolkien','Ernest Hemingway'], answer:1, explanation:'George Orwell published Nineteen Eighty-Four in 1949.' },
      { id:'u20', difficulty:'Medium', question:'Which country is home to the ancient city of Petra?', options:['Egypt','Jordan','Greece','Turkey'], answer:1, explanation:'Petra is an archaeological city in southern Jordan.' },
      { id:'u21', difficulty:'Medium', question:'What is the currency of Switzerland?', options:['Euro','Swiss franc','Krone','Pound'], answer:1, explanation:'Switzerland uses the Swiss franc.' },
      { id:'u22', difficulty:'Medium', question:'Which planet has the most prominent ring system?', options:['Mars','Saturn','Neptune','Venus'], answer:1, explanation:'Saturn is famous for its extensive ring system.' },
      { id:'u23', difficulty:'Medium', question:'In which year did the first iPhone launch?', options:['2005','2006','2007','2008'], answer:2, explanation:'Apple released the first iPhone in 2007.' },
      { id:'u24', difficulty:'Medium', question:'Which is the longest river in South America?', options:['Nile','Amazon','Paraná','Orinoco'], answer:1, explanation:'The Amazon is the longest river in South America.' },
      { id:'u25', difficulty:'Medium', question:'Which artist painted The Starry Night?', options:['Claude Monet','Pablo Picasso','Vincent van Gogh','Salvador Dalí'], answer:2, explanation:'Vincent van Gogh painted The Starry Night in 1889.' },
      { id:'u26', difficulty:'Medium', question:'What is the hardest naturally occurring substance?', options:['Quartz','Diamond','Granite','Iron'], answer:1, explanation:'Diamond is the hardest naturally occurring mineral on the Mohs scale.' },
      { id:'u27', difficulty:'Medium', question:'Which city hosted the 2016 Summer Olympics?', options:['London','Tokyo','Rio de Janeiro','Beijing'], answer:2, explanation:'Rio de Janeiro hosted the 2016 Summer Olympics.' },
      { id:'u28', difficulty:'Medium', question:'What is the main ingredient in traditional hummus?', options:['Lentils','Chickpeas','Kidney beans','Peas'], answer:1, explanation:'Traditional hummus is made primarily from chickpeas.' },
      { id:'u29', difficulty:'Medium', question:'Which blood type is commonly called the universal red-cell donor?', options:['AB positive','A negative','O negative','B positive'], answer:2, explanation:'O negative red blood cells are commonly used for emergency transfusions when the blood type is not yet known.' },
      { id:'u30', difficulty:'Medium', question:'Which country is famous for inventing the tango?', options:['Brazil','Argentina','Spain','Mexico'], answer:1, explanation:'The tango developed in the Río de la Plata region, especially Argentina and Uruguay.' },
      { id:'u31', difficulty:'Medium', question:'What is the name of the process by which plants make food using sunlight?', options:['Respiration','Photosynthesis','Fermentation','Pollination'], answer:1, explanation:'Photosynthesis converts light energy into chemical energy.' },
      { id:'u32', difficulty:'Medium', question:'Which is the largest internal organ in the human body?', options:['Heart','Liver','Lungs','Kidney'], answer:1, explanation:'The liver is the largest internal organ.' },
      { id:'u33', difficulty:'Medium', question:'Which famous ship sank on its maiden voyage in 1912?', options:['Britannic','Titanic','Queen Mary','Mayflower'], answer:1, explanation:'The RMS Titanic sank during its maiden voyage in 1912.' },
      { id:'u34', difficulty:'Medium', question:'Which country is home to the city of Marrakech?', options:['Morocco','Algeria','Tunisia','Egypt'], answer:0, explanation:'Marrakech is a major city in Morocco.' },
      { id:'u35', difficulty:'Medium', question:'What is the name of the galaxy that contains our Solar System?', options:['Andromeda','Whirlpool','Milky Way','Sombrero'], answer:2, explanation:'Our Solar System is located in the Milky Way.' },

      // HARD
      { id:'u36', difficulty:'Hard', question:'What is the deepest known point in Earth’s oceans?', options:['Tonga Trench','Java Trench','Challenger Deep','Puerto Rico Trench'], answer:2, explanation:'Challenger Deep lies in the Mariana Trench.' },
      { id:'u37', difficulty:'Hard', question:'Which mathematician is associated with the incompleteness theorems?', options:['Alan Turing','Kurt Gödel','Euclid','Blaise Pascal'], answer:1, explanation:'Kurt Gödel published his incompleteness theorems in 1931.' },
      { id:'u38', difficulty:'Hard', question:'Which country was formerly known as Abyssinia?', options:['Eritrea','Ethiopia','Sudan','Somalia'], answer:1, explanation:'Abyssinia was a historical name for Ethiopia.' },
      { id:'u39', difficulty:'Hard', question:'What is the SI unit of electrical resistance?', options:['Watt','Volt','Ohm','Ampere'], answer:2, explanation:'Electrical resistance is measured in ohms.' },
      { id:'u40', difficulty:'Hard', question:'Which treaty formally ended the state of war between Germany and the Allied Powers after World War I?', options:['Treaty of Paris','Treaty of Versailles','Treaty of Rome','Treaty of Utrecht'], answer:1, explanation:'The Treaty of Versailles was signed in 1919.' },
      { id:'u41', difficulty:'Hard', question:'What is the study of fungi called?', options:['Botany','Mycology','Ecology','Zoology'], answer:1, explanation:'Mycology is the branch of biology concerned with fungi.' },
      { id:'u42', difficulty:'Hard', question:'Which moon is the largest in the Solar System?', options:['Titan','Europa','Ganymede','Earth’s Moon'], answer:2, explanation:'Jupiter’s moon Ganymede is the largest moon in the Solar System.' },
      { id:'u43', difficulty:'Hard', question:'Who was the first woman to win a Nobel Prize?', options:['Rosalind Franklin','Marie Curie','Jane Addams','Dorothy Hodgkin'], answer:1, explanation:'Marie Curie won the Nobel Prize in Physics in 1903.' },
      { id:'u44', difficulty:'Hard', question:'Which philosopher wrote The Republic?', options:['Aristotle','Socrates','Plato','Epicurus'], answer:2, explanation:'Plato wrote The Republic, a foundational work of political philosophy.' },
      { id:'u45', difficulty:'Hard', question:'What is the approximate speed of light in a vacuum?', options:['30,000 km/s','150,000 km/s','300,000 km/s','500,000 km/s'], answer:2, explanation:'Light travels at approximately 299,792 kilometres per second in a vacuum.' },
      { id:'u46', difficulty:'Hard', question:'Which element has the atomic number 74?', options:['Platinum','Tungsten','Osmium','Lead'], answer:1, explanation:'Tungsten has atomic number 74 and the symbol W.' },
      { id:'u47', difficulty:'Hard', question:'Which ancient civilisation developed the cuneiform writing system?', options:['Romans','Sumerians','Aztecs','Phoenicians'], answer:1, explanation:'Cuneiform developed among the ancient Sumerians in Mesopotamia.' },
      { id:'u48', difficulty:'Hard', question:'What is the name of the boundary around a black hole beyond which nothing can escape?', options:['Event horizon','Singularity','Accretion disc','Photon belt'], answer:0, explanation:'The event horizon marks the point beyond which escape is impossible.' },
      { id:'u49', difficulty:'Hard', question:'Which scientist formulated the uncertainty principle?', options:['Niels Bohr','Werner Heisenberg','Max Planck','Erwin Schrödinger'], answer:1, explanation:'Werner Heisenberg formulated the uncertainty principle.' },
      { id:'u50', difficulty:'Hard', question:'Which strait separates Asia from North America?', options:['Strait of Gibraltar','Bering Strait','Bosporus','Strait of Malacca'], answer:1, explanation:'The Bering Strait separates Russia and Alaska.' }
    ],

    kenyan: [
      // EASY
      { id:'k1', difficulty:'Easy', question:'What is the capital city of Kenya?', options:['Mombasa','Nairobi','Kisumu','Nakuru'], answer:1, explanation:'Nairobi is the capital city of Kenya.' },
      { id:'k2', difficulty:'Easy', question:'How many counties does Kenya have?', options:['45','46','47','48'], answer:2, explanation:'Kenya has 47 counties.' },
      { id:'k3', difficulty:'Easy', question:'Which is the highest mountain in Kenya?', options:['Mount Elgon','Mount Kenya','Aberdare Range','Longonot'], answer:1, explanation:'Mount Kenya is the highest mountain in the country.' },
      { id:'k4', difficulty:'Easy', question:'What is Kenya’s national currency?', options:['Tanzanian shilling','Kenyan shilling','Ugandan shilling','Rwandan franc'], answer:1, explanation:'Kenya uses the Kenyan shilling.' },
      { id:'k5', difficulty:'Easy', question:'Which animal appears on Kenya’s coat of arms?', options:['Elephant','Lion','Giraffe','Leopard'], answer:1, explanation:'Two lions support Kenya’s coat of arms.' },
      { id:'k6', difficulty:'Easy', question:'Which Kenyan city is famous for its coastal beaches?', options:['Eldoret','Nairobi','Mombasa','Nyeri'], answer:2, explanation:'Mombasa is a major coastal city and popular beach destination.' },
      { id:'k7', difficulty:'Easy', question:'What are Kenya’s two official languages?', options:['English and French','Kiswahili and English','Kikuyu and English','Kiswahili and Arabic'], answer:1, explanation:'Kiswahili and English are Kenya’s official languages.' },
      { id:'k8', difficulty:'Easy', question:'Which Kenyan athlete broke the two-hour marathon barrier in a special event?', options:['David Rudisha','Eliud Kipchoge','Faith Kipyegon','Paul Tergat'], answer:1, explanation:'Eliud Kipchoge ran under two hours in the INEOS 1:59 Challenge.' },
      { id:'k9', difficulty:'Easy', question:'Which lake is shared by Kenya, Uganda and Tanzania?', options:['Lake Naivasha','Lake Turkana','Lake Victoria','Lake Baringo'], answer:2, explanation:'Lake Victoria is shared by the three East African countries.' },
      { id:'k10', difficulty:'Easy', question:'What is the name of Kenya’s national anthem?', options:['Ee Mungu Nguvu Yetu','Mungu Baba','Kenya Yetu','Wimbo wa Taifa'], answer:0, explanation:'Ee Mungu Nguvu Yetu is the Kenyan national anthem.' },
      { id:'k11', difficulty:'Easy', question:'Which colours appear on the Kenyan national flag?', options:['Blue, white and red','Black, red, green and white','Green, yellow and blue','Black, yellow and red'], answer:1, explanation:'The flag features black, red and green bands separated by white stripes.' },
      { id:'k12', difficulty:'Easy', question:'Which Kenyan coastal island is famous for its Old Town?', options:['Lamu','Rusinga','Mfangano','Wasini'], answer:0, explanation:'Lamu is known for its historic Swahili architecture and Old Town.' },
      { id:'k13', difficulty:'Easy', question:'What is the name of the famous annual cultural festival in Lamu?', options:['Lake Turkana Festival','Lamu Cultural Festival','Mombasa Carnival','Maralal Camel Derby'], answer:1, explanation:'The Lamu Cultural Festival celebrates the island’s Swahili heritage.' },
      { id:'k14', difficulty:'Easy', question:'Which Kenyan city is located beside Lake Victoria?', options:['Nakuru','Kisumu','Nyeri','Thika'], answer:1, explanation:'Kisumu is a major city on the shores of Lake Victoria.' },
      { id:'k15', difficulty:'Easy', question:'Which animal is especially associated with the Maasai Mara?', options:['Polar bear','Wildebeest','Penguin','Panda'], answer:1, explanation:'The Maasai Mara is famous for its wildlife and wildebeest migration.' },

      // MEDIUM
      { id:'k16', difficulty:'Medium', question:'In which year did Kenya gain independence?', options:['1957','1960','1963','1964'], answer:2, explanation:'Kenya gained independence on 12 December 1963.' },
      { id:'k17', difficulty:'Medium', question:'Who was Kenya’s first President?', options:['Daniel arap Moi','Jomo Kenyatta','Mwai Kibaki','Oginga Odinga'], answer:1, explanation:'Jomo Kenyatta became Kenya’s first President at independence.' },
      { id:'k18', difficulty:'Medium', question:'Which Kenyan community is particularly associated with the Isukuti dance?', options:['Luhya','Maasai','Kamba','Kalenjin'], answer:0, explanation:'Isukuti is a traditional dance of Luhya communities in western Kenya.' },
      { id:'k19', difficulty:'Medium', question:'Which national reserve is famous for the annual wildebeest migration?', options:['Amboseli','Nairobi National Park','Maasai Mara','Tsavo East'], answer:2, explanation:'The Maasai Mara is part of the wider Mara-Serengeti ecosystem.' },
      { id:'k20', difficulty:'Medium', question:'Which Kenyan town is often called the home of champions?', options:['Thika','Eldoret','Malindi','Garissa'], answer:1, explanation:'Eldoret is internationally associated with Kenyan distance running.' },
      { id:'k21', difficulty:'Medium', question:'Which lake in Kenya is famous for its flamingos?', options:['Lake Nakuru','Lake Victoria','Lake Jipe','Lake Chala'], answer:0, explanation:'Lake Nakuru is well known for flamingos, although their numbers vary.' },
      { id:'k22', difficulty:'Medium', question:'Where are Kenya’s Parliament Buildings located?', options:['KICC','Central Nairobi','Westlands','Karen'], answer:1, explanation:'The Parliament Buildings are located in central Nairobi.' },
      { id:'k23', difficulty:'Medium', question:'Which Kenyan won the Nobel Peace Prize in 2004?', options:['Wangari Maathai','Mekatilili wa Menza','Charity Ngilu','Achieng Oneko'], answer:0, explanation:'Wangari Maathai received the Nobel Peace Prize in 2004.' },
      { id:'k24', difficulty:'Medium', question:'Which Kenyan coastal town is famous for its historic Swahili architecture and Old Town?', options:['Kilifi','Lamu','Diani','Watamu'], answer:1, explanation:'Lamu Old Town is a UNESCO World Heritage Site.' },
      { id:'k25', difficulty:'Medium', question:'What is the central emblem on Kenya’s national flag?', options:['A shield and crossed spears','A lion and crown','A mountain and sun','An elephant and shield'], answer:0, explanation:'The flag features a Maasai shield and two crossed spears.' },
      { id:'k26', difficulty:'Medium', question:'Which Kenyan national park is famous for elephants with Mount Kilimanjaro in the background?', options:['Tsavo West','Amboseli','Aberdare','Meru'], answer:1, explanation:'Amboseli National Park is famous for its elephants and views of Kilimanjaro.' },
      { id:'k27', difficulty:'Medium', question:'Which Kenyan city is known as the Green City in the Sun?', options:['Mombasa','Nairobi','Kisumu','Nakuru'], answer:1, explanation:'Nairobi is popularly known as the Green City in the Sun.' },
      { id:'k28', difficulty:'Medium', question:'Which Kenyan community is traditionally associated with the Akamba carving tradition?', options:['Kamba','Kikuyu','Luo','Samburu'], answer:0, explanation:'The Akamba are widely recognised for their wood-carving traditions.' },
      { id:'k29', difficulty:'Medium', question:'Which Kenyan lake is the world’s largest permanent desert lake?', options:['Lake Naivasha','Lake Turkana','Lake Baringo','Lake Victoria'], answer:1, explanation:'Lake Turkana is the world’s largest permanent desert lake and is highly alkaline.' },
      { id:'k30', difficulty:'Medium', question:'Which Kenyan athlete is famous for the 800-metre world record?', options:['Eliud Kipchoge','David Rudisha','Conseslus Kipruto','Timothy Cheruiyot'], answer:1, explanation:'David Rudisha set the men’s 800-metre world record at the 2012 Olympics.' },
      { id:'k31', difficulty:'Medium', question:'Which historic fort in Mombasa is a UNESCO World Heritage Site?', options:['Fort Jesus','Fort Smith','Fort Nairobi','Fort Victoria'], answer:0, explanation:'Fort Jesus was built by the Portuguese in the 16th century.' },
      { id:'k32', difficulty:'Medium', question:'Which Kenyan city is the headquarters of the United Nations Environment Programme?', options:['Mombasa','Nairobi','Kisumu','Nakuru'], answer:1, explanation:'UNEP is headquartered in Nairobi.' },
      { id:'k33', difficulty:'Medium', question:'Which traditional Kenyan food is made from fermented milk?', options:['Mursik','Ugali','Mukimo','Githeri'], answer:0, explanation:'Mursik is a traditional fermented milk associated especially with the Kalenjin.' },
      { id:'k34', difficulty:'Medium', question:'Which Kenyan national park is located close to the capital city?', options:['Nairobi National Park','Tsavo East','Sibiloi','Mount Elgon'], answer:0, explanation:'Nairobi National Park borders the city of Nairobi.' },
      { id:'k35', difficulty:'Medium', question:'Which Kenyan town is famous for the annual Maralal International Camel Derby?', options:['Maralal','Nanyuki','Voi','Kitale'], answer:0, explanation:'The event is held in Maralal in Samburu County.' },

      // HARD
      { id:'k36', difficulty:'Hard', question:'Which was Kenya’s first national park?', options:['Tsavo National Park','Nairobi National Park','Amboseli National Park','Mount Kenya National Park'], answer:1, explanation:'Nairobi National Park was established in 1946.' },
      { id:'k37', difficulty:'Hard', question:'Which Kenyan was the first African woman to receive the Nobel Peace Prize?', options:['Martha Karua','Wangari Maathai','Phoebe Asiyo','Charity Ngilu'], answer:1, explanation:'Wangari Maathai became the first African woman Nobel Peace Prize laureate.' },
      { id:'k38', difficulty:'Hard', question:'In which year was Kenya’s current Constitution promulgated?', options:['2002','2007','2010','2013'], answer:2, explanation:'The Constitution of Kenya was promulgated on 27 August 2010.' },
      { id:'k39', difficulty:'Hard', question:'Which Kenyan archaeological site is associated with important early human fossils?', options:['Koobi Fora','Fort Jesus','Gedi Ruins','Thimlich Ohinga'], answer:0, explanation:'Koobi Fora, near Lake Turkana, is an important prehistoric fossil site.' },
      { id:'k40', difficulty:'Hard', question:'Which Kenyan freedom fighter was nicknamed the Mau Mau Field Marshal?', options:['Dedan Kimathi','Tom Mboya','Harry Thuku','Jaramogi Oginga Odinga'], answer:0, explanation:'Dedan Kimathi was a leading Mau Mau field commander.' },
      { id:'k41', difficulty:'Hard', question:'Which is the largest county in Kenya by land area?', options:['Turkana','Marsabit','Wajir','Garissa'], answer:0, explanation:'Turkana is Kenya’s largest county by area.' },
      { id:'k42', difficulty:'Hard', question:'Which Kenyan lake is the world’s largest permanent desert lake?', options:['Lake Baringo','Lake Turkana','Lake Naivasha','Lake Elementaita'], answer:1, explanation:'Lake Turkana is the world’s largest permanent desert lake.' },
      { id:'k43', difficulty:'Hard', question:'Who was Kenya’s first Vice President?', options:['Daniel arap Moi','Jaramogi Oginga Odinga','Joseph Murumbi','Mwai Kibaki'], answer:1, explanation:'Jaramogi Oginga Odinga served as Kenya’s first Vice President.' },
      { id:'k44', difficulty:'Hard', question:'Which county is home to the UNESCO-listed Thimlich Ohinga archaeological site?', options:['Migori','Kitale','Nyeri','Voi'], answer:0, explanation:'Thimlich Ohinga is located in Migori County.' },
      { id:'k45', difficulty:'Hard', question:'Which Kenyan river is the country’s longest?', options:['Athi River','Tana River','Ewaso Ng’iro','Nzoia River'], answer:1, explanation:'The Tana is Kenya’s longest river.' },
      { id:'k46', difficulty:'Hard', question:'Which was the first railway terminus of the Uganda Railway in Kenya?', options:['Nairobi','Mombasa','Kisumu','Nakuru'], answer:1, explanation:'The railway began at the coastal port of Mombasa.' },
      { id:'k47', difficulty:'Hard', question:'Which Kenyan woman became famous for resisting colonial authorities in the early 20th century?', options:['Mekatilili wa Menza','Wangari Maathai','Muthoni Nyanjiru','Grace Ogot'], answer:0, explanation:'Mekatilili wa Menza led resistance among the Giriama people.' },
      { id:'k48', difficulty:'Hard', question:'Which Kenyan mountain range is associated with the Aberdare National Park?', options:['Taita Hills','Aberdare Range','Chyulu Hills','Ngong Hills'], answer:1, explanation:'Aberdare National Park protects a section of the Aberdare Range.' },
      { id:'k49', difficulty:'Hard', question:'Which Kenyan leader was known as the Burning Spear?', options:['Jomo Kenyatta','Daniel arap Moi','Tom Mboya','Mwai Kibaki'], answer:0, explanation:'Jomo Kenyatta was popularly associated with the title Burning Spear.' },
      { id:'k50', difficulty:'Hard', question:'Which Kenyan coastal forest is famous for its biodiversity and nearby sacred Kaya forests?', options:['Arabuko-Sokoke Forest','Karura Forest','Mau Forest','Kakamega Forest'], answer:0, explanation:'Arabuko-Sokoke is a major coastal forest with remarkable biodiversity.' }
    ]
  };

  let category = 'universal';
  let questions = [];
  let currentIndex = 0;
  let score = 0;
  let selectedAnswer = null;
  let answered = false;
  let screen = 'categories';
  let roundNumber = 0;
  let secondsLeft = QUESTION_TIME;
  let usedQuestions = { universal: [], kenyan: [] };
  let timerId = null;
  let advanceTimer = null;

  $: currentQuestion = questions[currentIndex];
  $: progress = questions.length
    ? ((currentIndex + (answered ? 1 : 0)) / QUESTION_COUNT) * 100
    : 0;

  onMount(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        const parsed = JSON.parse(saved);
        usedQuestions = {
          universal: Array.isArray(parsed.universal) ? parsed.universal : [],
          kenyan: Array.isArray(parsed.kenyan) ? parsed.kenyan : []
        };
      }
    } catch (error) {
      console.warn('Could not load trivia history:', error);
    }
  });

  onDestroy(() => {
    stopTimers();
  });

  function saveHistory() {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(usedQuestions));
    } catch (error) {
      console.warn('Could not save trivia history:', error);
    }
  }

  function stopTimers() {
    if (timerId !== null) {
      clearInterval(timerId);
      timerId = null;
    }

    if (advanceTimer !== null) {
      clearTimeout(advanceTimer);
      advanceTimer = null;
    }
  }

  function shuffle(items) {
    const result = [...items];

    for (let i = result.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [result[i], result[j]] = [result[j], result[i]];
    }

    return result;
  }

  function startTimer() {
    if (timerId !== null) clearInterval(timerId);

    secondsLeft = QUESTION_TIME;

    timerId = setInterval(() => {
      if (answered) {
        clearInterval(timerId);
        timerId = null;
        return;
      }

      if (secondsLeft <= 1) {
        secondsLeft = 0;
        timeUp();
      } else {
        secondsLeft -= 1;
      }
    }, 1000);
  }

  function scheduleNextQuestion() {
    if (advanceTimer !== null) clearTimeout(advanceTimer);

    advanceTimer = setTimeout(() => {
      advanceTimer = null;
      nextQuestion();
    }, FEEDBACK_TIME);
  }

  function startRound() {
    stopTimers();

    const bank = questionBank[category];
    let used = usedQuestions[category];

    let available = bank.filter(q => !used.includes(q.id));

    if (available.length < QUESTION_COUNT) {
      usedQuestions[category] = [];
      used = [];
      available = [...bank];
    }

    const easy = shuffle(available.filter(q => q.difficulty === 'Easy'));
    const medium = shuffle(available.filter(q => q.difficulty === 'Medium'));
    const hard = shuffle(available.filter(q => q.difficulty === 'Hard'));

    questions = shuffle([
      ...easy.slice(0, 3),
      ...medium.slice(0, 4),
      ...hard.slice(0, 3)
    ]);

    usedQuestions[category] = [
      ...usedQuestions[category],
      ...questions.map(q => q.id)
    ];

    saveHistory();

    currentIndex = 0;
    score = 0;
    selectedAnswer = null;
    answered = false;
    roundNumber += 1;
    screen = 'playing';

    // Record one game start for each round when launched from a venue QR code.
    recordTriviaStart();

    startTimer();
  }

  function chooseCategory(value) {
    category = value;
    startRound();
  }

  function timeUp() {
    if (answered || screen !== 'playing') return;

    if (timerId !== null) {
      clearInterval(timerId);
      timerId = null;
    }

    answered = true;
    selectedAnswer = null;
    scheduleNextQuestion();
  }

  function selectAnswer(index) {
    if (answered || screen !== 'playing') return;

    if (timerId !== null) {
      clearInterval(timerId);
      timerId = null;
    }

    selectedAnswer = index;
    answered = true;

    if (index === currentQuestion.answer) {
      score += 1;
    }

    scheduleNextQuestion();
  }

  function nextQuestion() {
    stopTimers();

    if (currentIndex < QUESTION_COUNT - 1) {
      currentIndex += 1;
      selectedAnswer = null;
      answered = false;
      startTimer();
    } else {
      screen = 'results';
    }
  }

  function backToCategories() {
    stopTimers();
    screen = 'categories';
  }

  function getResultMessage() {
    if (score === 10) return 'Absolutely brilliant!';
    if (score >= 8) return 'You really know your stuff!';
    if (score >= 6) return 'Nicely played!';
    if (score >= 4) return 'Not bad at all!';
    return 'Time for another round!';
  }

  function getResultDescription() {
    if (score === 10) return 'A perfect round. You got every question right.';
    if (score >= 8) return 'An impressive performance. You know your trivia.';
    if (score >= 6) return 'A solid effort. You are getting there.';
    if (score >= 4) return 'There were a few tricky ones in there. Give it another go.';
    return 'Every round is a chance to learn something new.';
  }
</script>

<svelte:head>
  <title>Trivia | Cheza Social</title>
  <meta name="description" content="Play Universal or Kenyan Trivia with Cheza Social." />
</svelte:head>

<div class="trivia-page">
  <div class="game-shell">

    {#if screen === 'categories'}
      <section class="intro-screen">
        <div class="eyebrow"><span></span> CHEZA SOCIAL PRESENTS</div>

        <h1>Let's test<br /><em>what you know.</em></h1>

        <p class="intro-copy">
          Ten questions. Five seconds each. Three difficulty levels.
          Pick your category and see how much you know.
        </p>

        <div class="round-info">
          <div><strong>10</strong><span>Questions</span></div>
          <div><strong>05</strong><span>Seconds each</span></div>
          <div><strong>50</strong><span>Questions per category</span></div>
        </div>

        <div class="category-heading">
          <span>01 / CHOOSE YOUR CATEGORY</span>
          <p>Where shall we start?</p>
        </div>

        <div class="category-grid">
          <button class="category-card universal-card" onclick={() => chooseCategory('universal')}>
            <span class="category-number">01</span>
            <span class="category-icon">🌍</span>
            <span class="category-title">Universal Trivia</span>
            <span class="category-description">From pop culture to science, history and everything in between.</span>
            <span class="category-bottom">PLAY THIS CATEGORY <span>↗</span></span>
          </button>

          <button class="category-card kenya-card" onclick={() => chooseCategory('kenyan')}>
            <span class="category-number">02</span>
            <span class="category-icon">🇰🇪</span>
            <span class="category-title">Kenyan Trivia</span>
            <span class="category-description">How well do you know Kenya? Let's find out.</span>
            <span class="category-bottom">CHEZA SASA <span>↗</span></span>
          </button>
        </div>

        <p class="fresh-note">Fresh questions every round. You have five seconds to answer each one.</p>
      </section>

    {:else if screen === 'playing' && currentQuestion}
      <section class="quiz-screen">
        <div class="quiz-top">
          <button class="text-button" onclick={backToCategories}>← Categories</button>
          <span class="round-label">ROUND {String(roundNumber).padStart(2, '0')}</span>
          <span class="category-label">{category === 'kenyan' ? '🇰🇪 KENYAN' : '🌍 UNIVERSAL'}</span>
        </div>

        <div class="progress-area">
          <div class="progress-label">
            <span>QUESTION {String(currentIndex + 1).padStart(2, '0')} / 10</span>
            <span>{Math.round(progress)}% COMPLETE</span>
          </div>
          <div class="progress-track">
            <div class="progress-fill" style={`width: ${progress}%`}></div>
          </div>
        </div>

        <div class="timer-area">
          <div class="timer-label">
            <span>TIME LEFT</span>
            <strong class:urgent={secondsLeft <= 2}>{secondsLeft}s</strong>
          </div>
          <div class="timer-track">
            <div
              class="timer-fill"
              class:urgent={secondsLeft <= 2}
              style={`width: ${(secondsLeft / QUESTION_TIME) * 100}%`}
            ></div>
          </div>
        </div>

        <div class="question-area">
          <div class="question-meta">
            <span
              class="difficulty-pill"
              class:easy={currentQuestion.difficulty === 'Easy'}
              class:medium={currentQuestion.difficulty === 'Medium'}
              class:hard={currentQuestion.difficulty === 'Hard'}
            >{currentQuestion.difficulty}</span>
            <span class="points-label">QUESTION {currentIndex + 1} OF 10</span>
          </div>

          <h2>{currentQuestion.question}</h2>
          <p class="answer-prompt">Choose your answer before the timer runs out.</p>

          <div class="answers-list">
            {#each currentQuestion.options as option, index}
              <button
                class="answer-option"
                class:selected={selectedAnswer === index}
                class:correct={answered && index === currentQuestion.answer}
                class:incorrect={answered && selectedAnswer === index && selectedAnswer !== currentQuestion.answer}
                disabled={answered}
                onclick={() => selectAnswer(index)}
              >
                <span class="answer-letter">{String.fromCharCode(65 + index)}</span>
                <span class="answer-text">{option}</span>

                {#if answered && index === currentQuestion.answer}
                  <span class="answer-indicator">✓</span>
                {:else if answered && selectedAnswer === index}
                  <span class="answer-indicator">×</span>
                {/if}
              </button>
            {/each}
          </div>

          {#if answered}
            <div
              class="feedback-panel"
              class:feedback-correct={selectedAnswer === currentQuestion.answer}
              class:feedback-wrong={selectedAnswer !== currentQuestion.answer}
            >
              <div class="feedback-heading">
                <strong>
                  {#if selectedAnswer === null}
                    Time's up!
                  {:else if selectedAnswer === currentQuestion.answer}
                    Correct. Well done!
                  {:else}
                    Not quite!
                  {/if}
                </strong>
                <span>{selectedAnswer === currentQuestion.answer ? '✓' : '↗'}</span>
              </div>
              <p>{currentQuestion.explanation}</p>
              <p class="auto-advance">
                {currentIndex === QUESTION_COUNT - 1
                  ? 'Your results are coming up...'
                  : 'Next question coming up...'}
              </p>
            </div>
          {/if}
        </div>

        <div class="quiz-bottom">
          <span>CHEZA SOCIAL</span>
          <span>SCORE: {score} / {QUESTION_COUNT}</span>
        </div>
      </section>

    {:else if screen === 'results'}
      <section class="results-screen">
        <div class="eyebrow"><span></span> ROUND COMPLETE</div>
        <p class="results-category">{category === 'kenyan' ? '🇰🇪 KENYAN TRIVIA' : '🌍 UNIVERSAL TRIVIA'}</p>

        <div class="score-circle">
          <div>
            <strong>{score}</strong>
            <span>OUT OF 10</span>
          </div>
        </div>

        <h1>{getResultMessage()}</h1>
        <p class="result-description">{getResultDescription()}</p>

        <div class="result-stats">
          <div><strong>{score}</strong><span>Correct</span></div>
          <div><strong>{QUESTION_COUNT - score}</strong><span>Incorrect / timed out</span></div>
          <div><strong>{Math.round((score / QUESTION_COUNT) * 100)}%</strong><span>Accuracy</span></div>
        </div>

        <div class="results-actions">
          <button class="primary-button" onclick={startRound}>
            PLAY ANOTHER ROUND <span>↗</span>
          </button>
          <button class="secondary-button" onclick={backToCategories}>
            CHANGE CATEGORY
          </button>
        </div>

        <p class="fresh-note">Your next round will feature a fresh selection of questions.</p>
      </section>
    {/if}
  </div>
</div>

<style>
  :global(body) {
    background: #f7f5f0;
  }

  .trivia-page {
    min-height: 80vh;
    background: #f7f5f0;
    color: #252820;
    padding: 55px 24px 90px;
    font-family: inherit;
  }

  .game-shell {
    max-width: 880px;
    margin: 0 auto;
  }

  .intro-screen,
  .results-screen {
    max-width: 760px;
    margin: 0 auto;
  }

  .eyebrow {
    display: flex;
    align-items: center;
    gap: 10px;
    color: #777b64;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 2px;
  }

  .eyebrow span {
    width: 7px;
    height: 7px;
    border-radius: 50%;
    background: #b96d4e;
  }

  h1 {
    margin: 27px 0 18px;
    font-family: Georgia, 'Times New Roman', serif;
    font-size: clamp(48px, 8vw, 76px);
    font-weight: 400;
    line-height: .99;
    letter-spacing: -3px;
  }

  h1 em {
    color: #858a6b;
    font-weight: 400;
  }

  .intro-copy {
    max-width: 490px;
    color: #77776f;
    font-size: 15px;
    line-height: 1.8;
  }

  .round-info {
    display: flex;
    margin: 36px 0 60px;
    padding: 21px 0;
    border-top: 1px solid #dedbd2;
    border-bottom: 1px solid #dedbd2;
  }

  .round-info div {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 5px;
    padding-left: 22px;
    border-right: 1px solid #dedbd2;
  }

  .round-info div:first-child {
    padding-left: 0;
  }

  .round-info div:last-child {
    border-right: none;
  }

  .round-info strong {
    font-family: Georgia, serif;
    font-size: 27px;
    font-weight: 400;
  }

  .round-info span {
    color: #89877e;
    font-size: 11px;
  }

  .category-heading {
    margin-bottom: 20px;
  }

  .category-heading > span {
    color: #99958a;
    font-size: 10px;
    letter-spacing: 1.5px;
    font-weight: 700;
  }

  .category-heading p {
    margin: 8px 0 0;
    font-family: Georgia, serif;
    font-size: 25px;
  }

  .category-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 17px;
  }

  .category-card {
    display: flex;
    flex-direction: column;
    min-height: 270px;
    padding: 25px;
    border: 1px solid #e0ddd3;
    border-radius: 4px;
    text-align: left;
    color: #252820;
    cursor: pointer;
    transition: transform .2s ease, box-shadow .2s ease;
  }

  .category-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 30px #25282012;
  }

  .universal-card {
    background: #eaece3;
  }

  .kenya-card {
    background: #efe6dc;
  }

  .category-number {
    color: #8c8c7e;
    font-size: 10px;
    letter-spacing: 1px;
  }

  .category-icon {
    margin: 22px 0 12px;
    font-size: 29px;
  }

  .category-title {
    font-family: Georgia, serif;
    font-size: 25px;
  }

  .category-description {
    max-width: 270px;
    margin-top: 9px;
    color: #77776f;
    font-size: 12px;
    line-height: 1.7;
  }

  .category-bottom {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-top: auto;
    padding-top: 22px;
    color: #6d7455;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .category-bottom span {
    font-size: 17px;
  }

  .fresh-note {
    margin-top: 22px;
    color: #939087;
    font-size: 11px;
    text-align: center;
  }

  /* GAME SCREEN */

  .quiz-screen {
    max-width: 720px;
    margin: 0 auto;
  }

  .quiz-top {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 12px;
    padding-bottom: 20px;
    border-bottom: 1px solid #dedbd2;
  }

  .text-button {
    padding: 0;
    border: none;
    background: transparent;
    color: #77776f;
    font-size: 12px;
    cursor: pointer;
  }

  .round-label,
  .category-label {
    color: #858577;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .progress-area {
    margin: 28px 0 25px;
  }

  .progress-label {
    display: flex;
    justify-content: space-between;
    margin-bottom: 10px;
    color: #939087;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .progress-track,
  .timer-track {
    height: 4px;
    overflow: hidden;
    background: #e4e1d8;
  }

  .progress-fill {
    height: 100%;
    background: #858a6b;
    transition: width .3s ease;
  }

  .timer-area {
    margin-bottom: 38px;
  }

  .timer-label {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 9px;
    color: #89877e;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .timer-label strong {
    color: #737b5a;
    font-size: 20px;
    font-family: Georgia, serif;
  }

  .timer-label strong.urgent {
    color: #b96d4e;
  }

  .timer-fill {
    height: 100%;
    background: #858a6b;
    transition: width 1s linear;
  }

  .timer-fill.urgent {
    background: #b96d4e;
  }

  .question-meta {
    display: flex;
    align-items: center;
    gap: 12px;
    margin-bottom: 20px;
  }

  .difficulty-pill {
    padding: 6px 11px;
    border-radius: 20px;
    font-size: 10px;
    font-weight: 700;
  }

  .difficulty-pill.easy {
    background: #e1eadf;
    color: #54734f;
  }

  .difficulty-pill.medium {
    background: #f0e8d5;
    color: #98753b;
  }

  .difficulty-pill.hard {
    background: #f1dfd9;
    color: #a65f49;
  }

  .points-label {
    color: #99958a;
    font-size: 9px;
    letter-spacing: 1px;
  }

  .question-area h2 {
    max-width: 680px;
    margin: 0;
    font-family: Georgia, serif;
    font-size: clamp(28px, 5vw, 42px);
    font-weight: 400;
    line-height: 1.2;
    letter-spacing: -.8px;
  }

  .answer-prompt {
    margin: 12px 0 27px;
    color: #8a887f;
    font-size: 12px;
  }

  .answers-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
  }

  .answer-option {
    display: flex;
    align-items: center;
    gap: 15px;
    width: 100%;
    min-height: 62px;
    padding: 13px 17px;
    border: 1px solid #dedbd2;
    border-radius: 3px;
    background: #fbfaf7;
    color: #33342e;
    text-align: left;
    cursor: pointer;
    transition: border .2s ease, background .2s ease;
  }

  .answer-option:not(:disabled):hover {
    border-color: #858a6b;
    background: #f0f0e9;
  }

  .answer-letter {
    display: grid;
    place-items: center;
    width: 29px;
    height: 29px;
    flex-shrink: 0;
    border: 1px solid #dedbd2;
    border-radius: 50%;
    color: #858577;
    font-size: 10px;
  }

  .answer-text {
    flex: 1;
    font-size: 13px;
  }

  .answer-indicator {
    font-size: 17px;
    font-weight: 700;
  }

  .answer-option.correct {
    border-color: #829475;
    background: #e8eee4;
    color: #496344;
  }

  .answer-option.correct .answer-letter {
    border-color: #829475;
    background: #829475;
    color: white;
  }

  .answer-option.incorrect {
    border-color: #bd806b;
    background: #f4e8e3;
    color: #995c48;
  }

  .answer-option.incorrect .answer-letter {
    border-color: #bd806b;
    background: #bd806b;
    color: white;
  }

  .answer-option:disabled {
    cursor: default;
  }

  .feedback-panel {
    margin-top: 22px;
    padding: 19px 21px;
    border-radius: 3px;
  }

  .feedback-correct {
    background: #e8eee4;
    color: #496344;
  }

  .feedback-wrong {
    background: #f4e8e3;
    color: #995c48;
  }

  .feedback-heading {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-family: Georgia, serif;
    font-size: 19px;
  }

  .feedback-panel p {
    margin: 8px 0 0;
    font-size: 12px;
    line-height: 1.7;
  }

  .feedback-panel .auto-advance {
    margin-top: 15px;
    font-size: 10px;
    letter-spacing: .5px;
    opacity: .75;
  }

  .quiz-bottom {
    display: flex;
    justify-content: space-between;
    margin-top: 60px;
    padding-top: 18px;
    border-top: 1px solid #dedbd2;
    color: #a09c91;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  /* RESULTS */

  .results-screen {
    max-width: 760px;
    margin: 0 auto;
    padding-top: 20px;
    text-align: center;
  }

  .results-screen .eyebrow {
    justify-content: center;
  }

  .results-category {
    margin: 28px 0 20px;
    color: #858577;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.5px;
  }

  .score-circle {
    display: grid;
    place-items: center;
    width: 185px;
    height: 185px;
    margin: 0 auto 30px;
    border: 1px solid #858a6b;
    border-radius: 50%;
    background: #eaece3;
  }

  .score-circle div {
    display: flex;
    flex-direction: column;
    gap: 5px;
  }

  .score-circle strong {
    font-family: Georgia, serif;
    font-size: 65px;
    font-weight: 400;
    line-height: 1;
  }

  .score-circle span {
    color: #777b64;
    font-size: 9px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .results-screen h1 {
    margin: 0;
    font-size: clamp(35px, 6vw, 51px);
    letter-spacing: -1.5px;
  }

  .result-description {
    max-width: 400px;
    margin: 15px auto 30px;
    color: #828077;
    font-size: 13px;
    line-height: 1.7;
  }

  .result-stats {
    display: flex;
    justify-content: center;
    margin: 30px 0;
    padding: 22px 0;
    border-top: 1px solid #dedbd2;
    border-bottom: 1px solid #dedbd2;
  }

  .result-stats div {
    display: flex;
    flex: 1;
    flex-direction: column;
    gap: 5px;
    border-right: 1px solid #dedbd2;
  }

  .result-stats div:last-child {
    border-right: none;
  }

  .result-stats strong {
    font-family: Georgia, serif;
    font-size: 27px;
    font-weight: 400;
  }

  .result-stats span {
    color: #89877e;
    font-size: 10px;
  }

  .results-actions {
    max-width: 420px;
    margin: 0 auto;
  }

  .primary-button {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    padding: 19px 21px;
    border: none;
    border-radius: 2px;
    background: #737b5a;
    color: white;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1.2px;
    cursor: pointer;
    transition: background .2s ease;
  }

  .primary-button:hover {
    background: #596144;
  }

  .primary-button span {
    font-size: 17px;
  }

  .secondary-button {
    width: 100%;
    margin-top: 10px;
    padding: 17px;
    border: 1px solid #dedbd2;
    border-radius: 2px;
    background: transparent;
    color: #55564e;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1px;
    cursor: pointer;
  }

  .secondary-button:hover {
    background: #eeece5;
  }

  @media (max-width: 600px) {
    .trivia-page {
      padding: 35px 18px 65px;
    }

    .category-grid {
      grid-template-columns: 1fr;
    }

    .category-card {
      min-height: 235px;
    }

    .round-info {
      margin: 28px 0 45px;
    }

    .round-info div {
      padding-left: 12px;
    }

    .round-info strong {
      font-size: 23px;
    }

    .round-info span {
      font-size: 10px;
    }

    .quiz-top {
      flex-wrap: wrap;
    }

    .question-area h2 {
      font-size: 30px;
    }

    .progress-area {
      margin: 25px 0;
    }

    .score-circle {
      width: 155px;
      height: 155px;
    }

    .score-circle strong {
      font-size: 55px;
    }
  }
</style>
