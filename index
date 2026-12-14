<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>RedistrictLab: Congressional Gerrymandering Challenge</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            civic: {
              bg: '#F8FAFC',
              ink: '#0F172A',
              muted: '#475569',
              border: '#CBD5E1',
              blue: '#2563EB',
              blueLight: '#DBEAFE',
              red: '#DC2626',
              redLight: '#FEE2E2',
            }
          }
        }
      }
    };
  </script>
  <style>
    body {
      background-color: #F8FAFC;
      color: #0F172A;
      user-select: none;
      -webkit-user-select: none;
    }

    /* Precinct tile styling and crisp district perimeter borders */
    .precinct-cell {
      transition: transform 0.08s ease, box-shadow 0.12s ease, background-color 0.12s ease;
      touch-action: none;
      position: relative;
    }
    .precinct-cell:hover {
      z-index: 10;
      box-shadow: inset 0 0 0 2px rgba(15, 23, 42, 0.35);
    }

    @keyframes pulseWarning {
      0%, 100% { box-shadow: inset 0 0 0 3px #F59E0B; }
      50% { box-shadow: inset 0 0 0 5px #B45309; }
    }
    .non-contiguous-pulse {
      animation: pulseWarning 1.2s infinite;
    }

    /* Custom subtle scrollbar for compact Chromebook viewport */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F5F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
  </style>
</head>
<body class="min-h-screen flex flex-col font-sans antialiased">

  <!-- Top Editorial Masthead & Level Navigation -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-xs">
    <div class="max-w-[1440px] mx-auto px-3 sm:px-6 py-2.5 flex flex-wrap items-center justify-between gap-2">
      <!-- Brand Title -->
      <div class="flex items-center gap-2.5">
        <div class="w-8 h-8 rounded-lg bg-slate-900 text-white flex items-center justify-center font-extrabold text-sm tracking-tight shadow-xs">
          RL
        </div>
        <div>
          <div class="flex items-center gap-2">
            <h1 class="text-base sm:text-lg font-extrabold tracking-tight text-slate-900 leading-none">
              RedistrictLab
            </h1>
            <span class="hidden sm:inline-flex items-center px-2 py-0.5 rounded-full text-[11px] font-semibold bg-slate-100 text-slate-700 border border-slate-200">
              APHG Unit 4 • Political Geography
            </span>
          </div>
          <p class="text-[11px] text-slate-500 hidden md:block mt-0.5">
            Interactive Congressional Apportionment, Packing, Cracking &amp; Efficiency Gap Simulator
          </p>
        </div>
      </div>

      <!-- Level Selector Pills -->
      <nav aria-label="Scenario Levels" class="flex flex-wrap items-center gap-1.5">
        <button onclick="selectLevel(0)" id="lvl-btn-0" class="lvl-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold transition cursor-pointer">
          1. 4×4 Minority Rule
        </button>
        <button onclick="selectLevel(1)" id="lvl-btn-1" class="lvl-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold transition cursor-pointer">
          2. 5×5 Swing State
        </button>
        <button onclick="selectLevel(2)" id="lvl-btn-2" class="lvl-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold transition cursor-pointer">
          3. Metro vs. Rural
        </button>
        <button onclick="selectLevel(3)" id="lvl-btn-3" class="lvl-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold transition cursor-pointer">
          4. Chesapeake Bay
        </button>
      </nav>

      <!-- Utility Controls -->
      <div class="flex items-center gap-2">
        <button onclick="toggleGuideModal(true)" class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold bg-amber-50 text-amber-900 border border-amber-200 hover:bg-amber-100 transition cursor-pointer">
          <svg class="w-3.5 h-3.5 text-amber-600" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
          APHG Guide
        </button>
        <button onclick="resetCurrentLevel()" title="Reset Board (R)" class="inline-flex items-center gap-1 px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-slate-700 border border-slate-300 hover:bg-slate-50 transition cursor-pointer">
          <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 4v5h.582m15.356 2A8.001 8.001 0 004.582 9m0 0H9m11 11v-5h-.581m0 0a8.003 8.003 0 01-15.357-2m15.357 2H15" />
          </svg>
          Reset
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace: Responsive 12-Column Grid optimized for 1366x768 Chromebooks & Mobile -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto px-3 sm:px-6 py-3 grid grid-cols-1 lg:grid-cols-12 gap-4 items-start">

    <!-- LEFT COLUMN (7 cols on lg): Scenario Brief, Brush Palette & Interactive Precinct Grid -->
    <section class="lg:col-span-7 flex flex-col gap-3">

      <!-- Scenario Brief & Objective Banner -->
      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-xs">
        <div class="flex flex-wrap items-start justify-between gap-2">
          <div>
            <div class="flex items-center gap-2">
              <span id="scenario-badge" class="px-2 py-0.5 rounded-md text-[11px] font-bold uppercase tracking-wider bg-slate-900 text-white">
                Level 1
              </span>
              <h2 id="scenario-title" class="text-base sm:text-lg font-bold text-slate-900">
                The 4×4 Minority Rule
              </h2>
            </div>
            <p id="scenario-desc" class="text-xs sm:text-sm text-slate-600 mt-1 leading-relaxed">
              Statewide popular vote is 60% Blue / 40% Red. Draw 4 contiguous districts of 4 precincts each so the Red party wins at least 3 of 4 seats.
            </p>
          </div>

          <!-- Sub-Objective Toggle (Used in Level 2 & Level 3) -->
          <div id="sub-objective-container" class="hidden flex-wrap items-center gap-1 bg-slate-100 p-1 rounded-lg border border-slate-200">
            <!-- Populated dynamically -->
          </div>
        </div>

        <!-- Objective Checklist Pill Bar -->
        <div class="mt-3 pt-2.5 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2">
          <div class="flex flex-wrap items-center gap-2 text-xs">
            <span id="check-pop" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full font-medium bg-slate-100 text-slate-700">
              <span class="w-2 h-2 rounded-full bg-slate-400"></span>
              Equal Population
            </span>
            <span id="check-contig" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full font-medium bg-slate-100 text-slate-700">
              <span class="w-2 h-2 rounded-full bg-slate-400"></span>
              Contiguous Districts
            </span>
            <span id="check-goal" class="inline-flex items-center gap-1 px-2.5 py-1 rounded-full font-medium bg-slate-100 text-slate-700">
              <span class="w-2 h-2 rounded-full bg-slate-400"></span>
              <span id="goal-label-text">Target Seats</span>
            </span>
          </div>

          <button id="claim-victory-btn" onclick="openVictoryModal()" disabled
            class="px-3.5 py-1.5 rounded-lg text-xs font-bold transition shadow-xs disabled:opacity-40 disabled:cursor-not-allowed bg-emerald-600 text-white hover:bg-emerald-700 cursor-pointer">
            Complete &amp; Get Code →
          </button>
        </div>
      </div>

      <!-- District Brush Toolbar -->
      <div class="bg-white rounded-xl border border-slate-200 p-3 shadow-xs flex flex-wrap items-center justify-between gap-2">
        <div class="flex flex-wrap items-center gap-1.5" id="brush-palette">
          <!-- District brushes injected dynamically -->
        </div>

        <div class="flex items-center gap-2">
          <button onclick="setActiveBrush(0)" id="brush-eraser"
            class="inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold border transition cursor-pointer bg-slate-50 text-slate-700 border-slate-300 hover:bg-slate-100">
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M19 7l-.867 12.142A2 2 0 0116.138 21H7.862a2 2 0 01-1.995-1.858L5 7m5 4v6m4-6v6m1-10V4a1 1 0 00-1-1h-4a1 1 0 00-1 1v3M4 7h16" />
            </svg>
            Eraser <kbd class="ml-0.5 text-[10px] px-1 py-0.2 bg-white border border-slate-300 rounded">E</kbd>
          </button>
          <button onclick="autoFillRemaining()" title="Auto-assign unassigned cells"
            class="px-2.5 py-1.5 rounded-lg text-xs font-semibold text-slate-600 hover:text-slate-900 hover:bg-slate-100 border border-transparent hover:border-slate-200 transition cursor-pointer">
            Quick Fill
          </button>
        </div>
      </div>

      <!-- Interactive Precinct Map Board -->
      <div class="bg-white rounded-xl border border-slate-200 p-3 sm:p-4 shadow-xs flex flex-col items-center">
        <div class="w-full flex items-center justify-between text-[11px] text-slate-500 mb-2">
          <span>Click or drag across precincts to paint active district</span>
          <span class="font-mono">1 Precinct = 10,000 Residents</span>
        </div>

        <!-- Grid Container -->
        <div id="grid-wrapper" class="w-full flex justify-center items-center py-1">
          <div id="precinct-grid" class="grid gap-1 bg-slate-200 p-2 rounded-xl border border-slate-300 shadow-inner w-full max-w-[540px]">
            <!-- Precinct cells generated here -->
          </div>
        </div>

        <!-- Legend Footer -->
        <div class="w-full mt-3 pt-2.5 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-[11px] text-slate-600">
          <div class="flex items-center gap-3">
            <span class="inline-flex items-center gap-1.5">
              <span class="w-3 h-3 rounded-xs bg-blue-600 inline-block"></span> Blue Lean
            </span>
            <span class="inline-flex items-center gap-1.5">
              <span class="w-3 h-3 rounded-xs bg-red-600 inline-block"></span> Red Lean
            </span>
            <span class="inline-flex items-center gap-1.5">
              <span class="w-3 h-3 rounded-xs border-2 border-amber-500 bg-amber-50 inline-block"></span> Disconnected Island
            </span>
          </div>
          <span class="text-slate-400">Keys: <strong class="text-slate-600">1–6</strong> Brush • <strong class="text-slate-600">E</strong> Erase • <strong class="text-slate-600">R</strong> Reset</span>
        </div>
      </div>
    </section>

    <!-- RIGHT COLUMN (5 cols on lg): Live Telemetry, Seat Comparison, District Cards & Efficiency Gap -->
    <aside class="lg:col-span-5 flex flex-col gap-3">

      <!-- 1. Statewide Popular Vote vs. Congressional Seats Won -->
      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-xs">
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">
            Vote Share vs. Seat Allocation
          </h3>
          <span id="unassigned-counter" class="text-[11px] font-mono font-semibold text-slate-500">
            0 / 16 assigned
          </span>
        </div>

        <!-- Popular Vote Bar -->
        <div class="mb-2.5">
          <div class="flex justify-between text-xs font-semibold mb-1">
            <span class="text-blue-700" id="pop-blue-label">Blue Popular Vote: 60.0%</span>
            <span class="text-red-700" id="pop-red-label">Red Popular Vote: 40.0%</span>
          </div>
          <div class="w-full h-2.5 bg-slate-100 rounded-full overflow-hidden flex">
            <div id="pop-blue-bar" class="bg-blue-600 h-full transition-all duration-300" style="width: 60%"></div>
            <div id="pop-red-bar" class="bg-red-600 h-full transition-all duration-300" style="width: 40%"></div>
          </div>
        </div>

        <!-- Congressional Seats Bar -->
        <div>
          <div class="flex justify-between text-xs font-bold mb-1">
            <span class="text-blue-700" id="seat-blue-label">Blue Seats: 0</span>
            <span class="text-slate-500 font-medium" id="seat-tossup-label">Unassigned: 4</span>
            <span class="text-red-700" id="seat-red-label">Red Seats: 0</span>
          </div>
          <div id="seats-bar-container" class="w-full h-4 bg-slate-100 rounded-lg overflow-hidden flex gap-0.5 p-0.5 border border-slate-200">
            <!-- Seat blocks injected dynamically -->
          </div>
        </div>
      </div>

      <!-- 2. Per-District Breakdown & Packing/Cracking Detector -->
      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-xs">
        <div class="flex items-center justify-between mb-2">
          <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">
            District Telemetry &amp; Strategy Tags
          </h3>
          <span class="text-[11px] text-slate-400">Live Packing &amp; Cracking Analysis</span>
        </div>

        <div id="district-cards-list" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-1 gap-2 max-h-[275px] overflow-y-auto pr-0.5">
          <!-- District status cards populated dynamically -->
        </div>
      </div>

      <!-- 3. Live Efficiency Gap Calculator -->
      <div class="bg-white rounded-xl border border-slate-200 p-3.5 shadow-xs">
        <div class="flex items-center justify-between mb-1.5">
          <div class="flex items-center gap-1.5">
            <h3 class="text-xs font-bold uppercase tracking-wider text-slate-500">
              Efficiency Gap Calculator
            </h3>
            <span class="px-1.5 py-0.5 text-[10px] font-mono rounded bg-slate-100 text-slate-600 border border-slate-200">
              (W<sub>Blue</sub> − W<sub>Red</sub>) ÷ Total
            </span>
          </div>
          <span id="eg-badge" class="px-2 py-0.5 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600">
            Pending Map
          </span>
        </div>

        <p class="text-[11px] text-slate-500 mb-2.5 leading-snug">
          Measures partisan asymmetry via <strong>wasted votes</strong> (losing votes + winning surplus over 50%+1). Political scientists flag gaps above <strong>±7–8%</strong> as severe gerrymanders.
        </p>

        <!-- Wasted Vote Breakdown Grid -->
        <div class="grid grid-cols-3 gap-2 text-center mb-2.5">
          <div class="bg-blue-50/70 border border-blue-100 rounded-lg p-2">
            <div class="text-[10px] font-semibold uppercase text-blue-700">Blue Wasted</div>
            <div id="eg-wasted-blue" class="text-sm font-mono font-bold text-blue-900 mt-0.5">0</div>
          </div>
          <div class="bg-red-50/70 border border-red-100 rounded-lg p-2">
            <div class="text-[10px] font-semibold uppercase text-red-700">Red Wasted</div>
            <div id="eg-wasted-red" class="text-sm font-mono font-bold text-red-900 mt-0.5">0</div>
          </div>
          <div class="bg-slate-50 border border-slate-200 rounded-lg p-2">
            <div class="text-[10px] font-semibold uppercase text-slate-600">Efficiency Gap</div>
            <div id="eg-value" class="text-sm font-mono font-extrabold text-slate-900 mt-0.5">0.0%</div>
          </div>
        </div>

        <!-- Efficiency Gap Gauge (-30% Blue Advantage to +30% Red Advantage) -->
        <div class="relative pt-1">
          <div class="flex justify-between text-[10px] font-semibold text-slate-500 mb-1">
            <span class="text-blue-600">← Favors Blue</span>
            <span class="text-emerald-700">Fair Zone (±7%)</span>
            <span class="text-red-600">Favors Red →</span>
          </div>
          <div class="w-full h-3 bg-slate-100 rounded-full relative overflow-hidden border border-slate-200">
            <!-- Fair zone center highlight (-7% to +7% mapped onto -35% to +35% scale => 40% to 60%) -->
            <div class="absolute top-0 bottom-0 left-[40%] right-[40%] bg-emerald-100 border-x border-emerald-300"></div>
            <!-- Center zero tick -->
            <div class="absolute top-0 bottom-0 left-1/2 w-0.5 bg-slate-400 -translate-x-1/2"></div>
            <!-- Indicator needle -->
            <div id="eg-needle" class="absolute top-0 bottom-0 w-2.5 rounded-full bg-slate-900 shadow-xs transition-all duration-300 -translate-x-1/2" style="left: 50%"></div>
          </div>
        </div>
      </div>

    </aside>
  </main>

  <!-- Toast Message Box (Replaces any alert()) -->
  <div id="toast-box" class="fixed bottom-4 right-4 z-50 hidden items-center gap-2 bg-slate-900 text-white text-xs font-medium px-4 py-2.5 rounded-xl shadow-lg border border-slate-700">
    <span id="toast-text">Notification</span>
  </div>

  <!-- APHG Concept Guide Modal -->
  <div id="guide-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/60 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl p-5 sm:p-6">
      <div class="flex items-center justify-between pb-3 border-b border-slate-200">
        <div>
          <span class="text-[11px] font-bold uppercase tracking-wider text-amber-700 bg-amber-100 px-2 py-0.5 rounded">AP Human Geography • Unit 4</span>
          <h2 class="text-lg font-extrabold text-slate-900 mt-1">Political Geography &amp; Redistricting Field Guide</h2>
        </div>
        <button onclick="toggleGuideModal(false)" class="p-1.5 rounded-lg text-slate-400 hover:text-slate-700 hover:bg-slate-100 cursor-pointer">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <div class="space-y-4 mt-4 text-xs sm:text-sm text-slate-700 leading-relaxed">
        <div class="p-3 rounded-xl bg-blue-50/70 border border-blue-100">
          <h3 class="font-bold text-blue-900">1. Packing (Concentrating Opposition Voters)</h3>
          <p class="mt-1">
            Mapmakers cram as many rival voters as possible into a single district so the opposition wins that seat by an overwhelming landslide (e.g., <strong>75%–90%</strong>). All votes above 50%+1 are "wasted," reducing the rival party's influence in neighboring districts.
          </p>
        </div>

        <div class="p-3 rounded-xl bg-red-50/70 border border-red-100">
          <h3 class="font-bold text-red-900">2. Cracking (Diluting Opposition Voters)</h3>
          <p class="mt-1">
            Mapmakers split a concentrated voting bloc (such as an urban neighborhood) across several surrounding districts so the opposition falls just short of a majority in each one (e.g., losing <strong>44% to 56%</strong> across three districts instead of winning one).
          </p>
        </div>

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
          <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
            <h3 class="font-bold text-slate-900">3. Contiguity &amp; Compactness</h3>
            <p class="mt-1 text-xs">
              <strong>Contiguity</strong> requires every part of a district to be physically connected (no disconnected islands). <strong>Compactness</strong> encourages districts to have regular shapes rather than sprawling tentacles.
            </p>
          </div>
          <div class="p-3 rounded-xl bg-slate-50 border border-slate-200">
            <h3 class="font-bold text-slate-900">4. One Person, One Vote</h3>
            <p class="mt-1 text-xs">
              Following <em>Baker v. Carr</em> (1962) and <em>Wesberry v. Sanders</em> (1964), congressional districts within a state must have nearly identical populations to prevent malapportionment.
            </p>
          </div>
        </div>

        <div class="p-3 rounded-xl bg-emerald-50/70 border border-emerald-200">
          <h3 class="font-bold text-emerald-950">5. The Efficiency Gap Formula</h3>
          <p class="mt-1 text-xs">
            Proposed by Stephanopoulos &amp; McGhee (2014), the Efficiency Gap quantifies partisan gerrymandering by comparing each party's <strong>wasted votes</strong> (all votes cast for a losing candidate + surplus votes above 50% + 1 cast for a winning candidate) divided by total votes cast statewide.
          </p>
        </div>
      </div>

      <div class="mt-5 pt-3 border-t border-slate-200 flex justify-end">
        <button onclick="toggleGuideModal(false)" class="px-4 py-2 rounded-lg text-xs font-bold bg-slate-900 text-white hover:bg-slate-800 cursor-pointer">
          Back to Map
        </button>
      </div>
    </div>
  </div>

  <!-- Victory & Student Verification Code Modal -->
  <div id="victory-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/65 backdrop-blur-xs p-4">
    <div class="bg-white rounded-2xl border border-slate-200 max-w-lg w-full shadow-2xl p-6 text-center">
      <div class="w-12 h-12 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center mx-auto mb-3">
        <svg class="w-7 h-7" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
        </svg>
      </div>

      <span class="text-[11px] font-bold uppercase tracking-wider text-emerald-700 bg-emerald-50 border border-emerald-200 px-2.5 py-0.5 rounded-full">
        Redistricting Plan Certified
      </span>
      <h2 id="victory-title" class="text-xl font-extrabold text-slate-900 mt-2">
        Level Objective Achieved!
      </h2>
      <p id="victory-subtitle" class="text-xs sm:text-sm text-slate-600 mt-1">
        Your district map satisfies population equality, contiguity, and the partisan seat target.
      </p>

      <!-- Verification Code Box -->
      <div class="mt-4 bg-slate-900 text-white rounded-xl p-4 text-left font-mono">
        <div class="flex items-center justify-between text-[10px] text-slate-400 uppercase tracking-wider mb-1">
          <span>LMS Verification Code</span>
          <span id="victory-timestamp">APHG Unit 4</span>
        </div>
        <div class="flex items-center justify-between gap-2">
          <code id="verification-code-display" class="text-sm sm:text-base font-bold text-emerald-400 select-all">
            APHG-L1-R3B1-EG24
          </code>
          <button onclick="copyVerificationSummary()" class="px-2.5 py-1 rounded-md bg-slate-800 hover:bg-slate-700 text-xs font-sans font-semibold text-white border border-slate-600 cursor-pointer">
            Copy Summary
          </button>
        </div>
        <pre id="victory-summary-text" class="mt-3 pt-2.5 border-t border-slate-800 text-[11px] text-slate-300 whitespace-pre-wrap font-mono leading-relaxed"></pre>
      </div>

      <div class="mt-5 flex flex-wrap items-center justify-center gap-2.5">
        <button onclick="closeVictoryModal()" class="px-4 py-2 rounded-lg text-xs font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 cursor-pointer">
          Keep Exploring Map
        </button>
        <button onclick="nextLevel()" class="px-4 py-2 rounded-lg text-xs font-bold bg-blue-600 text-white hover:bg-blue-700 cursor-pointer">
          Next Challenge →
        </button>
      </div>
    </div>
  </div>

  <script>
    /**
     * District visual palette (high-contrast distinct colors for up to 6 districts)
     */
    const DISTRICT_STYLES = [
      { id: 1, name: 'District 1', short: 'D1', hex: '#0D9488', bg: 'bg-teal-600', light: 'bg-teal-50', text: 'text-teal-800', border: '#0F766E' },
      { id: 2, name: 'District 2', short: 'D2', hex: '#7C3AED', bg: 'bg-violet-600', light: 'bg-violet-50', text: 'text-violet-800', border: '#6D28D9' },
      { id: 3, name: 'District 3', short: 'D3', hex: '#D97706', bg: 'bg-amber-600', light: 'bg-amber-50', text: 'text-amber-800', border: '#B45309' },
      { id: 4, name: 'District 4', short: 'D4', hex: '#DB2777', bg: 'bg-pink-600', light: 'bg-pink-50', text: 'text-pink-800', border: '#BE185D' },
      { id: 5, name: 'District 5', short: 'D5', hex: '#0284C7', bg: 'bg-sky-600', light: 'bg-sky-50', text: 'text-sky-800', border: '#0369A1' },
      { id: 6, name: 'District 6', short: 'D6', hex: '#65A30D', bg: 'bg-lime-600', light: 'bg-lime-50', text: 'text-lime-800', border: '#4D7C0F' },
    ];

    /**
     * Curated APHG Level Scenarios
     * Each precinct cell has 10,000 total residents; `bluePct` is 0-100 (null = water/uninhabited).
     */
    const LEVELS = [
      {
        id: 1,
        shortTitle: '1. 4×4 Minority Rule',
        title: 'The 4×4 Minority Rule (Tutorial)',
        rows: 4,
        cols: 4,
        numDistricts: 4,
        targetSize: 4,
        // Overall: 96,000 Blue (60%) vs 64,000 Red (40%) across 16 precincts
        // Red can win 3 of 4 seats (75%) by packing Blue into one 100% Blue district and cracking the rest!
        grid: [
          [100, 100, 45, 45],
          [100, 100, 45, 45],
          [45,  45,  45, 45],
          [45,  45,  45, 45]
        ],
        objectives: [
          {
            id: 'red-majority',
            label: 'Gerrymander for Red (3+ Seats)',
            desc: 'Statewide vote is 60% Blue / 40% Red. Pack Blue voters into 1 landslide district so Red wins at least 3 of 4 seats (75%).',
            goalText: 'Red wins ≥ 3 of 4 seats',
            check: (stats) => stats.redSeats >= 3
          }
        ]
      },
      {
        id: 2,
        shortTitle: '2. 5×5 Swing State',
        title: 'The 5×5 Swing State Laboratory',
        rows: 5,
        cols: 5,
        numDistricts: 5,
        targetSize: 5,
        // Overall: Exact 50.0% Blue / 50.0% Red across 25 precincts (sum of bluePct = 1250)
        grid: [
          [80, 75, 50, 25, 20],
          [75, 70, 50, 30, 25],
          [55, 50, 50, 50, 45],
          [75, 70, 50, 30, 25],
          [80, 75, 50, 25, 20]
        ],
        objectives: [
          {
            id: 'max-blue',
            label: 'Maximize Blue (4+ Seats)',
            desc: 'Statewide vote is an exact 50%–50% tie. Use packing and cracking to win at least 4 of 5 seats for Blue.',
            goalText: 'Blue wins ≥ 4 of 5 seats',
            check: (stats) => stats.blueSeats >= 4
          },
          {
            id: 'max-red',
            label: 'Maximize Red (4+ Seats)',
            desc: 'Using the exact same 50%–50% map, flip your strategy to win at least 4 of 5 seats for Red.',
            goalText: 'Red wins ≥ 4 of 5 seats',
            check: (stats) => stats.redSeats >= 4
          },
          {
            id: 'fair-map',
            label: 'Fair & Competitive Map',
            desc: 'Draw a balanced map with at least 3 competitive districts (45%–55% vote share) and an Efficiency Gap under 7.0%.',
            goalText: '≥ 3 Competitive & |EG| < 7%',
            check: (stats) => stats.competitiveCount >= 3 && Math.abs(stats.efficiencyGap) < 7.0
          }
        ]
      },
      {
        id: 3,
        shortTitle: '3. Metro vs. Rural',
        title: 'Metro Hub vs. Rural Ring (6×6)',
        rows: 6,
        cols: 6,
        numDistricts: 6,
        targetSize: 6,
        // Realistic urban-core Blue concentration surrounded by Red suburbs/rural ring
        // Sum of 36 cells = 1872 => 52.0% Blue / 48.0% Red statewide
        grid: [
          [28, 32, 36, 36, 32, 28],
          [32, 46, 68, 72, 46, 32],
          [38, 74, 92, 90, 70, 38],
          [38, 70, 90, 92, 74, 38],
          [32, 46, 72, 68, 46, 32],
          [28, 32, 36, 36, 32, 28]
        ],
        objectives: [
          {
            id: 'crack-urban',
            label: 'Crack the City (Red 4+ Seats)',
            desc: 'Blue holds a 52% statewide majority concentrated in the dense urban core. Slice ("crack") the city outward like pizza wedges so Red wins 4+ of 6 seats.',
            goalText: 'Red wins ≥ 4 of 6 seats',
            check: (stats) => stats.redSeats >= 4
          },
          {
            id: 'pack-rural',
            label: 'Blue Supermajority (5+ Seats)',
            desc: 'Pack the outer Red rural ring into a single sacrificial district so Blue captures at least 5 of 6 seats.',
            goalText: 'Blue wins ≥ 5 of 6 seats',
            check: (stats) => stats.blueSeats >= 5
          }
        ]
      },
      {
        id: 4,
        shortTitle: '4. Chesapeake Bay',
        title: 'The Chesapeake Bay Challenge (Capstone)',
        rows: 6,
        cols: 7,
        numDistricts: 4,
        targetSize: 8,
        // Maryland-inspired irregular geometry: 32 active land precincts + 10 Chesapeake Bay water cells (null)
        // Overall statewide: 56.25% Blue / 43.75% Red
        grid: [
          [25, 30, 35, 48, 78, 82, 40],
          [28, 35, 55, 85, 88, 74, 36],
          [null, null, 45, 82, null, 68, 34],
          [null, null, null, 76, null, 44, 30],
          [null, null, null, 62, null, 40, 28],
          [null, null, null, 58, 46, 35, 25]
        ],
        objectives: [
          {
            id: 'bay-red-flip',
            label: 'Red Counter-Gerrymander (3+ Seats)',
            desc: 'Navigate the Chesapeake Bay coastline! Even though Blue holds 56.3% statewide, connect western & eastern shore precincts to win 3 of 4 seats for Red.',
            goalText: 'Red wins ≥ 3 of 4 seats',
            check: (stats) => stats.redSeats >= 3
          },
          {
            id: 'bay-blue-sweep',
            label: 'Blue 4–0 Sweep',
            desc: 'Pair the Baltimore/DC urban corridor with rural western and eastern shore precincts to win all 4 of 4 seats for Blue.',
            goalText: 'Blue wins all 4 of 4 seats',
            check: (stats) => stats.blueSeats === 4
          }
        ]
      }
    ];

    // Application State
    let currentLevelIdx = 0;
    let currentObjectiveIdx = 0;
    let activeBrush = 1; // 1..numDistricts, or 0 for eraser
    let isPointerDown = false;
    let assignments = []; // 2D array matching current level grid: 0 = unassigned, 1..N = district, -1 = water
    let latestStats = null;

    /**
     * Initialize application on DOM load
     */
    window.addEventListener('DOMContentLoaded', () => {
      selectLevel(0);

      // Global pointer release listener for smooth drag-painting
      window.addEventListener('pointerup', () => {
        isPointerDown = false;
      });

      // Keyboard shortcuts (1-6 for districts, E for eraser, R for reset)
      window.addEventListener('keydown', (e) => {
        if (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA') return;
        const key = e.key.toLowerCase();
        const lvl = LEVELS[currentLevelIdx];

        if (key >= '1' && key <= String(lvl.numDistricts)) {
          setActiveBrush(parseInt(key, 10));
        } else if (key === 'e' || key === '0') {
          setActiveBrush(0);
        } else if (key === 'r') {
          resetCurrentLevel();
        }
      });
    });

    /**
     * Switch active scenario level
     */
    function selectLevel(idx) {
      currentLevelIdx = idx;
      currentObjectiveIdx = 0;
      activeBrush = 1;

      // Update top level pill tabs
      document.querySelectorAll('.lvl-tab').forEach((btn, i) => {
        if (i === idx) {
          btn.className = 'lvl-tab px-2.5 py-1.5 rounded-lg text-xs font-bold transition cursor-pointer bg-slate-900 text-white shadow-xs';
        } else {
          btn.className = 'lvl-tab px-2.5 py-1.5 rounded-lg text-xs font-semibold transition cursor-pointer bg-slate-100 text-slate-600 hover:bg-slate-200';
        }
      });

      resetCurrentLevel(false);
    }

    /**
     * Reset precinct assignments for current level
     */
    function resetCurrentLevel(showNotification = true) {
      const lvl = LEVELS[currentLevelIdx];
      assignments = lvl.grid.map(row =>
        row.map(cell => (cell === null ? -1 : 0))
      );

      renderScenarioHeader();
      renderBrushPalette();
      renderPrecinctGrid();
      recalculateAnalytics();

      if (showNotification) {
        showToast('Board cleared. Ready to draw districts.');
      }
    }

    /**
     * Render Scenario Header & Sub-objective switcher
     */
    function renderScenarioHeader() {
      const lvl = LEVELS[currentLevelIdx];
      const obj = lvl.objectives[currentObjectiveIdx];

      document.getElementById('scenario-badge').textContent = `Level ${lvl.id}`;
      document.getElementById('scenario-title').textContent = lvl.title;
      document.getElementById('scenario-desc').textContent = obj.desc;
      document.getElementById('goal-label-text').textContent = obj.goalText;

      const subContainer = document.getElementById('sub-objective-container');
      if (lvl.objectives.length > 1) {
        subContainer.classList.remove('hidden');
        subContainer.classList.add('flex');
        subContainer.innerHTML = lvl.objectives.map((o, idx) => {
          const active = idx === currentObjectiveIdx;
          return `
            <button onclick="selectSubObjective(${idx})"
              class="px-2.5 py-1 rounded-md text-[11px] font-semibold transition cursor-pointer ${
                active ? 'bg-white text-slate-900 shadow-xs' : 'text-slate-600 hover:text-slate-900'
              }">
              ${o.label}
            </button>
          `;
        }).join('');
      } else {
        subContainer.classList.add('hidden');
        subContainer.classList.remove('flex');
      }
    }

    function selectSubObjective(objIdx) {
      currentObjectiveIdx = objIdx;
      renderScenarioHeader();
      recalculateAnalytics();
    }

    /**
     * Render District Brush Buttons
     */
    function renderBrushPalette() {
      const lvl = LEVELS[currentLevelIdx];
      const palette = document.getElementById('brush-palette');
      let html = '';

      for (let d = 1; d <= lvl.numDistricts; d++) {
        const style = DISTRICT_STYLES[d - 1];
        const isSelected = activeBrush === d;
        html += `
          <button onclick="setActiveBrush(${d})" id="brush-btn-${d}"
            class="inline-flex items-center gap-1.5 px-2.5 py-1.5 rounded-lg text-xs font-bold border transition cursor-pointer ${
              isSelected
                ? 'ring-2 ring-offset-1 ring-slate-900 bg-slate-900 text-white border-slate-900'
                : 'bg-white text-slate-800 border-slate-300 hover:bg-slate-50'
            }">
            <span class="w-3 h-3 rounded-xs shrink-0" style="background-color: ${style.hex}"></span>
            <span>${style.short}</span>
            <span id="brush-count-${d}" class="font-mono text-[11px] opacity-80">(0/${lvl.targetSize})</span>
          </button>
        `;
      }
      palette.innerHTML = html;
      updateEraserButtonStyle();
    }

    function setActiveBrush(brushId) {
      activeBrush = brushId;
      renderBrushPalette();
      if (latestStats) updateBrushCounts(latestStats.districtStats);
    }

    function updateEraserButtonStyle() {
      const eraserBtn = document.getElementById('brush-eraser');
      if (activeBrush === 0) {
        eraserBtn.className = 'inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-bold border transition cursor-pointer ring-2 ring-offset-1 ring-slate-900 bg-slate-900 text-white border-slate-900';
      } else {
        eraserBtn.className = 'inline-flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-semibold border transition cursor-pointer bg-slate-50 text-slate-700 border-slate-300 hover:bg-slate-100';
      }
    }

    /**
     * Build the interactive Precinct Grid DOM
     */
    function renderPrecinctGrid() {
      const lvl = LEVELS[currentLevelIdx];
      const gridEl = document.getElementById('precinct-grid');
      gridEl.style.gridTemplateColumns = `repeat(${lvl.cols}, minmax(0, 1fr))`;

      let html = '';
      for (let r = 0; r < lvl.rows; r++) {
        for (let c = 0; c < lvl.cols; c++) {
          const bluePct = lvl.grid[r][c];
          if (bluePct === null) {
            // Chesapeake Bay / Water non-land tile
            html += `
              <div class="aspect-square rounded-lg bg-sky-100/80 border border-sky-200/80 flex flex-col items-center justify-center text-sky-500/70 select-none">
                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M3 15c2.483 0 4.345-1.5 6-1.5s3.517 1.5 6 1.5 3.517-1.5 6-1.5M3 19c2.483 0 4.345-1.5 6-1.5s3.517 1.5 6 1.5 3.517-1.5 6-1.5" />
                </svg>
                <span class="text-[9px] font-semibold uppercase tracking-wider mt-0.5">Bay</span>
              </div>
            `;
            continue;
          }

          const redPct = 100 - bluePct;
          const isBlueLean = bluePct > 50;
          const isTie = bluePct === 50;

          // Subtle partisan tint background when unassigned
          let baseBg = '#FFFFFF';
          if (isBlueLean) {
            const alpha = Math.min(0.28, 0.08 + ((bluePct - 50) / 50) * 0.22);
            baseBg = `rgba(37, 99, 235, ${alpha.toFixed(2)})`;
          } else if (!isTie) {
            const alpha = Math.min(0.28, 0.08 + ((redPct - 50) / 50) * 0.22);
            baseBg = `rgba(220, 38, 38, ${alpha.toFixed(2)})`;
          }

          html += `
            <div id="cell-${r}-${c}"
              data-r="${r}" data-c="${c}"
              onpointerdown="handleCellPointerDown(${r}, ${c}, event)"
              onpointerenter="handleCellPointerEnter(${r}, ${c})"
              style="background-color: ${baseBg};"
              class="precinct-cell aspect-square rounded-lg bg-white border border-slate-300 flex flex-col items-center justify-between p-1 sm:p-1.5 cursor-pointer shadow-2xs">
              
              <!-- Top row: District badge pill -->
              <div class="w-full flex items-center justify-between">
                <span id="cell-badge-${r}-${c}" class="text-[9px] sm:text-[10px] font-extrabold px-1 rounded text-slate-400">
                  —
                </span>
                <span class="w-2 h-2 rounded-full ${isTie ? 'bg-slate-400' : isBlueLean ? 'bg-blue-600' : 'bg-red-600'}"></span>
              </div>

              <!-- Center Vote Split Readout -->
              <div class="text-center leading-tight my-auto">
                <div class="text-[11px] sm:text-xs font-extrabold font-mono ${
                  isTie ? 'text-slate-700' : isBlueLean ? 'text-blue-700' : 'text-red-700'
                }">
                  ${isTie ? '50/50' : isBlueLean ? `${bluePct}% B` : `${redPct}% R`}
                </div>
              </div>

              <!-- Bottom Proportional Mini Vote Bar -->
              <div class="w-full h-1.5 rounded-full overflow-hidden flex bg-slate-200">
                <div style="width: ${bluePct}%" class="bg-blue-600 h-full"></div>
                <div style="width: ${redPct}%" class="bg-red-600 h-full"></div>
              </div>
            </div>
          `;
        }
      }
      gridEl.innerHTML = html;
    }

    /**
     * Pointer handlers for click-and-drag painting
     */
    function handleCellPointerDown(r, c, e) {
      e.preventDefault();
      isPointerDown = true;
      paintCell(r, c);
    }

    function handleCellPointerEnter(r, c) {
      if (!isPointerDown) return;
      paintCell(r, c);
    }

    function paintCell(r, c) {
      if (assignments[r][c] === -1) return; // Water tile
      // Toggle off if clicking a single cell that already has the active brush
      if (assignments[r][c] === activeBrush) return;

      assignments[r][c] = activeBrush;
      updateGridVisuals();
      recalculateAnalytics();
    }

    /**
     * Quick Fill helper to assign remaining empty cells evenly for rapid experimentation
     */
    function autoFillRemaining() {
      const lvl = LEVELS[currentLevelIdx];
      const counts = Array(lvl.numDistricts + 1).fill(0);
      for (let r = 0; r < lvl.rows; r++) {
        for (let c = 0; c < lvl.cols; c++) {
          const d = assignments[r][c];
          if (d > 0) counts[d]++;
        }
      }

      let changed = false;
      for (let r = 0; r < lvl.rows; r++) {
        for (let c = 0; c < lvl.cols; c++) {
          if (assignments[r][c] === 0) {
            for (let d = 1; d <= lvl.numDistricts; d++) {
              if (counts[d] < lvl.targetSize) {
                assignments[r][c] = d;
                counts[d]++;
                changed = true;
                break;
              }
            }
          }
        }
      }

      if (changed) {
        updateGridVisuals();
        recalculateAnalytics();
        showToast('Unassigned precincts auto-filled.');
      } else {
        showToast('All districts are already at capacity.');
      }
    }

    /**
     * Breadth-First Search (BFS) Contiguity Checker
     * Returns { isContiguous: boolean, disconnectedCoords: Set<"r,c"> }
     */
    function checkDistrictContiguity(cells) {
      if (cells.length <= 1) {
        return { isContiguous: true, disconnectedCoords: new Set() };
      }

      const cellSet = new Set(cells.map(([r, c]) => `${r},${c}`));
      const visited = new Set();
      const queue = [cells[0]];
      visited.add(`${cells[0][0]},${cells[0][1]}`);

      const dirs = [[-1, 0], [1, 0], [0, -1], [0, 1]];

      while (queue.length > 0) {
        const [cr, cc] = queue.shift();
        for (const [dr, dc] of dirs) {
          const nr = cr + dr;
          const nc = cc + dc;
          const key = `${nr},${nc}`;
          if (cellSet.has(key) && !visited.has(key)) {
            visited.add(key);
            queue.push([nr, nc]);
          }
        }
      }

      const disconnectedCoords = new Set();
      if (visited.size < cells.length) {
        for (const [r, c] of cells) {
          const key = `${r},${c}`;
          if (!visited.has(key)) {
            disconnectedCoords.add(key);
          }
        }
      }

      return {
        isContiguous: visited.size === cells.length,
        disconnectedCoords
      };
    }

    /**
     * Update Grid Cell Borders, District Colors, and Disconnected Island Pulses
     */
    function updateGridVisuals(allDisconnectedSet = new Set()) {
      const lvl = LEVELS[currentLevelIdx];

      for (let r = 0; r < lvl.rows; r++) {
        for (let c = 0; c < lvl.cols; c++) {
          const d = assignments[r][c];
          if (d === -1) continue;

          const cellEl = document.getElementById(`cell-${r}-${c}`);
          const badgeEl = document.getElementById(`cell-badge-${r}-${c}`);
          const bluePct = lvl.grid[r][c];
          const redPct = 100 - bluePct;

          if (d === 0) {
            // Unassigned styling
            let baseBg = '#FFFFFF';
            if (bluePct > 50) {
              const alpha = Math.min(0.28, 0.08 + ((bluePct - 50) / 50) * 0.22);
              baseBg = `rgba(37, 99, 235, ${alpha.toFixed(2)})`;
            } else if (bluePct < 50) {
              const alpha = Math.min(0.28, 0.08 + ((redPct - 50) / 50) * 0.22);
              baseBg = `rgba(220, 38, 38, ${alpha.toFixed(2)})`;
            }
            cellEl.style.backgroundColor = baseBg;
            cellEl.style.borderColor = '#CBD5E1';
            cellEl.style.borderWidth = '1px';
            cellEl.classList.remove('non-contiguous-pulse');
            badgeEl.textContent = '—';
            badgeEl.style.backgroundColor = 'transparent';
            badgeEl.style.color = '#94A3B8';
          } else {
            const style = DISTRICT_STYLES[d - 1];
            // Blend subtle district tint with underlying partisan color
            cellEl.style.backgroundColor = `${style.hex}22`;
            cellEl.style.borderColor = style.border;

            // Thick outer borders where neighbor belongs to a different district
            const topSame = r > 0 && assignments[r - 1][c] === d;
            const bottomSame = r < lvl.rows - 1 && assignments[r + 1][c] === d;
            const leftSame = c > 0 && assignments[r][c - 1] === d;
            const rightSame = c < lvl.cols - 1 && assignments[r][c + 1] === d;

            cellEl.style.borderTopWidth = topSame ? '1px' : '3px';
            cellEl.style.borderBottomWidth = bottomSame ? '1px' : '3px';
            cellEl.style.borderLeftWidth = leftSame ? '1px' : '3px';
            cellEl.style.borderRightWidth = rightSame ? '1px' : '3px';

            badgeEl.textContent = style.short;
            badgeEl.style.backgroundColor = style.hex;
            badgeEl.style.color = '#FFFFFF';

            if (allDisconnectedSet.has(`${r},${c}`)) {
              cellEl.classList.add('non-contiguous-pulse');
            } else {
              cellEl.classList.remove('non-contiguous-pulse');
            }
          }
        }
      }
    }

    /**
     * Core Redistricting Engine: Computes Seats, Packing/Cracking Tags, Contiguity & Efficiency Gap
     */
    function recalculateAnalytics() {
      const lvl = LEVELS[currentLevelIdx];
      const POP_PER_PRECINCT = 10000;

      let totalStateBlueVotes = 0;
      let totalStateRedVotes = 0;
      let totalActivePrecincts = 0;
      let assignedPrecincts = 0;

      const districtCells = Array.from({ length: lvl.numDistricts + 1 }, () => []);

      for (let r = 0; r < lvl.rows; r++) {
        for (let c = 0; c < lvl.cols; c++) {
          const bluePct = lvl.grid[r][c];
          if (bluePct === null) continue;

          totalActivePrecincts++;
          const bVotes = (bluePct / 100) * POP_PER_PRECINCT;
          const rVotes = ((100 - bluePct) / 100) * POP_PER_PRECINCT;
          totalStateBlueVotes += bVotes;
          totalStateRedVotes += rVotes;

          const d = assignments[r][c];
          if (d > 0) {
            assignedPrecincts++;
            districtCells[d].push([r, c]);
          }
        }
      }

      const allDisconnectedSet = new Set();
      const districtStats = [];
      let blueSeats = 0;
      let redSeats = 0;
      let tieSeats = 0;
      let unassignedSeats = 0;
      let competitiveCount = 0;

      let totalWastedBlue = 0;
      let totalWastedRed = 0;
      let totalEvaluatedVotes = 0;

      for (let d = 1; d <= lvl.numDistricts; d++) {
        const cells = districtCells[d];
        const count = cells.length;
        const { isContiguous, disconnectedCoords } = checkDistrictContiguity(cells);
        disconnectedCoords.forEach(coord => allDisconnectedSet.add(coord));

        let bVotes = 0;
        let rVotes = 0;
        for (const [r, c] of cells) {
          const bp = lvl.grid[r][c];
          bVotes += (bp / 100) * POP_PER_PRECINCT;
          rVotes += ((100 - bp) / 100) * POP_PER_PRECINCT;
        }

        const totalDistVotes = bVotes + rVotes;
        const blueShare = totalDistVotes > 0 ? (bVotes / totalDistVotes) * 100 : 0;
        const redShare = totalDistVotes > 0 ? (rVotes / totalDistVotes) * 100 : 0;
        const isPopValid = count === lvl.targetSize;

        let winner = 'NONE';
        if (count > 0) {
          if (bVotes > rVotes) {
            winner = 'BLUE';
            if (isPopValid && isContiguous) blueSeats++;
          } else if (rVotes > bVotes) {
            winner = 'RED';
            if (isPopValid && isContiguous) redSeats++;
          } else {
            winner = 'TIE';
            if (isPopValid && isContiguous) tieSeats++;
          }
        }
        if (!(isPopValid && isContiguous)) {
          unassignedSeats++;
        }

        // APHG Tactical Strategy Detection (Packing, Cracking, Competitive)
        let strategyTag = null;
        if (count > 0) {
          const maxShare = Math.max(blueShare, redShare);
          const minShare = Math.min(blueShare, redShare);
          if (maxShare >= 72) {
            strategyTag = {
              type: 'PACKED',
              badgeClass: 'bg-purple-100 text-purple-800 border-purple-200',
              note: `Packed (${maxShare.toFixed(0)}% landslide wastes excess votes)`
            };
          } else if (minShare >= 42 && minShare < 50) {
            const losingParty = blueShare < 50 ? 'Blue' : 'Red';
            strategyTag = {
              type: 'CRACKED',
              badgeClass: 'bg-amber-100 text-amber-900 border-amber-200',
              note: `Cracked (${losingParty} diluted to ${minShare.toFixed(1)}% narrow loss)`
            };
          } else if (maxShare <= 55) {
            competitiveCount++;
            strategyTag = {
              type: 'COMPETITIVE',
              badgeClass: 'bg-emerald-100 text-emerald-800 border-emerald-200',
              note: 'Competitive toss-up district (within 10-pt margin)'
            };
          }
        }

        // Efficiency Gap Wasted Votes calculation for completed districts
        if (totalDistVotes > 0) {
          const thresholdToWin = Math.floor(totalDistVotes / 2) + 1;
          totalEvaluatedVotes += totalDistVotes;

          if (bVotes > rVotes) {
            totalWastedBlue += Math.max(0, bVotes - thresholdToWin);
            totalWastedRed += rVotes;
          } else if (rVotes > bVotes) {
            totalWastedRed += Math.max(0, rVotes - thresholdToWin);
            totalWastedBlue += bVotes;
          } else {
            totalWastedBlue += bVotes / 2;
            totalWastedRed += rVotes / 2;
          }
        }

        districtStats.push({
          id: d,
          style: DISTRICT_STYLES[d - 1],
          count,
          targetSize: lvl.targetSize,
          isPopValid,
          isContiguous,
          bVotes,
          rVotes,
          blueShare,
          redShare,
          winner,
          strategyTag
        });
      }

      // Efficiency Gap %: positive = favors Red (Blue wasted more), negative = favors Blue (Red wasted more)
      const efficiencyGap = totalEvaluatedVotes > 0
        ? ((totalWastedBlue - totalWastedRed) / totalEvaluatedVotes) * 100
        : 0;

      const allPopValid = districtStats.every(d => d.isPopValid);
      const allContiguous = districtStats.every(d => d.isContiguous);

      latestStats = {
        totalStateBlueVotes,
        totalStateRedVotes,
        totalActivePrecincts,
        assignedPrecincts,
        blueSeats,
        redSeats,
        tieSeats,
        unassignedSeats,
        competitiveCount,
        totalWastedBlue,
        totalWastedRed,
        efficiencyGap,
        allPopValid,
        allContiguous,
        districtStats
      };

      updateGridVisuals(allDisconnectedSet);
      updateBrushCounts(districtStats);
      renderTelemetryPanel(latestStats);
    }

    function updateBrushCounts(districtStats) {
      districtStats.forEach(d => {
        const el = document.getElementById(`brush-count-${d.id}`);
        if (el) {
          el.textContent = `(${d.count}/${d.targetSize})`;
        }
      });
    }

    /**
     * Update Right-Hand Telemetry Sidebar & Objective Checklist
     */
    function renderTelemetryPanel(stats) {
      const lvl = LEVELS[currentLevelIdx];
      const obj = lvl.objectives[currentObjectiveIdx];

      // 1. Assigned counter & Popular Vote bar
      document.getElementById('unassigned-counter').textContent =
        `${stats.assignedPrecincts} / ${stats.totalActivePrecincts} precincts assigned`;

      const totalStateVotes = stats.totalStateBlueVotes + stats.totalStateRedVotes;
      const stateBluePct = (stats.totalStateBlueVotes / totalStateVotes) * 100;
      const stateRedPct = 100 - stateBluePct;

      document.getElementById('pop-blue-label').textContent = `Blue Popular Vote: ${stateBluePct.toFixed(1)}%`;
      document.getElementById('pop-red-label').textContent = `Red Popular Vote: ${stateRedPct.toFixed(1)}%`;
      document.getElementById('pop-blue-bar').style.width = `${stateBluePct}%`;
      document.getElementById('pop-red-bar').style.width = `${stateRedPct}%`;

      // 2. Congressional Seats Bar
      document.getElementById('seat-blue-label').textContent = `Blue Seats: ${stats.blueSeats}`;
      document.getElementById('seat-red-label').textContent = `Red Seats: ${stats.redSeats}`;
      document.getElementById('seat-tossup-label').textContent =
        stats.unassignedSeats > 0 ? `Incomplete: ${stats.unassignedSeats}` : (stats.tieSeats > 0 ? `Tied: ${stats.tieSeats}` : 'All Certified');

      const seatsContainer = document.getElementById('seats-bar-container');
      let seatSegmentsHtml = '';
      for (let i = 0; i < stats.blueSeats; i++) {
        seatSegmentsHtml += `<div class="flex-1 bg-blue-600 rounded-xs transition-all"></div>`;
      }
      for (let i = 0; i < stats.tieSeats; i++) {
        seatSegmentsHtml += `<div class="flex-1 bg-slate-400 rounded-xs transition-all"></div>`;
      }
      for (let i = 0; i < stats.unassignedSeats; i++) {
        seatSegmentsHtml += `<div class="flex-1 bg-slate-200 rounded-xs transition-all"></div>`;
      }
      for (let i = 0; i < stats.redSeats; i++) {
        seatSegmentsHtml += `<div class="flex-1 bg-red-600 rounded-xs transition-all"></div>`;
      }
      seatsContainer.innerHTML = seatSegmentsHtml;

      // 3. Per-District Telemetry Cards
      const cardsList = document.getElementById('district-cards-list');
      cardsList.innerHTML = stats.districtStats.map(d => {
        const margin = Math.abs(d.blueShare - d.redShare).toFixed(1);
        const leadText = d.count === 0
          ? 'Empty'
          : d.winner === 'BLUE'
            ? `Blue +${margin}%`
            : d.winner === 'RED'
              ? `Red +${margin}%`
              : 'Exact Tie';

        const leadColor = d.winner === 'BLUE'
          ? 'text-blue-700'
          : d.winner === 'RED'
            ? 'text-red-700'
            : 'text-slate-500';

        return `
          <div class="p-2.5 rounded-lg border ${
            !d.isContiguous ? 'border-amber-400 bg-amber-50/40' : 'border-slate-200 bg-slate-50/50'
          } flex flex-col gap-1.5">
            <div class="flex items-center justify-between gap-2">
              <div class="flex items-center gap-2">
                <span class="w-3 h-3 rounded-xs shrink-0" style="background-color: ${d.style.hex}"></span>
                <span class="text-xs font-bold text-slate-900">${d.style.name}</span>
                <span class="text-[11px] font-mono px-1.5 py-0.2 rounded ${
                  d.isPopValid
                    ? 'bg-emerald-100 text-emerald-800 font-semibold'
                    : 'bg-slate-200 text-slate-700'
                }">
                  ${d.count}/${d.targetSize} (${(d.count * 10)}k)
                </span>
              </div>

              <div class="flex items-center gap-1.5">
                ${!d.isContiguous ? `
                  <span class="px-1.5 py-0.5 rounded text-[10px] font-bold bg-amber-500 text-white">
                    Split Island!
                  </span>
                ` : ''}
                <span class="text-xs font-mono font-bold ${leadColor}">${leadText}</span>
              </div>
            </div>

            <!-- Vote Split Progress Bar -->
            <div class="w-full h-1.5 bg-slate-200 rounded-full overflow-hidden flex">
              <div style="width: ${d.blueShare}%" class="bg-blue-600 h-full"></div>
              <div style="width: ${d.redShare}%" class="bg-red-600 h-full"></div>
            </div>

            <!-- Packing / Cracking Strategy Badge -->
            ${d.strategyTag ? `
              <div class="flex items-center justify-between gap-1 text-[11px]">
                <span class="px-1.5 py-0.2 rounded border font-bold text-[10px] ${d.strategyTag.badgeClass}">
                  ${d.strategyTag.type}
                </span>
                <span class="text-slate-500 truncate">${d.strategyTag.note}</span>
              </div>
            ` : `
              <div class="text-[11px] text-slate-400">
                ${d.count === 0 ? 'Select brush and click grid to assign precincts' : 'Standard partisan margin'}
              </div>
            `}
          </div>
        `;
      }).join('');

      // 4. Efficiency Gap Readout & Gauge
      document.getElementById('eg-wasted-blue').textContent = Math.round(stats.totalWastedBlue).toLocaleString();
      document.getElementById('eg-wasted-red').textContent = Math.round(stats.totalWastedRed).toLocaleString();

      const absEg = Math.abs(stats.efficiencyGap);
      const favorLabel = Math.abs(stats.efficiencyGap) < 0.05
        ? '0.0%'
        : stats.efficiencyGap > 0
          ? `R +${absEg.toFixed(1)}%`
          : `B +${absEg.toFixed(1)}%`;

      document.getElementById('eg-value').textContent = favorLabel;

      const egBadge = document.getElementById('eg-badge');
      if (stats.assignedPrecincts === 0) {
        egBadge.textContent = 'Pending Map';
        egBadge.className = 'px-2 py-0.5 rounded-full text-[11px] font-bold bg-slate-100 text-slate-600';
      } else if (absEg < 7.0) {
        egBadge.textContent = 'Within Fair Benchmark';
        egBadge.className = 'px-2 py-0.5 rounded-full text-[11px] font-bold bg-emerald-100 text-emerald-800';
      } else {
        egBadge.textContent = 'High Partisan Skew';
        egBadge.className = 'px-2 py-0.5 rounded-full text-[11px] font-bold bg-amber-100 text-amber-900';
      }

      // Map -35%..+35% onto 0%..100% slider track
      const clampedEg = Math.max(-35, Math.min(35, stats.efficiencyGap));
      const needlePercent = 50 + (clampedEg / 35) * 50;
      document.getElementById('eg-needle').style.left = `${needlePercent}%`;

      // 5. Objective Validation Pills & Victory Button
      const goalMet = stats.allPopValid && stats.allContiguous && obj.check(stats);

      updateCheckPill('check-pop', stats.allPopValid);
      updateCheckPill('check-contig', stats.allContiguous && stats.assignedPrecincts > 0);
      updateCheckPill('check-goal', goalMet);

      const victoryBtn = document.getElementById('claim-victory-btn');
      victoryBtn.disabled = !goalMet;
    }

    function updateCheckPill(elementId, passed) {
      const el = document.getElementById(elementId);
      const dot = el.querySelector('span');
      if (passed) {
        el.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full font-semibold bg-emerald-100 text-emerald-900 border border-emerald-200';
        dot.className = 'w-2 h-2 rounded-full bg-emerald-600';
      } else {
        el.className = 'inline-flex items-center gap-1.5 px-2.5 py-1 rounded-full font-medium bg-slate-100 text-slate-600 border border-transparent';
        dot.className = 'w-2 h-2 rounded-full bg-slate-400';
      }
    }

    /**
     * Modals & Verification Code Generator
     */
    function toggleGuideModal(show) {
      const modal = document.getElementById('guide-modal');
      if (show) {
        modal.classList.remove('hidden');
        modal.classList.add('flex');
      } else {
        modal.classList.add('hidden');
        modal.classList.remove('flex');
      }
    }

    function openVictoryModal() {
      if (!latestStats) return;
      const lvl = LEVELS[currentLevelIdx];
      const obj = lvl.objectives[currentObjectiveIdx];

      // Deterministic verification hash from district assignments
      const flatMap = assignments.flat().filter(v => v >= 0).join('');
      let hash = 0;
      for (let i = 0; i < flatMap.length; i++) {
        hash = ((hash << 5) - hash) + flatMap.charCodeAt(i);
        hash |= 0;
      }
      const checksum = Math.abs(hash).toString(36).toUpperCase().slice(0, 4).padEnd(4, 'X');
      const egCode = Math.round(Math.abs(latestStats.efficiencyGap));
      const code = `APHG-L${lvl.id}-B${latestStats.blueSeats}R${latestStats.redSeats}-EG${egCode}-${checksum}`;

      const packedCount = latestStats.districtStats.filter(d => d.strategyTag?.type === 'PACKED').length;
      const crackedCount = latestStats.districtStats.filter(d => d.strategyTag?.type === 'CRACKED').length;

      const summary = [
        `Scenario: ${lvl.title}`,
        `Objective: ${obj.label}`,
        `Final Seat Split: ${latestStats.blueSeats} Blue / ${latestStats.redSeats} Red`,
        `Efficiency Gap: ${latestStats.efficiencyGap > 0 ? 'Red +' : 'Blue +'}${Math.abs(latestStats.efficiencyGap).toFixed(1)}%`,
        `Tactics Detected: ${packedCount} Packed, ${crackedCount} Cracked`,
        `Verification Code: ${code}`
      ].join('\n');

      document.getElementById('victory-title').textContent = `${lvl.title} — Completed!`;
      document.getElementById('verification-code-display').textContent = code;
      document.getElementById('victory-summary-text').textContent = summary;

      const modal = document.getElementById('victory-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeVictoryModal() {
      const modal = document.getElementById('victory-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function nextLevel() {
      closeVictoryModal();
      const nextIdx = (currentLevelIdx + 1) % LEVELS.length;
      selectLevel(nextIdx);
    }

    function copyVerificationSummary() {
      const text = document.getElementById('victory-summary-text').textContent;
      const tempArea = document.createElement('textarea');
      tempArea.value = text;
      document.body.appendChild(tempArea);
      tempArea.select();
      try {
        document.execCommand('copy');
        showToast('Verification summary copied to clipboard!');
      } catch (err) {
        showToast('Select the code box to copy manually.');
      }
      document.body.removeChild(tempArea);
    }

    let toastTimeout = null;
    function showToast(msg) {
      const box = document.getElementById('toast-box');
      document.getElementById('toast-text').textContent = msg;
      box.classList.remove('hidden');
      box.classList.add('flex');
      clearTimeout(toastTimeout);
      toastTimeout = setTimeout(() => {
        box.classList.add('hidden');
        box.classList.remove('flex');
      }, 2600);
    }
  </script>
</body>
</html>
