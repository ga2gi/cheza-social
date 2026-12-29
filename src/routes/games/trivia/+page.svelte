<script>
  import { onMount, onDestroy } from 'svelte';
  import { page } from '$app/state';
  import { supabase } from '$lib/supabaseClient.js';

  const venueCode = page.url.searchParams.get('venue') || '';
  const sessionToken = page.url.searchParams.get('session') || '';
  const demoMode = page.url.searchParams.get('demo') === '1';

  // ── SESSION GATE ──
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

  async function recordTriviaStart() {
    if (demoMode) return;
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
  const QUESTION_TIME = 10;
  const FEEDBACK_TIME = 1500;
  const STORAGE_KEY = 'cheza-trivia-used-v2';

  const questionBank = {
    universal: [
      // ═══════════════════════════════════════════════════════════
      // EASY (30)
      // ═══════════════════════════════════════════════════════════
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
      { id:'u51', difficulty:'Easy', question:'How many continents are there on Earth?', options:['Five','Six','Seven','Eight'], answer:2, explanation:'There are seven continents.' },
      { id:'u52', difficulty:'Easy', question:'Which planet is closest to the Sun?', options:['Venus','Mercury','Earth','Mars'], answer:1, explanation:'Mercury is the closest planet to the Sun.' },
      { id:'u53', difficulty:'Easy', question:'What is the boiling point of water at sea level?', options:['50°C','80°C','100°C','120°C'], answer:2, explanation:'Water boils at 100°C at sea level.' },
      { id:'u54', difficulty:'Easy', question:'Which month has 28 or 29 days?', options:['January','February','March','April'], answer:1, explanation:'February has 28 days, or 29 in a leap year.' },
      { id:'u55', difficulty:'Easy', question:'What is the largest mammal in the world?', options:['Elephant','Blue whale','Giraffe','Hippopotamus'], answer:1, explanation:'The blue whale is the largest animal on Earth.' },
      { id:'u56', difficulty:'Easy', question:'Which gas do humans need to breathe to survive?', options:['Nitrogen','Carbon dioxide','Oxygen','Hydrogen'], answer:2, explanation:'Humans need oxygen to breathe.' },
      { id:'u57', difficulty:'Easy', question:'How many hours are in a day?', options:['12','20','24','36'], answer:2, explanation:'A day has 24 hours.' },
      { id:'u58', difficulty:'Easy', question:'Which is the largest desert in the world?', options:['Sahara','Gobi','Antarctic','Kalahari'], answer:2, explanation:'The Antarctic Desert is the largest desert in the world.' },
      { id:'u59', difficulty:'Easy', question:'How many players are on a football (soccer) team on the pitch?', options:['Nine','Ten','Eleven','Twelve'], answer:2, explanation:'A football team has eleven players on the pitch.' },
      { id:'u60', difficulty:'Easy', question:'Which is the tallest mountain in the world?', options:['Kilimanjaro','Mount Everest','K2','Denali'], answer:1, explanation:'Mount Everest is the tallest mountain above sea level.' },
      { id:'u61', difficulty:'Easy', question:'Which animal is known for changing colour?', options:['Zebra','Chameleon','Elephant','Lion'], answer:1, explanation:'Chameleons are known for changing colour.' },
      { id:'u62', difficulty:'Easy', question:'What is the main language spoken in France?', options:['Spanish','German','French','Italian'], answer:2, explanation:'French is the main language spoken in France.' },
      { id:'u63', difficulty:'Easy', question:'How many wheels does a bicycle have?', options:['One','Two','Three','Four'], answer:1, explanation:'A bicycle has two wheels.' },
      { id:'u64', difficulty:'Easy', question:'Which is the coldest season of the year?', options:['Summer','Spring','Autumn','Winter'], answer:3, explanation:'Winter is the coldest season.' },
      { id:'u65', difficulty:'Easy', question:'What is the colour of chlorophyll in plants?', options:['Red','Blue','Green','Yellow'], answer:2, explanation:'Chlorophyll is green, which is why plants look green.' },

      // ═══════════════════════════════════════════════════════════
      // MEDIUM (40)
      // ═══════════════════════════════════════════════════════════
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
      { id:'u29', difficulty:'Medium', question:'Which blood type is commonly called the universal red-cell donor?', options:['AB positive','A negative','O negative','B positive'], answer:2, explanation:'O negative red blood cells are commonly used in emergency transfusions when blood type is unknown.' },
      { id:'u30', difficulty:'Medium', question:'Which country is famous for inventing the tango?', options:['Brazil','Argentina','Spain','Mexico'], answer:1, explanation:'The tango developed in the Río de la Plata region, especially Argentina and Uruguay.' },
      { id:'u31', difficulty:'Medium', question:'What is the process by which plants make food using sunlight?', options:['Respiration','Photosynthesis','Fermentation','Pollination'], answer:1, explanation:'Photosynthesis converts light energy into chemical energy.' },
      { id:'u32', difficulty:'Medium', question:'Which is the largest internal organ in the human body?', options:['Heart','Liver','Lungs','Kidney'], answer:1, explanation:'The liver is the largest internal organ.' },
      { id:'u33', difficulty:'Medium', question:'Which famous ship sank on its maiden voyage in 1912?', options:['Britannic','Titanic','Queen Mary','Mayflower'], answer:1, explanation:'The RMS Titanic sank during its maiden voyage in 1912.' },
      { id:'u34', difficulty:'Medium', question:'Which country is home to the city of Marrakech?', options:['Morocco','Algeria','Tunisia','Egypt'], answer:0, explanation:'Marrakech is a major city in Morocco.' },
      { id:'u35', difficulty:'Medium', question:'What is the name of the galaxy that contains our Solar System?', options:['Andromeda','Whirlpool','Milky Way','Sombrero'], answer:2, explanation:'Our Solar System is located in the Milky Way.' },
      { id:'u66', difficulty:'Medium', question:'Who painted the Mona Lisa?', options:['Michelangelo','Leonardo da Vinci','Raphael','Vincent van Gogh'], answer:1, explanation:'Leonardo da Vinci painted the Mona Lisa.' },
      { id:'u67', difficulty:'Medium', question:'Which is the largest ocean on Earth by area?', options:['Atlantic','Pacific','Indian','Arctic'], answer:1, explanation:'The Pacific Ocean is the largest ocean by area.' },
      { id:'u68', difficulty:'Medium', question:'What is the capital city of Australia?', options:['Sydney','Melbourne','Canberra','Perth'], answer:2, explanation:'Canberra is the capital city of Australia.' },
      { id:'u69', difficulty:'Medium', question:'In which year did World War II end?', options:['1943','1944','1945','1946'], answer:2, explanation:'World War II ended in 1945.' },
      { id:'u70', difficulty:'Medium', question:'Which chemical element has the symbol "O"?', options:['Gold','Oxygen','Osmium','Ozone'], answer:1, explanation:'O is the chemical symbol for oxygen.' },
      { id:'u71', difficulty:'Medium', question:'What is the longest river in Africa?', options:['Congo','Nile','Niger','Zambezi'], answer:1, explanation:'The Nile is the longest river in Africa.' },
      { id:'u72', difficulty:'Medium', question:'Which animal is the fastest land animal?', options:['Cheetah','Lion','Horse','Ostrich'], answer:0, explanation:'The cheetah is the fastest land animal.' },
      { id:'u73', difficulty:'Medium', question:'Who developed the theory of relativity?', options:['Isaac Newton','Albert Einstein','Galileo Galilei','Nikola Tesla'], answer:1, explanation:'Albert Einstein developed the theory of relativity.' },
      { id:'u74', difficulty:'Medium', question:'What is the tallest mountain in Africa?', options:['Mount Kenya','Mount Kilimanjaro','Mount Elgon','Ras Dashen'], answer:1, explanation:'Mount Kilimanjaro is the tallest mountain in Africa.' },
      { id:'u75', difficulty:'Medium', question:'Which country is known as the Land of the Rising Sun?', options:['China','South Korea','Japan','Thailand'], answer:2, explanation:'Japan is known as the Land of the Rising Sun.' },
      { id:'u76', difficulty:'Medium', question:'In which year did the Berlin Wall fall?', options:['1987','1988','1989','1990'], answer:2, explanation:'The Berlin Wall fell in 1989.' },
      { id:'u77', difficulty:'Medium', question:'What is the smallest country in the world by area?', options:['Monaco','Vatican City','Nauru','San Marino'], answer:1, explanation:'Vatican City is the smallest country in the world.' },
      { id:'u78', difficulty:'Medium', question:'How many bones are in the adult human body?', options:['186','206','226','246'], answer:1, explanation:'The adult human body has 206 bones.' },
      { id:'u79', difficulty:'Medium', question:'Which gas makes up most of Earth’s atmosphere?', options:['Oxygen','Nitrogen','Carbon dioxide','Argon'], answer:1, explanation:'Nitrogen makes up about 78% of Earth’s atmosphere.' },
      { id:'u80', difficulty:'Medium', question:'Which is the largest country in the world by land area?', options:['Canada','China','Russia','United States'], answer:2, explanation:'Russia is the largest country by land area.' },
      { id:'u81', difficulty:'Medium', question:'What is the capital city of Canada?', options:['Toronto','Vancouver','Ottawa','Montreal'], answer:2, explanation:'Ottawa is the capital of Canada.' },
      { id:'u82', difficulty:'Medium', question:'Who was the first person to walk on the Moon?', options:['Buzz Aldrin','Yuri Gagarin','Neil Armstrong','Michael Collins'], answer:2, explanation:'Neil Armstrong was the first person to walk on the Moon.' },
      { id:'u83', difficulty:'Medium', question:'Which vitamin is produced when skin is exposed to sunlight?', options:['Vitamin A','Vitamin B12','Vitamin C','Vitamin D'], answer:3, explanation:'Vitamin D is produced when skin is exposed to sunlight.' },
      { id:'u84', difficulty:'Medium', question:'Which planet is known for its Great Red Spot?', options:['Mars','Jupiter','Saturn','Neptune'], answer:1, explanation:'Jupiter has the Great Red Spot, a giant storm.' },
      { id:'u85', difficulty:'Medium', question:'What is the currency of the United Kingdom?', options:['Euro','Dollar','Pound sterling','Franc'], answer:2, explanation:'The United Kingdom uses the pound sterling.' },

      // ═══════════════════════════════════════════════════════════
      // HARD (30)
      // ═══════════════════════════════════════════════════════════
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
      { id:'u50', difficulty:'Hard', question:'Which strait separates Asia from North America?', options:['Strait of Gibraltar','Bering Strait','Bosporus','Strait of Malacca'], answer:1, explanation:'The Bering Strait separates Russia and Alaska.' },
      { id:'u86', difficulty:'Hard', question:'Which ancient wonder of the world was located in Alexandria, Egypt?', options:['Hanging Gardens','Lighthouse of Alexandria','Colossus of Rhodes','Temple of Artemis'], answer:1, explanation:'The Lighthouse (Pharos) of Alexandria was one of the Seven Wonders.' },
      { id:'u87', difficulty:'Hard', question:'Who is credited with the invention of the printing press in Europe?', options:['Galileo Galilei','Johannes Gutenberg','Leonardo da Vinci','Isaac Newton'], answer:1, explanation:'Johannes Gutenberg invented the movable-type printing press in Europe around 1440.' },
      { id:'u88', difficulty:'Hard', question:'Which is the deepest freshwater lake in the world?', options:['Lake Superior','Lake Baikal','Lake Tanganyika','Caspian Sea'], answer:1, explanation:'Lake Baikal in Siberia is the deepest and oldest freshwater lake in the world.' },
      { id:'u89', difficulty:'Hard', question:'Which is the only mammal capable of true flight?', options:['Flying squirrel','Bat','Sugar glider','Colugo'], answer:1, explanation:'Bats are the only mammals capable of sustained flight.' },
      { id:'u90', difficulty:'Hard', question:'Which country has the most time zones?', options:['Russia','China','France','United States'], answer:2, explanation:'France has the most time zones because of its overseas territories.' },
      { id:'u91', difficulty:'Hard', question:'What is the term for the study of the origin and history of words?', options:['Phonetics','Etymology','Syntax','Semantics'], answer:1, explanation:'Etymology is the study of the origin and history of words.' },
      { id:'u92', difficulty:'Hard', question:'Which ancient city was buried by Mount Vesuvius in 79 AD?', options:['Athens','Pompeii','Carthage','Troy'], answer:1, explanation:'Pompeii was buried by the eruption of Mount Vesuvius in 79 AD.' },
      { id:'u93', difficulty:'Hard', question:'Which scientist proposed the three laws of planetary motion?', options:['Nicolaus Copernicus','Johannes Kepler','Galileo Galilei','Isaac Newton'], answer:1, explanation:'Johannes Kepler proposed the three laws of planetary motion.' },
      { id:'u94', difficulty:'Hard', question:'What is the chemical name for common table salt?', options:['Sodium bicarbonate','Sodium chloride','Potassium chloride','Calcium carbonate'], answer:1, explanation:'Table salt is sodium chloride (NaCl).' },
      { id:'u95', difficulty:'Hard', question:'Which mountain range separates Europe from Asia?', options:['Alps','Himalayas','Ural Mountains','Pyrenees'], answer:2, explanation:'The Ural Mountains separate Europe from Asia.' },
      { id:'u96', difficulty:'Hard', question:'Which is the largest species of shark?', options:['Great white shark','Whale shark','Tiger shark','Basking shark'], answer:1, explanation:'The whale shark is the largest fish in the world.' },
      { id:'u97', difficulty:'Hard', question:'In which year did the French Revolution begin?', options:['1776','1789','1799','1804'], answer:1, explanation:'The French Revolution began in 1789.' },
      { id:'u98', difficulty:'Hard', question:'What is the name of the highest mountain range in the world?', options:['Andes','Rockies','Alps','Himalayas'], answer:3, explanation:'The Himalayas include Mount Everest, the highest mountain in the world.' },
      { id:'u99', difficulty:'Hard', question:'Which is the largest island in the world?', options:['Borneo','Madagascar','Greenland','New Guinea'], answer:2, explanation:'Greenland is the largest island in the world (Australia is considered a continent).' },
      { id:'u100', difficulty:'Hard', question:'Who wrote the play Romeo and Juliet?', options:['Charles Dickens','William Shakespeare','Jane Austen','Mark Twain'], answer:1, explanation:'William Shakespeare wrote Romeo and Juliet.' }
    ],

    kenyan: [
      // ═══════════════════════════════════════════════════════════
      // EASY (30)
      // ═══════════════════════════════════════════════════════════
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
      { id:'k51', difficulty:'Easy', question:'What is the official name of Kenya?', options:['Republic of Kenya','Kingdom of Kenya','State of Kenya','Union of Kenya'], answer:0, explanation:'Kenya is officially the Republic of Kenya.' },
      { id:'k52', difficulty:'Easy', question:'Which ocean borders Kenya to the south-east?', options:['Atlantic Ocean','Indian Ocean','Pacific Ocean','Arctic Ocean'], answer:1, explanation:'Kenya is bordered by the Indian Ocean to the south-east.' },
      { id:'k53', difficulty:'Easy', question:'What is the term for Kenya’s parliament?', options:['Congress','National Assembly','Parliament of Kenya','House of Commons'], answer:2, explanation:'Kenya’s legislature is the Parliament of Kenya.' },
      { id:'k54', difficulty:'Easy', question:'Which Kenyan city is called the "Green City in the Sun"?', options:['Mombasa','Kisumu','Nairobi','Nakuru'], answer:2, explanation:'Nairobi is nicknamed the "Green City in the Sun".' },
      { id:'k55', difficulty:'Easy', question:'How many colours are on the Kenyan flag?', options:['Two','Three','Four','Five'], answer:2, explanation:'The Kenyan flag has four colours: black, red, green, and white.' },
      { id:'k56', difficulty:'Easy', question:'What is Kenya’s time zone?', options:['UTC+1','UTC+2','UTC+3','UTC+4'], answer:2, explanation:'Kenya uses East Africa Time (UTC+3).' },
      { id:'k57', difficulty:'Easy', question:'What is the name of the largest city in Kenya by population?', options:['Mombasa','Nakuru','Nairobi','Kisumu'], answer:2, explanation:'Nairobi is the largest city in Kenya by population.' },
      { id:'k58', difficulty:'Easy', question:'Which Kenyan athlete is famous for the 800-metre world record?', options:['Eliud Kipchoge','David Rudisha','Conseslus Kipruto','Timothy Cheruiyot'], answer:1, explanation:'David Rudisha set the men’s 800-metre world record at the 2012 Olympics.' },
      { id:'k59', difficulty:'Easy', question:'What is the name of the Kenyan national airline?', options:['Kenya Airways','Air Kenya','Kenya Airlines','East African Airways'], answer:0, explanation:'Kenya Airways is the national carrier.' },
      { id:'k60', difficulty:'Easy', question:'What is Kenya’s main export crop?', options:['Coffee','Tea','Cotton','Sisal'], answer:1, explanation:'Tea is Kenya’s leading export crop.' },
      { id:'k61', difficulty:'Easy', question:'How many players are on a rugby sevens team on the pitch?', options:['Five','Six','Seven','Eight'], answer:2, explanation:'Rugby sevens has seven players per team on the pitch.' },
      { id:'k62', difficulty:'Easy', question:'What is the name of the highest mountain in Kenya?', options:['Mount Elgon','Mount Kenya','Mount Longonot','Mount Kilimanjaro'], answer:1, explanation:'Mount Kenya is the highest mountain in Kenya and the second-highest in Africa.' },
      { id:'k63', difficulty:'Easy', question:'Which Kenyan city is known as the "home of champions"?', options:['Thika','Eldoret','Malindi','Garissa'], answer:1, explanation:'Eldoret is widely known as the "home of champions" for its running heritage.' },
      { id:'k64', difficulty:'Easy', question:'What is the name of Kenya’s largest lake?', options:['Lake Victoria','Lake Turkana','Lake Naivasha','Lake Baringo'], answer:0, explanation:'Lake Victoria is Kenya’s largest lake.' },

      // ═══════════════════════════════════════════════════════════
      // MEDIUM (40)
      // ═══════════════════════════════════════════════════════════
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
      { id:'k65', difficulty:'Medium', question:'Which Kenyan city is known for its tea plantations?', options:['Kericho','Lodwar','Garissa','Narok'], answer:0, explanation:'Kericho is Kenya’s centre of tea production.' },
      { id:'k66', difficulty:'Medium', question:'Which river is the longest in Kenya?', options:['Athi River','Tana River','Ewaso Ng’iro','Nzoia River'], answer:1, explanation:'The Tana River is Kenya’s longest river.' },
      { id:'k67', difficulty:'Medium', question:'What is the name of the Kenyan national rugby sevens team?', options:['Shujaa','Harambee Stars','Harambee Starlets','Shujaa wa Kenya'], answer:0, explanation:'The Kenya national rugby sevens team is nicknamed Shujaa.' },
      { id:'k68', difficulty:'Medium', question:'Which Kenyan city is the country’s second-largest by population?', options:['Kisumu','Mombasa','Nakuru','Eldoret'], answer:1, explanation:'Mombasa is Kenya’s second-largest city by population.' },
      { id:'k69', difficulty:'Medium', question:'What does the name "Harambee" mean in Kiswahili?', options:['Unity','All pull together','Strength','Freedom'], answer:1, explanation:'"Harambee" means "all pull together" — a Kenyan tradition of community effort.' },
      { id:'k70', difficulty:'Medium', question:'Which Kenyan national park is famous for its elephants with Mount Kilimanjaro in the background?', options:['Tsavo West','Amboseli','Aberdare','Meru'], answer:1, explanation:'Amboseli National Park is famous for its elephants and views of Kilimanjaro.' },
      { id:'k71', difficulty:'Medium', question:'Which Kenya county borders Uganda to the west?', options:['Narok','Busia','Kajiado','Garissa'], answer:1, explanation:'Busia County lies on the Kenya–Uganda border.' },
      { id:'k72', difficulty:'Medium', question:'Which is the largest river flowing into Lake Victoria in Kenya?', options:['Tana River','Nzoia River','Yala River','Sondu Miriu'], answer:1, explanation:'The Nzoia is the largest Kenyan river flowing into Lake Victoria.' },
      { id:'k73', difficulty:'Medium', question:'Which Kenyan athlete is famous for the marathon world record?', options:['Eliud Kipchoge','Paul Tergat','Wilson Kipsang','Daniel Wanjiru'], answer:0, explanation:'Eliud Kipchoge holds the official marathon world record.' },
      { id:'k74', difficulty:'Medium', question:'Which Kenyan community is associated with the Maasai jumping dance?', options:['Maasai','Kikuyu','Luo','Somali'], answer:0, explanation:'The Maasai are known for their adumu jumping dance.' },
      { id:'k75', difficulty:'Medium', question:'What is the name of the famous Kenyan athlete who won the 2012 Olympic 800m gold?', options:['David Rudisha','Eliud Kipchoge','Jairus Birech','Conseslus Kipruto'], answer:0, explanation:'David Rudisha won gold in the 800m at the 2012 London Olympics.' },
      { id:'k76', difficulty:'Medium', question:'What is the name of Kenya’s national flower?', options:['Protea','Tropical Hibiscus','Acacia','Rose'], answer:1, explanation:'Kenya’s national flower is often listed as the tropical hibiscus.' },
      { id:'k77', difficulty:'Medium', question:'Which Kenyan town is famous for the annual cultural festival that attracts many tourists?', options:['Lamu','Kitale','Narok','Embu'], answer:0, explanation:'The Lamu Cultural Festival is one of Kenya’s biggest cultural festivals.' },
      { id:'k78', difficulty:'Medium', question:'Which Kenyan national park is known for its big cats, especially lions?', options:['Nairobi National Park','Tsavo East','Maasai Mara','Amboseli'], answer:2, explanation:'The Maasai Mara is especially famous for its big cat populations.' },
      { id:'k79', difficulty:'Medium', question:'What is the official language of Kenya’s parliament?', options:['Kikuyu','English','Kiswahili','Luo'], answer:1, explanation:'English is the main language used in Kenya’s Parliament.' },
      { id:'k80', difficulty:'Medium', question:'Which Kenyan river flows through Nairobi’s city centre?', options:['Nairobi River','Athi River','Tana River','Ngong River'], answer:0, explanation:'The Nairobi River flows through the city of Nairobi.' },
      { id:'k81', difficulty:'Medium', question:'Which is Kenya’s largest city by land area?', options:['Nairobi','Mombasa','Kisumu','Nakuru'], answer:0, explanation:'Nairobi is Kenya’s largest city by land area (as a city-county).' },
      { id:'k82', difficulty:'Medium', question:'Which Kenyan community is famous for the Kakamega Forest?', options:['Isukha','Kikuyu','Turkana','Samburu'], answer:0, explanation:'The Isukha community is associated with the Kakamega Forest area.' },
      { id:'k83', difficulty:'Medium', question:'What is the name of Kenya’s largest sports stadium?', options:['Kasarani Stadium','Nyayo National Stadium','Afraha Stadium','Moi Stadium'], answer:0, explanation:'Kasarani Stadium (Moi International Sports Centre) is Kenya’s largest stadium.' },
      { id:'k84', difficulty:'Medium', question:'Which is the highest mountain range in Kenya?', options:['Aberdare Range','Taita Hills','Chyulu Hills','Ngong Hills'], answer:0, explanation:'The Aberdare Range is the highest mountain range in Kenya.' },
      { id:'k85', difficulty:'Medium', question:'Which Kenyan city is known as the "City in the Sun"?', options:['Mombasa','Nairobi','Kisumu','Nakuru'], answer:1, explanation:'Nairobi is known as the "Green City in the Sun".' },
      { id:'k86', difficulty:'Medium', question:'Which county is Kenya’s largest by land area?', options:['Turkana','Marsabit','Wajir','Garissa'], answer:0, explanation:'Turkana County is Kenya’s largest county by land area.' },
      { id:'k87', difficulty:'Medium', question:'Which is the deepest lake in Kenya?', options:['Lake Turkana','Lake Naivasha','Lake Baringo','Lake Victoria'], answer:0, explanation:'Lake Turkana is Kenya’s deepest lake.' },

      // ═══════════════════════════════════════════════════════════
      // HARD (30)
      // ═══════════════════════════════════════════════════════════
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
      { id:'k50', difficulty:'Hard', question:'Which Kenyan coastal forest is famous for its biodiversity and nearby sacred Kaya forests?', options:['Arabuko-Sokoke Forest','Karura Forest','Mau Forest','Kakamega Forest'], answer:0, explanation:'Arabuko-Sokoke is a major coastal forest with remarkable biodiversity.' },
      { id:'k88', difficulty:'Hard', question:'Which is the highest mountain in Kenya after Mount Kenya?', options:['Mount Elgon','Mount Longonot','Aberdare Range','Mount Satima'], answer:0, explanation:'Mount Elgon is the second-highest mountain in Kenya.' },
      { id:'k89', difficulty:'Hard', question:'What is the name of the highest peak on Mount Kenya?', options:['Batian','Nelion','Point Lenana','Mawenzi'], answer:0, explanation:'Batian is the highest peak on Mount Kenya at 5,199 metres.' },
      { id:'k90', difficulty:'Hard', question:'Which county borders Kenya to the north with Ethiopia?', options:['Marsabit','Turkana','Mandera','Wajir'], answer:0, explanation:'Marsabit County shares a border with Ethiopia.' },
      { id:'k91', difficulty:'Hard', question:'Which Kenyan lake is Africa’s largest freshwater lake by surface area?', options:['Lake Turkana','Lake Victoria','Lake Naivasha','Lake Baringo'], answer:1, explanation:'Lake Victoria is Africa’s largest freshwater lake by surface area.' },
      { id:'k92', difficulty:'Hard', question:'What was the name of the colonial-era legislative council in Kenya?', options:['Legislative Council','Kenya Assembly','East Africa Council','Colonial Parliament'], answer:0, explanation:'The Legislative Council (LegCo) was the colonial legislature in Kenya.' },
      { id:'k93', difficulty:'Hard', question:'Which Kenyan town is famous for the annual Maralal International Camel Derby?', options:['Maralal','Nanyuki','Voi','Kitale'], answer:0, explanation:'The event is held in Maralal in Samburu County.' },
      { id:'k94', difficulty:'Hard', question:'Which Kenyan forest is famous for being one of the largest indigenous forests in East Africa?', options:['Mau Forest','Karura Forest','Arabuko-Sokoke Forest','Kakamega Forest'], answer:0, explanation:'The Mau Forest Complex is the largest indigenous montane forest in East Africa.' },
      { id:'k95', difficulty:'Hard', question:'Which Kenyan county is home to the Ol Pejeta Conservancy?', options:['Laikipia','Nakuru','Narok','Kajiado'], answer:0, explanation:'Ol Pejeta Conservancy is located in Laikipia County.' },
      { id:'k96', difficulty:'Hard', question:'Which Kenyan town is famous for the production of sisal?', options:['Voi','Malindi','Kitale','Nyeri'], answer:0, explanation:'Voi is known for its sisal plantations in Taita-Taveta County.' },
      { id:'k97', difficulty:'Hard', question:'Which Kenyan river is the second-longest in the country?', options:['Athi River','Ewaso Ng’iro','Tana River','Nzoia River'], answer:1, explanation:'The Ewaso Ng’iro is Kenya’s second-longest river.' },
      { id:'k98', difficulty:'Hard', question:'Which Kenyan lake is known for its high salinity?', options:['Lake Baringo','Lake Magadi','Lake Naivasha','Lake Victoria'], answer:1, explanation:'Lake Magadi is a saline lake famous for its soda ash production.' },
      { id:'k99', difficulty:'Hard', question:'Which Kenyan county is home to the Kakamega Forest?', options:['Kakamega','Nyeri','Kisumu','Migori'], answer:0, explanation:'Kakamega Forest is located in Kakamega County, western Kenya.' },
      { id:'k100', difficulty:'Hard', question:'Which historical site in Kenya is known for the Gedi Ruins?', options:['Watamu','Malindi','Lamu','Mombasa'], answer:0, explanation:'The Gedi Ruins are located near Watamu, on the Kenyan coast.' }
    ]
  };

  let category = 'universal';
  let questions = [];
  let currentIndex = 0;
  let score = 0;
  let selectedAnswer = null;
  let answered = false;
  let screen = 'mode-choice';
  let roundNumber = 0;
  let secondsLeft = QUESTION_TIME;
  let usedQuestions = { universal: [], kenyan: [] };
  let timerId = null;
  let advanceTimer = null;

  // MULTIPLAYER STATE
  const MULTIPLAYER_TIME = 15;
  let mpNickname = '';
  let mpJoinCode = '';
  let mpError = '';
  let mpLoading = false;
  let mpRoom = null;
  let mpPlayer = null;
  let mpToken = null;
  let mpIsHost = false;
  let mpPlayers = [];
  let mpAnswers = [];
  let mpQuestion = null;
  let mpQuestionIndex = -1;
  let mpSelectedAnswer = null;
  let mpFeedback = null;
  let mpSecondsLeft = MULTIPLAYER_TIME;
  let mpChannel = null;
  let mpTimerId = null;
  let mpAdvanceStarted = false;
  let mpDeadline = null;

  // Pending category for the multiplayer flow when a user has already picked
  // "Universal · Multiplayer" or "Kenyan · Multiplayer" from the group-categories grid.
  let pendingMultiplayerCategory = null;

  $: mpMyAnswer = mpAnswers.find(a => a.player_id === mpPlayer?.id && a.question_index === mpQuestionIndex);
  $: mpAnsweredCount = mpAnswers.filter(a => a.question_index === mpQuestionIndex).length;
  $: mpLeaderboard = [...mpPlayers].sort((a, b) => b.score - a.score || a.nickname.localeCompare(b.nickname));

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

    checkSession();
  });

  onDestroy(() => {
    stopTimers();
    clearMultiplayerSubscription();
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

    recordTriviaStart();

    startTimer();
  }

  function chooseCategory(value) {
    category = value;
    startRound();
  }

  function chooseMultiplayerCategory(value) {
    pendingMultiplayerCategory = value;
    mpError = '';
    screen = 'mp-menu';
  }

  function openMultiplayerMenu() {
    pendingMultiplayerCategory = null;
    mpError = '';
    screen = 'mp-menu';
  }

  function startCreatingRoom() {
    mpError = '';
    if (pendingMultiplayerCategory) {
      createMultiplayerRoom(pendingMultiplayerCategory);
    } else {
      screen = 'mp-create';
    }
  }

  function goToModeChoice() {
    stopTimers();
    pendingMultiplayerCategory = null;
    mpError = '';
    screen = 'mode-choice';
  }

  function goToSoloCategories() {
    mpError = '';
    screen = 'solo-categories';
  }

  function goToGroupCategories() {
    mpError = '';
    screen = 'group-categories';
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
    screen = 'mode-choice';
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

  // MULTIPLAYER
  function createPlayerToken() {
    const bytes = new Uint8Array(32);
    crypto.getRandomValues(bytes);
    return Array.from(bytes, b => b.toString(16).padStart(2, '0')).join('');
  }

  function buildMultiplayerQuestions(selectedCategory) {
    const bank = questionBank[selectedCategory];
    const easy = shuffle(bank.filter(q => q.difficulty === 'Easy'));
    const medium = shuffle(bank.filter(q => q.difficulty === 'Medium'));
    const hard = shuffle(bank.filter(q => q.difficulty === 'Hard'));
    return shuffle([...easy.slice(0, 3), ...medium.slice(0, 4), ...hard.slice(0, 3)]);
  }

  function stopMultiplayerTimer() {
    if (mpTimerId !== null) { clearInterval(mpTimerId); mpTimerId = null; }
  }

  function clearMultiplayerSubscription() {
    stopMultiplayerTimer();
    if (mpChannel) { supabase.removeChannel(mpChannel); mpChannel = null; }
  }

  function setMultiplayerError(error) {
    mpError = error?.message || String(error);
    console.error('Trivia multiplayer:', error);
  }

  async function loadMultiplayerData() {
    if (!mpRoom) return;
    const [playersResult, answersResult] = await Promise.all([
      supabase.from('cs_trivia_players')
        .select('id, room_id, nickname, score, is_host, joined_at, last_seen')
        .eq('room_id', mpRoom.id).order('joined_at', { ascending: true }),
      supabase.from('cs_trivia_answers')
        .select('id, player_id, question_index, is_correct, points')
        .eq('room_id', mpRoom.id)
    ]);
    if (playersResult.error) console.error(playersResult.error);
    else mpPlayers = playersResult.data || [];
    if (answersResult.error) console.error(answersResult.error);
    else mpAnswers = answersResult.data || [];
  }

  function startMultiplayerClock() {
    stopMultiplayerTimer();
    if (!mpDeadline) return;
    mpAdvanceStarted = false;
    const tick = async () => {
      mpSecondsLeft = Math.max(0, Math.ceil((new Date(mpDeadline).getTime() - Date.now()) / 1000));
      if (mpSecondsLeft === 0 && mpIsHost && !mpAdvanceStarted) {
        mpAdvanceStarted = true;
        stopMultiplayerTimer();
        await advanceMultiplayerQuestion();
      }
    };
    tick();
    mpTimerId = setInterval(tick, 250);
  }

  async function connectToMultiplayerRoom() {
    if (!mpRoom) return;
    clearMultiplayerSubscription();
    mpChannel = supabase.channel(`trivia-room-${mpRoom.id}`)
      .on('postgres_changes', { event: '*', schema: 'public', table: 'cs_trivia_rooms', filter: `id=eq.${mpRoom.id}` }, async payload => {
        if (!payload.new?.id) return;
        const updated = payload.new;
        const changedQuestion = updated.question_index !== mpQuestionIndex;
        mpRoom = updated;
        mpQuestionIndex = updated.question_index;
        mpQuestion = updated.current_question;
        mpDeadline = updated.question_deadline;
        if (updated.status === 'finished') {
          stopMultiplayerTimer(); await loadMultiplayerData(); screen = 'mp-results';
        } else if (updated.status === 'playing') {
          screen = 'mp-playing';
          if (changedQuestion) { mpSelectedAnswer = null; mpFeedback = null; await loadMultiplayerData(); }
          startMultiplayerClock();
        } else if (updated.status === 'waiting') screen = 'mp-lobby';
      })
      .on('postgres_changes', { event: '*', schema: 'public', table: 'cs_trivia_players', filter: `room_id=eq.${mpRoom.id}` }, loadMultiplayerData)
      .on('postgres_changes', { event: '*', schema: 'public', table: 'cs_trivia_answers', filter: `room_id=eq.${mpRoom.id}` }, loadMultiplayerData)
      .subscribe();
    await loadMultiplayerData();
    mpQuestionIndex = mpRoom.question_index ?? -1;
    mpQuestion = mpRoom.current_question;
    mpDeadline = mpRoom.question_deadline;
    if (mpRoom.status === 'playing') { screen = 'mp-playing'; startMultiplayerClock(); }
    else if (mpRoom.status === 'finished') { screen = 'mp-results'; }
    else screen = 'mp-lobby';
  }

  async function createMultiplayerRoom(selectedCategory) {
    if (mpLoading) return;
    if (!mpNickname.trim()) { mpError = 'Enter your nickname first.'; return; }
    mpLoading = true; mpError = '';
    try {
      const token = createPlayerToken();
      const selectedQuestions = buildMultiplayerQuestions(selectedCategory);
      const { data, error } = await supabase.rpc('cs_trivia_create_room', {
        p_nickname: mpNickname.trim(), p_token: token,
        p_category: selectedCategory, p_questions: selectedQuestions,
        p_venue_code: venueCode || null
      });
      if (error) throw error;
      mpRoom = { id: data.room_id, room_code: data.room_code, status: 'waiting', category: selectedCategory, question_index: -1, current_question: null };
      mpPlayer = { id: data.player_id, nickname: data.nickname };
      mpToken = data.player_token; mpIsHost = true;
      await recordTriviaStart();
      await connectToMultiplayerRoom();
    } catch (error) { setMultiplayerError(error); }
    finally { mpLoading = false; }
  }

  async function joinMultiplayerRoom() {
    if (mpLoading) return;
    if (!mpNickname.trim() || !mpJoinCode.trim()) { mpError = 'Enter your nickname and the six-digit room code.'; return; }
    if (!/^\d{6}$/.test(mpJoinCode.trim())) { mpError = 'Room codes have six digits.'; return; }
    mpLoading = true; mpError = '';
    try {
      const token = createPlayerToken();
      const { data, error } = await supabase.rpc('cs_trivia_join_room', {
        p_room_code: mpJoinCode.trim(), p_nickname: mpNickname.trim(), p_token: token
      });
      if (error) throw error;
      const { data: room, error: roomError } = await supabase.from('cs_trivia_rooms').select('*').eq('id', data.room_id).single();
      if (roomError) throw roomError;
      mpRoom = room; mpPlayer = { id: data.player_id, nickname: data.nickname };
      mpToken = data.player_token; mpIsHost = false;
      pendingMultiplayerCategory = null;
      await connectToMultiplayerRoom();
    } catch (error) { setMultiplayerError(error); }
    finally { mpLoading = false; }
  }

  async function startMultiplayerGame() {
    if (!mpIsHost || !mpRoom || mpLoading || mpPlayers.length < 2) return;
    mpLoading = true; mpError = '';
    try {
      const { error } = await supabase.rpc('cs_trivia_start_room', { p_room_id: mpRoom.id, p_player_id: mpPlayer.id, p_token: mpToken });
      if (error) throw error;
      const { data, error: readError } = await supabase.from('cs_trivia_rooms').select('*').eq('id', mpRoom.id).single();
      if (readError) throw readError;
      mpRoom = data; mpQuestion = data.current_question; mpQuestionIndex = data.question_index; mpDeadline = data.question_deadline;
      screen = 'mp-playing'; await loadMultiplayerData(); startMultiplayerClock();
    } catch (error) { setMultiplayerError(error); }
    finally { mpLoading = false; }
  }

  async function submitMultiplayerAnswer(index) {
    if (mpSelectedAnswer !== null || !mpRoom || !mpPlayer || mpSecondsLeft <= 0) return;
    mpSelectedAnswer = index; mpError = '';
    const { data, error } = await supabase.rpc('cs_trivia_submit_answer', {
      p_room_id: mpRoom.id, p_player_id: mpPlayer.id, p_token: mpToken, p_answer_index: index
    });
    if (error) { mpSelectedAnswer = null; setMultiplayerError(error); return; }
    mpFeedback = data; await loadMultiplayerData();
  }

  async function advanceMultiplayerQuestion() {
    if (!mpIsHost || !mpRoom || !mpPlayer) return;
    const { error } = await supabase.rpc('cs_trivia_next_question', { p_room_id: mpRoom.id, p_player_id: mpPlayer.id, p_token: mpToken });
    if (error) { setMultiplayerError(error); return; }
    const { data, error: readError } = await supabase.from('cs_trivia_rooms').select('*').eq('id', mpRoom.id).single();
    if (readError) { setMultiplayerError(readError); return; }
    mpRoom = data; mpQuestion = data.current_question; mpQuestionIndex = data.question_index; mpDeadline = data.question_deadline;
    if (data.status === 'finished') { screen = 'mp-results'; stopMultiplayerTimer(); }
    else { mpSelectedAnswer = null; mpFeedback = null; await loadMultiplayerData(); startMultiplayerClock(); }
  }

  function leaveMultiplayerRoom() {
    clearMultiplayerSubscription();
    mpRoom = null; mpPlayer = null; mpToken = null; mpIsHost = false;
    mpPlayers = []; mpAnswers = []; mpQuestion = null; mpSelectedAnswer = null;
    mpFeedback = null; mpQuestionIndex = -1; mpDeadline = null; mpError = '';
    pendingMultiplayerCategory = null;
    screen = 'mode-choice';
  }
</script>

<svelte:head>
  <title>Trivia | Cheza Social</title>
  <meta name="description" content="Play Universal or Kenyan Trivia with Cheza Social." />
</svelte:head>

<div class="trivia-page">
  <div class="game-shell">

    {#if !sessionChecked}
      <section class="session-gate">
        <div class="gate-spinner"></div>
        <p>Checking your play session…</p>
      </section>

    {:else if !sessionValid}
      <section class="session-gate">
        <div class="gate-icon">!</div>
        <div class="eyebrow"><span></span> CHEZA SOCIAL ACCESS</div>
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
          <a href="https://ga2gi.github.io/cheza-social-business/#pricing" target="_blank" rel="noopener noreferrer">Add this to your venue ↗</a>
        </div>
      {/if}

      <!-- ═══════════════════════════════════════════════════════ -->
      <!-- SCREEN 1 — HOW ARE YOU PLAYING?                         -->
      <!-- ═══════════════════════════════════════════════════════ -->
      {#if screen === 'mode-choice'}
        <section class="intro-screen">
          <div class="eyebrow"><span></span> CHEZA SOCIAL PRESENTS</div>

          <h1>Let's test<br /><em>what you know.</em></h1>

          <p class="intro-copy">
            Ten questions. Ten seconds each. How are you playing today?
          </p>

          <div class="round-info">
            <div><strong>10</strong><span>Questions</span></div>
            <div><strong>10</strong><span>Seconds each</span></div>
            <div><strong>100</strong><span>Questions per category</span></div>
          </div>

          <div class="mode-grid">
            <button class="mode-card mode-solo" onclick={goToSoloCategories}>
              <span class="mode-icon">🎯</span>
              <span class="mode-kicker">ON YOUR OWN</span>
              <strong class="mode-title">Play solo</strong>
              <span class="mode-desc">Play by yourself — 10 questions, no room, no setup.</span>
              <span class="mode-cta">Play solo <span>↗</span></span>
            </button>

            <button class="mode-card mode-group" onclick={goToGroupCategories}>
              <span class="mode-icon">👥</span>
              <span class="mode-kicker">2–20 PLAYERS</span>
              <strong class="mode-title">Play as a group</strong>
              <span class="mode-desc">One person hosts a room, everyone else joins with a 6-digit code. Same questions, live scores.</span>
              <span class="mode-cta">Play as a group <span>↗</span></span>
            </button>
          </div>

          <p class="fresh-note">Fresh questions every round. You have ten seconds to answer each one.</p>
        </section>

      <!-- ═══════════════════════════════════════════════════════ -->
      <!-- SCREEN 2a — SOLO: PICK A CATEGORY                       -->
      <!-- ═══════════════════════════════════════════════════════ -->
      {:else if screen === 'solo-categories'}
        <section class="intro-screen">
          <button class="text-button back-to-mode" onclick={goToModeChoice}>← Back to mode choice</button>

          <div class="eyebrow"><span></span> PLAY SOLO</div>

          <h1>Pick your<br /><em>category.</em></h1>

          <p class="intro-copy">
            One player, ten questions, ten seconds each. Universal or Kenyan — your call.
          </p>

          <div class="category-grid">
            <button class="category-card universal-card" onclick={() => chooseCategory('universal')}>
              <span class="category-number">01</span>
              <span class="category-icon">🌍</span>
              <span class="category-title">Universal Trivia</span>
              <span class="category-description">From pop culture to science, history and everything in between.</span>
              <span class="category-bottom">PLAY SOLO <span>↗</span></span>
            </button>

            <button class="category-card kenya-card" onclick={() => chooseCategory('kenyan')}>
              <span class="category-number">02</span>
              <span class="category-icon">🇰🇪</span>
              <span class="category-title">Kenyan Trivia</span>
              <span class="category-description">Geography, history and how well you really know Kenya.</span>
              <span class="category-bottom">PLAY SOLO <span>↗</span></span>
            </button>
          </div>
        </section>

      <!-- ═══════════════════════════════════════════════════════ -->
      <!-- SCREEN 2b — GROUP: PICK A CATEGORY + HOW-TO             -->
      <!-- ═══════════════════════════════════════════════════════ -->
      {:else if screen === 'group-categories'}
        <section class="intro-screen">
          <button class="text-button back-to-mode" onclick={goToModeChoice}>← Back to mode choice</button>

          <div class="eyebrow"><span></span> PLAY AS A GROUP</div>

          <h1>Pick your<br /><em>category.</em></h1>

          <p class="intro-copy">
            Up to 20 players in one room. One person hosts, everyone else joins with the code.
          </p>

          <div class="category-grid">
            <button class="category-card universal-card multiplayer" onclick={() => chooseMultiplayerCategory('universal')}>
              <span class="category-number">01</span>
              <span class="multiplayer-badge">PLAY WITH FRIENDS</span>
              <span class="category-icon">🌍</span>
              <span class="category-title">Universal Trivia</span>
              <span class="category-description">From pop culture to science, history and everything in between.</span>
              <span class="category-bottom">HOST OR JOIN A ROOM <span>↗</span></span>
            </button>

            <button class="category-card kenya-card multiplayer" onclick={() => chooseMultiplayerCategory('kenyan')}>
              <span class="category-number">02</span>
              <span class="multiplayer-badge">PLAY WITH FRIENDS</span>
              <span class="category-icon">🇰🇪</span>
              <span class="category-title">Kenyan Trivia</span>
              <span class="category-description">Geography, history and how well you really know Kenya.</span>
              <span class="category-bottom">HOST OR JOIN A ROOM <span>↗</span></span>
            </button>
          </div>

          <div class="mp-howto">
            <div class="mp-howto-title">HOW MULTIPLAYER WORKS</div>
            <ol class="mp-howto-steps">
              <li><strong>One person hosts.</strong> Tap a category above, enter a nickname, and create a room. You'll get a <strong>6-digit code</strong>.</li>
              <li><strong>Everyone else joins.</strong> Friends tap the same category on their own phone, enter their nickname, and type the 6-digit code under "Join a room".</li>
              <li><strong>The host starts.</strong> When at least 2 players have joined, the host taps <strong>Start game</strong>.</li>
              <li><strong>Everyone plays together.</strong> All players see the same 10 questions and have 15 seconds per question. A live scoreboard updates as people answer.</li>
            </ol>
            <p class="mp-howto-note">You need at least 2 players to start. Maximum 20 players per room.</p>
          </div>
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
              <strong class:urgent={secondsLeft <= 3}>{secondsLeft}s</strong>
            </div>
            <div class="timer-track">
              <div
                class="timer-fill"
                class:urgent={secondsLeft <= 3}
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

      {:else if screen === 'mp-menu'}
        <section class="mp-panel">
          <button class="text-button" onclick={() => { mpError = ''; screen = 'group-categories'; }}>← Back to group trivia</button>
          <div class="eyebrow"><span></span> CHEZA SOCIAL MULTIPLAYER</div>
          <h1>Better <em>together.</em></h1>
          <p class="intro-copy">
            {#if pendingMultiplayerCategory}
              {pendingMultiplayerCategory === 'kenyan' ? 'Kenyan' : 'Universal'} Trivia — play with up to 20 people.
              Enter a nickname, then create a room or join one.
            {:else}
              Create a room for your group or join a game already in progress. Up to 20 players can join.
            {/if}
          </p>

          <div class="mp-reminder">
            <strong>Quick reminder:</strong> one person creates the room and shares the 6-digit code. Everyone else joins with that code on their own phone.
            The host starts the game once at least 2 players have joined. Everyone plays the same 10 questions, 15 seconds each.
          </div>

          <label class="mp-label" for="mp-nickname">YOUR NICKNAME</label>
          <input id="mp-nickname" class="mp-input" maxlength="20" bind:value={mpNickname} placeholder="Enter a nickname" autocomplete="nickname" />
          <div class="mp-actions-grid">
            <div class="mp-action-card">
              <span class="mp-card-number">01 / HOST</span>
              <h2>Create a room</h2>
              <p>
                {#if pendingMultiplayerCategory}
                  {pendingMultiplayerCategory === 'kenyan' ? 'Kenyan' : 'Universal'} Trivia — invite everyone with your six-digit code.
                {:else}
                  Choose a category and invite everyone with your six-digit code.
                {/if}
              </p>
              <button class="primary-button" disabled={mpLoading || !mpNickname.trim()} onclick={startCreatingRoom}>
                {mpLoading ? 'CREATING…' : 'CREATE ROOM'} <span>↗</span>
              </button>
            </div>
            <div class="mp-action-card">
              <span class="mp-card-number">02 / JOIN</span>
              <h2>Join a room</h2>
              <p>Have a room code? Enter it and jump into the game.</p>
              <label class="mp-label" for="mp-room-code">SIX-DIGIT ROOM CODE</label>
              <input id="mp-room-code" class="mp-input" maxlength="6" inputmode="numeric" bind:value={mpJoinCode} placeholder="000000" />
              <button class="primary-button" disabled={mpLoading || !mpNickname.trim() || mpJoinCode.trim().length !== 6} onclick={joinMultiplayerRoom}>{mpLoading ? 'JOINING…' : 'JOIN ROOM'} <span>↗</span></button>
            </div>
          </div>
          {#if mpError}<p class="mp-error">{mpError}</p>{/if}
        </section>

      {:else if screen === 'mp-create'}
        <section class="mp-panel">
          <button class="text-button" onclick={() => { mpError = ''; screen = 'mp-menu'; }}>← Back</button>
          <div class="eyebrow"><span></span> CREATE YOUR GAME</div>
          <h1>Choose your <em>category.</em></h1>
          <p class="intro-copy">Your group will answer the same 10 questions, with 15 seconds per question.</p>
          <div class="category-grid">
            <button class="category-card universal-card" disabled={mpLoading} onclick={() => createMultiplayerRoom('universal')}>
              <span class="category-number">01</span><span class="category-icon">🌍</span><span class="category-title">Universal Trivia</span><span class="category-description">Pop culture, science, history and more.</span><span class="category-bottom">{mpLoading ? 'CREATING…' : 'CREATE ROOM'} <span>↗</span></span>
            </button>
            <button class="category-card kenya-card" disabled={mpLoading} onclick={() => createMultiplayerRoom('kenyan')}>
              <span class="category-number">02</span><span class="category-icon">🇰🇪</span><span class="category-title">Kenyan Trivia</span><span class="category-description">Put your knowledge of Kenya to the test.</span><span class="category-bottom">{mpLoading ? 'CREATING…' : 'CREATE ROOM'} <span>↗</span></span>
            </button>
          </div>
          {#if mpError}<p class="mp-error">{mpError}</p>{/if}
        </section>

      {:else if screen === 'mp-lobby'}
        <section class="mp-panel mp-lobby">
          <div class="eyebrow"><span></span> ROOM LOBBY</div>
          <p class="mp-overline">SHARE THIS CODE WITH YOUR GROUP</p>
          <div class="mp-room-code">{mpRoom?.room_code}</div>
          <button class="secondary-button mp-copy-button" onclick={() => navigator.clipboard?.writeText(mpRoom?.room_code || '')}>COPY ROOM CODE</button>
          <h1>Who's <em>playing?</em></h1>
          <p class="intro-copy">{mpPlayers.length} of 20 players joined. {mpIsHost ? 'Start when everyone is ready.' : 'Waiting for the host to start the game.'}</p>
          <div class="mp-lobby-hint">
            {#if mpIsHost}
              Share the code above. Everyone should join with it on their own phone. Once <strong>at least 2 players</strong> have joined, tap <strong>Start game</strong>.
            {:else}
              You're in. The host will start the game once everyone's joined. Keep this screen open — the game will appear automatically.
            {/if}
          </div>
          <div class="mp-player-list">
            {#each mpPlayers as player, i (player.id)}
              <div class="mp-player-row"><span class="mp-player-number">{String(i + 1).padStart(2, '0')}</span><strong>{player.nickname}</strong>{#if player.is_host}<span class="mp-host-tag">HOST</span>{/if}</div>
            {/each}
          </div>
          {#if mpIsHost}
            <button class="primary-button" disabled={mpLoading || mpPlayers.length < 2} onclick={startMultiplayerGame}>{mpLoading ? 'STARTING…' : mpPlayers.length < 2 ? 'WAITING FOR PLAYERS' : 'START GAME'} <span>↗</span></button>
            <p class="fresh-note">You need at least 2 players. Maximum 20.</p>
          {:else}
            <p class="mp-waiting-note">You're in! The host will start the game shortly.</p>
          {/if}
          {#if mpError}<p class="mp-error">{mpError}</p>{/if}
          <button class="secondary-button" onclick={leaveMultiplayerRoom}>LEAVE ROOM</button>
        </section>

      {:else if screen === 'mp-playing' && mpQuestion}
        <section class="quiz-screen">
          <div class="quiz-top"><button class="text-button" onclick={leaveMultiplayerRoom}>← Leave</button><span class="round-label">MULTIPLAYER</span><span class="category-label">{mpRoom?.category === 'kenyan' ? '🇰🇪 KENYAN' : '🌍 UNIVERSAL'}</span></div>
          <div class="progress-area"><div class="progress-label"><span>QUESTION {String(mpQuestionIndex + 1).padStart(2, '0')} / 10</span><span>{mpAnsweredCount} / {mpPlayers.length} ANSWERED</span></div><div class="progress-track"><div class="progress-fill" style={`width: ${((mpQuestionIndex + 1) / 10) * 100}%`}></div></div></div>
          <div class="timer-area"><div class="timer-label"><span>TIME LEFT</span><strong class:urgent={mpSecondsLeft <= 4}>{mpSecondsLeft}s</strong></div><div class="timer-track"><div class="timer-fill" class:urgent={mpSecondsLeft <= 4} style={`width: ${(mpSecondsLeft / MULTIPLAYER_TIME) * 100}%`}></div></div></div>
          <div class="question-area"><div class="question-meta"><span class="points-label">QUESTION {mpQuestionIndex + 1} OF 10</span></div><h2>{mpQuestion.question}</h2><p class="answer-prompt">Choose your answer. Everyone gets the same 15 seconds.</p>
            <div class="answers-list">{#each mpQuestion.options as option, index}<button class="answer-option" class:selected={mpSelectedAnswer === index} class:correct={mpFeedback && mpSelectedAnswer === index && mpFeedback.correct} class:incorrect={mpFeedback && mpSelectedAnswer === index && !mpFeedback.correct} disabled={mpSelectedAnswer !== null || mpSecondsLeft <= 0} onclick={() => submitMultiplayerAnswer(index)}><span class="answer-letter">{String.fromCharCode(65 + index)}</span><span class="answer-text">{option}</span>{#if mpSelectedAnswer === index}<span class="answer-indicator">✓</span>{/if}</button>{/each}</div>
            {#if mpFeedback}<div class="feedback-panel" class:feedback-correct={mpFeedback.correct} class:feedback-wrong={!mpFeedback.correct}><div class="feedback-heading"><strong>{mpFeedback.correct ? 'Correct. Well done!' : 'Answer submitted!'}</strong><span>{mpFeedback.correct ? '+1' : '↗'}</span></div><p>{mpFeedback.explanation || 'Your answer has been recorded.'}</p><p class="auto-advance">Waiting for the next question…</p></div>{:else if mpSelectedAnswer !== null}<p class="mp-waiting-note">Answer submitted. Waiting for the next question…</p>{:else if mpSecondsLeft <= 0}<p class="mp-waiting-note">Time is up. Waiting for the host…</p>{/if}
          </div>
          <div class="quiz-bottom"><span>CHEZA SOCIAL</span><span>PLAYERS: {mpPlayers.length}</span></div>
          <div class="mp-live-leaderboard"><strong>LIVE SCORES</strong>{#each mpLeaderboard as player, i}<div><span>{i + 1}. {player.nickname}{player.id === mpPlayer?.id ? ' (YOU)' : ''}</span><b>{player.score}</b></div>{/each}</div>
          {#if mpError}<p class="mp-error">{mpError}</p>{/if}
        </section>

      {:else if screen === 'mp-results'}
        <section class="results-screen">
          <div class="eyebrow"><span></span> GAME COMPLETE</div>
          <p class="results-category">{mpRoom?.category === 'kenyan' ? '🇰🇪 KENYAN TRIVIA' : '🌍 UNIVERSAL TRIVIA'}</p>
          <h1>That's a <em>wrap.</em></h1>
          <p class="result-description">Here is how your group finished. Every point counts!</p>
          <div class="mp-final-leaderboard">{#each mpLeaderboard as player, i}<div class="mp-final-row" class:mp-winner={i === 0}><span class="mp-rank">{i === 0 ? '🏆' : String(i + 1).padStart(2, '0')}</span><strong>{player.nickname}{player.id === mpPlayer?.id ? ' (YOU)' : ''}</strong><b>{player.score} <small>PTS</small></b></div>{/each}</div>
          <div class="results-actions"><button class="primary-button" onclick={leaveMultiplayerRoom}>BACK TO TRIVIA <span>↗</span></button></div>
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
              CHANGE MODE OR CATEGORY
            </button>
          </div>

          <p class="fresh-note">Your next round will feature a fresh selection of questions.</p>
        </section>
      {/if}
    {/if}
  </div>
</div>

<style>
  :global(body) {
    background: #f7f5f0;
  }

  .trivia-page {
    min-height: 80vh;
    min-height: 100dvh;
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
    margin: 36px 0 48px;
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

  /* MODE CHOICE (new) */

  .mode-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px;
    margin-top: 8px;
  }

  .mode-card {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    text-align: left;
    min-height: 260px;
    padding: 28px 26px 24px;
    border: 1px solid #e0ddd3;
    border-radius: 4px;
    background: #fffefa;
    color: #252820;
    cursor: pointer;
    transition: transform .2s ease, box-shadow .2s ease;
  }

  .mode-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 30px #25282012;
  }

  .mode-solo {
    background: #eaece3;
  }

  .mode-group {
    background: #efe6dc;
    border-color: #737b5a;
    box-shadow: inset 0 0 0 1px #737b5a;
  }

  .mode-icon {
    font-size: 34px;
    margin-bottom: 14px;
  }

  .mode-kicker {
    color: #8c8c7e;
    font-size: 9px;
    letter-spacing: 1.4px;
    font-weight: 700;
    margin-bottom: 12px;
  }

  .mode-title {
    font-family: Georgia, serif;
    font-size: 28px;
    font-weight: 400;
    margin-bottom: 10px;
    line-height: 1.1;
  }

  .mode-desc {
    color: #77776f;
    font-size: 13px;
    line-height: 1.65;
    margin-bottom: 22px;
    flex: 1;
  }

  .mode-cta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    width: 100%;
    padding-top: 16px;
    border-top: 1px solid #dedbd2;
    color: #6d7455;
    font-size: 10px;
    font-weight: 700;
    letter-spacing: 1px;
  }

  .mode-cta span {
    font-size: 17px;
  }

  /* BACK LINK ON CATEGORY SCREENS */
  .back-to-mode {
    margin-bottom: 24px;
    display: inline-block;
  }

  /* CATEGORY SCREENS */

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

  .category-card.multiplayer {
    border-color: #737b5a;
    box-shadow: inset 0 0 0 1px #737b5a;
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

  .multiplayer-badge {
    display: inline-block;
    align-self: flex-start;
    margin-top: 10px;
    padding: 4px 9px;
    background: #737b5a;
    color: white;
    font-size: 8px;
    letter-spacing: 1.4px;
    font-weight: 800;
    border-radius: 3px;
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

  /* MULTIPLAYER HOW-TO (group-categories screen) */

  .mp-howto {
    margin-top: 32px;
    padding: 22px 24px;
    background: #fbfaf7;
    border: 1px solid #dedbd2;
    border-radius: 4px;
  }

  .mp-howto-title {
    color: #737b5a;
    font-size: 10px;
    font-weight: 800;
    letter-spacing: 1.6px;
    margin-bottom: 14px;
  }

  .mp-howto-steps {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    gap: 12px;
    counter-reset: mp-step;
  }

  .mp-howto-steps li {
    position: relative;
    padding-left: 34px;
    color: #55564e;
    font-size: 13px;
    line-height: 1.6;
    counter-increment: mp-step;
  }

  .mp-howto-steps li::before {
    content: counter(mp-step);
    position: absolute;
    left: 0;
    top: 0;
    width: 22px;
    height: 22px;
    display: grid;
    place-items: center;
    background: #737b5a;
    color: white;
    border-radius: 50%;
    font-size: 10px;
    font-weight: 800;
  }

  .mp-howto-steps li strong {
    color: #252820;
  }

  .mp-howto-note {
    margin: 14px 0 0;
    padding-top: 14px;
    border-top: 1px solid #e8e6dc;
    color: #89877e;
    font-size: 11.5px;
    line-height: 1.6;
    font-style: italic;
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

    .mode-grid {
      grid-template-columns: 1fr;
      gap: 14px;
    }

    .mode-card {
      min-height: 220px;
      padding: 22px 20px 20px;
    }

    .mode-title {
      font-size: 24px;
    }

    .category-grid {
      grid-template-columns: 1fr;
    }

    .category-card {
      min-height: 235px;
    }

    .round-info {
      margin: 28px 0 36px;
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

    .mp-howto {
      padding: 18px 18px;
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

  /* MULTIPLAYER */
  .multiplayer-entry { margin-top: 48px; padding-top: 28px; border-top: 1px solid #dedbd2; }
  .multiplayer-entry .primary-button { max-width: 100%; }
  .mp-panel { max-width: 760px; margin: 0 auto; }
  .mp-panel > .text-button { margin-bottom: 35px; }
  .mp-label { display: block; margin: 22px 0 9px; color: #858577; font-size: 10px; font-weight: 700; letter-spacing: 1.2px; }
  .mp-input { display: block; width: 100%; min-height: 52px; padding: 13px 15px; border: 1px solid #dedbd2; border-radius: 3px; background: #fbfaf7; color: #252820; font: inherit; font-size: 14px; outline: none; }
  .mp-input:focus { border-color: #858a6b; }
  .mp-actions-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-top: 28px; }
  .mp-action-card { padding: 23px; border: 1px solid #dedbd2; background: #fbfaf7; }
  .mp-card-number, .mp-overline { color: #89877e; font-size: 9px; font-weight: 700; letter-spacing: 1.3px; }
  .mp-action-card h2 { margin: 17px 0 8px; font: 400 26px Georgia, serif; }
  .mp-action-card p { min-height: 55px; color: #77776f; font-size: 12px; line-height: 1.7; }
  .mp-action-card .primary-button { margin-top: 18px; }
  .mp-error { margin: 20px 0; padding: 13px 15px; background: #f4e8e3; color: #995c48; font-size: 12px; line-height: 1.6; }
  .mp-lobby { max-width: 620px; text-align: center; }
  .mp-lobby .eyebrow { justify-content: center; }
  .mp-overline { margin: 42px 0 8px; }
  .mp-room-code { font: 400 clamp(48px, 12vw, 78px) Georgia, serif; letter-spacing: 9px; color: #252820; }
  .mp-copy-button { max-width: 240px; margin: 5px auto 35px; }
  .mp-lobby h1 { margin-top: 18px; }
  .mp-player-list { margin: 28px 0; border-top: 1px solid #dedbd2; text-align: left; }
  .mp-player-row { display: flex; align-items: center; gap: 15px; padding: 15px 4px; border-bottom: 1px solid #dedbd2; }
  .mp-player-number { color: #99958a; font-size: 10px; }
  .mp-player-row strong { flex: 1; font-size: 13px; }
  .mp-host-tag { color: #737b5a; font-size: 9px; font-weight: 700; letter-spacing: 1px; }
  .mp-waiting-note { margin: 20px 0; color: #77776f; font-size: 12px; text-align: center; }
  .mp-live-leaderboard { margin-top: 28px; padding: 18px; background: #eeece5; }
  .mp-live-leaderboard > strong { display: block; margin-bottom: 12px; color: #777b64; font-size: 9px; letter-spacing: 1.2px; }
  .mp-live-leaderboard div { display: flex; justify-content: space-between; padding: 7px 0; color: #55564e; font-size: 11px; }
  .mp-final-leaderboard { max-width: 500px; margin: 30px auto; border-top: 1px solid #dedbd2; text-align: left; }
  .mp-final-row { display: flex; align-items: center; gap: 14px; padding: 17px 10px; border-bottom: 1px solid #dedbd2; }
  .mp-final-row strong { flex: 1; font-size: 13px; }
  .mp-final-row b { font: 400 22px Georgia, serif; }
  .mp-final-row small { color: #89877e; font: 700 9px inherit; }
  .mp-rank { width: 27px; color: #858a6b; font-size: 12px; }
  .mp-winner { background: #eaece3; }
  .mp-final-row.mp-winner strong { color: #596144; }

  .mp-reminder {
    margin: 20px 0 0;
    padding: 15px 18px;
    background: #f1f1e9;
    border-left: 3px solid #737b5a;
    border-radius: 3px;
    color: #55564e;
    font-size: 12px;
    line-height: 1.65;
  }

  .mp-reminder strong {
    color: #252820;
  }

  .mp-lobby-hint {
    max-width: 460px;
    margin: 0 auto 22px;
    padding: 13px 16px;
    background: #f8efdb;
    border: 1px solid #e0c6a0;
    border-radius: 4px;
    color: #80601d;
    font-size: 12px;
    line-height: 1.6;
    text-align: left;
  }

  .mp-lobby-hint strong {
    color: #5f440f;
  }

  /* SESSION GATE */
  .session-gate {
    max-width: 560px;
    margin: 0 auto;
    padding: 60px 20px;
    text-align: center;
  }

  .gate-spinner {
    width: 34px;
    height: 34px;
    margin: 0 auto 22px;
    border: 3px solid #e4e1d8;
    border-top-color: #858a6b;
    border-radius: 50%;
    animation: gate-spin .8s linear infinite;
  }

  @keyframes gate-spin {
    to { transform: rotate(360deg); }
  }

  .session-gate p {
    color: #77776f;
    font-size: 13px;
    line-height: 1.7;
  }

  .gate-icon {
    width: 52px;
    height: 52px;
    display: grid;
    place-items: center;
    margin: 0 auto 22px;
    border-radius: 50%;
    background: #f1dfd9;
    color: #a65f49;
    font-size: 22px;
    font-weight: 700;
  }

  .session-gate .eyebrow {
    justify-content: center;
  }

  .session-gate h1 {
    margin: 22px 0 18px;
    font-size: clamp(34px, 6vw, 48px);
    letter-spacing: -1.5px;
  }

  .gate-copy {
    max-width: 400px;
    margin: 0 auto 26px;
  }

  .gate-button {
    display: inline-block;
    min-width: 180px;
    padding: 15px 22px;
    border: none;
    border-radius: 3px;
    background: #252820;
    color: #fff;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 1px;
    cursor: pointer;
    transition: background .2s ease;
  }

  .gate-button:hover {
    background: #737b5a;
  }

  .gate-hint {
    margin-top: 22px;
    color: #939087;
    font-size: 11px;
  }

  /* DEMO BANNER */
  .demo-banner {
    max-width: 760px;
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

  /* TABLET-ISH */
  @media (max-width: 900px) {
    .trivia-page {
      padding: 45px 20px 75px;
    }

    .round-info {
      margin: 30px 0 36px;
    }

    .category-card {
      min-height: 240px;
    }
  }

  /* SMALL PHONES */
  @media (max-width: 480px) {
    .trivia-page {
      padding: 28px 14px 50px;
    }

    .eyebrow {
      font-size: 9px;
      letter-spacing: 1.5px;
    }

    h1 {
      font-size: clamp(40px, 11vw, 56px);
      letter-spacing: -2px;
      margin: 20px 0 14px;
    }

    .intro-copy {
      font-size: 14px;
      line-height: 1.7;
    }

    .round-info {
      margin: 22px 0 30px;
      padding: 16px 0;
    }

    .round-info div {
      padding-left: 10px;
    }

    .round-info strong {
      font-size: 20px;
    }

    .round-info span {
      font-size: 9px;
    }

    .category-heading p {
      font-size: 21px;
    }

    .category-card {
      min-height: 200px;
      padding: 20px;
    }

    .category-title {
      font-size: 21px;
    }

    .category-icon {
      margin: 14px 0 8px;
      font-size: 24px;
    }

    .category-description {
      font-size: 11.5px;
    }

    .multiplayer-entry {
      margin-top: 35px;
      padding-top: 22px;
    }

    .multiplayer-entry .primary-button,
    .mp-action-card .primary-button {
      padding: 16px 18px;
    }

    .mp-howto {
      margin-top: 22px;
      padding: 16px 15px;
    }

    .mp-howto-steps li {
      font-size: 12px;
      padding-left: 30px;
    }

    .quiz-top {
      gap: 8px;
    }

    .quiz-bottom {
      margin-top: 35px;
      padding-top: 14px;
    }

    .question-area h2 {
      font-size: 25px;
      line-height: 1.25;
    }

    .answer-option {
      min-height: 56px;
      padding: 12px 13px;
      gap: 11px;
    }

    .answer-text {
      font-size: 13px;
    }

    .feedback-panel {
      padding: 15px 16px;
      margin-top: 18px;
    }

    .feedback-heading {
      font-size: 17px;
    }

    .timer-label strong {
      font-size: 18px;
    }

    .results-screen h1 {
      font-size: clamp(30px, 8vw, 42px);
    }

    .score-circle {
      width: 140px;
      height: 140px;
      margin-bottom: 22px;
    }

    .score-circle strong {
      font-size: 50px;
    }

    .result-stats {
      flex-direction: column;
      gap: 12px;
      padding: 18px 0;
      text-align: center;
    }

    .result-stats div {
      border-right: none;
      border-bottom: 1px solid #dedbd2;
      padding-bottom: 12px;
    }

    .result-stats div:last-child {
      border-bottom: none;
      padding-bottom: 0;
    }

    .results-actions .primary-button {
      padding: 16px 18px;
    }

    .mp-room-code {
      letter-spacing: 5px;
    }
  }

  /* VERY SMALL SCREENS */
  @media (max-width: 400px) {
    .trivia-page {
      padding: 24px 12px 45px;
    }

    .round-info {
      flex-direction: column;
      gap: 14px;
      padding: 14px 0;
      text-align: left;
    }

    .round-info div {
      padding-left: 0;
      border-right: none;
    }

    .round-info div:first-child {
      padding-left: 0;
    }

    .category-card {
      min-height: 175px;
      padding: 18px;
    }

    .category-bottom {
      padding-top: 16px;
    }

    .answer-letter {
      width: 26px;
      height: 26px;
      font-size: 9px;
    }

    .answer-text {
      font-size: 12.5px;
    }
  }

  /* LANDSCAPE PHONES */
  @media (max-height: 500px) and (orientation: landscape) {
    .trivia-page {
      padding: 20px 20px 30px;
    }

    h1 {
      font-size: 36px;
      margin: 8px 6px;
      letter-spacing: -1.5px;
    }

    .intro-copy {
      margin-bottom: 0;
    }

    .round-info {
      margin: 16px 0 20px;
      padding: 12px 0;
    }

    .category-heading p {
      font-size: 18px;
    }
  }
</style>