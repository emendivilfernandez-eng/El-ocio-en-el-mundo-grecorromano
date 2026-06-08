[El ocio en el mundo grecorromano.html](https://github.com/user-attachments/files/28706281/El.ocio.en.el.mundo.grecorromano.html)
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Expediente Secreto: El Ocio Clásico</title>
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Courier+Prime:ital,wght@0,400;0,700;1,400;1,700&family=Cinzel:wght@400;700&display=swap');
        
        .font-terminal { font-family: 'Courier Prime', monospace; }
        .font-classic { font-family: 'Cinzel', serif; }
        
        @keyframes blink { 50% { opacity: 0; } }
        .cursor-blink::after {
            content: '_';
            animation: blink 1s infinite;
        }

        /* Imágenes de respaldo via Unsplash para los entornos DUA */
        .bg-teatro-gr { background-image: linear-gradient(rgba(0,25,12,0.85), rgba(0,12,6,0.92)), url('https://images.unsplash.com/photo-1608958416715-cf36db8a1562?q=80&w=800'); }
        .bg-teatro-ro { background-image: linear-gradient(rgba(25,0,0,0.85), rgba(12,0,0,0.92)), url('https://images.unsplash.com/photo-1552832230-c0197dd311b5?q=80&w=800'); }
        .bg-anfi-ro { background-image: linear-gradient(rgba(30,12,0,0.85), rgba(15,6,0,0.92)), url('https://images.unsplash.com/photo-1552832230-c0197dd311b5?q=80&w=800'); }
        .bg-circo-ro { background-image: linear-gradient(rgba(6,6,30,0.85), rgba(0,0,18,0.92)), url('https://images.unsplash.com/photo-1599733589046-10c005739ef9?q=80&w=800'); }
        .bg-estadio-gr { background-image: linear-gradient(rgba(20,20,20,0.88), rgba(8,8,8,0.95)), url('https://images.unsplash.com/photo-1541443131876-44b03de101c5?q=80&w=800'); }
    </style>
</head>
<body class="bg-zinc-950 text-emerald-400 font-terminal min-h-screen flex flex-col justify-between selection:bg-emerald-800 selection:text-white overflow-x-hidden">

    <!-- REPRODUCTOR VINCULADO AL ARCHIVO LOCAL EN LA MISMA CARPETA -->
    <audio id="musica-fondo" loop preload="auto">
        <source src="SONIDO INTERESTELAR.mp3" type="audio/mp3">
    </audio>

    <!-- CABECERA DE SEGUIMIENTO -->
    <header class="border-b border-emerald-900/60 bg-zinc-900/80 p-4 backdrop-blur-md sticky top-0 z-50 shadow-lg">
        <div class="max-w-6xl mx-auto flex flex-col md:flex-row justify-between items-center gap-2">
            <div class="flex items-center gap-3">
                <span class="w-3 h-3 rounded-full bg-emerald-500 animate-pulse"></span>
                <h1 class="font-classic text-xl md:text-2xl font-bold tracking-widest text-emerald-300">EXPEDIENTE_OCIO_OLIMPO</h1>
            </div>
            <div class="flex items-center gap-6 text-xs md:text-sm bg-zinc-950 px-4 py-1.5 rounded border border-emerald-900/40">
                <div>PROGRESO: <span id="ui-progreso" class="text-white font-bold">0/12</span></div>
                <div class="h-4 w-px bg-emerald-900"></div>
                <div>ÉXITOS: <span id="ui-exitos" class="text-emerald-300 font-bold">0</span></div>
                <div class="h-4 w-px bg-emerald-900"></div>
                <button id="btn-mutear" class="text-emerald-400 hover:text-white font-bold transition-colors cursor-pointer">🔊 MÚSICA: OFF</button>
            </div>
        </div>
    </header>

    <!-- CONTENEDOR DE PANTALLAS -->
    <main class="flex-grow max-w-4xl w-full mx-auto p-4 md:p-6 flex flex-col justify-center items-center">
        
        <!-- PANTALLA 1: INICIO -->
        <section id="pantalla-inicio" class="w-full bg-zinc-900/90 border-2 border-emerald-800/80 rounded-xl p-6 md:p-8 shadow-2xl backdrop-blur-md">
            <h2 class="font-classic text-2xl md:text-4xl text-center text-emerald-300 mb-6 font-bold tracking-wide border-b border-emerald-900 pb-4">CLASIFICADO: OPERACIÓN COLISEO</h2>
            <p class="mb-4 text-justify leading-relaxed text-zinc-300">
                Atención, agente del tiempo. Una paradoja cronológica amenaza con desestabilizar las estructuras del Imperio Romano. Los hilos de la historia del ocio clásico se han enredado: las carreras de carros, las tragedias griegas y los combates de gladiadores corren el riesgo de olvidarse en los edificios equivocados.
            </p>
            <p class="mb-6 text-justify leading-relaxed text-zinc-300 font-bold text-emerald-400">
                Si no logras superar correctamente al menos 10 situaciones de las 12 seleccionadas al azar por el sistema, la paradoja colapsará y el mismísimo Coliseo de Roma será destruido para siempre.
            </p>
            <div class="bg-zinc-950 border border-emerald-900/60 p-4 rounded-lg mb-6 text-xs text-zinc-400 space-y-2">
                <p class="text-emerald-300 font-bold">REGLAS DEL EXPEDIENTE DUA:</p>
                <p>• El sistema seleccionará aleatoriamente 12 situaciones de un banco automatizado de 36 de forma balanceada.</p>
                <p>• En Grecia, tu avatar guía será la diosa <span class="text-sky-400 font-bold">ATENEA</span>. En Roma, adoptará su forma de <span class="text-amber-400 font-bold">MINERVA</span>.</p>
                <p>• Si fallas, tendrás un <span class="text-amber-400 font-bold">segundo e irrenunciable intento</span> con retroalimentación en pantalla.</p>
                <p class="text-amber-400 font-bold">⚠️ NOTA DE CARGA: Asegúrate de tener el archivo "SONIDO INTERESTELAR.mp3" guardado en la misma carpeta que este archivo HTML para que se escuche la banda sonora.</p>
            </div>
            <div class="text-center">
                <button id="btn-iniciar" class="cursor-pointer font-classic bg-emerald-700 hover:bg-emerald-600 text-zinc-950 font-bold px-8 py-3.5 rounded-lg text-lg tracking-widest transition-all shadow-lg hover:scale-[1.02]">
                    INICIAR TRANSMISIÓN HISTÓRICA
                </button>
            </div>
        </section>

        <!-- PANTALLA 2: JUEGO -->
        <section id="pantalla-juego" class="w-full hidden bg-cover bg-center rounded-xl overflow-hidden border-2 border-emerald-800 shadow-2xl min-h-[500px] flex flex-col justify-between">
            <div id="capa-filtro" class="flex-grow p-4 md:p-6 flex flex-col justify-between bg-zinc-950/80">
                
                <!-- Panel del Avatar -->
                <div class="flex flex-col sm:flex-row items-center gap-4 bg-zinc-900/90 border border-emerald-900/60 p-4 rounded-xl backdrop-blur-sm">
                    <div id="avatar-img-frame" class="w-16 h-16 rounded-full flex items-center justify-center border-2 font-classic text-2xl font-bold shrink-0"></div>
                    <div class="w-full text-center sm:text-left">
                        <div class="flex justify-between items-center flex-col sm:flex-row">
                            <span id="avatar-nombre" class="font-classic font-bold text-lg tracking-wide"></span>
                            <span id="badge-ubicacion" class="text-xs px-2 py-0.5 rounded border uppercase mt-1 sm:mt-0"></span>
                        </div>
                        <p id="avatar-discurso" class="text-sm text-zinc-300 mt-1 italic font-sans leading-relaxed"></p>
                    </div>
                </div>

                <!-- Cuadro de la Situación -->
                <div class="my-6 bg-zinc-950/90 border-l-4 border-emerald-500 p-4 rounded-r-lg">
                    <span class="text-xs text-emerald-500 block mb-1 font-bold tracking-widest">SITUACIÓN CRONOLÓGICA:</span>
                    <p id="texto-situacion" class="text-white text-base md:text-lg font-medium"></p>
                </div>

                <!-- Opciones -->
                <div class="space-y-3">
                    <span class="text-xs text-zinc-400 block mb-1 font-bold">SELECCIONA LA RESPUESTA CORRECTA EN EL PANEL:</span>
                    <div id="grid-opciones" class="grid grid-cols-1 md:grid-cols-2 gap-3"></div>
                </div>

            </div>
        </section>

        <!-- PANTALLA 3: FEEDBACK -->
        <section id="pantalla-resultado" class="w-full hidden bg-zinc-900/90 border-2 rounded-xl p-6 md:p-8 shadow-2xl text-center">
            <div id="resultado-icono" class="text-5xl mb-4"></div>
            <h3 id="resultado-titulo" class="font-classic text-2xl md:text-3xl font-bold tracking-wider mb-4"></h3>
            
            <div class="bg-zinc-950 border border-zinc-800 p-4 rounded-lg my-6 max-w-2xl mx-auto">
                <span class="text-xs text-zinc-500 block mb-2 font-bold tracking-widest">REGISTRO DE RETROALIMENTACIÓN:</span>
                <p id="resultado-feedback" class="text-zinc-300 text-sm md:text-base leading-relaxed text-justify font-sans"></p>
            </div>

            <div class="mt-6">
                <button id="btn-resultado-accion" class="cursor-pointer font-classic bg-emerald-700 hover:bg-emerald-600 text-zinc-950 font-bold px-6 py-3 rounded-lg tracking-widest transition-all uppercase text-sm"></button>
            </div>
        </section>

        <!-- PANTALLA 4: FINAL -->
        <section id="pantalla-final" class="w-full hidden bg-zinc-900/90 border-2 rounded-xl p-6 md:p-8 shadow-2xl text-center">
            <div id="final-icono" class="text-6xl mb-4 animate-bounce"></div>
            <h2 id="final-titulo" class="font-classic text-3xl md:text-4xl font-bold tracking-widest mb-4"></h2>
            <p id="final-mensaje" class="text-zinc-300 max-w-xl mx-auto mb-6 leading-relaxed"></p>
            
            <div class="bg-zinc-950 border border-emerald-950 p-4 rounded-lg max-w-md mx-auto mb-8 grid grid-cols-2 gap-4">
                <div>
                    <span class="text-xs text-zinc-500 block">SITUACIONES PROCESADAS</span>
                    <span class="text-xl font-bold text-white">12 / 12</span>
                </div>
                <div>
                    <span class="text-xs text-zinc-500 block">SITUACIONES CORRECTAS</span>
                    <span id="final-aciertos" class="text-xl font-bold text-emerald-400">0</span>
                </div>
            </div>

            <button id="btn-reiniciar" class="cursor-pointer font-classic bg-emerald-600 hover:bg-emerald-500 text-zinc-950 font-bold px-8 py-3.5 rounded-lg tracking-widest transition-all">
                REINICIAR APLICACIÓN Y BARAJADO
            </button>
        </section>

    </main>

    <!-- PIE DE PÁGINA -->
    <footer class="border-t border-emerald-900/40 bg-zinc-950 p-3 text-center text-[10px] text-zinc-600 tracking-wider">
        CULTURA CLÁSICA 2º ESO • COMPATIBILIDAD SINCRÓNICA LOCAL TOTAL DUA
    </footer>

    <!-- LÓGICA JAVASCRIPT CORREGIDA Y BLINDADA -->
    <script>
        const bancoPreguntas = [
            // GRECIA - TEATROS (9)
            { id: 1, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Asistes a las Grandes Dionisias en Atenas para presenciar el estreno de la tragedia 'Antígona' de Sófocles. ¿En qué estructura se acomoda el público de forma semicircular aprovechando la falda de la colina?", opciones: ["En el Teatro", "En el Anfiteatro", "En el Circo Máximo", "En el Estadio Olímpico"], correcta: 0, fb: "Correcto. Los teatros griegos se construían sobre colinas para la acústica y albergaban las representaciones de tragedias y comedias dramáticas." },
            { id: 2, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "El coro se prepara para danzar y cantar alrededor del altar de Dioniso en el centro de la escena. ¿Cómo se llama este espacio circular característico del teatro griego?", opciones: ["Cávea", "Orquesta (Orchestra)", "Espina", "Pulvinar"], correcta: 1, fb: "¡Excelente! La orchestra era el espacio circular central reservado para el coro en los teatros de la Antigua Grecia." },
            { id: 3, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Un actor se coloca una gran máscara con un megáfono incorporado para interpretar a Edipo Rey. ¿Hacia qué recinto arquitectónico debe dirigirse?", opciones: ["Al Circo", "Al Anfiteatro de Epidauro", "Al Teatro griego", "Al Estadio de Delfos"], correcta: 2, fb: "Correcto. Los actores griegos usaban máscaras para amplificar su voz y cambiar de personaje dentro del Teatro." },
            { id: 4, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Deseas presenciar el concurso de comedias satíricas de Aristófanes. ¿Dónde se reunían los ciudadanos atenienses a votar las mejores obras festivas?", opciones: ["En el Teatro", "En las Termas", "En el Circo", "En el Anfiteatro"], correcta: 0, fb: "Muy bien. Las comedias formaban parte de los certámenes teatrales financiados por la polis en los recintos teatrales." },
            { id: 5, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Te encuentras maravillado por la perfecta acústica del recinto de Epidauro, donde se escucha una moneda caer desde la última grada de la cávea. ¿Qué edificio griego estás visitando?", opciones: ["El Anfiteatro Flavio", "El Teatro de Epidauro", "El Circo de Taraco", "El Estadio de Olimpia"], correcta: 1, fb: "¡Exacto! El Teatro de Epidauro es el máximo exponente de la genialidad acústica estructural griega." },
            { id: 6, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Los ciudadanos de una polis debaten si acudir a ver una obra de Eurípides. Este autor es célebre por sus obras teatrales. ¿Cuál es el recinto idóneo para su representación?", opciones: ["El Anfiteatro", "El Circo", "El Teatro", "La Palestra"], correcta: 2, fb: "Exacto, Eurípides era uno de los tres grandes dramaturgos de la tragedia griega representadas exclusivamente en teatros." },
            { id: 7, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Se va a representar un drama donde se utiliza la 'máchane' (grúa) para hacer aparecer a un dios desde el cielo (deus ex machina). ¿Qué recinto dispone de esta maquinaria teatral?", opciones: ["El Teatro", "El Estadio", "El Circo", "El Anfiteatro"], correcta: 0, fb: "Correcto. La maquinaria escénica formaba parte del trasfondo o 'skené' del Teatro griego." },
            { id: 8, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Para los griegos, asistir a estas obras era una forma de 'catarsis' o purificación espiritual a través del temor y la compasión. ¿A qué espectáculo y edificio asistían?", opciones: ["Al combate de gladiadores en el anfiteatro", "A la tragedia en el Teatro", "A las carreras de carros en el circo", "A las luchas del estadio"], correcta: 1, fb: "¡Gran respuesta! La catarsis era un concepto puramente asociado a la vivencia de la tragedia en el teatro griego." },
            { id: 9, cultura: "Grecia", edificio: "Teatro", bg: "bg-teatro-gr", sit: "Te fijas en que el edificio está dividido en tres partes esenciales: orchestra, skené y koilon (graderío). ¿Qué tipo de monumento arquitectónico estás analizando?", opciones: ["Un Circo romano", "Un Anfiteatro imperial", "Un Estadio olímpico", "Un Teatro griego"], correcta: 3, fb: "Perfecto. El koilon, la orchestra y la skené definen formalmente las partes del teatro en Grecia." },

            // GRECIA - ESTADIOS (9)
            { id: 10, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Los atletas se untan el cuerpo con aceite de oliva antes de participar en la carrera a pie de una longitud exacta de 600 pies (un 'stadiun'). ¿Hacia dónde se dirigen?", opciones: ["Al Estadio", "Al Teatro", "Al Anfiteatro", "Al Circo"], correcta: 0, fb: "Correcto. Los estadios griegos medían un 'estadio' de longitud y se destinaban a las pruebas atléticas a pie." },
            { id: 11, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Se celebran los célebres Juegos Panhelénicos en honor a Zeus en Olimpia. ¿En qué espacio alargado con graderíos rectilíneos compiten los atletas en el Pentatlón?", opciones: ["En el Teatro", "En el Estadio", "En el Anfiteatro", "En las Naumaquias"], correcta: 1, fb: "¡Muy bien! El Estadio de Olimpia era la sede principal de las competiciones atléticas olímpicas." },
            { id: 12, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Un corredor de los Juegos Píticos de Delfos compite en la prueba del 'hoplitódromo' (carrera armados con escudos y cascos). ¿Qué recinto acoge este evento atlético?", opciones: ["El Circo", "El Teatro de Dioniso", "El Estadio", "El Anfiteatro Flavio"], correcta: 2, fb: "Correcto. El Estadio albergaba todas las variedades de carreras atléticas, incluidas las de soldados armados." },
            { id: 13, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "El vencedor de la carrera de velocidad recibe como único premio una corona de olivo silvestre (cotinos). ¿En qué recinto sagrado se corona el atleta ante la grada?", opciones: ["En el Estadio de Olimpia", "En el Anfiteatro de Roma", "En el Circo de Mérida", "En el Teatro de Sagunto"], correcta: 0, fb: "¡Excelente! Los campeones de los juegos atléticos panhelénicos eran vitoreados en el propio Estadio." },
            { id: 14, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Observas una competición de salto de longitud donde los atletas usan pesas de piedra llamadas 'halteras' para impulsarse. ¿Qué recinto estás observando?", opciones: ["Un Teatro", "Un Anfiteatro", "Un Estadio", "Un Circo"], correcta: 2, fb: "¡Así es! El salto de longitud era parte del pentatlón desarrollado en el Estadio." },
            { id: 15, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Durante los Juegos, se declara la 'ekecheiria' o tregua sagrada para que todo el mundo pueda viajar de forma segura. ¿A qué competiciones en qué recinto se refiere principalmente?", opciones: ["Al Teatro de Atenas", "A los combates de fieras en el anfiteatro", "A las carreras del circo romano", "A los certámenes de atletismo en el Estadio"], correcta: 3, fb: "Correcto. La tregua sagrada protegía los viajes de atletas y espectadores hacia los Estadios de los juegos." },
            { id: 16, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Los jueces de los juegos, llamados Helenódicas, se sitúan en una tribuna especial para vigilar que los atletas no hagan trampas en la carrera del dólico. ¿Dónde se ubican?", opciones: ["En el Estadio", "En el Teatro", "En el Anfiteatro", "En las Termas"], correcta: 0, fb: "Muy bien. Los jueces controlaban las disciplinas atléticas desde las gradas del Estadio." },
            { id: 17, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Se realiza el lanzamiento de jabalina con ayuda de una correa de cuero llamada 'amentum'. ¿Qué recinto clásico tiene las dimensiones longitudinales idóneas para este lanzamiento?", opciones: ["El Teatro", "El Estadio", "El Anfiteatro", "La Curia"], correcta: 1, fb: "Correcto. Los lanzamientos de jabalina y disco requerían del gran descampado lineal del Estadio." },
            { id: 18, cultura: "Grecia", edificio: "Estadio", bg: "bg-estadio-gr", sit: "Deseas ver la prueba del Pancracio, una lucha brutal a mano abierta donde casi todo estaba permitido. ¿Dónde se reuniía la multitud en Grecia para animar a estos colosos?", opciones: ["En el Circo Máximo", "En el Anfiteatro", "En el Estadio", "En la Skené"], correcta: 2, fb: "Exacto. Los combates atléticos pesados griegos se dirimían en los complejos del Estadio o su palestra anexa." },

            // ROMA - TEATROS (6)
            { id: 19, cultura: "Roma", edificio: "Teatro", bg: "bg-teatro-ro", sit: "A diferencia de Grecia, este teatro romano se alza sobre arquerías construidas por el propio ser humano y su orquesta es semicircular para acoger asientos VIP de senadores. ¿Qué recinto es?", opciones: ["El Teatro", "El Anfiteatro", "El Estadio", "El Circo"], correcta: 0, fb: "¡Excelente! Los romanos edificaban teatros exentos gracias al arco y el hormigón, y redujeron la orchestra a un semicírculo." },
            { id: 20, cultura: "Roma", edificio: "Teatro", bg: "bg-teatro-ro", sit: "Se va a representar una comedia ligera de Plauto llena de enredos amorosos y esclavos astutos en la ciudad de Roma. ¿Dónde se congrega el pueblo llano?", opciones: ["En el Anfiteatro", "En el Teatro", "En el Circo Máximo", "En el Estadio"], correcta: 1, fb: "Correcto. Las comedias de Plauto y Terencio se escenificaban en el Teatro romano." },
            { id: 21, cultura: "Roma", edificio: "Teatro", bg: "bg-teatro-ro", sit: "Observas un muro monumental de fondo decorado con tres pisos de columnas y estatuas detrás del escenario, llamado 'frons scenae'. ¿De qué edificio romano es característico?", opciones: ["Del Anfiteatro", "Del Circo", "Del Teatro", "De la Basílica"], correcta: 2, fb: "¡Muy bien! El frente escénico (frons scenae) es el elemento monumental más espectacular del Teatro romano." },
            { id: 22, cultura: "Roma", edificio: "Teatro", bg: "bg-teatro-ro", sit: "Se presenta un espectáculo de Pantomima donde un solo actor danza e imita historias mitológicas sin hablar, acompañado de una orquesta. ¿Adónde acudes?", opciones: ["Al Teatro", "Al Anfiteatro Flavio", "Al Circo de Mérida", "Al Estadio"], correcta: 0, fb: "Exacto. Las pantomimas y mimos eran los entretenimientos teatrales favoritos de la Roma imperial." },
            { id: 23, cultura: "Roma", edificio: "Teatro", bg: "bg-teatro-ro", sit: "Cruzas los vomitorios para acceder a la 'cavea' y sentarte en la sección reservada según tu estatus social para ver una obra trágica de Séneca. ¿Dónde estás?", opciones: ["En el Estadio", "En el Teatro", "En el Anfiteatro", "En el Circo"], correcta: 1, fb: "Correcto. El graderío del Teatro romano (cavea) organizaba estrictamente a los espectadores según su rango." },
            { id: 24, cultura: "Roma", edificio: "Teatro", bg: "bg-teatro-ro", sit: "Se despliega un gran toldo o 'velum' sobre las cabezas de los espectadores para protegerlos del sol mientras disfrutan de un recital poético musical. ¿Qué edificio romano posee esta estructura?", opciones: ["El Circo", "Las Termas", "El Teatro (y también el Anfiteatro)", "El Foro"], correcta: 2, fb: "¡Bien pensado! El velum protegía los graderíos de teatros y anfiteatros de las inclemencias del sol." },

            // ROMA - ANFITEATROS (6)
            { id: 25, cultura: "Roma", edificio: "Anfiteatro", bg: "bg-anfi-ro", sit: "Oyes el rugido del público de Roma exclamando '¡Ave, Caesar, morituri te salutant!' mientras dos gladiadores armados con un tridente y una red se enfrentan. ¿Dónde estás?", opciones: ["En el Teatro de Marcelo", "En el Circo Máximo", "En el Anfiteatro (Coliseo)", "En el Estadio de Domiciano"], correcta: 2, fb: "¡Excelente! Los combates de gladiadores (munera) se celebraban en el Anfiteatro, caracterizado por su planta elíptica." },
            { id: 26, cultura: "Roma", edificio: "Anfiteatro", bg: "bg-anfi-ro", sit: "El emperador organiza una 'venatio', una cacería espectacular con leones, leopardos y tigres traídos de África en medio de una arena elíptica. ¿Qué recinto acoge este evento?", opciones: ["El Anfiteatro", "El Teatro", "El Estadio", "El Templo"], correcta: 0, fb: "Correcto. Las luchas de fieras o venationes se desarrollaban en la arena del Anfiteatro." },
            { id: 27, cultura: "Roma", edificio: "Anfiteatro", bg: "bg-anfi-ro", sit: "Bajo la arena del edificio hay una red compleja de túneles, jaulas y montacargas conocida como el 'hipogeo'. ¿A qué estructura monumental romana pertenece?", opciones: ["Al Teatro de Mérida", "Al Anfiteatro Flavio", "Al Circo Máximo", "Al Estadio Olímpico"], correcta: 1, fb: "¡Así es! El hipogeo era la zona subterránea del Anfiteatro de donde aparecían gladiadores y fieras por sorpresa." },
            { id: 28, cultura: "Roma", edificio: "Anfiteatro", bg: "bg-anfi-ro", sit: "Asistes a la ejecución pública de unos criminales que son arrojados a las bestias a mediodía (damnatio ad bestias). ¿Qué recinto concentraba este macabro ocio de masas?", opciones: ["El Anfiteatro", "El Teatro", "El Circo", "El Curato"], correcta: 0, fb: "Correcto. El anfiteatro servía para espectáculos de gladiadores, fieras y ejecuciones públicas." },
            { id: 29, cultura: "Roma", edificio: "Anfiteatro", bg: "bg-anfi-ro", sit: "El recinto se inunda por completo de agua mediante canales subterráneos para escenificar una batalla naval real o 'naumaquia'. ¿Qué edificio tiene esta versatilidad elíptica?", opciones: ["El Teatro", "El Estadio", "El Anfiteatro", "El Circo"], correcta: 2, fb: "Muy bien. Algunos anfiteatros romanos como el Coliseo podían inundarse en sus primeros años para recrear batallas navales." },
            { id: 30, cultura: "Roma", edificio: "Anfiteatro", bg: "bg-anfi-ro", sit: "Visualizas un edificio que parece el resultado de unir dos teatros de cara, creando una arena completamente cerrada y ovalada. ¿Cuál es su nombre arquitectónico?", opciones: ["Circo", "Estadio", "Anfiteatro", "Teatro Doble"], correcta: 2, fb: "¡Exacto! Etimológicamente 'amphi-theatrum' significa 'dos teatros orientados cara a cara', conformando la elipse." },

            // ROMA - CIRCOS (6)
            { id: 31, cultura: "Roma", edificio: "Circo", bg: "bg-circo-ro", sit: "La multitud ruge enfurecida apoyando a la facción de los Verdes frente a los Azules mientras unos carros tirados por cuatro caballos (cuadrigas) toman una curva peligrosa. ¿Dónde te encuentras?", opciones: ["En el Circo Máximo", "En el Anfiteatro Flavio", "En el Teatro de Pompeyo", "En el Estadio"], correcta: 0, fb: "¡Brillante! Las carreras de cuadrigas y bigas se disputaban en el Circo, el edificio para espectáculos más grande de Roma." },
            { id: 32, cultura: "Roma", edificio: "Circo", bg: "bg-circo-ro", sit: "Los carros deben dar 7 vueltas completas alrededor de una barrera central decorada con estatuas y obeliscos llamada 'espina'. ¿Qué recinto tiene esta monumental espina central?", opciones: ["El Anfiteatro", "El Circo", "El Teatro", "El Foro"], correcta: 1, fb: "Correcto. La espina dividía la pista de carreras del Circo y sostenía los contadores de vueltas (huevos o delfines)." },
            { id: 33, cultura: "Roma", edificio: "Circo", bg: "bg-circo-ro", sit: "Un auriga famoso maniobra con maestría para no estrellar su carro contra los pilares cónicos que marcan los extremos de la espina, llamados 'metas'. ¿Dónde se localizan las metas?", opciones: ["En el Teatro", "En el Estadio", "En el Circo", "En el Anfiteatro"], correcta: 2, fb: "¡Muy bien! Las metas eran los puntos críticos de giro mortal en los extremos de la espina del Circo." },
            { id: 34, cultura: "Roma", edificio: "Circo", bg: "bg-circo-ro", sit: "El magistrado deja caer un pañuelo blanco llamado 'mappa' desde su tribuna para dar la salida oficial a los competidores ecuestres. ¿Qué gran fiesta del ocio arranka y dónde?", opciones: ["Una comedia en el Teatro", "Las carreras en el Circo", "Los gladiadores en el Anfiteatro", "Las olimpiadas en el Estadio"], correcta: 1, fb: "Exacto. El lanzamiento de la mappa daba inicio a las carreras de carros en el Circo." },
            { id: 35, cultura: "Roma", edificio: "Circo", bg: "bg-circo-ro", sit: "Observas las verjas o cajones de salida de madera desde donde los caballos y carros esperan nerviosos la señal de partida. ¿Cómo se denominan estas estructuras del Circo?", opciones: ["Cáveas", "Vomitorios", "Cárceres (Carceres)", "Escenas"], correcta: 2, fb: "¡Excelente! Los carceres eran las cocheras porticadas dispuestas en arco en un extremo de la pista del Circo." },
            { id: 36, cultura: "Roma", edificio: "Circo", bg: "bg-circo-ro", sit: "Te encuentras en la pista de carreras más colosal de la antigüedad, con capacidad para más de 150.000 espectadores animando a los caballos. ¿Qué monumento visitas?", opciones: ["El Circo Máximo de Roma", "El Coliseo Romano", "El Teatro de Epidauro", "El Estadio de Olimpia"], correcta: 0, fb: "Perfecto. El Circo Máximo de Roma era el coloso absoluto del ocio y entertainment romano." }
        ];

        // LOGICA DE CONTROL JUEGO
        let preguntasMision = [];
        let indiceActual = 0;
        let aciertos = 0;
        let intentosPreguntaActual = 0;
        let musicaMuteada = true;

        const audioFondo = document.getElementById("musica-fondo");
        let ctxAudio = null;

        // MOTOR SINTETIZADOR INTERNO PARA EFECTOS DE ÉXITO/FALLO
        function iniciarContextoEfectos() {
            if (!ctxAudio) {
                ctxAudio = new (window.AudioContext || window.webkitAudioContext)();
            }
        }

        function sonarExitoSintetizado() {
            if (!ctxAudio) return;
            let ahora = ctxAudio.currentTime;
            let frecs = [329.63, 415.30, 493.88, 659.25]; // Mi Mayor Ascendente
            frecs.forEach((f, i) => {
                let osc = ctxAudio.createOscillator();
                let gain = ctxAudio.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(f, ahora + (i * 0.05));
                gain.gain.setValueAtTime(0.12, ahora + (i * 0.05));
                gain.gain.exponentialRampToValueAtTime(0.001, ahora + 0.4 + (i * 0.05));
                osc.connect(gain);
                gain.connect(ctxAudio.destination);
                osc.start(ahora + (i * 0.05));
                osc.stop(ahora + 0.5 + (i * 0.05));
            });
        }

        function sonarFalloSintetizado() {
            if (!ctxAudio) return;
            let ahora = ctxAudio.currentTime;
            let osc1 = ctxAudio.createOscillator();
            let osc2 = ctxAudio.createOscillator();
            let gain = ctxAudio.createGain();
            osc1.type = 'sawtooth'; osc2.type = 'sine';
            osc1.frequency.setValueAtTime(110, ahora);
            osc1.frequency.linearRampToValueAtTime(65, ahora + 0.35);
            osc2.frequency.setValueAtTime(114, ahora);
            osc2.frequency.linearRampToValueAtTime(69, ahora + 0.35);
            gain.gain.setValueAtTime(0.18, ahora);
            gain.gain.exponentialRampToValueAtTime(0.001, ahora + 0.35);
            osc1.connect(gain); osc2.connect(gain);
            gain.connect(ctxAudio.destination);
            osc1.start(); osc2.start();
            osc1.stop(ahora + 0.4); osc2.stop(ahora + 0.4);
        }

        // CONTROL PANTALLAS INTERFAZ
        const domInicio = document.getElementById("pantalla-inicio");
        const domJuego = document.getElementById("pantalla-juego");
        const domResultado = document.getElementById("pantalla-resultado");
        const domFinal = document.getElementById("pantalla-final");

        document.getElementById("btn-iniciar").addEventListener("click", comenzarMision);
        document.getElementById("btn-mutear").addEventListener("click", alternarCanalMusica);
        document.getElementById("btn-resultado-accion").addEventListener("click", procesarTransicionSiguiente);
        document.getElementById("btn-reiniciar").addEventListener("click", volverAlMenu);

        function alternarCanalMusica() {
            musicaMuteada = !musicaMuteada;
            const btn = document.getElementById("btn-mutear");
            if (musicaMuteada) {
                audioFondo.pause();
                btn.innerText = "❌ MÚSICA: OFF";
                btn.className = "text-zinc-500 hover:text-white font-bold transition-colors cursor-pointer";
            } else {
                audioFondo.volume = 0.25;
                audioFondo.play().catch(e => console.log("Audio en espera de interacción local."));
                btn.innerText = "🔊 MÚSICA: ON";
                btn.className = "text-emerald-400 hover:text-white font-bold transition-colors cursor-pointer";
            }
        }

        function comenzarMision() {
            // Arreglo de la errata crítica: llamamos a la función correcta
            iniciarContextoEfectos();
            
            // Intentar arrancar la música interestelar de fondo sin congelar la app si falla
            musicaMuteada = false;
            const btnM = document.getElementById("btn-mutear");
            btnM.innerText = "🔊 MÚSICA: ON";
            btnM.className = "text-emerald-400 hover:text-white font-bold transition-colors cursor-pointer";
            audioFondo.volume = 0.25;
            
            // El truco definitivo: capturamos el fallo del play() para que no rompa la ejecución del juego
            audioFondo.play().catch((error) => {
                console.log("Música en espera o archivo no encontrado localmente, continuando juego sin bloquear.");
            });

            // Selección equilibrada del banco de preguntas
            preguntasMision = [...bancoPreguntas]
                .sort(() => Math.random() - 0.5)
                .slice(0, 12);

            indiceActual = 0; 
            aciertos = 0; 
            intentosPreguntaActual = 0;

            // Transición limpia de pantallas
            domInicio.classList.add("hidden");
            domJuego.classList.remove("hidden");

            actualizarMarcadores();
            montarEscenario();
        }

        function montarEscenario() {
            intentosPreguntaActual = 0;
            const q = preguntasMision[indiceActual];

            // Inyección dinámica de fondos adaptados DUA
            domJuego.className = `w-full bg-cover bg-center rounded-xl overflow-hidden border-2 shadow-2xl min-h-[500px] flex flex-col justify-between ${q.bg}`;

            const filtro = document.getElementById("capa-filtro");
            const avFrame = document.getElementById("avatar-img-frame");
            const txtNombre = document.getElementById("avatar-nombre");
            const badgeUbi = document.getElementById("badge-ubicacion");
            const txtDiscurso = document.getElementById("avatar-discurso");
            const txtSit = document.getElementById("texto-situacion");
            const gridOpciones = document.getElementById("grid-opciones");

            if (q.cultura === "Grecia") {
                filtro.className = "flex-grow p-4 md:p-6 flex flex-col justify-between bg-emerald-950/85";
                avFrame.className = "w-16 h-16 rounded-full flex items-center justify-center border-2 border-sky-400 bg-sky-950 text-sky-300 font-classic text-2xl font-bold shrink-0";
                avFrame.innerText = "A";
                txtNombre.innerText = "ATENEA (Consejo Griego)";
                txtNombre.className = "font-classic font-bold text-lg tracking-wide text-sky-300";
                badgeUbi.innerText = `Grecia • Hélade • ${q.edificio}`;
                badgeUbi.className = "text-xs px-2 py-0.5 rounded border border-sky-800 text-sky-400 bg-sky-950/50 uppercase mt-1 sm:mt-0";
                txtDiscurso.innerText = "Analiza los detalles de la polis, viajero. La geometría del espacio revela el alma del certamen clásico.";
            } else {
                filtro.className = "flex-grow p-4 md:p-6 flex flex-col justify-between bg-rose-950/85";
                avFrame.className = "w-16 h-16 rounded-full flex items-center justify-center border-2 border-amber-400 bg-amber-950 text-amber-300 font-classic text-2xl font-bold shrink-0";
                avFrame.innerText = "M";
                txtNombre.innerText = "MINERVA (Legado Romano)";
                txtNombre.className = "font-classic font-bold text-lg tracking-wide text-amber-300";
                badgeUbi.innerText = `Imperio Romano • ${q.edificio}`;
                badgeUbi.className = "text-xs px-2 py-0.5 rounded border border-amber-800 text-amber-400 bg-amber-950/50 uppercase mt-1 sm:mt-0";
                txtDiscurso.innerText = "Roma premia la disciplina. El ocio de masas de los recintos imperiales sigue reglas estrictas de arquitectura.";
            }

            txtSit.innerText = q.sit;
            gridOpciones.innerHTML = "";

            q.opciones.forEach((opcion, idx) => {
                const btn = document.createElement("button");
                btn.type = "button";
                btn.className = "cursor-pointer w-full text-left bg-zinc-900/95 hover:bg-zinc-800 border border-zinc-700 hover:border-emerald-500 p-3.5 rounded-lg text-sm md:text-base text-zinc-200 transition-all flex items-center gap-3";
                btn.innerHTML = `<span class="font-terminal text-emerald-500 font-bold bg-zinc-950 px-2 py-0.5 rounded border border-zinc-800">${String.fromCharCode(65 + idx)}</span> <span>${opcion}</span>`;
                btn.onclick = function() { evaluarRespuesta(idx); };
                gridOpciones.appendChild(btn);
            });
        }

        function evaluarRespuesta(indiceElegido) {
            const q = preguntasMision[indiceActual];
            intentosPreguntaActual++;

            domJuego.classList.add("hidden");
            domResultado.classList.remove("hidden");

            const icon = document.getElementById("resultado-icono");
            const titulo = document.getElementById("resultado-titulo");
            const feedback = document.getElementById("resultado-feedback");
            const btnAccion = document.getElementById("btn-resultado-accion");

            if (indiceElegido === q.correcta) {
                aciertos++;
                sonarExitoSintetizado();
                
                domResultado.className = "w-full bg-zinc-900/95 border-2 border-emerald-500 rounded-xl p-6 md:p-8 shadow-2xl text-center";
                icon.innerText = "✓";
                icon.className = "text-5xl text-emerald-400 mb-2 font-bold bg-emerald-950/50 w-16 h-16 flex items-center justify-center rounded-full mx-auto border border-emerald-500";
                titulo.innerText = "CONEXIÓN ESTABLECIDA SIN ERRORES";
                titulo.className = "font-classic text-xl md:text-2xl font-bold tracking-wider text-emerald-400 mb-2";
                feedback.innerText = q.fb;
                btnAccion.innerText = "SIGUIENTE SITUACIÓN";
                btnAccion.className = "cursor-pointer font-classic bg-emerald-600 hover:bg-emerald-500 text-zinc-950 font-bold px-6 py-2.5 rounded-lg tracking-widest text-sm";
                btnAccion.setAttribute("data-next", "avanzar");
            } else {
                sonarFalloSintetizado();
                domResultado.className = "w-full bg-zinc-900/95 border-2 border-red-500 rounded-xl p-6 md:p-8 shadow-2xl text-center";
                icon.innerText = "✗";
                icon.className = "text-5xl text-red-400 mb-2 font-bold bg-red-950/50 w-16 h-16 flex items-center justify-center rounded-full mx-auto border border-red-500";

                if (intentosPreguntaActual === 1) {
                    titulo.innerText = "ADVERTENCIA: PARADOJA TEMPORAL";
                    titulo.className = "font-classic text-xl md:text-2xl font-bold tracking-wider text-amber-400 mb-2";
                    feedback.innerText = `Pista DUA de análisis: No encaja. Recuerda que los espectáculos de masas se dividían metódicamente: los Teatros acogían obras literarias; los Anfiteatros elípticos procesaban combates de gladiadores y fieras; los Circos alargados se usaban para carreras de carros; y los Estadios para atletismo. Tienes un SEGUNDO INTENTO inmediato.`;
                    btnAccion.innerText = "REINTENTAR SITUACIÓN (ÚLTIMO INTENTO)";
                    btnAccion.className = "cursor-pointer font-classic bg-amber-600 hover:bg-amber-500 text-zinc-950 font-bold px-6 py-2.5 rounded-lg tracking-widest text-sm";
                    btnAccion.setAttribute("data-next", "reintentar");
                } else {
                    titulo.innerText = "SITUACIÓN BLOQUEADA PERMANENTEMENTE";
                    titulo.className = "font-classic text-xl md:text-2xl font-bold tracking-wider text-red-500 mb-2";
                    feedback.innerText = `Segundo intento agotado de forma incorrecta. El sistema purga la sección. El recinto correcto era: ${q.opciones[q.correcta]}. Avanzamos para proteger la matriz cronológica.`;
                    btnAccion.innerText = "AVANZAR REGISTRO";
                    btnAccion.className = "cursor-pointer font-classic bg-zinc-700 hover:bg-zinc-600 text-white font-bold px-6 py-2.5 rounded-lg tracking-widest text-sm";
                    btnAccion.setAttribute("data-next", "avanzar");
                }
            }
            actualizarMarcadores();
        }

        function procesarTransicionSiguiente(e) {
            const comando = e.target.getAttribute("data-next");
            domResultado.classList.add("hidden");

            if (comando === "reintentar") {
                domJuego.classList.remove("hidden");
            } else {
                indiceActual++;
                if (indiceActual < 12) {
                    domJuego.classList.remove("hidden");
                    montarEscenario();
                } else {
                    finalizarEvaluacionMision();
                }
            }
        }

        function finalizarEvaluacionMision() {
            domJuego.classList.add("hidden");
            domResultado.classList.add("hidden");
            domFinal.classList.remove("hidden");

            const icono = document.getElementById("final-icono");
            const titulo = document.getElementById("final-titulo");
            const mensaje = document.getElementById("final-mensaje");
            document.getElementById("final-aciertos").innerText = aciertos;

            if (aciertos >= 10) {
                domFinal.className = "w-full bg-zinc-900/95 border-2 border-emerald-500 rounded-xl p-6 md:p-8 shadow-2xl text-center max-w-2xl mx-auto";
                icono.innerText = "🏛️";
                titulo.innerText = "¡MISIÓN CONCLUIDA: COLISEO SALVADO!";
                titulo.className = "font-classic text-2xl md:text-4xl font-bold tracking-widest text-emerald-400 mb-4";
                text_content = `Felicidades, analista. Has resuelto el entuerto temporal de la Cultura Clásica con un total de ${aciertos} aciertos. Los ciudadanos de Grecia y Roma disfrutan de sus espectáculos en sus respectivos recintos originales. Las estructuras del Coliseo permanecen a salvo.`;
                mensaje.innerText = text_content;
            } else {
                domFinal.className = "w-full bg-zinc-900/95 border-2 border-red-600 rounded-xl p-6 md:p-8 shadow-2xl text-center max-w-2xl mx-auto";
                icono.innerText = "💥";
                titulo.innerText = "CRONOLOGÍA COLAPSADA: COLISEO DESTRUIDO";
                titulo.className = "font-classic text-2xl md:text-4xl font-bold tracking-widest text-red-500 mb-4";
                text_content = `Catástrofe temporal. Solo has validado ${aciertos} situaciones de las 10 mínimas requeridas. La paradoja ha concentrado energía crítica y el Coliseo de Roma se ha desvanecido de la historia occidental. Debes reiniciar el bucle temporal del expediente.`;
                mensaje.innerText = text_content;
            }
        }

        function actualizarMarcadores() {
            const indicadorProgreso = Math.min(indiceActual + 1, 12);
            document.getElementById("ui-progreso").innerText = `${indicadorProgreso}/12`;
            document.getElementById("ui-exitos").innerText = aciertos;
        }

        function volverAlMenu() {
            audioFondo.pause();
            audioFondo.currentTime = 0;
            domFinal.classList.add("hidden");
            domInicio.classList.remove("hidden");
            musicaMuteada = true;
            document.getElementById("btn-mutear").innerText = "🔊 MÚSICA: OFF";
            actualizarMarcadores();
        }
    </script>
</body>
</html>
