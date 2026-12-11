[index.html](https://github.com/user-attachments/files/36247283/index.html)
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aventura del Saber - Evaluaciones de Primaria</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Fredoka:wght@500;600;700&family=Nunito:wght@500;600;700;800&display=swap" rel="stylesheet" />
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Nunito', 'sans-serif'],
            display: ['Fredoka', 'sans-serif'],
          },
          colors: {
            skyBg: '#E0F4FF',
            sunYellow: '#FFD166',
            coralRed: '#FF6B6B',
            mintGreen: '#06D6A0',
            oceanBlue: '#118AB2',
            deepNavy: '#073B4C',
            grapePurple: '#8338EC',
          }
        }
      }
    }
  </script>
  <style>
    body {
      font-family: 'Nunito', sans-serif;
      background: linear-gradient(180deg, #bae6fd 0%, #e0f2fe 45%, #fef9c3 100%);
      min-height: 100vh;
      color: #073B4C;
      overflow-x: hidden;
    }
    h1, h2, h3, .font-display {
      font-family: 'Fredoka', sans-serif;
    }
    .sky-decor {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .cloud {
      position: absolute;
      background: rgba(255, 255, 255, 0.85);
      border-radius: 9999px;
      box-shadow: 0 8px 20px rgba(17, 138, 178, 0.08);
      animation: floatCloud linear infinite;
    }
    .cloud::before, .cloud::after {
      content: '';
      position: absolute;
      background: inherit;
      border-radius: 50%;
    }
    .cloud-1 { width: 140px; height: 46px; top: 8%; left: -160px; animation-duration: 48s; }
    .cloud-1::before { width: 64px; height: 64px; top: -30px; left: 22px; }
    .cloud-1::after { width: 48px; height: 48px; top: -20px; left: 72px; }
    .cloud-2 { width: 180px; height: 56px; top: 22%; left: -200px; animation-duration: 65s; animation-delay: -20s; opacity: 0.75; }
    .cloud-2::before { width: 80px; height: 80px; top: -38px; left: 28px; }
    .cloud-2::after { width: 60px; height: 60px; top: -24px; left: 94px; }
    .cloud-3 { width: 120px; height: 40px; top: 68%; left: -150px; animation-duration: 54s; animation-delay: -35s; opacity: 0.7; }
    .cloud-3::before { width: 54px; height: 54px; top: -24px; left: 18px; }
    .cloud-3::after { width: 40px; height: 40px; top: -16px; left: 60px; }
    @keyframes floatCloud {
      0% { transform: translateX(0); }
      100% { transform: translateX(calc(100vw + 380px)); }
    }
    .floating-shape {
      position: absolute;
      animation: bobbing 5s ease-in-out infinite;
      opacity: 0.45;
    }
    @keyframes bobbing {
      0%, 100% { transform: translateY(0) rotate(0deg); }
      50% { transform: translateY(-14px) rotate(8deg); }
    }
    .btn-bouncy {
      transition: transform 0.15s cubic-bezier(0.34, 1.56, 0.64, 1), box-shadow 0.15s ease;
    }
    .btn-bouncy:hover:not(:disabled) {
      transform: translateY(-2px);
    }
    .btn-bouncy:active:not(:disabled) {
      transform: translateY(2px);
    }
    .option-card {
      transition: all 0.18s ease;
    }
    .option-card:hover {
      transform: translateX(4px);
    }
    #confetti-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 60;
    }
    @media print {
      body {
        background: #ffffff !important;
        color: #000000 !important;
      }
      .sky-decor, #confetti-canvas, .no-print {
        display: none !important;
      }
      .print-card {
        box-shadow: none !important;
        border: 1px solid #cbd5e1 !important;
      }
    }
  </style>
</head>
<body class="relative flex flex-col justify-between selection:bg-amber-200 selection:text-deepNavy">

  <!-- Fondo animado decorativo -->
  <div class="sky-decor" aria-hidden="true">
    <div class="cloud cloud-1"></div>
    <div class="cloud cloud-2"></div>
    <div class="cloud cloud-3"></div>
    <svg class="floating-shape w-10 h-10 text-amber-400 top-16 right-12" style="animation-delay: 0.4s;" viewBox="0 0 24 24" fill="currentColor">
      <path d="M12 2l2.9 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l7.1-1.01L12 2z"/>
    </svg>
    <svg class="floating-shape w-9 h-9 text-teal-400 bottom-28 left-10" style="animation-delay: 1.5s;" viewBox="0 0 24 24" fill="currentColor">
      <circle cx="12" cy="12" r="9"/>
    </svg>
    <svg class="floating-shape w-11 h-11 text-purple-400 top-1/2 right-8" style="animation-delay: 2.3s;" viewBox="0 0 24 24" fill="currentColor">
      <polygon points="12,2 22,20 2,20"/>
    </svg>
  </div>

  <!-- Canvas para celebración de resultados -->
  <canvas id="confetti-canvas"></canvas>

  <!-- Barra Superior Persistente -->
  <header class="relative z-20 w-full bg-white/90 backdrop-blur-md border-b-4 border-sky-200 shadow-sm no-print">
    <div class="max-w-6xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-amber-400 to-orange-500 flex items-center justify-center text-white shadow-md text-2xl font-display">
          🚀
        </div>
        <div>
          <h1 class="text-xl sm:text-2xl font-bold text-deepNavy leading-tight tracking-tight">
            Aventura del Saber
          </h1>
          <p class="text-xs sm:text-sm font-semibold text-oceanBlue">
            Evaluaciones de Educación Primaria • Currículo Nacional (DCB)
          </p>
        </div>
      </div>

      <div class="flex items-center gap-2 sm:gap-3">
        <span class="hidden md:inline-flex items-center px-3 py-1 rounded-full bg-amber-100 text-amber-900 text-xs font-bold border border-amber-300">
          Elaborado por Jimmy M. Carrasco R.
        </span>
        <button id="btn-sound-toggle" type="button" onclick="toggleSound()" title="Activar o silenciar sonidos"
          class="btn-bouncy flex items-center gap-1.5 px-3 py-2 rounded-xl bg-sky-100 hover:bg-sky-200 text-deepNavy font-bold text-sm border-2 border-sky-300">
          <span id="sound-icon">🔊</span>
          <span class="hidden sm:inline" id="sound-label">Sonido ON</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Contenedor Principal de Vistas -->
  <main class="relative z-10 flex-grow w-full max-w-6xl mx-auto px-4 py-6 sm:py-8">

    <!-- ==================== VISTA 1: CONFIGURACIÓN E INICIO ==================== -->
    <section id="view-setup" class="space-y-6">
      <!-- Banner de Bienvenida -->
      <div class="bg-white/95 rounded-3xl p-6 sm:p-8 shadow-xl border-4 border-sky-200 text-center relative overflow-hidden">
        <div class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-emerald-100 text-emerald-800 font-bold text-xs sm:text-sm mb-3 border border-emerald-300">
          <span>📚 100% Alineado al Diseño Curricular Básico (1º a 6º Grado)</span>
        </div>
        <h2 class="text-2xl sm:text-4xl font-bold text-deepNavy mb-2">
          ¡Hola, superestudiante! ¿Listo para demostrar lo que sabes?
        </h2>
        <p class="text-slate-600 max-w-2xl mx-auto text-sm sm:text-base font-medium">
          Cada evaluación se genera de forma <strong class="text-oceanBlue">aleatoria y diferente</strong> en cada intento, con preguntas diseñadas según las competencias, capacidades y desempeños de tu grado.
        </p>
        <div class="mt-3 inline-block px-4 py-1 rounded-xl bg-indigo-50 border border-indigo-200 text-indigo-900 font-extrabold text-xs sm:text-sm">
          ✨ Elaborado por Jimmy M. Carrasco R.
        </div>
      </div>

      <!-- Mensaje de alerta amigable -->
      <div id="setup-alert" class="hidden bg-rose-100 border-2 border-rose-400 text-rose-900 px-5 py-3.5 rounded-2xl font-bold flex items-center justify-between shadow-md">
        <div class="flex items-center gap-3">
          <span class="text-2xl">⚠️</span>
          <span id="setup-alert-text">Por favor completa todos los datos antes de comenzar.</span>
        </div>
        <button type="button" onclick="hideSetupAlert()" class="text-rose-700 hover:text-rose-950 font-extrabold px-2">✕</button>
      </div>

      <!-- Paso 1: Nombre del Estudiante -->
      <div class="bg-white/95 rounded-3xl p-6 shadow-lg border-4 border-amber-200">
        <div class="flex items-center gap-3 mb-4">
          <span class="w-9 h-9 rounded-full bg-amber-400 text-deepNavy font-display font-bold flex items-center justify-center text-lg shadow">1</span>
          <h3 class="text-xl font-bold text-deepNavy">Escribe tus Nombres y Apellidos</h3>
        </div>
        <div class="max-w-xl">
          <label for="student-name" class="block text-sm font-bold text-slate-700 mb-1.5">Nombre completo del estudiante:</label>
          <input id="student-name" type="text" maxlength="80" placeholder="Ejemplo: Camila Sofía Quispe Mamani"
            class="w-full px-4 py-3.5 rounded-2xl border-2 border-slate-300 focus:border-oceanBlue focus:ring-4 focus:ring-sky-200 outline-none text-base sm:text-lg font-bold text-deepNavy bg-sky-50/40 transition" />
        </div>
      </div>

      <!-- Paso 2: Selección de Grado (Renderizado directo en HTML + sincronizado con JS) -->
      <div class="bg-white/95 rounded-3xl p-6 shadow-lg border-4 border-teal-200">
        <div class="flex items-center gap-3 mb-4">
          <span class="w-9 h-9 rounded-full bg-teal-400 text-deepNavy font-display font-bold flex items-center justify-center text-lg shadow">2</span>
          <h3 class="text-xl font-bold text-deepNavy">Elige tu Grado de Primaria</h3>
        </div>
        <div id="grade-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-6 gap-3 sm:gap-4">
          <button type="button" data-grade="1º" onclick="selectGrade('1º')"
            class="grade-btn btn-bouncy p-4 rounded-2xl border-4 border-deepNavy bg-sky-100 shadow-md scale-105 transition flex flex-col items-center justify-center gap-1">
            <span class="w-10 h-10 rounded-full bg-gradient-to-br from-sky-400 to-blue-500 text-white font-display font-bold flex items-center justify-center text-lg shadow">1º</span>
            <span class="font-extrabold text-deepNavy text-sm">1º Grado</span>
          </button>
          <button type="button" data-grade="2º" onclick="selectGrade('2º')"
            class="grade-btn btn-bouncy p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition flex flex-col items-center justify-center gap-1">
            <span class="w-10 h-10 rounded-full bg-gradient-to-br from-teal-400 to-emerald-500 text-white font-display font-bold flex items-center justify-center text-lg shadow">2º</span>
            <span class="font-extrabold text-deepNavy text-sm">2º Grado</span>
          </button>
          <button type="button" data-grade="3º" onclick="selectGrade('3º')"
            class="grade-btn btn-bouncy p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition flex flex-col items-center justify-center gap-1">
            <span class="w-10 h-10 rounded-full bg-gradient-to-br from-amber-400 to-orange-500 text-white font-display font-bold flex items-center justify-center text-lg shadow">3º</span>
            <span class="font-extrabold text-deepNavy text-sm">3º Grado</span>
          </button>
          <button type="button" data-grade="4º" onclick="selectGrade('4º')"
            class="grade-btn btn-bouncy p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition flex flex-col items-center justify-center gap-1">
            <span class="w-10 h-10 rounded-full bg-gradient-to-br from-purple-400 to-indigo-500 text-white font-display font-bold flex items-center justify-center text-lg shadow">4º</span>
            <span class="font-extrabold text-deepNavy text-sm">4º Grado</span>
          </button>
          <button type="button" data-grade="5º" onclick="selectGrade('5º')"
            class="grade-btn btn-bouncy p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition flex flex-col items-center justify-center gap-1">
            <span class="w-10 h-10 rounded-full bg-gradient-to-br from-pink-400 to-rose-500 text-white font-display font-bold flex items-center justify-center text-lg shadow">5º</span>
            <span class="font-extrabold text-deepNavy text-sm">5º Grado</span>
          </button>
          <button type="button" data-grade="6º" onclick="selectGrade('6º')"
            class="grade-btn btn-bouncy p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition flex flex-col items-center justify-center gap-1">
            <span class="w-10 h-10 rounded-full bg-gradient-to-br from-cyan-500 to-teal-600 text-white font-display font-bold flex items-center justify-center text-lg shadow">6º</span>
            <span class="font-extrabold text-deepNavy text-sm">6º Grado</span>
          </button>
        </div>
      </div>

      <!-- Paso 3: Modalidad y Área -->
      <div class="bg-white/95 rounded-3xl p-6 shadow-lg border-4 border-purple-200">
        <div class="flex items-center gap-3 mb-4">
          <span class="w-9 h-9 rounded-full bg-purple-400 text-white font-display font-bold flex items-center justify-center text-lg shadow">3</span>
          <h3 class="text-xl font-bold text-deepNavy">Selecciona el Tipo de Evaluación</h3>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 mb-6">
          <button type="button" id="mode-area-btn" onclick="selectMode('AREA')"
            class="btn-bouncy text-left p-5 rounded-2xl border-4 border-oceanBlue bg-sky-50 shadow-md transition">
            <div class="flex items-start justify-between gap-2">
              <div>
                <span class="inline-block px-3 py-1 rounded-full bg-oceanBlue text-white text-xs font-extrabold mb-2">
                  20 PREGUNTAS • 90 MINUTOS
                </span>
                <h4 class="text-xl font-bold text-deepNavy">Evaluación por Área Curricular</h4>
                <p class="text-sm text-slate-600 mt-1 font-medium">
                  Evalúa tus competencias en una sola área: Personal Social, Comunicación, Matemática o Ciencia y Tecnología.
                </p>
              </div>
              <span class="text-3xl">🎯</span>
            </div>
          </button>

          <button type="button" id="mode-general-btn" onclick="selectMode('GENERAL')"
            class="btn-bouncy text-left p-5 rounded-2xl border-4 border-slate-200 bg-white hover:border-amber-300 shadow-sm transition">
            <div class="flex items-start justify-between gap-2">
              <div>
                <span class="inline-block px-3 py-1 rounded-full bg-amber-500 text-white text-xs font-extrabold mb-2">
                  60 PREGUNTAS • 150 MINUTOS
                </span>
                <h4 class="text-xl font-bold text-deepNavy">Evaluación General Integral</h4>
                <p class="text-sm text-slate-600 mt-1 font-medium">
                  15 preguntas de Personal Social, 15 de Comunicación, 15 de Matemática y 15 de Ciencia y Tecnología (60 en total).
                </p>
              </div>
              <span class="text-3xl">🏆</span>
            </div>
          </button>
        </div>

        <!-- Selector de Área Específica (Renderizado directo en HTML + sincronizado con JS) -->
        <div id="area-selector-container" class="pt-2 border-t-2 border-dashed border-slate-200">
          <p class="text-sm font-extrabold text-slate-700 mb-3">Escoge el Área Curricular a evaluar:</p>
          <div id="area-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3.5">
            <button type="button" data-area="Personal Social" onclick="selectArea('Personal Social')"
              class="area-btn btn-bouncy text-left p-4 rounded-2xl border-4 border-oceanBlue bg-sky-50 shadow-md transition">
              <div class="text-2xl mb-1">🌎</div>
              <h5 class="font-display font-bold text-deepNavy text-base">Personal Social</h5>
              <p class="text-xs text-slate-600 font-semibold mt-0.5">Identidad, convivencia, historia y ambiente</p>
            </button>
            <button type="button" data-area="Comunicación" onclick="selectArea('Comunicación')"
              class="area-btn btn-bouncy text-left p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition">
              <div class="text-2xl mb-1">📖</div>
              <h5 class="font-display font-bold text-deepNavy text-base">Comunicación</h5>
              <p class="text-xs text-slate-600 font-semibold mt-0.5">Lectura, escritura y expresión oral</p>
            </button>
            <button type="button" data-area="Matemática" onclick="selectArea('Matemática')"
              class="area-btn btn-bouncy text-left p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition">
              <div class="text-2xl mb-1">🧮</div>
              <h5 class="font-display font-bold text-deepNavy text-base">Matemática</h5>
              <p class="text-xs text-slate-600 font-semibold mt-0.5">Cantidad, álgebra, geometría y datos</p>
            </button>
            <button type="button" data-area="Ciencia Y Tecnología" onclick="selectArea('Ciencia Y Tecnología')"
              class="area-btn btn-bouncy text-left p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition">
              <div class="text-2xl mb-1">🔬</div>
              <h5 class="font-display font-bold text-deepNavy text-base">Ciencia Y Tecnología</h5>
              <p class="text-xs text-slate-600 font-semibold mt-0.5">Indagación, mundo natural y tecnología</p>
            </button>
          </div>
        </div>

        <!-- Resumen de Evaluación General -->
        <div id="general-info-container" class="hidden pt-3 border-t-2 border-dashed border-amber-300">
          <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-4 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3">
              <span class="text-3xl">🌟</span>
              <div>
                <h5 class="font-bold text-deepNavy">Distribución Equitativa del Examen General (60 preguntas)</h5>
                <p class="text-xs sm:text-sm text-slate-700 font-semibold">
                  15 Personal Social + 15 Comunicación + 15 Matemática + 15 Ciencia y Tecnología • Duración: 150 minutos (2h 30m).
                </p>
              </div>
            </div>
            <span class="px-3 py-1.5 rounded-xl bg-white border border-amber-300 text-amber-900 font-extrabold text-xs whitespace-nowrap">
              Escala Vigesimal: 0 a 20
            </span>
          </div>
        </div>
      </div>

      <!-- Botón de Inicio -->
      <div class="flex flex-col items-center justify-center pt-2 pb-4">
        <button type="button" onclick="startExam()"
          class="btn-bouncy w-full sm:w-auto px-10 py-4 rounded-2xl bg-gradient-to-r from-emerald-500 via-teal-500 to-oceanBlue text-white font-display text-xl sm:text-2xl font-bold shadow-xl border-b-4 border-teal-800 flex items-center justify-center gap-3">
          <span>¡Comenzar Evaluación!</span>
          <span>🚀</span>
        </button>
        <p class="text-xs text-slate-600 font-bold mt-2">
          Nota vigesimal de 0 a 20 • 5 alternativas (A, B, C, D, E) por pregunta
        </p>
      </div>
    </section>

    <!-- ==================== VISTA 2: EVALUACIÓN EN CURSO ==================== -->
    <section id="view-exam" class="hidden space-y-5">
      <div class="bg-white/95 rounded-3xl p-4 sm:p-5 shadow-lg border-4 border-sky-200">
        <div class="flex flex-wrap items-center justify-between gap-4">
          <div class="flex items-center gap-3">
            <div class="w-11 h-11 rounded-2xl bg-sky-100 text-oceanBlue flex items-center justify-center font-display font-bold text-xl border-2 border-sky-300">
              🎓
            </div>
            <div>
              <p id="exam-student-display" class="font-extrabold text-deepNavy text-base sm:text-lg leading-tight">Estudiante</p>
              <p id="exam-meta-display" class="text-xs sm:text-sm font-bold text-oceanBlue">1º Grado • Matemática</p>
            </div>
          </div>

          <div id="timer-box" class="flex items-center gap-2.5 px-4 py-2 rounded-2xl bg-amber-100 border-2 border-amber-300 text-deepNavy shadow-sm">
            <span class="text-xl">⏱️</span>
            <div>
              <p class="text-[10px] uppercase tracking-wider font-extrabold text-slate-600 leading-none">Tiempo Restante</p>
              <p id="timer-display" class="font-display text-xl sm:text-2xl font-bold leading-tight">90:00</p>
            </div>
          </div>
        </div>

        <div class="mt-4">
          <div class="flex justify-between text-xs font-extrabold text-slate-600 mb-1">
            <span id="progress-text">Pregunta 1 de 20</span>
            <span id="answered-count-text">0 respondidas</span>
          </div>
          <div class="w-full h-3.5 bg-slate-200 rounded-full overflow-hidden p-0.5">
            <div id="progress-bar-fill" class="h-full bg-gradient-to-r from-emerald-400 to-oceanBlue rounded-full transition-all duration-300" style="width: 5%;"></div>
          </div>
        </div>
      </div>

      <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-start">
        <div class="lg:col-span-8 bg-white/95 rounded-3xl p-5 sm:p-7 shadow-xl border-4 border-indigo-100 space-y-5">
          <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b-2 border-slate-100">
            <div class="flex flex-wrap items-center gap-2">
              <span id="q-number-badge" class="px-3.5 py-1 rounded-xl bg-deepNavy text-white font-display font-bold text-sm">
                Pregunta #1
              </span>
              <span id="q-area-badge" class="px-3 py-1 rounded-xl bg-sky-100 text-oceanBlue font-extrabold text-xs border border-sky-300">
                Matemática
              </span>
            </div>
            <button type="button" id="btn-flag-question" onclick="toggleFlagCurrent()"
              class="btn-bouncy px-3 py-1.5 rounded-xl border-2 border-amber-300 bg-amber-50 hover:bg-amber-100 text-amber-900 font-bold text-xs flex items-center gap-1.5">
              <span id="flag-icon">🚩</span>
              <span id="flag-text">Marcar para revisar</span>
            </button>
          </div>

          <div class="bg-slate-50 rounded-2xl p-3 border border-slate-200 text-xs space-y-1">
            <p class="text-slate-700"><strong class="text-deepNavy">Competencia DCB:</strong> <span id="q-competencia">...</span></p>
            <p class="text-slate-600"><strong class="text-deepNavy">Capacidad:</strong> <span id="q-capacidad">...</span></p>
          </div>

          <div id="q-reading-box" class="hidden bg-amber-50/90 border-l-4 border-amber-400 rounded-r-2xl p-4 text-slate-800 text-sm sm:text-base leading-relaxed font-medium">
          </div>

          <div id="q-visual-box" class="hidden flex justify-center items-center bg-sky-50/60 rounded-2xl p-4 border-2 border-sky-100">
          </div>

          <div>
            <h3 id="q-prompt" class="text-lg sm:text-xl font-extrabold text-deepNavy leading-snug">
              Cargando pregunta...
            </h3>
          </div>

          <div id="q-options-list" class="space-y-3"></div>

          <div class="pt-4 border-t-2 border-slate-100 flex flex-wrap items-center justify-between gap-3">
            <button type="button" id="btn-prev" onclick="prevQuestion()"
              class="btn-bouncy px-5 py-3 rounded-2xl bg-slate-200 hover:bg-slate-300 disabled:opacity-40 text-deepNavy font-extrabold text-sm flex items-center gap-2">
              <span>⬅️</span>
              <span>Anterior</span>
            </button>

            <div class="flex items-center gap-3">
              <button type="button" id="btn-next" onclick="nextQuestion()"
                class="btn-bouncy px-6 py-3 rounded-2xl bg-oceanBlue hover:bg-sky-700 text-white font-extrabold text-sm flex items-center gap-2 shadow-md">
                <span>Siguiente</span>
                <span>➡️</span>
              </button>

              <button type="button" id="btn-finish-early" onclick="openFinishModal()"
                class="btn-bouncy px-5 py-3 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-extrabold text-sm flex items-center gap-2 shadow-md">
                <span>Finalizar</span>
                <span>✅</span>
              </button>
            </div>
          </div>
        </div>

        <aside class="lg:col-span-4 bg-white/95 rounded-3xl p-5 shadow-lg border-4 border-teal-100 space-y-4">
          <div class="flex items-center justify-between">
            <h4 class="font-display font-bold text-lg text-deepNavy">Mapa de Preguntas</h4>
            <span id="map-summary-badge" class="text-xs font-extrabold px-2.5 py-1 rounded-lg bg-teal-100 text-teal-900">
              0 / 20
            </span>
          </div>

          <div class="grid grid-cols-2 gap-2 text-xs font-bold text-slate-600 bg-slate-50 p-2.5 rounded-xl border border-slate-200">
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-oceanBlue inline-block"></span> Actual
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-emerald-400 inline-block"></span> Respondida
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-amber-300 border border-amber-500 inline-block"></span> Revisar 🚩
            </div>
            <div class="flex items-center gap-1.5">
              <span class="w-3.5 h-3.5 rounded bg-slate-200 inline-block"></span> Sin responder
            </div>
          </div>

          <div id="question-map-grid" class="grid grid-cols-5 sm:grid-cols-6 lg:grid-cols-5 gap-2 max-h-80 overflow-y-auto pr-1"></div>

          <button type="button" onclick="openFinishModal()"
            class="btn-bouncy w-full py-3 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 text-white font-display font-bold text-base shadow-md border-b-4 border-teal-800">
            Entregar Evaluación 📋
          </button>
        </aside>
      </div>
    </section>

    <!-- ==================== VISTA 3: RESULTADOS Y RETROALIMENTACIÓN ==================== -->
    <section id="view-results" class="hidden space-y-6">
      <div class="print-card bg-white/95 rounded-3xl p-6 sm:p-8 shadow-xl border-4 border-amber-300 relative overflow-hidden">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6 border-b-2 border-dashed border-slate-200 pb-6">
          <div class="text-center md:text-left space-y-1.5">
            <span class="inline-block px-3.5 py-1 rounded-full bg-indigo-100 text-indigo-900 font-extrabold text-xs">
              CONSTANCIA DE EVALUACIÓN ESCOLAR • DCB PRIMARIA
            </span>
            <h2 id="res-student-name" class="text-2xl sm:text-3xl font-bold text-deepNavy">
              Nombre del Estudiante
            </h2>
            <p id="res-exam-details" class="text-sm sm:text-base font-bold text-oceanBlue">
              Grado • Área • Tiempo empleado
            </p>
            <p class="text-xs font-extrabold text-slate-500 pt-1">
              Elaborado por Jimmy M. Carrasco R.
            </p>
          </div>

          <div class="flex items-center gap-4 bg-gradient-to-br from-amber-50 to-yellow-100 p-4 sm:p-5 rounded-3xl border-4 border-amber-300 shadow-inner">
            <div class="text-center">
              <p class="text-xs font-extrabold uppercase tracking-wider text-amber-900">Puntaje Vigesimal</p>
              <div class="flex items-baseline justify-center gap-1">
                <span id="res-vigesimal-score" class="font-display text-4xl sm:text-5xl font-bold text-deepNavy">20</span>
                <span class="font-display text-xl font-bold text-slate-500">/ 20</span>
              </div>
              <span id="res-achievement-badge" class="mt-1 inline-block px-3 py-0.5 rounded-full bg-emerald-500 text-white text-xs font-extrabold">
                AD - Logro Destacado
              </span>
            </div>
          </div>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 sm:gap-4 my-6">
          <div class="bg-sky-50 border-2 border-sky-200 rounded-2xl p-4 text-center">
            <p class="text-xs font-extrabold text-slate-600">Total Preguntas</p>
            <p id="res-total-q" class="font-display text-2xl sm:text-3xl font-bold text-deepNavy mt-1">20</p>
          </div>
          <div class="bg-emerald-50 border-2 border-emerald-300 rounded-2xl p-4 text-center">
            <p class="text-xs font-extrabold text-emerald-800">Correctas ✅</p>
            <p id="res-correct-q" class="font-display text-2xl sm:text-3xl font-bold text-emerald-600 mt-1">0</p>
          </div>
          <div class="bg-rose-50 border-2 border-rose-300 rounded-2xl p-4 text-center">
            <p class="text-xs font-extrabold text-rose-800">Incorrectas ❌</p>
            <p id="res-incorrect-q" class="font-display text-2xl sm:text-3xl font-bold text-rose-600 mt-1">0</p>
          </div>
          <div class="bg-amber-50 border-2 border-amber-300 rounded-2xl p-4 text-center">
            <p class="text-xs font-extrabold text-amber-800">Sin Responder ⚪</p>
            <p id="res-blank-q" class="font-display text-2xl sm:text-3xl font-bold text-amber-600 mt-1">0</p>
          </div>
        </div>

        <div id="res-general-breakdown" class="hidden mb-6 bg-slate-50 rounded-2xl p-4 sm:p-5 border-2 border-slate-200">
          <h3 class="font-display font-bold text-lg text-deepNavy mb-3">📊 Desempeño por Área Curricular (15 preguntas c/u)</h3>
          <div id="res-areas-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3"></div>
        </div>

        <div class="bg-indigo-50/90 border-2 border-indigo-200 rounded-2xl p-5 space-y-3">
          <div class="flex items-start gap-3">
            <span id="res-feedback-emoji" class="text-3xl">🌟</span>
            <div class="space-y-1.5">
              <h3 id="res-feedback-title" class="font-display font-bold text-lg sm:text-xl text-deepNavy">
                ¡Excelente trabajo!
              </h3>
              <p id="res-feedback-message" class="text-sm sm:text-base text-slate-700 font-medium leading-relaxed">
                Mensaje de retroalimentación...
              </p>
              <div id="res-reinforce-box" class="pt-2"></div>
            </div>
          </div>
        </div>

        <div class="mt-6 flex flex-wrap items-center justify-center gap-3 no-print">
          <button type="button" onclick="retryNewRandomExam()"
            class="btn-bouncy px-6 py-3.5 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-600 text-white font-display font-bold text-base shadow-lg border-b-4 border-teal-800 flex items-center gap-2">
            <span>🔄</span>
            <span>Intentar Nueva Evaluación Aleatoria</span>
          </button>
          <button type="button" onclick="returnToSetup()"
            class="btn-bouncy px-6 py-3.5 rounded-2xl bg-oceanBlue hover:bg-sky-700 text-white font-display font-bold text-base shadow-md flex items-center gap-2">
            <span>🏠</span>
            <span>Cambiar Grado o Área</span>
          </button>
          <button type="button" id="btn-print-result" onclick="printResultsSafe()"
            class="btn-bouncy px-5 py-3.5 rounded-2xl bg-amber-400 hover:bg-amber-500 text-deepNavy font-display font-bold text-base shadow-md border-b-4 border-amber-600 flex items-center gap-2">
            <span>🖨️</span>
            <span>Imprimir Resultado</span>
          </button>
        </div>
      </div>

      <div class="print-card bg-white/95 rounded-3xl p-6 sm:p-8 shadow-xl border-4 border-sky-200 space-y-5">
        <div class="flex flex-wrap items-center justify-between gap-3 border-b-2 border-slate-100 pb-4">
          <div>
            <h3 class="font-display font-bold text-xl sm:text-2xl text-deepNavy">
              🔍 Revisión y Retroalimentación Detallada
            </h3>
            <p class="text-xs sm:text-sm text-slate-600 font-semibold">
              Revisa cada pregunta, tu respuesta, la clave correcta y la explicación según el desempeño del DCB.
            </p>
          </div>

          <div class="flex items-center gap-2 no-print">
            <button type="button" onclick="filterReview('ALL')" id="filter-all"
              class="px-3.5 py-1.5 rounded-xl bg-deepNavy text-white font-bold text-xs">
              Todas
            </button>
            <button type="button" onclick="filterReview('INCORRECT')" id="filter-incorrect"
              class="px-3.5 py-1.5 rounded-xl bg-rose-100 text-rose-900 font-bold text-xs">
              Incorrectas / Sin responder
            </button>
            <button type="button" onclick="filterReview('CORRECT')" id="filter-correct"
              class="px-3.5 py-1.5 rounded-xl bg-emerald-100 text-emerald-900 font-bold text-xs">
              Correctas
            </button>
          </div>
        </div>

        <div id="review-questions-list" class="space-y-4"></div>
      </div>
    </section>

  </main>

  <!-- Modal de Confirmación para Finalizar Evaluación -->
  <div id="finish-modal" class="hidden fixed inset-0 z-50 bg-slate-900/60 backdrop-blur-sm flex items-center justify-center p-4 no-print">
    <div class="bg-white rounded-3xl max-w-md w-full p-6 sm:p-7 shadow-2xl border-4 border-amber-300 text-center space-y-4">
      <div class="w-16 h-16 rounded-full bg-amber-100 text-amber-600 flex items-center justify-center text-4xl mx-auto">
        🏁
      </div>
      <h3 class="font-display text-2xl font-bold text-deepNavy">¿Deseas entregar tu evaluación?</h3>
      <p id="finish-modal-msg" class="text-slate-600 font-semibold text-sm sm:text-base">
        Has respondido todas las preguntas.
      </p>
      <div class="flex flex-col sm:flex-row gap-3 pt-2">
        <button type="button" onclick="closeFinishModal()"
          class="btn-bouncy flex-1 py-3 rounded-2xl bg-slate-200 hover:bg-slate-300 text-deepNavy font-extrabold text-sm">
          Seguir Revisando
        </button>
        <button type="button" onclick="submitExam()"
          class="btn-bouncy flex-1 py-3 rounded-2xl bg-emerald-500 hover:bg-emerald-600 text-white font-extrabold text-sm shadow-md">
          Sí, Ver Resultados 🎉
        </button>
      </div>
    </div>
  </div>

  <!-- Pie de Página Permanente con Créditos -->
  <footer class="relative z-10 w-full bg-white/90 border-t-4 border-sky-200 py-4 px-4 mt-8">
    <div class="max-w-6xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-2 text-center sm:text-left">
      <p class="text-xs sm:text-sm font-bold text-slate-600">
        Aventura del Saber • Banco Curricular de Educación Primaria (1º a 6º Grado)
      </p>
      <p class="text-xs sm:text-sm font-extrabold text-deepNavy bg-amber-100 px-3.5 py-1 rounded-full border border-amber-300">
        Elaborado por Jimmy M. Carrasco R.
      </p>
    </div>
  </footer>

  <script>
    /* ============================================================================
       1. ESTADO GLOBAL Y UTILIDADES DE AUDIO / CONFETI
       ============================================================================ */
    const state = {
      studentName: '',
      grade: '1º',
      mode: 'AREA',
      area: 'Personal Social',
      questions: [],
      answers: [],
      flagged: [],
      currentIndex: 0,
      totalSeconds: 90 * 60,
      remainingSeconds: 90 * 60,
      timerInterval: null,
      startTimeMs: 0,
      soundEnabled: true,
      reviewFilter: 'ALL'
    };

    let audioCtx = null;
    function playTone(freq, duration = 0.12, type = 'sine', vol = 0.08) {
      if (!state.soundEnabled) return;
      try {
        if (!audioCtx) {
          const Ctx = window.AudioContext || window.webkitAudioContext;
          if (Ctx) audioCtx = new Ctx();
        }
        if (!audioCtx) return;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (e) {}
    }

    function toggleSound() {
      state.soundEnabled = !state.soundEnabled;
      document.getElementById('sound-icon').textContent = state.soundEnabled ? '🔊' : '🔇';
      document.getElementById('sound-label').textContent = state.soundEnabled ? 'Sonido ON' : 'Sonido OFF';
      if (state.soundEnabled) playTone(660, 0.1);
    }

    function launchConfetti() {
      const canvas = document.getElementById('confetti-canvas');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      const colors = ['#FFD166', '#06D6A0', '#118AB2', '#FF6B6B', '#8338EC'];
      const pieces = Array.from({ length: 110 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * -canvas.height,
        w: 8 + Math.random() * 8,
        h: 6 + Math.random() * 6,
        color: colors[Math.floor(Math.random() * colors.length)],
        vy: 2.5 + Math.random() * 4,
        vx: -1.5 + Math.random() * 3,
        rot: Math.random() * 360
      }));
      let frames = 0;
      function draw() {
        ctx.clearRect(0, 0, canvas.width, canvas.height);
        pieces.forEach(p => {
          p.x += p.vx;
          p.y += p.vy;
          p.rot += 4;
          ctx.save();
          ctx.translate(p.x, p.y);
          ctx.rotate((p.rot * Math.PI) / 180);
          ctx.fillStyle = p.color;
          ctx.fillRect(-p.w / 2, -p.h / 2, p.w, p.h);
          ctx.restore();
        });
        frames++;
        if (frames < 180) requestAnimationFrame(draw);
        else ctx.clearRect(0, 0, canvas.width, canvas.height);
      }
      draw();
    }

    /* ============================================================================
       2. NAVEGACIÓN DE CONFIGURACIÓN (GRADOS, ÁREAS Y MODALIDAD)
       ============================================================================ */
    function selectGrade(g) {
      state.grade = g;
      playTone(520, 0.08);
      document.querySelectorAll('.grade-btn').forEach(btn => {
        const active = btn.getAttribute('data-grade') === g;
        btn.className = active
          ? 'grade-btn btn-bouncy p-4 rounded-2xl border-4 border-deepNavy bg-sky-100 shadow-md scale-105 transition flex flex-col items-center justify-center gap-1'
          : 'grade-btn btn-bouncy p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition flex flex-col items-center justify-center gap-1';
      });
    }

    function selectArea(a) {
      state.area = a;
      playTone(580, 0.08);
      document.querySelectorAll('.area-btn').forEach(btn => {
        const active = btn.getAttribute('data-area') === a;
        btn.className = active
          ? 'area-btn btn-bouncy text-left p-4 rounded-2xl border-4 border-oceanBlue bg-sky-50 shadow-md transition'
          : 'area-btn btn-bouncy text-left p-4 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 transition';
      });
    }

    function selectMode(m) {
      state.mode = m;
      playTone(620, 0.08);
      const areaBtn = document.getElementById('mode-area-btn');
      const genBtn = document.getElementById('mode-general-btn');
      const areaCont = document.getElementById('area-selector-container');
      const genCont = document.getElementById('general-info-container');
      if (m === 'AREA') {
        areaBtn.className = 'btn-bouncy text-left p-5 rounded-2xl border-4 border-oceanBlue bg-sky-50 shadow-md transition';
        genBtn.className = 'btn-bouncy text-left p-5 rounded-2xl border-4 border-slate-200 bg-white hover:border-amber-300 shadow-sm transition';
        areaCont.classList.remove('hidden');
        genCont.classList.add('hidden');
      } else {
        genBtn.className = 'btn-bouncy text-left p-5 rounded-2xl border-4 border-amber-500 bg-amber-50 shadow-md transition';
        areaBtn.className = 'btn-bouncy text-left p-5 rounded-2xl border-4 border-slate-200 bg-white hover:border-sky-300 shadow-sm transition';
        areaCont.classList.add('hidden');
        genCont.classList.remove('hidden');
      }
    }

    function showSetupAlert(msg) {
      const box = document.getElementById('setup-alert');
      document.getElementById('setup-alert-text').textContent = msg;
      box.classList.remove('hidden');
      box.scrollIntoView({ behavior: 'smooth', block: 'center' });
    }

    function hideSetupAlert() {
      document.getElementById('setup-alert').classList.add('hidden');
    }

    /* ============================================================================
       3. GENERADOR ALEATORIO DE PREGUNTAS ALINEADO AL DCB (1º A 6º GRADO)
       ============================================================================ */
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function randInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min;
    }

    function gradeLevel(g) {
      return parseInt(g.replace('º', ''), 10) || 1;
    }

    // Genera pregunta con 5 alternativas (A-E) barajadas
    function buildQuestionObj(area, comp, cap, prompt, correctText, distractors, explanation, reading = '', visual = '') {
      const uniqueDistractors = Array.from(new Set(distractors.filter(d => d !== correctText)));
      while (uniqueDistractors.length < 4) {
        uniqueDistractors.push('Ninguna de las anteriores situaciones corresponde al caso.');
      }
      const options = shuffleArray([correctText, ...uniqueDistractors.slice(0, 4)]);
      const correctIndex = options.indexOf(correctText);
      return {
        area,
        competencia: comp,
        capacidad: cap,
        prompt,
        reading,
        visual,
        options,
        correctIndex,
        explanation
      };
    }

    // Generadores dinámicos de Matemática por grado (garantizan infinitas variaciones)
    function generateMathQuestions(grade, count) {
      const lvl = gradeLevel(grade);
      const list = [];
      const usedPrompts = new Set();

      const generators = [
        // C1: Resuelve problemas de cantidad
        () => {
          const comp = 'Resuelve problemas de cantidad';
          const cap = 'Traduce cantidades a expresiones numéricas';
          if (lvl === 1) {
            const a = randInt(5, 18), b = randInt(4, 15);
            const ans = a + b;
            return buildQuestionObj('Matemática', comp, cap,
              `Lucía tiene ${a} semillas de pallar y su amigo Mateo le regala ${b} semillas más para jugar. ¿Cuántas semillas tiene Lucía en total?`,
              `${ans} semillas`,
              [`${ans - 1} semillas`, `${ans + 2} semillas`, `${Math.abs(a - b)} semillas`, `${ans + 10} semillas`],
              `Al juntar o agregar cantidades (${a} + ${b}), obtenemos un total de ${ans} semillas.`
            );
          } else if (lvl === 2) {
            const total = randInt(35, 78), spent = randInt(12, 29);
            const ans = total - spent;
            return buildQuestionObj('Matemática', comp, cap,
              `En la biblioteca del aula había ${total} cuentos ilustrados. Si los estudiantes prestaron ${spent} cuentos para leer en casa, ¿cuántos cuentos quedaron en el estante?`,
              `${ans} cuentos`,
              [`${total + spent} cuentos`, `${ans + 10} cuentos`, `${ans - 2} cuentos`, `${spent} cuentos`],
              `Para saber cuántos quedan tras quitar una cantidad, restamos: ${total} - ${spent} = ${ans} cuentos.`
            );
          } else if (lvl === 3) {
            const boxes = randInt(4, 9), perBox = randInt(6, 12);
            const ans = boxes * perBox;
            return buildQuestionObj('Matemática', comp, cap,
              `En una campaña de reciclaje se llenaron ${boxes} cajas con ${perBox} botellas plásticas cada una. ¿Cuántas botellas se recolectaron en total?`,
              `${ans} botellas`,
              [`${boxes + perBox} botellas`, `${ans + perBox} botellas`, `${ans - boxes} botellas`, `${ans + 10} botellas`],
              `Repetir ${boxes} veces ${perBox} equivale a multiplicar ${boxes} × ${perBox} = ${ans} botellas.`
            );
          } else if (lvl === 4) {
            const total = randInt(12, 24) * 4;
            const ans = total / 4;
            return buildQuestionObj('Matemática', comp, cap,
              `Una panadería preparó ${total} panes chapla y los repartió en partes iguales en 4 canastas. ¿Cuántos panes colocó en cada canasta (1/4 del total)?`,
              `${ans} panes`,
              [`${ans * 2} panes`, `${total - 4} panes`, `${ans + 4} panes`, `${ans - 3} panes`],
              `Repartir en 4 partes iguales es dividir ${total} ÷ 4 = ${ans} panes por canasta.`
            );
          } else if (lvl === 5) {
            const p1 = randInt(12, 28) + 0.5, p2 = randInt(8, 19) + 0.25;
            const ans = (p1 + p2).toFixed(2);
            return buildQuestionObj('Matemática', comp, cap,
              `Para un proyecto de ciencias, Diego compró una lupa a S/ ${p1.toFixed(2)} y un cuaderno de campo a S/ ${p2.toFixed(2)}. ¿Cuánto gastó en total?`,
              `S/ ${ans}`,
              [`S/ ${(p1 + p2 + 1).toFixed(2)}`, `S/ ${(p1 - p2).toFixed(2)}`, `S/ ${(p1 + p2 - 0.5).toFixed(2)}`, `S/ ${(p1 + p2 + 10).toFixed(2)}`],
              `Sumando los números decimales alineando la coma: ${p1.toFixed(2)} + ${p2.toFixed(2)} = S/ ${ans}.`
            );
          } else {
            const base = randInt(4, 9);
            const sq = base * base;
            const pct = [20, 25, 50][randInt(0, 2)];
            const total = randInt(4, 12) * 20;
            const ans = (total * pct) / 100;
            return buildQuestionObj('Matemática', comp, cap,
              `De los ${total} estudiantes de 6º grado de una escuela, el ${pct}% participa en el taller de robótica. ¿Cuántos estudiantes asisten a robótica? (Dato adicional: ${base}² = ${sq})`,
              `${ans} estudiantes`,
              [`${ans + 10} estudiantes`, `${total - ans} estudiantes`, `${pct} estudiantes`, `${ans / 2} estudiantes`],
              `Calculamos el ${pct}% de ${total}: (${pct} ÷ 100) × ${total} = ${ans} estudiantes.`
            );
          }
        },
        // C1b: Valor posicional / equivalencias
        () => {
          const comp = 'Resuelve problemas de cantidad';
          const cap = 'Comunica su comprensión sobre los números y las operaciones';
          if (lvl <= 2) {
            const d = randInt(2, 8), u = randInt(1, 9);
            const num = d * 10 + u;
            return buildQuestionObj('Matemática', comp, cap,
              `¿Cuál de las siguientes expresiones equivale correctamente al número ${num}?`,
              `${d} decenas y ${u} unidades`,
              [`${u} decenas y ${d} unidades`, `${d + u} decenas`, `${num} decenas`, `${d} centenas y ${u} unidades`],
              `En el tablero posicional, el número ${num} está formado por ${d} decenas (${d * 10}) y ${u} unidades.`
            );
          } else if (lvl <= 4) {
            const c = randInt(2, 8), d = randInt(1, 9), u = randInt(1, 8);
            const num = c * 100 + d * 10 + u;
            return buildQuestionObj('Matemática', comp, cap,
              `Un número de tres cifras tiene ${c} centenas, ${d} decenas y ${u} unidades. ¿Qué número es?`,
              `${num}`,
              [`${u * 100 + d * 10 + c}`, `${c * 100 + u * 10 + d}`, `${c + d + u}`, `${num + 100}`],
              `${c} centenas = ${c * 100}, ${d} decenas = ${d * 10} y ${u} unidades = ${u}. Sumando: ${num}.`
            );
          } else {
            const a = randInt(2, 5), b = randInt(2, 4);
            const num = a * 12;
            return buildQuestionObj('Matemática', comp, cap,
              `¿Cuál de los siguientes números es múltiplo tanto de ${a * 2} como de ${b * 3}?`,
              `${num * b}`,
              [`${num * b + 1}`, `${num * b + 3}`, `${a + b}`, `${num * b - 1}`],
              `${num * b} es divisible exactamente entre ${a * 2} y entre ${b * 3}, por lo tanto es múltiplo común.`
            );
          }
        },
        // C2: Regularidad, equivalencia y cambio
        () => {
          const comp = 'Resuelve problemas de regularidad, equivalencia y cambio';
          const cap = 'Usa estrategias y procedimientos para encontrar reglas generales';
          if (lvl <= 2) {
            const start = randInt(2, 10), step = randInt(2, 4);
            const s1 = start, s2 = start + step, s3 = start + step * 2, s4 = start + step * 3;
            const ans = start + step * 4;
            return buildQuestionObj('Matemática', comp, cap,
              `Observa la siguiente secuencia numérica creciente: ${s1} ; ${s2} ; ${s3} ; ${s4} ; ... ¿Qué número continúa en el patrón?`,
              `${ans}`,
              [`${ans + 1}`, `${ans - step}`, `${ans + step}`, `${s4 + 1}`],
              `La regla de formación suma +${step} en cada paso (${s4} + ${step} = ${ans}).`
            );
          } else if (lvl <= 4) {
            const leftA = randInt(6, 15), leftB = randInt(4, 12);
            const rightKnown = randInt(5, 14);
            const ans = leftA + leftB - rightKnown;
            return buildQuestionObj('Matemática', comp, cap,
              `En una balanza en equilibrio, en el platillo izquierdo hay pesas de ${leftA} kg y ${leftB} kg. En el platillo derecho hay una pesa de ${rightKnown} kg y una bolsa misteriosa. ¿Cuánto pesa la bolsa?`,
              `${ans} kg`,
              [`${leftA + leftB} kg`, `${ans + 2} kg`, `${rightKnown} kg`, `${ans + rightKnown} kg`],
              `Para mantener la igualdad: ${leftA} + ${leftB} = ${leftA + leftB} kg. Luego ${leftA + leftB} - ${rightKnown} = ${ans} kg.`
            );
          } else {
            const x = randInt(4, 15), a = randInt(7, 22);
            const b = 2 * x + a;
            return buildQuestionObj('Matemática', comp, cap,
              `Resuelve la siguiente ecuación para hallar el valor de la incógnita "x":   2x + ${a} = ${b}`,
              `x = ${x}`,
              [`x = ${x + 2}`, `x = ${b - a}`, `x = ${x - 1}`, `x = ${b + a}`],
              `Restamos ${a} en ambos miembros: 2x = ${b - a}. Dividimos entre 2: x = ${x}.`
            );
          }
        },
        // C3: Forma, movimiento y localización
        () => {
          const comp = 'Resuelve problemas de forma, movimiento y localización';
          const cap = 'Comunica su comprensión sobre las formas y relaciones geométricas';
          if (lvl <= 2) {
            const figs = [
              { name: 'triángulo', sides: 3, vertices: 3 },
              { name: 'cuadrado', sides: 4, vertices: 4 },
              { name: 'rectángulo', sides: 4, vertices: 4 },
              { name: 'pentágono', sides: 5, vertices: 5 }
            ];
            const f = figs[randInt(0, figs.length - 1)];
            return buildQuestionObj('Matemática', comp, cap,
              `Si dibujas un ${f.name} en tu cuaderno cuadriculado, ¿cuántos lados y cuántos vértices (esquinas) tiene esta figura?`,
              `${f.sides} lados y ${f.vertices} vértices`,
              [`${f.sides + 1} lados y ${f.vertices} vértices`, `${f.sides - 1} lados y ${f.vertices - 1} vértices`, `2 lados y ${f.vertices} vértices`, `6 lados y 6 vértices`],
              `Un ${f.name} es un polígono cerrado que posee exactamente ${f.sides} lados rectos y ${f.vertices} vértices.`
            );
          } else if (lvl <= 4) {
            const lado = randInt(5, 16);
            const perim = lado * 4;
            return buildQuestionObj('Matemática', comp, cap,
              `El biohuerto escolar tiene forma de cuadrado y cada uno de sus lados mide ${lado} metros. ¿Cuál es el perímetro total del biohuerto?`,
              `${perim} metros`,
              [`${lado * 2} metros`, `${lado + 4} metros`, `${perim + 4} metros`, `${lado * 3} metros`],
              `El perímetro de un cuadrado es la suma de sus 4 lados iguales: 4 × ${lado} m = ${perim} metros.`
            );
          } else {
            const base = randInt(6, 14), altura = randInt(4, 10);
            const area = (base * altura) / 2;
            return buildQuestionObj('Matemática', comp, cap,
              `Un banderín triangular de la olimpiada escolar tiene una base de ${base} cm y una altura de ${altura} cm. ¿Cuál es el área de su superficie?`,
              `${area} cm²`,
              [`${base * altura} cm²`, `${base + altura} cm²`, `${area + 6} cm²`, `${base * 2 + altura} cm²`],
              `El área del triángulo se calcula con (base × altura) ÷ 2 = (${base} × ${altura}) ÷ 2 = ${area} cm².`
            );
          }
        },
        // C4: Gestión de datos e incertidumbre
        () => {
          const comp = 'Resuelve problemas de gestión de datos e incertidumbre';
          const cap = 'Comunica la comprensión de los conceptos estadísticos y probabilísticos';
          const fut = randInt(8, 16), vol = randInt(5, 14), bas = randInt(3, 10);
          const total = fut + vol + bas;
          if (lvl <= 3) {
            return buildQuestionObj('Matemática', comp, cap,
              `En una encuesta del aula sobre deportes favoritos: Fútbol obtuvo ${fut} votos, Vóley ${vol} votos y Básquet ${bas} votos. ¿Cuántos estudiantes participaron en total en la encuesta?`,
              `${total} estudiantes`,
              [`${fut + vol} estudiantes`, `${total + 3} estudiantes`, `${fut} estudiantes`, `${total - 2} estudiantes`],
              `Sumamos las frecuencias de todas las categorías: ${fut} + ${vol} + ${bas} = ${total} estudiantes.`
            );
          } else {
            const rojas = randInt(3, 7), azules = randInt(2, 5);
            const totCanicas = rojas + azules;
            return buildQuestionObj('Matemática', comp, cap,
              `En una bolsa opaca hay ${rojas} canicas rojas y ${azules} canicas azules del mismo tamaño. Si sacas una canica sin mirar, ¿cuál es la probabilidad de que sea roja?`,
              `${rojas}/${totCanicas}`,
              [`${azules}/${totCanicas}`, `1/${rojas}`, `${rojas}/${azules}`, `1/${totCanicas}`],
              `Probabilidad = casos favorables / casos posibles = ${rojas} rojas de un total de ${totCanicas} canicas (${rojas}/${totCanicas}).`
            );
          }
        }
      ];

      let guard = 0;
      while (list.length < count && guard < 400) {
        guard++;
        const gen = generators[list.length % generators.length];
        const q = gen();
        if (!usedPrompts.has(q.prompt)) {
          usedPrompts.add(q.prompt);
          list.push(q);
        }
      }
      return list;
    }

    // Banco curricular estructurado por Área y Ciclo/Grado (Personal Social, Comunicación, Ciencia y Tecnología)
    function getCurricularTemplates(area, grade) {
      const lvl = gradeLevel(grade);
      const isCycle3 = lvl <= 2;      // 1º y 2º
      const isCycle4 = lvl >= 3 && lvl <= 4; // 3º y 4º
      // Ciclo V: 5º y 6º

      if (area === 'Personal Social') {
        const base = [
          {
            comp: 'Construye su identidad',
            cap: 'Se valora a sí mismo',
            prompt: isCycle3
              ? 'Cuando logras atarte los pasadores o terminar tu dibujo solo, sientes alegría y orgullo por lo que puedes hacer. ¿Qué capacidad estás fortaleciendo?'
              : 'Reconocer tus propias cualidades, habilidades, logros y aceptarte como una persona única y valiosa fortalece principalmente tu:',
            correct: 'Autoestima y valoración personal',
            distractors: ['Egoísmo frente a los demás', 'Miedo a intentar cosas nuevas', 'Desinterés por aprender', 'Competencia desleal'],
            exp: 'Valorarse a sí mismo implica reconocer con agrado nuestras características, habilidades y logros.'
          },
          {
            comp: 'Construye su identidad',
            cap: 'Autorregula sus emociones',
            prompt: 'Si durante un juego en el recreo sientes mucho enojo porque perdiste un punto, ¿cuál es la estrategia más saludable para autorregular tu emoción?',
            correct: 'Respirar profundamente, calmarte y dialogar con respeto con tus compañeros',
            distractors: ['Gritar y empujar al compañero que ganó', 'Romper los materiales del juego', 'Dejar de hablarles para siempre', 'Culpar a la profesora sin motivo'],
            exp: 'Autorregular emociones significa identificar lo que sentimos y aplicar estrategias (como respirar o dialogar) para no dañar a otros.'
          },
          {
            comp: 'Construye su identidad',
            cap: 'Vive su sexualidad de manera plena y responsable',
            prompt: 'En el aula, tanto las niñas como los niños desean participar en el campeonato de fútbol y en el taller de danza. ¿Qué afirmación es correcta?',
            correct: 'Niñas y niños tienen los mismos derechos y pueden participar en todas las actividades con igualdad',
            distractors: ['Solo los niños pueden jugar fútbol', 'Solo las niñas pueden bailar en el festival', 'Las niñas no deben hacer deporte', 'Cada juego es exclusivo de un solo género'],
            exp: 'Según el DCB, niñas y niños se relacionan con igualdad y respeto, participando sin distinciones ni estereotipos de género.'
          },
          {
            comp: 'Construye su identidad',
            cap: 'Vive su sexualidad de manera plena y responsable',
            prompt: 'Si una persona desconocida o conocida intenta tocar tu cuerpo o pedirte que guardes un secreto que te hace sentir incómodo, ¿qué debes hacer?',
            correct: 'Decir "¡NO!" con firmeza, alejarte y contarle de inmediato a un adulto de confianza',
            distractors: ['Guardar el secreto para no tener problemas', 'Aceptar regalos y quedarte callado', 'Sentirte culpable y no decir nada', 'Esperar varios meses sin avisar a nadie'],
            exp: 'Debemos proteger nuestra integridad y privacidad recurriendo de inmediato a familiares o docentes de confianza.'
          },
          {
            comp: 'Convive y participa democráticamente',
            cap: 'Construye y asume acuerdos y normas',
            prompt: '¿Por qué es importante que todos los estudiantes participen en la elaboración de las normas de convivencia del aula?',
            correct: 'Porque al construirlas juntos todos se comprometen a cumplirlas para vivir en armonía',
            distractors: ['Para castigar a los compañeros que nos caen mal', 'Para que solo el delegado tenga derechos', 'Porque las normas sirven para no jugar nunca', 'Para evitar trabajar en equipo'],
            exp: 'La participación democrática en las normas promueve el buen trato, la responsabilidad compartida y la armonía en el aula.'
          },
          {
            comp: 'Convive y participa democráticamente',
            cap: 'Maneja conflictos de manera constructiva',
            prompt: 'Dos compañeros discuten porque ambos quieren usar el mismo libro de cuentos al mismo tiempo. ¿Cómo se resuelve el conflicto de forma constructiva?',
            correct: 'Dialogando, escuchándose por turnos y acordando compartirlo o turnarse el tiempo',
            distractors: ['Jalando el libro hasta que se rompa', 'Insultándose para ver quién grita más fuerte', 'Escondiendo el libro en la mochila', 'Pidiendo que expulsen al otro del salón'],
            exp: 'El diálogo, la escucha activa y la negociación permiten hallar soluciones justas sin violencia.'
          },
          {
            comp: 'Convive y participa democráticamente',
            cap: 'Delibera sobre asuntos públicos',
            prompt: 'En la escuela observan que los patios quedan sucios después del recreo. Al deliberar en asamblea de aula sobre este asunto público, ¿qué decisión busca el bien común?',
            correct: 'Organizar brigadas ecológicas y colocar tachos diferenciados para mantener limpio el patio de todos',
            distractors: ['Dejar que solo el personal de limpieza recoja todo', 'Tirar la basura detrás de las macetas', 'Prohibir salir al recreo todo el año', 'Ignorar el problema porque no es en nuestra casa'],
            exp: 'Deliberar sobre asuntos públicos implica argumentar y elegir propuestas que beneficien a toda la comunidad educativa.'
          },
          {
            comp: 'Convive y participa democráticamente',
            cap: 'Interactúa con las personas reconociendo que todos tenemos derechos',
            prompt: 'Llega al salón un compañero nuevo que proviene de otra región del país y habla con un acento distinto. ¿Cuál es la actitud correcta?',
            correct: 'Recibirlo con amabilidad, respetar sus costumbres y valorar la diversidad cultural del Perú',
            distractors: ['Burlarse de su forma de hablar', 'No incluirlo en los grupos de trabajo', 'Pedirle que olvide sus costumbres', 'Ignorarlo durante el recreo'],
            exp: 'Todas las personas tenemos derecho al buen trato y a expresar nuestra identidad cultural sin discriminación.'
          },
          {
            comp: 'Construye interpretaciones históricas',
            cap: 'Comprende el tiempo histórico',
            prompt: isCycle3
              ? 'Ordena correctamente las etapas del tiempo desde lo que ya ocurrió hasta lo que todavía va a suceder:'
              : '¿Cuál de las siguientes fuentes históricas es una fuente material o monumental de nuestro pasado?',
            correct: isCycle3
              ? 'Pasado → Presente → Futuro'
              : 'Los complejos arqueológicos, ceramios antiguos y tejidos ancestrales',
            distractors: isCycle3
              ? ['Futuro → Pasado → Presente', 'Presente → Pasado → Futuro', 'Futuro → Presente → Pasado', 'Ayer → Mañana → Hoy']
              : ['Un pronóstico del clima de mañana', 'Una conversación imaginaria', 'Un juego de video moderno', 'Una lista de compras de hoy'],
            exp: isCycle3
              ? 'La secuencia temporal ordena los hechos en pasado (lo ocurrido), presente (lo actual) y futuro (lo que vendrá).'
              : 'Las fuentes materiales son objetos, construcciones y restos arqueológicos creados por sociedades del pasado.'
          },
          {
            comp: 'Construye interpretaciones históricas',
            cap: 'Elabora explicaciones sobre procesos históricos',
            prompt: '¿Para qué estudiamos la historia de nuestra familia, comunidad y país?',
            correct: 'Para comprender nuestros orígenes, valorar los aportes de nuestros antepasados y construir un mejor futuro',
            distractors: ['Para memorizar fechas sin entender qué pasó', 'Para repetir los mismos errores del pasado', 'Para creer que solo una persona hizo toda la historia', 'Porque la historia nunca cambia nada'],
            exp: 'Comprender los procesos históricos permite identificar causas, consecuencias y valorar nuestra herencia cultural.'
          },
          {
            comp: 'Gestiona responsablemente el espacio y el ambiente',
            cap: 'Comprende las relaciones entre los elementos naturales y sociales',
            prompt: 'En una comunidad vemos ríos, montañas, árboles, y también puentes, escuelas y carreteras. ¿Cuáles son elementos naturales?',
            correct: 'Los ríos, las montañas y los árboles',
            distractors: ['Los puentes y las carreteras', 'Las escuelas y los hospitales', 'Los semáforos y las plazas', 'Los edificios y las fábricas'],
            exp: 'Los elementos naturales existen en la naturaleza sin intervención humana, mientras que los sociales son construidos por las personas.'
          },
          {
            comp: 'Gestiona responsablemente el espacio y el ambiente',
            cap: 'Maneja fuentes de información para comprender el espacio geográfico',
            prompt: 'Si te paras mirando hacia donde sale el Sol por la mañana (Este), ¿qué punto cardinal queda detrás de ti?',
            correct: 'El Oeste',
            distractors: ['El Norte', 'El Sur', 'El Noreste', 'El Este nuevamente'],
            exp: 'Si miras al Este, detrás está el Oeste, a tu izquierda el Norte y a tu derecha el Sur.'
          },
          {
            comp: 'Gestiona responsablemente el espacio y el ambiente',
            cap: 'Genera acciones para preservar el ambiente',
            prompt: 'Durante un simulacro de sismo en la escuela, ¿cuál es la acción responsable que debes realizar?',
            correct: 'Mantener la calma y desplazarte ordenadamente hacia las zonas seguras señalizadas sin correr ni empujar',
            distractors: ['Correr gritando por las escaleras', 'Regresar al salón a recoger la mochila', 'Quedarte debajo de una ventana de vidrio', 'Empujar a tus compañeros para salir primero'],
            exp: 'Reconocer y seguir las rutas y señales de evacuación con calma salva vidas ante emergencias.'
          },
          {
            comp: 'Gestiona responsablemente los recursos económicos',
            cap: 'Toma decisiones económicas y financieras',
            prompt: 'El agua potable y la energía eléctrica que usamos en casa y en la escuela tienen un costo y pueden agotarse. ¿Qué acción demuestra consumo responsable?',
            correct: 'Cerrar bien el caño mientras te enjabonas las manos y apagar las luces que no se usan',
            distractors: ['Dejar el caño abierto todo el recreo', 'Dejar el televisor encendido cuando nadie lo mira', 'Desperdiciar hojas limpias del cuaderno', 'Comprar cosas innecesarias todos los días'],
            exp: 'El ahorro y cuidado de los recursos protege la economía familiar y el ambiente.'
          },
          {
            comp: 'Gestiona responsablemente los recursos económicos',
            cap: 'Comprende las relaciones entre los elementos del sistema económico y financiero',
            prompt: isCycle3
              ? '¿Qué función cumplen los trabajadores de nuestra comunidad como panaderos, agricultores y médicos?'
              : '¿Cuál es la diferencia principal entre una necesidad básica y un deseo de consumo?',
            correct: isCycle3
              ? 'Producen bienes y brindan servicios para satisfacer las necesidades de las familias'
              : 'La necesidad es indispensable para vivir con bienestar (alimentación, salud), mientras que el deseo es algo secundario',
            distractors: isCycle3
              ? ['Evitar que las personas obtengan alimentos', 'Trabajar sin ayudar a la comunidad', 'Gastar todos los recursos naturales', 'Impedir el intercambio de productos']
              : ['Los deseos son más urgentes que la salud y el agua', 'No existe ninguna diferencia entre ambos', 'Las necesidades solo las tienen los adultos', 'La publicidad siempre nos indica necesidades vitales'],
            exp: isCycle3
              ? 'Las ocupaciones económicas permiten producir bienes y servicios esenciales para la comunidad.'
              : 'Diferenciar necesidades de deseos permite tomar decisiones financieras responsables y ahorrar.'
          },
          // 5 preguntas adicionales para asegurar >= 20 únicas por área
          {
            comp: 'Construye su identidad',
            cap: 'Reflexiona y argumenta éticamente',
            prompt: 'Encuentras una cartuchera perdida en el patio del colegio con colores nuevos. ¿Qué acción demuestra honestidad y ética?',
            correct: 'Entregarla a tu docente o en la dirección para devolverla a su dueño',
            distractors: ['Guardarla en tu mochila para quedártela', 'Repartir los colores entre tus amigos', 'Dejarla tirada en el suelo para que la pisen', 'Borrar el nombre del dueño'],
            exp: 'Actuar éticamente significa hacer lo correcto respetando las pertenencias y derechos de los demás.'
          },
          {
            comp: 'Convive y participa democráticamente',
            cap: 'Participa en acciones que promueven el bienestar común',
            prompt: '¿Qué derecho fundamental garantiza que todo niño y niña sea reconocido oficialmente por el Estado desde su nacimiento?',
            correct: 'El derecho al nombre y a la identidad (contar con DNI)',
            distractors: ['El derecho a no hacer tareas', 'El derecho a no respetar las normas', 'El derecho a tener videojuegos', 'El derecho a llegar tarde siempre'],
            exp: 'La Convención sobre los Derechos del Niño reconoce el derecho a un nombre, nacionalidad e identidad.'
          },
          {
            comp: 'Gestiona responsablemente el espacio y el ambiente',
            cap: 'Genera acciones para preservar el ambiente',
            prompt: '¿Qué significa aplicar la regla de las "3R" (Reducir, Reutilizar y Reciclar) en nuestra escuela?',
            correct: 'Disminuir residuos, volver a usar materiales útiles y separar los desechos aprovechables',
            distractors: ['Quemar toda la basura en el patio', 'Comprar más envases descartables', 'Mezclar restos orgánicos con pilas', 'Arrojar plásticos a los ríos'],
            exp: 'Las 3R reducen la contaminación ambiental y conservan los recursos del planeta.'
          },
          {
            comp: 'Construye interpretaciones históricas',
            cap: 'Interpreta críticamente fuentes diversas',
            prompt: 'Si quieres investigar cómo era tu barrio hace 50 años, ¿cuál es la fuente oral más valiosa a la que puedes recurrir?',
            correct: 'Entrevistar a tus abuelos o vecinos mayores de la comunidad',
            distractors: ['Revisar una revista de moda actual', 'Preguntar a un bebé', 'Inventar una historia fantástica', 'Mirar un catálogo de juguetes nuevos'],
            exp: 'Los testimonios de los adultos mayores son fuentes orales fundamentales de la historia local.'
          },
          {
            comp: 'Gestiona responsablemente los recursos económicos',
            cap: 'Toma decisiones económicas y financieras',
            prompt: 'Cuando ves un anuncio publicitario muy llamativo en televisión o internet sobre un dulce o juguete, ¿qué debes hacer como consumidor informado?',
            correct: 'Analizar si realmente lo necesitas, revisar su calidad o valor nutritivo y consultar en familia',
            distractors: ['Comprarlo de inmediato sin pensar', 'Gastar todo tu ahorro sin verificar el precio', 'Creer que la publicidad nunca exagera', 'Pedir dinero prestado para comprarlo'],
            exp: 'Un consumidor informado evalúa críticamente la publicidad antes de decidir una compra.'
          }
        ];
        return base;
      }

      if (area === 'Comunicación') {
        return [
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Obtiene información del texto escrito',
            reading: '<strong>Lectura:</strong> "Cada mañana, antes de que salga el sol en los Andes, don Jacinto riega sus cultivos de quinua con agua limpia del manantial. Él sabe que este grano dorado alimenta y da mucha energía a los niños de su pueblo."',
            prompt: 'Según el texto leído, ¿qué cultiva don Jacinto cada mañana?',
            correct: 'Quinua',
            distractors: ['Caña de azúcar', 'Algodón', 'Cacao', 'Café'],
            exp: 'El texto menciona explícitamente: "don Jacinto riega sus cultivos de quinua".'
          },
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Infiere e interpreta información del texto escrito',
            reading: '<strong>Lectura:</strong> "Elena miró por la ventana y vio el cielo cubierto de nubes grises y oscuras. Antes de salir de casa, guardó su paraguas azul y se puso su casaca impermeable."',
            prompt: 'A partir de las pistas del texto, ¿qué se puede inferir que va a ocurrir?',
            correct: 'Que pronto va a llover',
            distractors: ['Que hace mucho calor de verano', 'Que Elena va a nadar a la playa', 'Que es de medianoche', 'Que Elena perdió su mochila'],
            exp: 'Las nubes grises, el paraguas y la casaca impermeable permiten deducir que lloverá.'
          },
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Infiere e interpreta información del texto escrito',
            reading: '<strong>Lectura:</strong> "El zorro andino caminaba sigilosamente entre los ichus para no despertar a las vizcachas."',
            prompt: 'En el texto, ¿qué significa la palabra "sigilosamente"?',
            correct: 'En silencio y con mucho cuidado para no ser oído',
            distractors: ['Haciendo mucho ruido y saltando', 'Corriendo a toda velocidad', 'Gritando muy fuerte', 'Durmiendo profundamente'],
            exp: 'Por el contexto ("para no despertar a las vizcachas"), sigilosamente significa de forma silenciosa y cautelosa.'
          },
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Reflexiona y evalúa la forma, el contenido y contexto del texto escrito',
            reading: '<strong>Afiche:</strong> "¡CUIDEMOS EL AGUA, CADA GOTA CUENTA! Cierra el caño al cepillarte los dientes."',
            prompt: '¿Cuál es el propósito principal de este afiche?',
            correct: 'Convencer y sensibilizar a las personas para que ahorren y cuiden el agua',
            distractors: ['Contar un cuento sobre peces', 'Vender cepillos de dientes', 'Enseñar a preparar refrescos', 'Describir cómo se construye una piscina'],
            exp: 'Los afiches tienen como propósito comunicativo persuadir o promover conductas positivas en los lectores.'
          },
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Infiere e interpreta información del texto escrito',
            reading: '<strong>Fábula breve:</strong> "La hormiga trabajó todo el verano guardando semillas, mientras la cigarra solo cantaba. Cuando llegó el invierno frío, la hormiga tuvo alimento y compartió con la cigarra, quien aprendió la lección."',
            prompt: '¿Cuál es la enseñanza o moraleja principal de esta historia?',
            correct: 'Que el esfuerzo y la previsión son importantes, y la solidaridad nos ayuda a mejorar',
            distractors: ['Que nunca debemos ayudar a nadie', 'Que en verano no existe el trabajo', 'Que cantar es malo para los insectos', 'Que el invierno dura todo el año'],
            exp: 'La fábula transmite una enseñanza sobre la responsabilidad del trabajo previsor y el valor de compartir.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Utiliza convenciones del lenguaje escrito de forma pertinente',
            prompt: '¿En cuál de las siguientes oraciones se han usado correctamente las letras mayúsculas y el punto final?',
            correct: 'Mi amiga Valeria viajó a Cusco con su familia.',
            distractors: ['mi amiga valeria viajó a cusco con su familia', 'Mi amiga valeria Viajó a Cusco con su Familia.', 'mi amiga Valeria viajó a cusco con su familia.', 'MI AMIGA valeria viajó a Cusco'],
            exp: 'Se escribe con mayúscula al iniciar una oración, en los nombres propios (Valeria, Cusco) y se cierra con punto final.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Organiza y desarrolla las ideas de forma coherente y cohesionada',
            prompt: 'Completa la oración con el conector lógico más adecuado: "Estudié con mucha dedicación para mi exposición, _________ pude explicar todo con seguridad."',
            correct: 'por eso',
            distractors: ['sin embargo', 'aunque', 'pero', 'a pesar de que'],
            exp: 'El conector "por eso" establece una relación lógica de causa y consecuencia entre estudiar y exponer bien.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Adecúa el texto a la situación comunicativa',
            prompt: 'Si vas a escribir una carta formal al director de tu escuela solicitando permiso para usar el auditorio, ¿qué saludo es el más adecuado?',
            correct: 'Estimado señor Director, reciba usted un cordial saludo:',
            distractors: ['¡Qué tal bro, préstame el salón!', 'Oye, abre la puerta del auditorio ya.', 'Hola pata, ¿cómo andas?', 'Chau amigo, nos vemos luego.'],
            exp: 'Adecuar el texto implica elegir un registro formal respetuoso cuando nos dirigimos a una autoridad.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Utiliza convenciones del lenguaje escrito de forma pertinente',
            prompt: '¿Cuál de las siguientes listas de palabras lleva tilde correctamente según las reglas de acentuación?',
            correct: 'árbol, canción, médico',
            distractors: ['arbol, cancion, medico', 'arból, canción, medicó', 'árbol, cáncion, medíco', 'árbol, canción, medico'],
            exp: '"Árbol" (grave terminada en l), "canción" (aguda terminada en n) y "médico" (esdrújula) llevan tilde.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Organiza y desarrolla las ideas de forma coherente y cohesionada',
            prompt: '¿Cuál es el orden lógico de las partes de un texto narrativo (como un cuento)?',
            correct: 'Inicio → Nudo (problema) → Desenlace (final)',
            distractors: ['Desenlace → Inicio → Nudo', 'Nudo → Desenlace → Título', 'Final → Título → Inicio', 'Índice → Desenlace → Inicio'],
            exp: 'Todo cuento organiza sus hechos secuencialmente en inicio, nudo y desenlace.'
          },
          {
            comp: 'Se comunica oralmente',
            cap: 'Utiliza recursos no verbales y paraverbales de forma estratégica',
            prompt: 'Cuando expones un tema frente a tus compañeros de clase, ¿cómo te ayudan los recursos paraverbales y no verbales?',
            correct: 'Usando un volumen de voz claro, entonación adecuada, gestos y mirando al público',
            distractors: ['Hablando muy bajito mirando al piso', 'Leyendo todo de espaldas al salón', 'Gritando sin hacer pausas', 'Tapándote la cara con el cuaderno'],
            exp: 'La entonación, el volumen (paraverbales) y los gestos o contacto visual (no verbales) mantienen el interés del público.'
          },
          {
            comp: 'Se comunica oralmente',
            cap: 'Interactúa estratégicamente con distintos interlocutores',
            prompt: 'Durante un diálogo grupal en el aula, ¿qué norma de cortesía permite una comunicación respetuosa?',
            correct: 'Escuchar con atención sin interrumpir y pedir la palabra levantando la mano',
            distractors: ['Hablar todos al mismo tiempo', 'Burlarse cuando alguien se equivoca', 'Interrumpir para cambiar de tema', 'No mirar a quien está hablando'],
            exp: 'Respetar los turnos de conversación y escuchar activamente son normas esenciales del intercambio oral.'
          },
          // 8 preguntas adicionales para completar 20 únicas
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Obtiene información del texto escrito',
            reading: '<strong>Texto informativo:</strong> "El colibrí gigante es el picaflor más grande del mundo y habita en las zonas altoandinas de Sudamérica. Se alimenta principalmente del néctar de las flores y de pequeños insectos."',
            prompt: '¿De qué se alimenta principalmente el colibrí gigante?',
            correct: 'Del néctar de las flores y de pequeños insectos',
            distractors: ['De peces de los ríos', 'De raíces y tubérculos', 'De semillas secas de trigo', 'De hojas de eucalipto'],
            exp: 'El texto señala directamente que se alimenta de néctar floral y pequeños insectos.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Utiliza convenciones del lenguaje escrito de forma pertinente',
            prompt: '¿Para qué se utiliza la coma enumerativa en la siguiente oración: "En mi mochila llevo cuadernos, lápices, borrador y regla"?',
            correct: 'Para separar los elementos de una enumeración',
            distractors: ['Para terminar el párrafo', 'Para reemplazar al punto aparte', 'Para indicar una pregunta', 'Para escribir nombres propios'],
            exp: 'La coma enumerativa separa elementos sucesivos dentro de una serie.'
          },
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Infiere e interpreta información del texto escrito',
            prompt: '¿Qué recurso literario se emplea en la expresión: "Sus ojos brillaban como dos luceros en la noche"?',
            correct: 'Comparación o símil',
            distractors: ['Enumeración numérica', 'Instrucción científica', 'Definición de diccionario', 'Sigla institucional'],
            exp: 'El uso de la palabra "como" establece una comparación entre el brillo de los ojos y los luceros.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Reflexiona y evalúa la forma, el contenido y contexto del texto escrito',
            prompt: 'Antes de entregar la versión final de un cuento que escribiste, ¿por qué es importante revisarlo?',
            correct: 'Para verificar que las ideas sean claras, tengan coherencia y corregir errores de ortografía',
            distractors: ['Para borrar todo y dejar la hoja en blanco', 'Para quitar los puntos y las mayúsculas', 'Para cambiar el tema por algo sin sentido', 'Porque revisar no sirve para mejorar'],
            exp: 'La revisión permite mejorar la coherencia, el vocabulario y la ortografía del texto.'
          },
          {
            comp: 'Se comunica oralmente',
            cap: 'Adecúa, organiza y desarrolla el texto de forma coherente y cohesionada',
            prompt: 'Si vas a narrar una anécdota familiar a tus compañeros, ¿qué conectores de secuencia te ayudan a ordenar los hechos?',
            correct: 'Primero, luego, después y finalmente',
            distractors: ['Nunca, jamás, tampoco', 'Quizás, tal vez, acaso', 'Menos, entre, hacia', 'Sino, aunque, mas'],
            exp: 'Los conectores temporales ordenan cronológicamente las acciones de una narración.'
          },
          {
            comp: 'Lee diversos tipos de texto',
            cap: 'Infiere e interpreta información del texto escrito',
            prompt: 'En un texto instructivo (como una receta de cocina), ¿qué función cumplen los verbos como "lava", "mezcla" y "corta"?',
            correct: 'Indican los pasos o acciones que debe seguir el lector en orden',
            distractors: ['Describen el paisaje de la ciudad', 'Expresan tristeza de un personaje', 'Sirven para despedirse en una carta', 'Indican el precio de los ingredientes'],
            exp: 'Los textos instructivos usan verbos en imperativo o infinitivo para guiar procedimientos paso a paso.'
          },
          {
            comp: 'Escribe diversos tipos de textos',
            cap: 'Utiliza convenciones del lenguaje escrito de forma pertinente',
            prompt: '¿Cuál es el sinónimo más adecuado de la palabra "alegre" en la oración: "El niño estaba muy alegre por su premio"?',
            correct: 'Contento',
            distractors: ['Triste', 'Enojado', 'Cansado', 'Asustado'],
            exp: '"Contento" tiene un significado semejante a "alegre" y mantiene el sentido de la oración.'
          },
          {
            comp: 'Se comunica oralmente',
            cap: 'Infiere e interpreta información del texto oral',
            prompt: 'Cuando escuchamos un relato oral en clase, ¿cómo identificamos el tema principal?',
            correct: 'Preguntándonos: ¿de qué trata principalmente todo lo que se ha contado?',
            distractors: ['Contando cuántas palabras dijo el hablante', 'Recordando solo la última palabra', 'Fijándonos únicamente en el color de su ropa', 'Ignorando las ideas más importantes'],
            exp: 'El tema sintetiza el asunto central alrededor del cual giran todas las ideas del discurso.'
          }
        ];
      }

      // Ciencia Y Tecnología
      return [
        {
          comp: 'Indaga mediante métodos científicos para construir conocimientos',
          cap: 'Problematiza situaciones para hacer indagación',
          prompt: 'Un estudiante observa que una planta en la sombra crece más débil que otra junto a la ventana y se pregunta: "¿Cómo influye la luz solar en el crecimiento de las plantas?". ¿Qué paso del método científico está realizando?',
          correct: 'Formular una pregunta de indagación basada en su observación',
          distractors: ['Publicar el libro final sin experimentar', 'Guardar los materiales sin observar nada', 'Ignorar los cambios de la planta', 'Adivinar sin comprobar'],
          exp: 'Toda indagación científica parte de observar un fenómeno y formular una pregunta investigable.'
        },
        {
          comp: 'Indaga mediante métodos científicos para construir conocimientos',
          cap: 'Diseña estrategias para hacer indagación',
          prompt: 'Para comprobar si una semilla germina más rápido en algodón húmedo que en algodón seco, ¿qué debes mantener igual en ambos vasos para que el experimento sea justo?',
          correct: 'El tipo de semilla, el tamaño del vaso y la cantidad de luz que reciben',
          distractors: ['Poner piedras en uno y tierra en otro', 'Colocar un vaso en el refrigerador y otro al sol', 'Usar semillas de distintas especies', 'No observar ninguno de los dos vasos'],
          exp: 'Controlar las variables intervinientes permite asegurar que el cambio observado se deba solo al agua.'
        },
        {
          comp: 'Indaga mediante métodos científicos para construir conocimientos',
          cap: 'Genera y registra datos o información',
          prompt: 'Durante una semana mides con una regla la altura de tu planta cada día. ¿Cuál es la mejor forma de organizar los datos obtenidos?',
          correct: 'Registrarlos ordenadamente en una tabla de doble entrada día por día',
          distractors: ['Tratar de recordar todos los números de memoria', 'Anotarlos en papeles sueltos sin fecha', 'Inventar medidas que no ocurrieron', 'Borrar los datos de los primeros días'],
          exp: 'Las tablas y gráficos permiten organizar datos cualitativos y cuantitativos para analizarlos con precisión.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: '¿Qué necesitan las plantas para fabricar su propio alimento mediante la fotosíntesis?',
          correct: 'Luz solar, agua, dióxido de carbono del aire y nutrientes del suelo',
          distractors: ['Únicamente oscuridad total', 'Solo plástico y piedras', 'Leche y pan todos los días', 'Únicamente viento frío'],
          exp: 'Las plantas son organismos autótrofos que transforman energía luminosa, agua y CO₂ en alimento y oxígeno.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: '¿Cuál es la función principal del sistema digestivo en los seres humanos?',
          correct: 'Transformar los alimentos en nutrientes para que la sangre los lleve a todo el cuerpo',
          distractors: ['Bombear la sangre por las arterias', 'Permitir la entrada de oxígeno a los pulmones', 'Sostener el cuerpo mediante los huesos', 'Controlar los movimientos reflejos'],
          exp: 'El sistema digestivo descompone los alimentos y absorbe los nutrientes esenciales para nuestras células.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: 'Cuando dejamos un cubo de hielo fuera del congelador en un día soleado, se derrite y se convierte en agua líquida. ¿Qué tipo de cambio sufrió el agua?',
          correct: 'Un cambio de estado físico reversible (fusión por acción del calor)',
          distractors: ['Un cambio irreversible donde desaparece el agua', 'Una combustión química con fuego', 'Una transformación en piedra sólida', 'Un cambio que nunca puede volver a congelarse'],
          exp: 'El paso de sólido a líquido por calor es un cambio reversible, pues al enfriarse vuelve a ser hielo.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: '¿Qué fenómeno natural explica la sucesión del día y la noche en nuestro planeta Tierra?',
          correct: 'El movimiento de rotación de la Tierra sobre su propio eje',
          distractors: ['El movimiento de la Luna alrededor del Sol', 'Las fases de lluvia y sequía', 'La erupción de los volcanes', 'El movimiento de las nubes en el cielo'],
          exp: 'La Tierra gira sobre su eje cada 24 horas; la cara iluminada por el Sol está de día y la opuesta de noche.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: 'En un ecosistema altoandino habitan el ichu (planta), la vicuña (herbívoro) y el puma (carnívoro), además del agua, el suelo y el aire. ¿Cuáles son componentes abióticos (no vivos)?',
          correct: 'El agua, el suelo, el aire y la luz solar',
          distractors: ['La vicuña y el puma', 'El ichu y las flores', 'Las aves y los insectos', 'Los hongos y las bacterias'],
          exp: 'Los factores abióticos son los elementos físicos sin vida que permiten el desarrollo de los seres vivos (bióticos).'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Evalúa las implicancias del saber y del quehacer científico y tecnológico',
          prompt: '¿Cómo ayudó la invención del microscopio al cuidado de la salud humana?',
          correct: 'Permitió observar microorganismos invisibles a simple vista y descubrir cómo prevenir enfermedades',
          distractors: ['Permitió viajar más rápido en carretera', 'Sirvió para observar planetas lejanos en el espacio', 'Reemplazó la alimentación saludable', 'Eliminó la necesidad de lavarse las manos'],
          exp: 'El microscopio reveló bacterias y células, impulsando vacunas, higiene y tratamientos médicos.'
        },
        {
          comp: 'Diseña y construye soluciones tecnológicas para resolver problemas de su entorno',
          cap: 'Delimita una alternativa de solución tecnológica',
          prompt: 'En un huerto escolar las plantas se secan los fines de semana porque nadie va a regarlas. ¿Cuál sería una alternativa de solución tecnológica adecuada?',
          correct: 'Construir un sistema de riego por goteo reutilizando botellas plásticas',
          distractors: ['Arrancar todas las plantas del huerto', 'Echar agua hirviendo los viernes', 'Tapar las plantas con bolsas negras', 'Dejar de sembrar en la escuela'],
          exp: 'El riego por goteo casero resuelve un problema concreto usando materiales accesibles y sostenibles.'
        },
        {
          comp: 'Diseña y construye soluciones tecnológicas para resolver problemas de su entorno',
          cap: 'Diseña la alternativa de solución tecnológica',
          prompt: 'Antes de construir un filtro de agua casero en clase, ¿qué debes elaborar en tu cuaderno?',
          correct: 'Un dibujo o esquema detallando sus partes, materiales y pasos de construcción',
          distractors: ['Una canción sobre los ríos', 'Una lista de deportes favoritos', 'Un cuento sin relación con el agua', 'Nada, empezar cortando materiales al azar'],
          exp: 'Representar gráficamente el prototipo y listar materiales y pasos asegura una construcción ordenada.'
        },
        {
          comp: 'Diseña y construye soluciones tecnológicas para resolver problemas de su entorno',
          cap: 'Evalúa y comunica el funcionamiento de la alternativa de solución tecnológica',
          prompt: 'Después de probar tu prototipo tecnológico y notar que tiene una pequeña fuga de agua, ¿qué corresponde hacer?',
          correct: 'Identificar la falla, realizar ajustes para mejorar su funcionamiento y volver a probarlo',
          distractors: ['Tirar todo el trabajo a la basura', 'Decir que funciona perfecto aunque gotee', 'Culpar a los materiales sin revisar el armado', 'Ocultar el prototipo para que nadie lo vea'],
          exp: 'Validar y mejorar el prototipo es parte clave del diseño tecnológico.'
        },
        // 8 preguntas adicionales para completar 20 únicas
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: '¿Por qué es importante el suelo fértil para los seres vivos terrestres?',
          correct: 'Porque proporciona agua, minerales y soporte para las raíces de las plantas que inician las cadenas alimenticias',
          distractors: ['Porque está hecho únicamente de plástico', 'Porque impide que crezcan las plantas', 'Porque no contiene ningún nutriente', 'Porque solo sirve para construir pistas'],
          exp: 'El suelo contiene materia orgánica, minerales, aire y agua esenciales para la vida vegetal y animal.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: 'Cuando frotas un globo inflado contra tu cabello seco, este atrae pequeños trozos de papel. ¿Qué fenómeno físico ocurre?',
          correct: 'Electrización por frotamiento (cargas eléctricas en la materia)',
          distractors: ['Derretimiento del plástico', 'Evaporación del aire', 'Magnetismo terrestre', 'Fotosíntesis instantánea'],
          exp: 'Al frotar el globo se transfieren cargas eléctricas que atraen cuerpos ligeros como papelitos.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: '¿Qué diferencia principal existe entre una célula vegetal y una célula animal?',
          correct: 'La célula vegetal posee pared celular y cloroplastos para realizar la fotosíntesis',
          distractors: ['La célula animal tiene raíces y hojas', 'La célula vegetal no tiene núcleo ni membrana', 'Solo los animales están formados por células', 'Las plantas no tienen células vivas'],
          exp: 'Los cloroplastos y la pared celular rígida son estructuras propias de las células vegetales.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: 'Si sostienes una cuchara de metal dentro de una taza con sopa caliente, al poco tiempo el mango también se calienta. ¿Cómo se transmite ese calor?',
          correct: 'Por conducción térmica a través de las partículas del metal',
          distractors: ['Por congelamiento rápido', 'Por reflexión de la luz', 'Porque el metal produce fuego propio', 'Por gravedad lunar'],
          exp: 'Los metales son buenos conductores térmicos: el movimiento molecular transmite el calor de un extremo a otro.'
        },
        {
          comp: 'Indaga mediante métodos científicos para construir conocimientos',
          cap: 'Analiza datos e información',
          prompt: 'Al finalizar un experimento, comparas tus resultados con tu hipótesis inicial y descubres que ocurrió algo distinto a lo que pensabas. ¿Qué debes hacer?',
          correct: 'Explicar con honestidad los resultados obtenidos y elaborar tus conclusiones basadas en las evidencias',
          distractors: ['Cambiar los datos para que coincidan con tu hipótesis', 'Borrar las mediciones reales', 'Dejar la investigación sin conclusión', 'Inventar un gráfico falso'],
          exp: 'En ciencia, refutar una hipótesis también aporta conocimiento valioso si se sustenta en datos reales.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: '¿Por qué un ecosistema con gran biodiversidad (muchas especies distintas) es más estable ante cambios ambientales?',
          correct: 'Porque existen múltiples relaciones alimenticias y funciones ecológicas que compensan las alteraciones',
          distractors: ['Porque todas las especies comen exactamente lo mismo', 'Porque no existen depredadores ni plantas', 'Porque los animales nunca necesitan agua', 'Porque la biodiversidad debilita el suelo'],
          exp: 'La diversidad biológica fortalece las redes tróficas y la resiliencia de los ecosistemas.'
        },
        {
          comp: 'Diseña y construye soluciones tecnológicas para resolver problemas de su entorno',
          cap: 'Implementa y valida alternativas de solución tecnológica',
          prompt: 'Al manipular tijeras, pegamentos o herramientas durante la construcción de un prototipo en el aula, ¿qué norma fundamental debes cumplir?',
          correct: 'Seguir las medidas de seguridad y usar cada herramienta según su función',
          distractors: ['Correr con las tijeras abiertas en la mano', 'Probar materiales desconocidos llevándolos a la boca', 'Trabajar sin supervisión ni orden', 'Dejar herramientas cortantes en las sillas'],
          exp: 'Cumplir las normas de seguridad previene accidentes durante la implementación tecnológica.'
        },
        {
          comp: 'Explica el mundo natural y artificial basándose en conocimientos sobre seres vivos, materia y energía, biodiversidad, Tierra y universo',
          cap: 'Comprende y usa conocimientos sobre los seres vivos, materia y energía, biodiversidad, Tierra y universo',
          prompt: '¿Qué transformación de energía ocurre cuando enciendes una linterna que funciona con pilas?',
          correct: 'La energía química de las pilas se transforma en energía eléctrica y luego en energía luminosa',
          distractors: ['La luz se transforma en agua fría', 'El sonido se convierte en tierra', 'No ocurre ninguna transformación de energía', 'La energía desaparece por completo'],
          exp: 'La energía no se crea ni se destruye, solo se transforma de una forma a otra para cumplir funciones útiles.'
        }
      ];
    }

    function generateAreaQuestions(grade, area, count) {
      if (area === 'Matemática') {
        return shuffleArray(generateMathQuestions(grade, count)).slice(0, count);
      }
      const templates = getCurricularTemplates(area, grade);
      const shuffled = shuffleArray(templates);
      const result = [];
      for (let i = 0; i < count; i++) {
        const t = shuffled[i % shuffled.length];
        result.push(buildQuestionObj(
          area,
          t.comp,
          t.cap,
          t.prompt,
          t.correct,
          t.distractors,
          t.exp,
          t.reading || '',
          t.visual || ''
        ));
      }
      return result;
    }

    function buildExamQuestions() {
      if (state.mode === 'AREA') {
        return generateAreaQuestions(state.grade, state.area, 20);
      }
      // Evaluación General: 60 preguntas (15 de cada una de las 4 áreas)
      const areas = ['Personal Social', 'Comunicación', 'Matemática', 'Ciencia Y Tecnología'];
      let all = [];
      areas.forEach(a => {
        all = all.concat(generateAreaQuestions(state.grade, a, 15));
      });
      return shuffleArray(all);
    }

    /* ============================================================================
       4. EJECUCIÓN DE LA EVALUACIÓN Y CRONÓMETRO
       ============================================================================ */
    function startExam() {
      const nameInput = document.getElementById('student-name').value.trim();
      if (!nameInput) {
        showSetupAlert('Por favor, escribe tus nombres y apellidos antes de iniciar la evaluación.');
        document.getElementById('student-name').focus();
        return;
      }
      hideSetupAlert();
      state.studentName = nameInput;
      state.questions = buildExamQuestions();
      state.answers = new Array(state.questions.length).fill(null);
      state.flagged = new Array(state.questions.length).fill(false);
      state.currentIndex = 0;
      state.totalSeconds = state.mode === 'AREA' ? 90 * 60 : 150 * 60;
      state.remainingSeconds = state.totalSeconds;
      state.startTimeMs = Date.now();

      document.getElementById('exam-student-display').textContent = state.studentName;
      document.getElementById('exam-meta-display').textContent =
        state.mode === 'AREA'
          ? `${state.grade} Grado • Área: ${state.area} (${state.questions.length} preguntas)`
          : `${state.grade} Grado • Evaluación General Integral (${state.questions.length} preguntas)`;

      document.getElementById('view-setup').classList.add('hidden');
      document.getElementById('view-results').classList.add('hidden');
      document.getElementById('view-exam').classList.remove('hidden');

      playTone(660, 0.15);
      startTimer();
      renderQuestion();
      renderQuestionMap();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function startTimer() {
      if (state.timerInterval) clearInterval(state.timerInterval);
      updateTimerDisplay();
      state.timerInterval = setInterval(() => {
        state.remainingSeconds--;
        updateTimerDisplay();
        if (state.remainingSeconds <= 0) {
          clearInterval(state.timerInterval);
          submitExam();
        }
      }, 1000);
    }

    function updateTimerDisplay() {
      const mins = Math.floor(Math.max(0, state.remainingSeconds) / 60);
      const secs = Math.max(0, state.remainingSeconds) % 60;
      const formatted = `${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
      const el = document.getElementById('timer-display');
      const box = document.getElementById('timer-box');
      if (el) el.textContent = formatted;
      if (box && state.remainingSeconds <= 300) {
        box.className = 'flex items-center gap-2.5 px-4 py-2 rounded-2xl bg-rose-100 border-2 border-rose-400 text-rose-900 shadow-sm animate-pulse';
      }
    }

    function renderQuestion() {
      const idx = state.currentIndex;
      const total = state.questions.length;
      const q = state.questions[idx];
      if (!q) return;

      document.getElementById('q-number-badge').textContent = `Pregunta #${idx + 1}`;
      document.getElementById('q-area-badge').textContent = q.area;
      document.getElementById('q-competencia').textContent = q.competencia;
      document.getElementById('q-capacidad').textContent = q.capacidad;
      document.getElementById('q-prompt').textContent = q.prompt;

      const readingBox = document.getElementById('q-reading-box');
      if (q.reading) {
        readingBox.innerHTML = q.reading;
        readingBox.classList.remove('hidden');
      } else {
        readingBox.classList.add('hidden');
      }

      const visualBox = document.getElementById('q-visual-box');
      if (q.visual) {
        visualBox.innerHTML = q.visual;
        visualBox.classList.remove('hidden');
      } else {
        visualBox.classList.add('hidden');
      }

      // Flag estado
      const isFlagged = state.flagged[idx];
      document.getElementById('flag-text').textContent = isFlagged ? 'Marcada para revisar' : 'Marcar para revisar';
      document.getElementById('btn-flag-question').className = isFlagged
        ? 'btn-bouncy px-3 py-1.5 rounded-xl border-2 border-amber-500 bg-amber-300 text-deepNavy font-extrabold text-xs flex items-center gap-1.5'
        : 'btn-bouncy px-3 py-1.5 rounded-xl border-2 border-amber-300 bg-amber-50 hover:bg-amber-100 text-amber-900 font-bold text-xs flex items-center gap-1.5';

      // Alternativas A, B, C, D, E
      const letters = ['A', 'B', 'C', 'D', 'E'];
      const selectedOpt = state.answers[idx];
      const optionsHtml = q.options.map((optText, optIdx) => {
        const isChosen = selectedOpt === optIdx;
        return `
          <button type="button" onclick="selectOption(${optIdx})"
            class="option-card w-full text-left p-4 rounded-2xl border-3 flex items-center gap-3.5 transition ${
              isChosen
                ? 'border-oceanBlue bg-sky-100/90 shadow-md ring-2 ring-oceanBlue'
                : 'border-slate-200 bg-white hover:border-sky-300 hover:bg-sky-50/40'
            }">
            <span class="w-9 h-9 rounded-xl font-display font-bold text-base flex items-center justify-center shrink-0 ${
              isChosen ? 'bg-oceanBlue text-white' : 'bg-slate-100 text-deepNavy border border-slate-300'
            }">${letters[optIdx]}</span>
            <span class="font-bold text-sm sm:text-base text-deepNavy leading-snug">${optText}</span>
          </button>
        `;
      }).join('');
      document.getElementById('q-options-list').innerHTML = optionsHtml;

      // Progreso
      const answeredCount = state.answers.filter(a => a !== null).length;
      document.getElementById('progress-text').textContent = `Pregunta ${idx + 1} de ${total}`;
      document.getElementById('answered-count-text').textContent = `${answeredCount} respondidas`;
      document.getElementById('progress-bar-fill').style.width = `${Math.round(((idx + 1) / total) * 100)}%`;

      document.getElementById('btn-prev').disabled = idx === 0;
      document.getElementById('btn-next').classList.toggle('hidden', idx === total - 1);
    }

    function selectOption(optIdx) {
      state.answers[state.currentIndex] = optIdx;
      playTone(540 + optIdx * 40, 0.08);
      renderQuestion();
      renderQuestionMap();
    }

    function toggleFlagCurrent() {
      state.flagged[state.currentIndex] = !state.flagged[state.currentIndex];
      playTone(480, 0.08);
      renderQuestion();
      renderQuestionMap();
    }

    function prevQuestion() {
      if (state.currentIndex > 0) {
        state.currentIndex--;
        renderQuestion();
        renderQuestionMap();
      }
    }

    function nextQuestion() {
      if (state.currentIndex < state.questions.length - 1) {
        state.currentIndex++;
        renderQuestion();
        renderQuestionMap();
      }
    }

    function jumpToQuestion(idx) {
      state.currentIndex = idx;
      renderQuestion();
      renderQuestionMap();
    }

    function renderQuestionMap() {
      const total = state.questions.length;
      const answeredCount = state.answers.filter(a => a !== null).length;
      document.getElementById('map-summary-badge').textContent = `${answeredCount} / ${total}`;

      const grid = document.getElementById('question-map-grid');
      grid.innerHTML = state.questions.map((_, i) => {
        const isCurrent = i === state.currentIndex;
        const isAnswered = state.answers[i] !== null;
        const isFlagged = state.flagged[i];

        let cls = 'bg-slate-200 text-slate-700 hover:bg-slate-300';
        if (isCurrent) cls = 'bg-oceanBlue text-white ring-2 ring-deepNavy scale-105';
        else if (isFlagged) cls = 'bg-amber-300 text-deepNavy border-2 border-amber-500';
        else if (isAnswered) cls = 'bg-emerald-400 text-deepNavy';

        return `
          <button type="button" onclick="jumpToQuestion(${i})"
            class="h-9 rounded-xl font-display font-bold text-xs transition ${cls}">
            ${i + 1}
          </button>
        `;
      }).join('');
    }

    /* ============================================================================
       5. FINALIZACIÓN, CALIFICACIÓN VIGESIMAL (0 A 20) Y RETROALIMENTACIÓN
       ============================================================================ */
    function openFinishModal() {
      const unanswered = state.answers.filter(a => a === null).length;
      const msg = unanswered > 0
        ? `Aún tienes ${unanswered} pregunta(s) sin responder. ¿Deseas entregar tu evaluación ahora?`
        : '¡Has respondido todas las preguntas! ¿Listo para conocer tu calificación vigesimal?';
      document.getElementById('finish-modal-msg').textContent = msg;
      document.getElementById('finish-modal').classList.remove('hidden');
    }

    function closeFinishModal() {
      document.getElementById('finish-modal').classList.add('hidden');
    }

    function submitExam() {
      closeFinishModal();
      if (state.timerInterval) clearInterval(state.timerInterval);

      const total = state.questions.length;
      let correct = 0;
      let incorrect = 0;
      let blank = 0;

      const areaStats = {
        'Personal Social': { correct: 0, total: 0 },
        'Comunicación': { correct: 0, total: 0 },
        'Matemática': { correct: 0, total: 0 },
        'Ciencia Y Tecnología': { correct: 0, total: 0 }
      };

      state.questions.forEach((q, idx) => {
        const ans = state.answers[idx];
        if (areaStats[q.area]) areaStats[q.area].total++;
        if (ans === null) {
          blank++;
        } else if (ans === q.correctIndex) {
          correct++;
          if (areaStats[q.area]) areaStats[q.area].correct++;
        } else {
          incorrect++;
        }
      });

      // Puntaje vigesimal 0 a 20
      const vigesimal = Math.round((correct / total) * 20);
      const elapsedSec = Math.max(1, Math.round((Date.now() - state.startTimeMs) / 1000));
      const elapsedMin = Math.floor(elapsedSec / 60);
      const elapsedRemSec = elapsedSec % 60;

      document.getElementById('res-student-name').textContent = state.studentName;
      document.getElementById('res-exam-details').textContent =
        state.mode === 'AREA'
          ? `${state.grade} Grado • Área: ${state.area} • Tiempo empleado: ${elapsedMin}m ${elapsedRemSec}s`
          : `${state.grade} Grado • Evaluación General (4 Áreas) • Tiempo empleado: ${elapsedMin}m ${elapsedRemSec}s`;

      document.getElementById('res-vigesimal-score').textContent = vigesimal;
      document.getElementById('res-total-q').textContent = total;
      document.getElementById('res-correct-q').textContent = correct;
      document.getElementById('res-incorrect-q').textContent = incorrect;
      document.getElementById('res-blank-q').textContent = blank;

      // Escala de logro MINEDU
      const badge = document.getElementById('res-achievement-badge');
      const fbEmoji = document.getElementById('res-feedback-emoji');
      const fbTitle = document.getElementById('res-feedback-title');
      const fbMsg = document.getElementById('res-feedback-message');

      if (vigesimal >= 18) {
        badge.textContent = 'AD - Logro Destacado';
        badge.className = 'mt-1 inline-block px-3 py-0.5 rounded-full bg-emerald-500 text-white text-xs font-extrabold';
        fbEmoji.textContent = '🏆';
        fbTitle.textContent = `¡Felicitaciones, ${state.studentName}! Nivel de Logro Destacado (AD)`;
        fbMsg.textContent = 'Has demostrado un dominio sobresaliente de las competencias, capacidades y desempeños de tu grado. ¡Sigue cultivando tu curiosidad y dedicación!';
        launchConfetti();
        playTone(784, 0.25);
      } else if (vigesimal >= 14) {
        badge.textContent = 'A - Logro Esperado';
        badge.className = 'mt-1 inline-block px-3 py-0.5 rounded-full bg-sky-500 text-white text-xs font-extrabold';
        fbEmoji.textContent = '🌟';
        fbTitle.textContent = `¡Muy bien hecho, ${state.studentName}! Logro Esperado (A)`;
        fbMsg.textContent = 'Has alcanzado los aprendizajes esperados para tu grado. Revisa las preguntas falladas abajo para perfeccionar aún más tus habilidades.';
        launchConfetti();
        playTone(660, 0.2);
      } else if (vigesimal >= 11) {
        badge.textContent = 'B - En Proceso';
        badge.className = 'mt-1 inline-block px-3 py-0.5 rounded-full bg-amber-500 text-white text-xs font-extrabold';
        fbEmoji.textContent = '💪';
        fbTitle.textContent = `¡Vas por buen camino, ${state.studentName}! En Proceso (B)`;
        fbMsg.textContent = 'Estás avanzando en el desarrollo de tus competencias. Te recomendamos leer con calma la retroalimentación de cada pregunta y volver a practicar.';
      } else {
        badge.textContent = 'C - En Inicio';
        badge.className = 'mt-1 inline-block px-3 py-0.5 rounded-full bg-rose-500 text-white text-xs font-extrabold';
        fbEmoji.textContent = '📚';
        fbTitle.textContent = `¡Ánimo, ${state.studentName}! Nivel En Inicio (C)`;
        fbMsg.textContent = 'Cada intento es una oportunidad para aprender. Revisa paso a paso las explicaciones de tus respuestas y vuelve a intentarlo.';
      }

      // Desglose por áreas si es Evaluación General
      const breakdownBox = document.getElementById('res-general-breakdown');
      if (state.mode === 'GENERAL') {
        breakdownBox.classList.remove('hidden');
        const areasGrid = document.getElementById('res-areas-grid');
        areasGrid.innerHTML = Object.entries(areaStats).map(([areaName, st]) => {
          const areaNote = Math.round((st.correct / (st.total || 1)) * 20);
          return `
            <div class="bg-white rounded-2xl p-3.5 border-2 border-slate-200 shadow-sm">
              <p class="font-extrabold text-deepNavy text-sm">${areaName}</p>
              <p class="text-xs text-slate-600 font-bold mt-1">Aciertos: ${st.correct} / ${st.total}</p>
              <p class="font-display text-lg font-bold text-oceanBlue mt-0.5">Nota área: ${areaNote} / 20</p>
            </div>
          `;
        }).join('');
      } else {
        breakdownBox.classList.add('hidden');
      }

      // Competencias a reforzar
      const weakComps = new Set();
      state.questions.forEach((q, idx) => {
        if (state.answers[idx] !== q.correctIndex) weakComps.add(`${q.area}: ${q.competencia}`);
      });
      const reinforceBox = document.getElementById('res-reinforce-box');
      if (weakComps.size > 0) {
        reinforceBox.innerHTML = `
          <p class="text-xs font-extrabold text-indigo-900 mb-1">📌 Competencias sugeridas para reforzar:</p>
          <ul class="list-disc list-inside text-xs text-slate-700 font-semibold space-y-0.5">
            ${Array.from(weakComps).slice(0, 5).map(c => `<li>${c}</li>`).join('')}
          </ul>
        `;
      } else {
        reinforceBox.innerHTML = `<p class="text-xs font-extrabold text-emerald-700">✨ ¡Dominaste el 100% de las competencias evaluadas!</p>`;
      }

      state.reviewFilter = 'ALL';
      renderReviewList();

      document.getElementById('view-exam').classList.add('hidden');
      document.getElementById('view-results').classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function filterReview(mode) {
      state.reviewFilter = mode;
      document.getElementById('filter-all').className = mode === 'ALL'
        ? 'px-3.5 py-1.5 rounded-xl bg-deepNavy text-white font-bold text-xs'
        : 'px-3.5 py-1.5 rounded-xl bg-slate-200 text-slate-800 font-bold text-xs';
      document.getElementById('filter-incorrect').className = mode === 'INCORRECT'
        ? 'px-3.5 py-1.5 rounded-xl bg-rose-600 text-white font-bold text-xs'
        : 'px-3.5 py-1.5 rounded-xl bg-rose-100 text-rose-900 font-bold text-xs';
      document.getElementById('filter-correct').className = mode === 'CORRECT'
        ? 'px-3.5 py-1.5 rounded-xl bg-emerald-600 text-white font-bold text-xs'
        : 'px-3.5 py-1.5 rounded-xl bg-emerald-100 text-emerald-900 font-bold text-xs';
      renderReviewList();
    }

    function renderReviewList() {
      const letters = ['A', 'B', 'C', 'D', 'E'];
      const container = document.getElementById('review-questions-list');
      const items = state.questions.map((q, idx) => ({ q, idx, userAns: state.answers[idx] }))
        .filter(item => {
          const isOk = item.userAns === item.q.correctIndex;
          if (state.reviewFilter === 'CORRECT') return isOk;
          if (state.reviewFilter === 'INCORRECT') return !isOk;
          return true;
        });

      if (items.length === 0) {
        container.innerHTML = `<p class="text-center text-slate-500 font-bold py-6">No hay preguntas en esta categoría.</p>`;
        return;
      }

      container.innerHTML = items.map(({ q, idx, userAns }) => {
        const isCorrect = userAns === q.correctIndex;
        const userText = userAns !== null ? `${letters[userAns]}) ${q.options[userAns]}` : 'Sin responder';
        const correctText = `${letters[q.correctIndex]}) ${q.options[q.correctIndex]}`;

        return `
          <div class="rounded-2xl p-4 sm:p-5 border-2 ${isCorrect ? 'border-emerald-300 bg-emerald-50/40' : 'border-rose-300 bg-rose-50/40'} space-y-2.5">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <span class="px-2.5 py-0.5 rounded-lg bg-deepNavy text-white font-display font-bold text-xs">Pregunta #${idx + 1}</span>
                <span class="px-2.5 py-0.5 rounded-lg bg-white border border-slate-300 text-slate-700 font-bold text-xs">${q.area}</span>
              </div>
              <span class="px-3 py-0.5 rounded-full text-xs font-extrabold ${isCorrect ? 'bg-emerald-500 text-white' : 'bg-rose-500 text-white'}">
                ${isCorrect ? '✅ Correcta' : '❌ Por mejorar'}
              </span>
            </div>
            <p class="text-xs text-slate-600 font-semibold"><strong>Competencia:</strong> ${q.competencia}</p>
            <p class="font-extrabold text-deepNavy text-sm sm:text-base">${q.prompt}</p>
            <div class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-xs sm:text-sm">
              <div class="p-2.5 rounded-xl bg-white border ${isCorrect ? 'border-emerald-300' : 'border-rose-300'}">
                <span class="font-bold text-slate-500 block">Tu respuesta:</span>
                <span class="font-extrabold ${isCorrect ? 'text-emerald-700' : 'text-rose-700'}">${userText}</span>
              </div>
              <div class="p-2.5 rounded-xl bg-white border border-emerald-300">
                <span class="font-bold text-slate-500 block">Respuesta correcta:</span>
                <span class="font-extrabold text-emerald-700">${correctText}</span>
              </div>
            </div>
            <div class="p-3 rounded-xl bg-sky-50 border border-sky-200 text-xs sm:text-sm text-slate-700">
              <strong class="text-oceanBlue">💡 Retroalimentación:</strong> ${q.explanation}
            </div>
          </div>
        `;
      }).join('');
    }

    function printResultsSafe() {
      try {
        window.focus();
        window.print();
      } catch (e) {}
    }

    function retryNewRandomExam() {
      startExam();
    }

    function returnToSetup() {
      if (state.timerInterval) clearInterval(state.timerInterval);
      document.getElementById('view-results').classList.add('hidden');
      document.getElementById('view-exam').classList.add('hidden');
      document.getElementById('view-setup').classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }
  </script>
</body>
</html>
