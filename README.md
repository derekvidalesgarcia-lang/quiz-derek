[Derekquiz.html](https://github.com/user-attachments/files/26621329/Derekquiz.html)
{\rtf1\ansi\ansicpg1252\cocoartf2868
\cocoatextscaling0\cocoaplatform0{\fonttbl\f0\fswiss\fcharset0 Helvetica;}
{\colortbl;\red255\green255\blue255;}
{\*\expandedcolortbl;;}
\margl1440\margr1440\vieww11520\viewh8400\viewkind0
\pard\tx720\tx1440\tx2160\tx2880\tx3600\tx4320\tx5040\tx5760\tx6480\tx7200\tx7920\tx8640\pardirnatural\partightenfactor0

\f0\fs24 \cf0 <!DOCTYPE html>\
\
<html lang="es">\
<head>\
<meta charset="UTF-8">\
<meta name="viewport" content="width=device-width, initial-scale=1.0">\
<title>\'bfQu\'e9 tanto me conoces?</title>\
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">\
<style>\
  :root \{\
    --gold: #c9a84c;\
    --gold-light: #e8c97a;\
    --dark: #0d0d0d;\
    --dark2: #161616;\
    --dark3: #1e1e1e;\
    --text: #f0ece4;\
    --muted: #7a7568;\
    --correct: #4caf84;\
    --wrong: #e05a5a;\
  \}\
\
- \{ margin: 0; padding: 0; box-sizing: border-box; \}\
\
body \{\
background: var(\'96dark);\
color: var(\'96text);\
font-family: \'91DM Sans\'92, sans-serif;\
min-height: 100vh;\
display: flex;\
align-items: center;\
justify-content: center;\
padding: 20px;\
background-image: radial-gradient(ellipse at 20% 50%, #1a1408 0%, transparent 60%),\
radial-gradient(ellipse at 80% 10%, #120f02 0%, transparent 50%);\
\}\
\
.container \{ width: 100%; max-width: 680px; \}\
\
#intro \{ text-align: center; animation: fadeUp 0.8s ease both; \}\
\
.crown \{\
font-size: 48px;\
margin-bottom: 16px;\
display: block;\
animation: float 3s ease-in-out infinite;\
\}\
\
@keyframes float \{\
0%,100% \{ transform: translateY(0); \}\
50% \{ transform: translateY(-8px); \}\
\}\
\
#intro h1 \{\
font-family: \'91Playfair Display\'92, serif;\
font-size: clamp(2rem, 6vw, 3.5rem);\
font-weight: 900;\
line-height: 1.1;\
color: var(\'96gold);\
margin-bottom: 12px;\
\}\
\
#intro p \{\
color: var(\'96muted);\
font-size: 1rem;\
font-weight: 300;\
margin-bottom: 40px;\
line-height: 1.6;\
\}\
\
.btn-start \{\
background: var(\'96gold);\
color: var(\'96dark);\
border: none;\
padding: 16px 48px;\
font-family: \'91DM Sans\'92, sans-serif;\
font-size: 1rem;\
font-weight: 500;\
letter-spacing: 0.08em;\
text-transform: uppercase;\
cursor: pointer;\
transition: all 0.2s;\
clip-path: polygon(8px 0%, 100% 0%, calc(100% - 8px) 100%, 0% 100%);\
\}\
\
.btn-start:hover \{\
background: var(\'96gold-light);\
transform: translateY(-2px);\
box-shadow: 0 12px 32px rgba(201,168,76,0.3);\
\}\
\
#quiz \{ display: none; \}\
\
.progress-bar \{\
height: 2px;\
background: var(\'96dark3);\
margin-bottom: 40px;\
overflow: hidden;\
\}\
\
.progress-fill \{\
height: 100%;\
background: linear-gradient(90deg, var(\'96gold), var(\'96gold-light));\
transition: width 0.5s ease;\
\}\
\
.q-counter \{\
font-size: 0.75rem;\
letter-spacing: 0.15em;\
text-transform: uppercase;\
color: var(\'96muted);\
margin-bottom: 8px;\
\}\
\
.question-text \{\
font-family: \'91Playfair Display\'92, serif;\
font-size: clamp(1.1rem, 3.2vw, 1.6rem);\
font-weight: 700;\
line-height: 1.4;\
margin-bottom: 32px;\
color: var(\'96text);\
\}\
\
.options \{ display: flex; flex-direction: column; gap: 12px; \}\
\
.option \{\
background: var(\'96dark2);\
border: 1px solid #2a2a2a;\
color: var(\'96text);\
padding: 16px 20px;\
text-align: left;\
font-family: \'91DM Sans\'92, sans-serif;\
font-size: 0.95rem;\
font-weight: 400;\
cursor: pointer;\
transition: all 0.2s;\
border-radius: 2px;\
position: relative;\
overflow: hidden;\
\}\
\
.option::before \{\
content: \'91\'92;\
position: absolute;\
left: 0; top: 0; bottom: 0;\
width: 3px;\
background: var(\'96gold);\
transform: scaleY(0);\
transition: transform 0.2s;\
\}\
\
.option:hover:not(:disabled) \{ border-color: var(\'96gold); background: #1e1b12; \}\
.option:hover:not(:disabled)::before \{ transform: scaleY(1); \}\
\
.option.correct \{ border-color: var(\'96correct); background: rgba(76,175,132,0.1); color: var(\'96correct); \}\
.option.correct::before \{ background: var(\'96correct); transform: scaleY(1); \}\
\
.option.wrong \{ border-color: var(\'96wrong); background: rgba(224,90,90,0.1); color: var(\'96wrong); \}\
.option.wrong::before \{ background: var(\'96wrong); transform: scaleY(1); \}\
\
.option:disabled \{ cursor: default; \}\
\
.feedback \{\
margin-top: 20px;\
padding: 14px 18px;\
background: var(\'96dark3);\
border-left: 3px solid var(\'96gold);\
font-size: 0.85rem;\
color: var(\'96muted);\
line-height: 1.5;\
display: none;\
animation: fadeUp 0.3s ease both;\
\}\
\
.btn-next \{\
margin-top: 28px;\
background: transparent;\
border: 1px solid var(\'96gold);\
color: var(\'96gold);\
padding: 12px 36px;\
font-family: \'91DM Sans\'92, sans-serif;\
font-size: 0.9rem;\
font-weight: 500;\
letter-spacing: 0.08em;\
text-transform: uppercase;\
cursor: pointer;\
transition: all 0.2s;\
display: none;\
\}\
\
.btn-next:hover \{ background: var(\'96gold); color: var(\'96dark); \}\
\
#results \{ display: none; text-align: center; animation: fadeUp 0.8s ease both; \}\
\
.score-circle \{\
width: 140px;\
height: 140px;\
border-radius: 50%;\
border: 2px solid var(\'96gold);\
display: flex;\
flex-direction: column;\
align-items: center;\
justify-content: center;\
margin: 0 auto 32px;\
position: relative;\
\}\
\
.score-circle::before \{\
content: \'91\'92;\
position: absolute;\
inset: -8px;\
border-radius: 50%;\
border: 1px solid rgba(201,168,76,0.2);\
\}\
\
.score-number \{ font-family: \'91Playfair Display\'92, serif; font-size: 3rem; font-weight: 900; color: var(\'96gold); line-height: 1; \}\
.score-total \{ font-size: 0.8rem; color: var(\'96muted); letter-spacing: 0.1em; \}\
\
#results h2 \{ font-family: \'91Playfair Display\'92, serif; font-size: clamp(1.5rem, 4vw, 2.2rem); margin-bottom: 12px; color: var(\'96text); \}\
\
#results .verdict \{\
color: var(\'96muted);\
font-size: 1rem;\
line-height: 1.6;\
margin-bottom: 40px;\
max-width: 480px;\
margin-left: auto;\
margin-right: auto;\
\}\
\
.btn-retry \{\
background: var(\'96gold);\
color: var(\'96dark);\
border: none;\
padding: 14px 40px;\
font-family: \'91DM Sans\'92, sans-serif;\
font-size: 0.9rem;\
font-weight: 500;\
letter-spacing: 0.08em;\
text-transform: uppercase;\
cursor: pointer;\
transition: all 0.2s;\
\}\
\
.btn-retry:hover \{ background: var(\'96gold-light); \}\
\
@keyframes fadeUp \{\
from \{ opacity: 0; transform: translateY(24px); \}\
to \{ opacity: 1; transform: translateY(0); \}\
\}\
\
.slide-in \{ animation: fadeUp 0.4s ease both; \}\
</style>\
\
</head>\
<body>\
<div class="container">\
\
  <div id="intro">\
    <span class="crown">\uc0\u55357 \u56401 </span>\
    <h1>\'bfQu\'e9 tanto<br>me conoces?</h1>\
    <p>25 preguntas. Nada f\'e1cil.<br>A ver si realmente prestas atenci\'f3n.</p>\
    <button class="btn-start" onclick="startQuiz()">Empezar</button>\
  </div>\
\
  <div id="quiz">\
    <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>\
    <div class="q-counter" id="qCounter"></div>\
    <div class="question-text" id="questionText"></div>\
    <div class="options" id="optionsContainer"></div>\
    <div class="feedback" id="feedback"></div>\
    <button class="btn-next" id="btnNext" onclick="nextQuestion()">Siguiente \uc0\u8594 </button>\
  </div>\
\
  <div id="results">\
    <div class="score-circle">\
      <div class="score-number" id="scoreNum">0</div>\
      <div class="score-total" id="scoreTotal">/25</div>\
    </div>\
    <h2 id="resultTitle"></h2>\
    <p class="verdict" id="resultVerdict"></p>\
    <button class="btn-retry" onclick="restartQuiz()">Intentar de nuevo</button>\
  </div>\
\
</div>\
\
<script>\
const questions = [\
  \{\
    q: "\'bfA qu\'e9 edad quiero tener mi primer deportivo alem\'e1n?",\
    opts: ["20", "21", "22", "23"],\
    correct: 1,\
    feedback: "Antes de los 21. No es un sue\'f1o vago \'97 tiene fecha."\
  \},\
  \{\
    q: "\'bfCu\'e1l es el \'fanico ritmo que siento que realmente domino en la pista?",\
    opts: ["Vallenato", "Banda", "Cumbia", "Reggaeton"],\
    correct: 2,\
    feedback: "La cumbia. Con el resto hay entusiasmo, con la cumbia hay dominio."\
  \},\
  \{\
    q: "Cuando alguien me pregunta c\'f3mo estoy, \'bfqu\'e9 hago casi siempre?",\
    opts: ["Digo lo que siento si tengo confianza", "Siempre digo que estoy bien aunque no lo est\'e9", "Respondo diferente dependiendo del d\'eda", "Prefiero desviar el tema"],\
    correct: 1,\
    feedback: "Siempre digo que estoy bien. No es mentira \'97 es mi modo por defecto."\
  \},\
  \{\
    q: "\'bfDe qui\'e9n hered\'e9 la costumbre de vestirme bien a donde sea?",\
    opts: ["De mi pap\'e1, que siempre iba formal", "De mi abuelo, que se cambiaba de outfit hasta 3 veces al d\'eda", "Lo desarroll\'e9 solo viendo redes", "De un t\'edo que era muy presumido"],\
    correct: 1,\
    feedback: "De mi abuelo. Se cambiaba de 2 a 3 veces al d\'eda con tal de estar presentable. Viene de familia la vanidad."\
  \},\
  \{\
    q: "\'bfCu\'e1l es la m\'fasica que me da mucha 'agusticidad' aunque la tachen de m\'fasica de se\'f1ores?",\
    opts: ["Cumbia sinaloense", "M\'fasica norte\'f1a", "Mariachi cl\'e1sico", "Corridos tumbados"],\
    correct: 1,\
    feedback: "La m\'fasica norte\'f1a. Tiene algo que no s\'e9 explicar pero que me llega directo."\
  \},\
  \{\
    q: "Cuando salgo con alguien, \'bfc\'f3mo manejo la cuenta?",\
    opts: ["Divido siempre para que sea justo", "Invito casi siempre, aunque aprecio mucho si el otro intenta colaborar", "Espero a ver qui\'e9n saca primero", "Depende de si me cay\'f3 bien o no"],\
    correct: 1,\
    feedback: "Siempre invito. Pero aprecio demasiado la intenci\'f3n de colaborar \'97 hasta con gel de manos."\
  \},\
  \{\
    q: "\'bfQu\'e9 me pasa cuando algo parece imposible de lograr?",\
    opts: ["Me frustra y busco una alternativa", "Lo acepto y sigo con otra cosa", "Me encanta porque me pongo m\'e1s terco hasta conseguirlo", "Necesito un descanso antes de retomarlo"],\
    correct: 2,\
    feedback: "Me encanta. Cuando me propongo algo soy muy terco hasta lograrlo. El obst\'e1culo es el combustible."\
  \},\
  \{\
    q: "\'bfQu\'e9 anime marc\'f3 una etapa importante de mi vida?",\
    opts: ["Naruto Shippuden", "Dragon Ball Z", "One Piece", "Fullmetal Alchemist"],\
    correct: 2,\
    feedback: "One Piece. Me mantuvo cuerdo en momentos dif\'edciles. No es solo un anime \'97 es parte de mi historia."\
  \},\
  \{\
    q: "\'bfCu\'e1l es mi plan favorito cuando estamos todos los amigos juntos?",\
    opts: ["Ir a ver un partido al estadio", "Salir de viaje de fin de semana", "Juntarse en casa, poner m\'fasica, ver partido y prender el asador", "Rentarse una caba\'f1a"],\
    correct: 2,\
    feedback: "M\'fasica, partido, asador y amigos. Sin pretensiones. El plan perfecto."\
  \},\
  \{\
    q: "\'bfCu\'e1l es mi equipo de futbol?",\
    opts: ["Rayados de Monterrey", "Am\'e9rica", "Tigres UANL", "Cruz Azul"],\
    correct: 2,\
    feedback: "Tigres. Cuando ganan campeonatos es una alegr\'eda incomparable."\
  \},\
  \{\
    q: "\'bfQu\'e9 m\'fasica prefiero para manejar solo o acompa\'f1ado?",\
    opts: ["Electr\'f3nica para mantenerme despierto", "Norte\'f1o porque me relaja", "Drake, esa vibra no tiene comparaci\'f3n", "Reggaeton para ir con energ\'eda"],\
    correct: 2,\
    feedback: "Drake. Solo o acompa\'f1ado, ese mood en el carro es \'fanico."\
  \},\
  \{\
    q: "\'bfQu\'e9 hago cuando voy con alguien desconocido y hay silencio?",\
    opts: ["Saco el celular para no incomodarme yo", "Hablo mucho para que no sienta que yo estoy inc\'f3modo", "Lo dejo fluir natural", "Le pregunto directamente si le pasa algo"],\
    correct: 1,\
    feedback: "Hablo mucho. Me incomoda hacerle sentir al otro que yo estoy inc\'f3modo."\
  \},\
  \{\
    q: "\'bfC\'f3mo me siento cuando veo que soy el m\'e1s joven en los c\'edrculos donde me muevo?",\
    opts: ["Orgullo puro \'97 es se\'f1al de que voy bien", "A veces siento que voy atrasado aunque racionalmente s\'e9 que no es as\'ed", "Me da igual la edad de los dem\'e1s", "Me siento fuera de lugar a veces"],\
    correct: 1,\
    feedback: "A veces siento que voy atrasado. Pero cuando volteo, siempre soy el m\'e1s joven de todos los c\'edrculos donde estoy."\
  \},\
  \{\
    q: "\'bfQu\'e9 hago cuando veo a alguien conocido lograr algo importante, aunque no sea tan cercano?",\
    opts: ["Lo admiro en silencio", "Le mando un mensaje de felicitaci\'f3n y lo aliento", "Lo celebro con los amigos en com\'fan", "Lo doy por visto y sigo"],\
    correct: 1,\
    feedback: "Siempre mando un mensaje. Porque eso me gustar\'eda que hicieran conmigo."\
  \},\
  \{\
    q: "\'bfQu\'e9 tan seguido pido favores o dinero prestado?",\
    opts: ["Lo hago cuando lo necesito, sin drama", "Casi nunca \'97 no me gusta pedir nada a nadie", "Solo a personas muy cercanas y de confianza", "Prefiero la deuda formal antes que pedir a alguien conocido"],\
    correct: 1,\
    feedback: "No me gusta pedir favores ni dinero prestado. Est\'e1 entre las cosas que menos me gustan."\
  \},\
  \{\
    q: "\'bfCu\'e1l es mi relaci\'f3n con los perfumes?",\
    opts: ["Tengo uno que funciona y ya", "Me gustan pero no soy obsesivo con eso", "Me encantan \'97 entro a tiendas solo a oler, de todos los rangos y precios", "Los compro cuando me regalan uno"],\
    correct: 2,\
    feedback: "Me encanta oler perfumes. Baratos, nicho, dise\'f1ador, l\'ednea privada \'97 todos son deliciosos."\
  \},\
  \{\
    q: "\'bfA qu\'e9 festival me gustar\'eda ir alg\'fan d\'eda?",\
    opts: ["Un festival de reggaeton con grandes artistas latinos", "Un festival de m\'fasica electr\'f3nica", "Un festival de rock alternativo", "Un palenque o festival norte\'f1o grande"],\
    correct: 1,\
    feedback: "Electr\'f3nica. Es uno de mis sue\'f1os ir a un festival de ese g\'e9nero en la vida."\
  \},\
  \{\
    q: "\'bfQu\'e9 me hace feliz del futbol m\'e1s all\'e1 del marcador?",\
    opts: ["La t\'e1ctica, el an\'e1lisis y la estrategia", "La convivencia, el ejercicio, los amigos y la adrenalina", "El morbo y la rivalidad", "La identidad que da apoyar a tu equipo"],\
    correct: 1,\
    feedback: "Todo lo que rodea al futbol: convivencia, ejercicio, amigos y adrenalina. El partido es solo la excusa."\
  \},\
  \{\
    q: "\'bfQu\'e9 sue\'f1o de largo plazo me representa m\'e1s?",\
    opts: ["Un penthouse en la ciudad", "Vivir en otro pa\'eds", "Tener una quinta, rancho o hacienda", "Retirarse antes de los 40 y viajar"],\
    correct: 2,\
    feedback: "Una quinta, rancho o hacienda. Algo que construya para pasar el rato. Sue\'f1o de due\'f1o."\
  \},\
  \{\
    q: "\'bfC\'f3mo reacciono cuando alguien me dice que conf\'ede m\'e1s en m\'ed mismo?",\
    opts: ["Ya lo s\'e9, ya trabajo en eso", "Lo agradezco pero no me lo creo mucho", "En el fondo s\'e9 que tienen raz\'f3n, aunque yo no siempre veo lo que ellos ven en m\'ed", "Me parece que exageran con sus halagos"],\
    correct: 2,\
    feedback: "S\'e9 que tienen raz\'f3n. Mucha gente ve un futuro brillante en m\'ed. El problema es que yo no siempre lo veo \'97 pero deber\'eda confiar en eso ciegamente."\
  \},\
  \{\
    q: "\'bfQu\'e9 fue uno de mis recuerdos m\'e1s bonitos en la vida?",\
    opts: ["Un viaje especial con la familia", "Un partido de Tigres que gan\'e9 en el estadio", "Quedar campe\'f3n con mis amigos en el equipo de futbol", "El d\'eda que cerr\'e9 mi primer gran negocio"],\
    correct: 2,\
    feedback: "Quedar campe\'f3n con mis amigos. Adrenalina, convivencia y victoria todo junto en un momento."\
  \},\
  \{\
    q: "\'bfPor qu\'e9 me da felicidad que mis amigas quieran salir conmigo a solas?",\
    opts: ["Porque me gusta ser el centro de atenci\'f3n", "Porque significa que conf\'edan en m\'ed y que las respeto, lo que me hace sentir buen amigo", "Porque me da la oportunidad de conocerlas m\'e1s", "Porque disfruto la compa\'f1\'eda femenina"],\
    correct: 1,\
    feedback: "Porque significa que soy un buen amigo y que las respeto. Eso me hace muy feliz."\
  \},\
  \{\
    q: "\'bfCu\'e1l es la comida que m\'e1s me llega al alma?",\
    opts: ["Un buen corte de res en restaurante", "Mariscos frescos", "Comida casera: frijoles, arroz y un guiso", "Tacos de cualquier tipo"],\
    correct: 2,\
    feedback: "Comida casera. Frijoles, arroz y un guiso. No hay restaurante que le gane a eso."\
  \},\
  \{\
    q: "\'bfQu\'e9 hago cuando tengo que acompa\'f1ar a alguien a un lugar aburrido o sin chiste?",\
    opts: ["Voy pero digo que es tedioso", "Mando a alguien m\'e1s si puedo", "Lo acompa\'f1o sin problema \'97 me gusta llevar a quien sea hasta donde sea", "Voy pero paso el tiempo en el celular"],\
    correct: 2,\
    feedback: "Me gusta acompa\'f1ar a quien sea hasta la vuelta m\'e1s equis. Al dentista, al trabajo, donde sea."\
  \},\
  \{\
    q: "\'bfC\'f3mo me siento cuando estoy estresado o bajo presi\'f3n?",\
    opts: ["Me bloqueo y rindo menos", "Lo manejo pero prefiero evitarlo", "Me gusta \'97 es donde rindo mejor y aparezco de verdad", "Depende del tipo de presi\'f3n"],\
    correct: 2,\
    feedback: "Me gusta trabajar bajo presi\'f3n. Me encanta sentirme estresado \'97 es cuando aparezco de verdad."\
  \}\
];\
\
let current = 0;\
let score = 0;\
let answered = false;\
\
function startQuiz() \{\
  document.getElementById('intro').style.display = 'none';\
  document.getElementById('quiz').style.display = 'block';\
  renderQuestion();\
\}\
\
function renderQuestion() \{\
  answered = false;\
  const q = questions[current];\
  document.getElementById('progressFill').style.width = ((current / questions.length) * 100) + '%';\
  document.getElementById('qCounter').textContent = `Pregunta $\{current + 1\} de $\{questions.length\}`;\
  document.getElementById('questionText').textContent = q.q;\
  document.getElementById('feedback').style.display = 'none';\
  document.getElementById('btnNext').style.display = 'none';\
\
  const container = document.getElementById('optionsContainer');\
  container.innerHTML = '';\
  container.classList.add('slide-in');\
  setTimeout(() => container.classList.remove('slide-in'), 400);\
\
  q.opts.forEach((opt, i) => \{\
    const btn = document.createElement('button');\
    btn.className = 'option';\
    btn.textContent = opt;\
    btn.onclick = () => selectOption(i);\
    container.appendChild(btn);\
  \});\
\}\
\
function selectOption(selected) \{\
  if (answered) return;\
  answered = true;\
\
  const q = questions[current];\
  const buttons = document.querySelectorAll('.option');\
\
  buttons.forEach((btn, i) => \{\
    btn.disabled = true;\
    if (i === q.correct) btn.classList.add('correct');\
    else if (i === selected && selected !== q.correct) btn.classList.add('wrong');\
  \});\
\
  if (selected === q.correct) score++;\
\
  const fb = document.getElementById('feedback');\
  fb.textContent = q.feedback;\
  fb.style.display = 'block';\
\
  const btnNext = document.getElementById('btnNext');\
  btnNext.style.display = 'inline-block';\
  btnNext.textContent = current < questions.length - 1 ? 'Siguiente \uc0\u8594 ' : 'Ver resultado';\
\}\
\
function nextQuestion() \{\
  current++;\
  if (current < questions.length) renderQuestion();\
  else showResults();\
\}\
\
function showResults() \{\
  document.getElementById('quiz').style.display = 'none';\
  const r = document.getElementById('results');\
  r.style.display = 'block';\
\
  document.getElementById('scoreNum').textContent = score;\
\
  let title, verdict;\
  if (score === 25) \{\
    title = "Eres mi persona de confianza \uc0\u55357 \u56613 ";\
    verdict = "Perfecto. Conoces cada detalle \'97 los sue\'f1os, las contradicciones, los gustos escondidos. Eso no se da con cualquiera.";\
  \} else if (score >= 20) \{\
    title = "S\'ed me conoces bien \uc0\u55357 \u56394 ";\
    verdict = "Tienes muy claro qui\'e9n soy. Me prestas atenci\'f3n de verdad y eso lo valoro. Solo unos detalles se te escaparon.";\
  \} else if (score >= 14) \{\
    title = "Sabes lo b\'e1sico, pero falta fondo \uc0\u55358 \u56596 ";\
    verdict = "Conoces la superficie. Los detalles que me definen de verdad todav\'eda no los tienes del todo. Falta convivir m\'e1s.";\
  \} else if (score >= 8) \{\
    title = "Nos conocemos poco, s\'e9 honesto \uc0\u55357 \u56837 ";\
    verdict = "No pasa nada. Todos empezamos en alg\'fan punto. Ya sabes en qu\'e9 enfocarte si quieres conocerme de verdad.";\
  \} else \{\
    title = "\'bfSeguro que me conoces? \uc0\u55357 \u56448 ";\
    verdict = "Eso estuvo duro. Quiz\'e1s necesitamos convivir m\'e1s \'97 o quiz\'e1s soy m\'e1s dif\'edcil de leer de lo que parece.";\
  \}\
\
  document.getElementById('resultTitle').textContent = title;\
  document.getElementById('resultVerdict').textContent = verdict;\
\}\
\
function restartQuiz() \{\
  current = 0;\
  score = 0;\
  answered = false;\
  document.getElementById('results').style.display = 'none';\
  document.getElementById('quiz').style.display = 'block';\
  renderQuestion();\
\}\
</script>\
\
</body>\
</html>}
