<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>GitHub Profile README Generator & Live Preview | Aryan Agrawal</title>
  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Lucide Icons -->
  <script src="https://unpkg.com/lucide@latest"></script>
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600;700&display=swap" rel="stylesheet">

  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          animation: {
            'glow-pulse': 'glowPulse 3s infinite ease-in-out',
            'float': 'float 6s ease-in-out infinite',
            'shine': 'shine 2s linear infinite',
            'gradient-x': 'gradientX 6s ease infinite',
            'matrix-fade': 'matrixFade 2s ease-in-out infinite alternate',
          },
          keyframes: {
            glowPulse: {
              '0%, 100%': { opacity: 0.4, transform: 'scale(1)' },
              '50%': { opacity: 0.8, transform: 'scale(1.05)' },
            },
            float: {
              '0%, 100%': { transform: 'translateY(0px)' },
              '50%': { transform: 'translateY(-10px)' },
            },
            shine: {
              '0%': { backgroundPosition: '200% 0' },
              '100%': { backgroundPosition: '-200% 0' },
            },
            gradientX: {
              '0%, 100%': { 'background-size': '200% 200%', 'background-position': 'left center' },
              '50%': { 'background-size': '200% 200%', 'background-position': 'right center' },
            },
            matrixFade: {
              '0%': { opacity: 0.1 },
              '100%': { opacity: 0.25 },
            },
          },
        },
      },
    }
  </script>

  <style>
    /* Custom Scrollbars */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #0f172a;
    }
    ::-webkit-scrollbar-thumb {
      background: #334155;
      border-radius: 4px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #475569;
    }

    /* Glassmorphism Effect */
    .glass-card {
      background: rgba(15, 23, 42, 0.75);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255, 255, 255, 0.08);
    }
    .glass-card-hover {
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .glass-card-hover:hover {
      transform: translateY(-4px);
      border-color: rgba(99, 102, 241, 0.4);
      box-shadow: 0 12px 30px -10px rgba(99, 102, 241, 0.25);
    }

    /* Matrix canvas overlay */
    #matrixCanvas {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      opacity: 0.15;
      z-index: 0;
    }

    /* Gradient border animation */
    .animated-border {
      position: relative;
    }
    .animated-border::before {
      content: '';
      position: absolute;
      inset: -1px;
      background: linear-gradient(90deg, #3b82f6, #8b5cf6, #ec4899, #3b82f6);
      border-radius: 0.75rem;
      z-index: -1;
      animation: gradientX 4s linear infinite;
    }

    /* Badge Shiny Hover */
    .badge-shiny {
      position: relative;
      overflow: hidden;
    }
    .badge-shiny::after {
      content: '';
      position: absolute;
      top: -50%;
      left: -50%;
      width: 200%;
      height: 200%;
      background: linear-gradient(
        60deg,
        transparent 30%,
        rgba(255, 255, 255, 0.25) 50%,
        transparent 70%
      );
      transform: rotate(30deg) translateY(-100%);
      transition: transform 0.6s ease;
    }
    .badge-shiny:hover::after {
      transform: rotate(30deg) translateY(100%);
    }
  </style>
</head>

<body class="bg-slate-950 text-slate-100 font-sans min-h-screen flex flex-col selection:bg-indigo-500 selection:text-white relative overflow-x-hidden">

  <!-- Header / Navbar -->
  <header class="sticky top-0 z-50 border-b border-slate-800/80 bg-slate-950/80 backdrop-blur-xl px-4 lg:px-8 py-3.5 flex flex-wrap items-center justify-between gap-4">
    <div class="flex items-center gap-3">
      <div class="p-2 rounded-xl bg-indigo-600/20 border border-indigo-500/30 text-indigo-400">
        <i data-lucide="github" class="w-6 h-6"></i>
      </div>
      <div>
        <h1 class="font-bold text-lg text-white flex items-center gap-2">
          GitHub README Architect
          <span class="text-xs px-2 py-0.5 rounded-full bg-gradient-to-r from-indigo-500 to-purple-500 text-white font-mono uppercase tracking-wider font-semibold">Pro</span>
        </h1>
        <p class="text-xs text-slate-400">Interactive Animated Profile Builder for <span class="text-indigo-400 font-medium">Aryan Agrawal</span></p>
      </div>
    </div>

    <!-- Top Action Toolbar -->
    <div class="flex items-center gap-2 sm:gap-3">
      <button id="resetDefaultsBtn" class="flex items-center gap-1.5 px-3 py-1.5 rounded-lg text-xs font-medium bg-slate-800/80 hover:bg-slate-700 text-slate-300 hover:text-white transition border border-slate-700">
        <i data-lucide="rotate-ccw" class="w-3.5 h-3.5"></i>
        <span>Reset Profile</span>
      </button>
      <button id="copyMarkdownBtn" class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-indigo-600 hover:bg-indigo-500 text-white shadow-lg shadow-indigo-600/20 transition active:scale-95">
        <i data-lucide="copy" class="w-3.5 h-3.5"></i>
        <span id="copyBtnText">Copy README Code</span>
      </button>
      <button id="downloadMarkdownBtn" class="flex items-center gap-1.5 px-3.5 py-1.5 rounded-lg text-xs font-semibold bg-emerald-600 hover:bg-emerald-500 text-white shadow-lg shadow-emerald-600/20 transition active:scale-95">
        <i data-lucide="download" class="w-3.5 h-3.5"></i>
        <span>Download .md</span>
      </button>
    </div>
  </header>

  <!-- Main Grid Layout -->
  <main class="flex-1 grid grid-cols-1 lg:grid-cols-12 min-h-0 relative">

    <!-- LEFT PANEL: Controls / Config / Raw Code Editor Tabs (5 cols) -->
    <section class="lg:col-span-5 border-r border-slate-800/80 bg-slate-900/50 flex flex-col h-auto lg:h-[calc(100vh-61px)]">

      <!-- Tab Navigation Header -->
      <div class="flex items-center border-b border-slate-800 bg-slate-950/40 p-2 gap-1 text-xs font-medium">
        <button id="tabBuilderBtn" class="flex-1 flex items-center justify-center gap-2 py-2 px-3 rounded-lg bg-indigo-600/20 text-indigo-400 border border-indigo-500/30 font-semibold transition">
          <i data-lucide="sliders" class="w-4 h-4"></i>
          <span>Profile Builder</span>
        </button>
        <button id="tabCodeBtn" class="flex-1 flex items-center justify-center gap-2 py-2 px-3 rounded-lg hover:bg-slate-800/60 text-slate-400 hover:text-slate-200 transition">
          <i data-lucide="code-2" class="w-4 h-4"></i>
          <span>Markdown Code</span>
        </button>
        <button id="tabGuideBtn" class="flex-1 flex items-center justify-center gap-2 py-2 px-3 rounded-lg hover:bg-slate-800/60 text-slate-400 hover:text-slate-200 transition">
          <i data-lucide="help-circle" class="w-4 h-4"></i>
          <span>Setup Guide</span>
        </button>
      </div>

      <!-- TAB CONTENT CONTAINER -->
      <div class="flex-1 overflow-y-auto p-4 space-y-6">

        <!-- ================= TAB 1: BUILDER CONTROLS ================= -->
        <div id="tabBuilderContent" class="space-y-6">
          <!-- Theme Presets Selection -->
          <div class="space-y-2.5">
            <label class="text-xs font-semibold text-slate-300 uppercase tracking-wider flex items-center justify-between">
              <span class="flex items-center gap-1.5"><i data-lucide="palette" class="w-4 h-4 text-indigo-400"></i> Theme Preset</span>
              <span id="currentThemeBadge" class="text-[10px] px-2 py-0.5 rounded-full bg-indigo-500/10 text-indigo-300 border border-indigo-500/20">Tokyo Night</span>
            </label>
            <div class="grid grid-cols-2 sm:grid-cols-3 gap-2">
              <button data-theme="tokyonight" class="theme-option p-2.5 rounded-xl border border-indigo-500/50 bg-slate-900 text-left hover:border-indigo-400 transition flex flex-col justify-between h-16 group">
                <span class="text-xs font-semibold text-white group-hover:text-indigo-300">Tokyo Night</span>
                <div class="flex gap-1">
                  <span class="w-3 h-3 rounded-full bg-[#1a1b26]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#7aa2f7]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#bb9af7]"></span>
                </div>
              </button>
              <button data-theme="cyberpunk" class="theme-option p-2.5 rounded-xl border border-slate-800 bg-slate-900 text-left hover:border-cyan-400 transition flex flex-col justify-between h-16 group">
                <span class="text-xs font-semibold text-white group-hover:text-cyan-300">Cyberpunk Neon</span>
                <div class="flex gap-1">
                  <span class="w-3 h-3 rounded-full bg-[#0d0f18]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#00f0ff]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#ff0055]"></span>
                </div>
              </button>
              <button data-theme="dracula" class="theme-option p-2.5 rounded-xl border border-slate-800 bg-slate-900 text-left hover:border-purple-400 transition flex flex-col justify-between h-16 group">
                <span class="text-xs font-semibold text-white group-hover:text-purple-300">Dracula</span>
                <div class="flex gap-1">
                  <span class="w-3 h-3 rounded-full bg-[#282a36]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#bd93f9]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#ff79c6]"></span>
                </div>
              </button>
              <button data-theme="onedark" class="theme-option p-2.5 rounded-xl border border-slate-800 bg-slate-900 text-left hover:border-blue-400 transition flex flex-col justify-between h-16 group">
                <span class="text-xs font-semibold text-white group-hover:text-blue-300">One Dark</span>
                <div class="flex gap-1">
                  <span class="w-3 h-3 rounded-full bg-[#282c34]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#61afef]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#e06c75]"></span>
                </div>
              </button>
              <button data-theme="sunset" class="theme-option p-2.5 rounded-xl border border-slate-800 bg-slate-900 text-left hover:border-orange-400 transition flex flex-col justify-between h-16 group">
                <span class="text-xs font-semibold text-white group-hover:text-orange-300">Sunset Glow</span>
                <div class="flex gap-1">
                  <span class="w-3 h-3 rounded-full bg-[#1e1b18]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#ff7e5f]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#feb47b]"></span>
                </div>
              </button>
              <button data-theme="matrix" class="theme-option p-2.5 rounded-xl border border-slate-800 bg-slate-900 text-left hover:border-emerald-400 transition flex flex-col justify-between h-16 group">
                <span class="text-xs font-semibold text-white group-hover:text-emerald-300">Hacker Green</span>
                <div class="flex gap-1">
                  <span class="w-3 h-3 rounded-full bg-[#05100a]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#00ff66]"></span>
                  <span class="w-3 h-3 rounded-full bg-[#00b341]"></span>
                </div>
              </button>
            </div>
          </div>

          <!-- Feature Toggles -->
          <div class="space-y-3 p-4 rounded-xl border border-slate-800 bg-slate-950/60">
            <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider flex items-center gap-1.5">
              <i data-lucide="toggle-left" class="w-4 h-4 text-indigo-400"></i> Widget & Section Toggles
            </h3>

            <div class="grid grid-cols-2 gap-2.5 text-xs">
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleTypingHeader" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>Typing Header</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleWaveBanner" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>Wave Divider</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleGithubStats" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>GitHub Stats</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleTopLangs" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>Top Languages</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleStreak" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>Streak Stats</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleVisitorCounter" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>Visitor Counter</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleBadgeGlow" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>Shining Badges</span>
              </label>
              <label class="flex items-center gap-2 p-2 rounded-lg bg-slate-900 hover:bg-slate-800/80 cursor-pointer border border-slate-800 transition">
                <input type="checkbox" id="toggleMatrixBg" checked class="rounded border-slate-700 text-indigo-600 focus:ring-indigo-500 bg-slate-800" />
                <span>Matrix Background</span>
              </label>
            </div>
          </div>

          <!-- Personal Information Inputs -->
          <div class="space-y-3">
            <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider flex items-center gap-1.5">
              <i data-lucide="user" class="w-4 h-4 text-indigo-400"></i> Identity & Intro
            </h3>
            <div class="grid grid-cols-2 gap-3 text-xs">
              <div>
                <label class="block text-slate-400 mb-1">Full Name</label>
                <input type="text" id="inputName" value="Aryan Agrawal" class="w-full bg-slate-950 border border-slate-800 rounded-lg p-2 text-white focus:outline-none focus:border-indigo-500 transition" />
              </div>
              <div>
                <label class="block text-slate-400 mb-1">GitHub Handle</label>
                <input type="text" id="inputGithubUser" value="aryananilagrawal-source" class="w-full bg-slate-950 border border-slate-800 rounded-lg p-2 text-white focus:outline-none focus:border-indigo-500 transition" />
              </div>
            </div>
            <div class="text-xs">
              <label class="block text-slate-400 mb-1">Education / Tagline</label>
              <input type="text" id="inputEdu" value="B.Tech CSE (AI & ML) at SRM Institute of Science and Technology" class="w-full bg-slate-950 border border-slate-800 rounded-lg p-2 text-white focus:outline-none focus:border-indigo-500 transition" />
            </div>
            <div class="text-xs">
              <label class="block text-slate-400 mb-1">Bio / Focus Statement</label>
              <textarea id="inputBio" rows="2" class="w-full bg-slate-950 border border-slate-800 rounded-lg p-2 text-white focus:outline-none focus:border-indigo-500 transition">Passionate about Software Engineering, Multithreaded Systems, Operating Systems, and high-performance Data Structures & Algorithms.</textarea>
            </div>
          </div>

          <!-- Tech Stack Skills Selector -->
          <div class="space-y-3">
            <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider flex items-center gap-1.5">
              <i data-lucide="cpu" class="w-4 h-4 text-indigo-400"></i> Tech Stack Badges
            </h3>
            <p class="text-[11px] text-slate-400">Click to toggle skills displayed in badge format:</p>
            <div id="techStackContainer" class="flex flex-wrap gap-1.5">
              <!-- Dynamically populated skills badges -->
            </div>
          </div>

          <!-- Featured Projects Editor -->
          <div class="space-y-3">
            <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider flex items-center gap-1.5">
              <i data-lucide="folder-git-2" class="w-4 h-4 text-indigo-400"></i> Featured Projects
            </h3>
            <!-- Project 1 -->
            <div class="p-3 rounded-xl bg-slate-950/60 border border-slate-800 text-xs space-y-2">
              <div class="flex items-center justify-between">
                <span class="font-semibold text-indigo-400">Project 1</span>
                <span class="text-[10px] text-slate-500">Hackathon Project</span>
              </div>
              <input type="text" id="p1Title" value="VoltGrid AI" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-white" />
              <input type="text" id="p1Tags" value="Java, Multithreading, Microgrid Control, Web Dashboard" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-slate-300" />
              <textarea id="p1Desc" rows="2" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-slate-300">Autonomous dynamic EV load balancing and microgrid management prototype with a 100 ms control loop and substation power caps.</textarea>
            </div>
            <!-- Project 2 -->
            <div class="p-3 rounded-xl bg-slate-950/60 border border-slate-800 text-xs space-y-2">
              <div class="flex items-center justify-between">
                <span class="font-semibold text-indigo-400">Project 2</span>
                <span class="text-[10px] text-slate-500">Desktop Visualizer</span>
              </div>
              <input type="text" id="p2Title" value="DSA STUDIO" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-white" />
              <input type="text" id="p2Tags" value="Python, Tkinter, Algorithms, Graphs & Heaps" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-slate-300" />
              <textarea id="p2Desc" rows="2" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-slate-300">Modular Python and Tkinter visualization app featuring sorting, searching, heaps, graphs, BFS/DFS, and Dijkstra with step replay.</textarea>
            </div>
            <!-- Project 3 -->
            <div class="p-3 rounded-xl bg-slate-950/60 border border-slate-800 text-xs space-y-2">
              <div class="flex items-center justify-between">
                <span class="font-semibold text-indigo-400">Project 3</span>
                <span class="text-[10px] text-slate-500">Browser Tool</span>
              </div>
              <input type="text" id="p3Title" value="TimeGuard Browser Extension" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-white" />
              <input type="text" id="p3Tags" value="JavaScript, Chrome Extension Manifest, HTML/CSS" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-slate-300" />
              <textarea id="p3Desc" rows="2" class="w-full bg-slate-900 border border-slate-800 rounded p-1.5 text-slate-300">Browser monitoring web app and extension setup for tracking tab activity and daily focus habits.</textarea>
            </div>
          </div>

          <!-- Social Links -->
          <div class="space-y-3">
            <h3 class="text-xs font-semibold text-slate-300 uppercase tracking-wider flex items-center gap-1.5">
              <i data-lucide="share-2" class="w-4 h-4 text-indigo-400"></i> Social Links & Contact
            </h3>
            <div class="space-y-2 text-xs">
              <div>
                <label class="block text-slate-400 mb-1">LinkedIn URL</label>
                <input type="text" id="inputLinkedin" value="https://linkedin.com/in/aryan-agrawal" class="w-full bg-slate-950 border border-slate-800 rounded-lg p-2 text-white" />
              </div>
              <div>
                <label class="block text-slate-400 mb-1">Email Address</label>
                <input type="text" id="inputEmail" value="aryananilagrawal@gmail.com" class="w-full bg-slate-950 border border-slate-800 rounded-lg p-2 text-white" />
              </div>
            </div>
          </div>
        </div>

        <!-- ================= TAB 2: MARKDOWN CODE OUTPUT ================= -->
        <div id="tabCodeContent" class="hidden space-y-4">
          <div class="flex items-center justify-between">
            <p class="text-xs text-slate-400">Copy this exact Markdown into your repository's <code class="text-indigo-400 font-mono">README.md</code>:</p>
            <span class="text-[10px] px-2 py-0.5 rounded bg-slate-800 text-slate-400 font-mono">Production Ready</span>
          </div>
          <div class="relative group">
            <pre id="rawMarkdownCode" class="w-full h-[520px] p-4 bg-slate-950 border border-slate-800 rounded-xl font-mono text-xs text-indigo-300 overflow-x-auto overflow-y-auto whitespace-pre-wrap select-all leading-relaxed"></pre>
          </div>
        </div>

        <!-- ================= TAB 3: SETUP GUIDE ================= -->
        <div id="tabGuideContent" class="hidden space-y-4 text-xs">
          <div class="p-4 rounded-xl bg-indigo-500/10 border border-indigo-500/20 text-indigo-200 space-y-2">
            <h4 class="font-bold text-sm flex items-center gap-2">
              <i data-lucide="sparkles" class="w-4 h-4 text-indigo-400"></i> How GitHub Profile READMEs Work
            </h4>
            <p>GitHub automatically renders a README.md file located at the root of a public repository with a name matching your GitHub username.</p>
          </div>
          <ol class="space-y-3 list-decimal list-inside text-slate-300">
            <li class="p-3 rounded-lg bg-slate-950 border border-slate-800">
              <strong class="text-white">Create a Special Repository:</strong>
              <p class="mt-1 text-slate-400">Go to <a href="https://github.com/new" target="_blank" class="text-indigo-400 underline">github.com/new</a> and name the repository exactly matching your username: <code class="text-emerald-400 font-mono">aryananilagrawal-source</code>.</p>
            </li>
            <li class="p-3 rounded-lg bg-slate-950 border border-slate-800">
              <strong class="text-white">Ensure it is Public:</strong>
              <p class="mt-1 text-slate-400">Check the box to make the repo <strong>Public</strong> and check <strong>Add a README file</strong>.</p>
            </li>
            <li class="p-3 rounded-lg bg-slate-950 border border-slate-800">
              <strong class="text-white">Paste generated Markdown:</strong>
              <p class="mt-1 text-slate-400">Open the README.md file in edit mode, copy the code from the <strong>Markdown Code</strong> tab above, paste it, and commit changes.</p>
            </li>
          </ol>
        </div>

      </div>
    </section>

    <!-- RIGHT PANEL: DYNAMIC LIVE PREVIEW (7 cols) -->
    <section class="lg:col-span-7 bg-slate-950 p-4 sm:p-8 overflow-y-auto relative flex flex-col justify-start">

      <!-- Background Matrix / Grid Effects -->
      <canvas id="matrixCanvas"></canvas>
      <div class="absolute inset-0 bg-[radial-gradient(#3b82f6_1px,transparent_1px)] [background-size:24px_24px] opacity-10 pointer-events-none"></div>

      <!-- Preview Device Header Bar -->
      <div class="w-full max-w-3xl mx-auto mb-4 flex items-center justify-between text-xs text-slate-400 border-b border-slate-800 pb-3 relative z-10">
        <div class="flex items-center gap-2">
          <span class="w-3 h-3 rounded-full bg-red-500/80 inline-block"></span>
          <span class="w-3 h-3 rounded-full bg-yellow-500/80 inline-block"></span>
          <span class="w-3 h-3 rounded-full bg-green-500/80 inline-block"></span>
          <span class="ml-2 font-mono text-[11px] text-slate-400">github.com/<span id="previewHeaderUser">aryananilagrawal-source</span></span>
        </div>
        <div class="flex items-center gap-2">
          <span class="flex items-center gap-1 text-[11px] text-emerald-400 font-medium bg-emerald-500/10 px-2 py-0.5 rounded-full border border-emerald-500/20">
            <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span> Live Render
          </span>
        </div>
      </div>

      <!-- README PREVIEW CONTAINER CANVAS -->
      <div id="readmePreviewContainer" class="w-full max-w-3xl mx-auto glass-card rounded-2xl p-6 sm:p-10 shadow-2xl relative z-10 border border-slate-800 space-y-8 transition-all">

        <!-- TOP CAPSULE / WAVE HEADER -->
        <div id="previewWaveContainer" class="w-full overflow-hidden rounded-xl">
          <img id="previewWaveImg" src="https://capsule-render.vercel.app/api?type=waving&color=0:7aa2f7,100:bb9af7&height=180§ion=header&text=Hi%20there,%20I'm%20Aryan%20Agrawal%20👋&fontSize=32&fontAlign=50&fontAlignY=38&animation=twinkling&stroke=ffffff&strokeWidth=0" alt="Capsule Header" class="w-full object-cover rounded-xl" />
        </div>

        <!-- TYPING ANIMATION TITLE -->
        <div id="previewTypingContainer" class="text-center space-y-2">
          <img id="previewTypingImg" src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&duration=3000&pause=1000&color=7AA2F7¢er=true&vCenter=true&width=500&lines=B.Tech+CSE+(AI+%26+ML)+%40+SRM;Full+Stack+%26+Systems+Developer;Distributed+Systems+%26+Multithreading;SIH+Finalist+%26+Hackathon+Enthusiast" alt="Typing Title" class="mx-auto max-w-full" />
        </div>

        <!-- INTRO BIO CARD -->
        <div class="glass-card p-5 rounded-xl border border-slate-800 space-y-3 relative overflow-hidden group">
          <div class="absolute -right-10 -bottom-10 w-32 h-32 bg-indigo-500/10 rounded-full blur-2xl group-hover:bg-indigo-500/20 transition"></div>
          <h2 class="text-sm font-bold text-indigo-400 uppercase tracking-widest flex items-center gap-2">
            <i data-lucide="terminal" class="w-4 h-4"></i> About Me
          </h2>
          <p id="previewBio" class="text-slate-300 text-sm leading-relaxed font-sans">
            Passionate about Software Engineering, Multithreaded Systems, Operating Systems, and high-performance Data Structures & Algorithms.
          </p>
          <div class="flex flex-wrap gap-2 pt-2 text-xs text-slate-400 font-mono">
            <span class="flex items-center gap-1"><i data-lucide="graduation-cap" class="w-3.5 h-3.5 text-indigo-400"></i> <span id="previewEdu">SRM Institute of Science and Technology</span></span>
          </div>
        </div>

        <!-- TECH STACK BADGES SECTION -->
        <div class="space-y-3">
          <h2 class="text-sm font-bold text-indigo-400 uppercase tracking-widest flex items-center gap-2">
            <i data-lucide="code" class="w-4 h-4"></i> Technical Expertise & Stack
          </h2>
          <div id="previewBadgesContainer" class="flex flex-wrap gap-2">
            <!-- Badges render here dynamically -->
          </div>
        </div>

        <!-- FEATURED PROJECTS SECTION -->
        <div class="space-y-4">
          <h2 class="text-sm font-bold text-indigo-400 uppercase tracking-widest flex items-center gap-2">
            <i data-lucide="rocket" class="w-4 h-4"></i> Featured Projects
          </h2>
          <div id="previewProjectsGrid" class="grid grid-cols-1 gap-3">
            <!-- Project cards render dynamically -->
          </div>
        </div>

        <!-- GITHUB STATS & METRICS WIDGETS -->
        <div id="previewStatsSection" class="space-y-4 pt-2">
          <h2 class="text-sm font-bold text-indigo-400 uppercase tracking-widest flex items-center gap-2">
            <i data-lucide="bar-chart-2" class="w-4 h-4"></i> GitHub Analytics & Metrics
          </h2>
          <div class="grid grid-cols-1 md:grid-cols-2 gap-3">
            <!-- Stats Card -->
            <div id="previewStatsCard" class="overflow-hidden rounded-xl bg-slate-900/80 border border-slate-800 p-2 flex justify-center items-center">
              <img id="imgGithubStats" src="https://github-readme-stats.vercel.app/api?username=aryananilagrawal-source&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="GitHub Stats" class="w-full object-contain" />
            </div>
            <!-- Top Langs Card -->
            <div id="previewTopLangsCard" class="overflow-hidden rounded-xl bg-slate-900/80 border border-slate-800 p-2 flex justify-center items-center">
              <img id="imgTopLangs" src="https://github-readme-stats.vercel.app/api/top-langs/?username=aryananilagrawal-source&layout=compact&theme=tokyonight&hide_border=true&bg_color=0d1117" alt="Top Languages" class="w-full object-contain" />
            </div>
          </div>
          <!-- Streak Card -->
          <div id="previewStreakCard" class="overflow-hidden rounded-xl bg-slate-900/80 border border-slate-800 p-2 flex justify-center items-center">
            <img id="imgStreak" src="https://github-readme-streak-stats.herokuapp.com/?user=aryananilagrawal-source&theme=tokyonight&hide_border=true&background=0d1117" alt="Streak Stats" class="w-full object-contain" />
          </div>
        </div>

        <!-- VISITOR COUNTER & FOOTER BADGES -->
        <div class="pt-4 border-t border-slate-800/80 flex flex-wrap items-center justify-between gap-4 text-xs text-slate-400">
          <div id="previewVisitorContainer" class="flex items-center gap-2">
            <span class="text-slate-400 text-xs">Profile Views:</span>
            <img id="imgVisitorCounter" src="https://komarev.com/ghpvc/?username=aryananilagrawal-source&color=7aa2f7&style=flat-square" alt="Visitor Counter" />
          </div>
          <div id="previewSocialsContainer" class="flex items-center gap-2">
            <!-- Social Buttons render here -->
          </div>
        </div>

      </div>
    </section>
  </main>

  <!-- JAVASCRIPT LOGIC & DYNAMIC GENERATOR -->
  <script>
    document.addEventListener("DOMContentLoaded", () => {
      lucide.createIcons();

      const themes = {
        tokyonight: {
          name: "Tokyo Night",
          statsTheme: "tokyonight",
          bg: "0d1117",
          primary: "7aa2f7",
          secondary: "bb9af7",
          waveGradient: "0:7aa2f7,100:bb9af7",
        },
        cyberpunk: {
          name: "Cyberpunk Neon",
          statsTheme: "synthwave",
          bg: "0d0f18",
          primary: "00f0ff",
          secondary: "ff0055",
          waveGradient: "0:00f0ff,100:ff0055",
        },
        dracula: {
          name: "Dracula",
          statsTheme: "dracula",
          bg: "282a36",
          primary: "bd93f9",
          secondary: "ff79c6",
          waveGradient: "0:bd93f9,100:ff79c6",
        },
        onedark: {
          name: "One Dark",
          statsTheme: "onedark",
          bg: "282c34",
          primary: "61afef",
          secondary: "e06c75",
          waveGradient: "0:61afef,100:e06c75",
        },
        sunset: {
          name: "Sunset Glow",
          statsTheme: "sunset-orange",
          bg: "1e1b18",
          primary: "ff7e5f",
          secondary: "feb47b",
          waveGradient: "0:ff7e5f,100:feb47b",
        },
        matrix: {
          name: "Hacker Green",
          statsTheme: "chartreuse-dark",
          bg: "05100a",
          primary: "00ff66",
          secondary: "00b341",
          waveGradient: "0:00ff66,100:00b341",
        },
      };

      const availableSkills = [
        { name: "C", logo: "c", color: "00599C", active: true },
        { name: "C++", logo: "cplusplus", color: "00599C", active: true },
        { name: "Java", logo: "openjdk", color: "ED8B00", active: true },
        { name: "Python", logo: "python", color: "3776AB", active: true },
        { name: "JavaScript", logo: "javascript", color: "F7DF1E", logoColor: "black", active: true },
        { name: "Node.js", logo: "nodedotjs", color: "339933", active: true },
        { name: "HTML5", logo: "html5", color: "E34F26", active: true },
        { name: "CSS3", logo: "css3", color: "1572B6", active: true },
        { name: "TailwindCSS", logo: "tailwindcss", color: "38B2AC", active: false },
        { name: "MySQL", logo: "mysql", color: "4479A1", active: true },
        { name: "Git", logo: "git", color: "F05032", active: true },
        { name: "GitHub", logo: "github", color: "181717", active: true },
        { name: "Linux", logo: "linux", color: "FCC624", logoColor: "black", active: false },
        { name: "React", logo: "react", color: "61DAFB", logoColor: "black", active: false },
      ];

      let currentThemeKey = "tokyonight";

      const inputs = {
        name: document.getElementById("inputName"),
        githubUser: document.getElementById("inputGithubUser"),
        edu: document.getElementById("inputEdu"),
        bio: document.getElementById("inputBio"),
        linkedin: document.getElementById("inputLinkedin"),
        email: document.getElementById("inputEmail"),
        p1Title: document.getElementById("p1Title"),
        p1Tags: document.getElementById("p1Tags"),
        p1Desc: document.getElementById("p1Desc"),
        p2Title: document.getElementById("p2Title"),
        p2Tags: document.getElementById("p2Tags"),
        p2Desc: document.getElementById("p2Desc"),
        p3Title: document.getElementById("p3Title"),
        p3Tags: document.getElementById("p3Tags"),
        p3Desc: document.getElementById("p3Desc"),
      };

      const toggles = {
        typing: document.getElementById("toggleTypingHeader"),
        wave: document.getElementById("toggleWaveBanner"),
        stats: document.getElementById("toggleGithubStats"),
        langs: document.getElementById("toggleTopLangs"),
        streak: document.getElementById("toggleStreak"),
        visitor: document.getElementById("toggleVisitorCounter"),
        glow: document.getElementById("toggleBadgeGlow"),
        matrix: document.getElementById("toggleMatrixBg"),
      };

      // Tab Switching
      const tabs = [
        { btn: document.getElementById("tabBuilderBtn"), content: document.getElementById("tabBuilderContent") },
        { btn: document.getElementById("tabCodeBtn"), content: document.getElementById("tabCodeContent") },
        { btn: document.getElementById("tabGuideBtn"), content: document.getElementById("tabGuideContent") },
      ];

      tabs.forEach((tab) => {
        tab.btn.addEventListener("click", () => {
          tabs.forEach((t) => {
            t.btn.classList.remove("bg-indigo-600/20", "text-indigo-400", "border", "border-indigo-500/30", "font-semibold");
            t.btn.classList.add("hover:bg-slate-800/60", "text-slate-400");
            t.content.classList.add("hidden");
          });
          tab.btn.classList.add("bg-indigo-600/20", "text-indigo-400", "border", "border-indigo-500/30", "font-semibold");
          tab.btn.classList.remove("hover:bg-slate-800/60", "text-slate-400");
          tab.content.classList.remove("hidden");
        });
      });

      // Tech Stack Renderer
      const techStackContainer = document.getElementById("techStackContainer");

      function renderSkillSelectors() {
        techStackContainer.innerHTML = "";
        availableSkills.forEach((skill, index) => {
          const btn = document.createElement("button");
          btn.type = "button";
          btn.className = `px-2.5 py-1 rounded-md text-xs font-mono transition border ${
            skill.active
              ? "bg-indigo-600/20 border-indigo-500 text-indigo-300 font-semibold"
              : "bg-slate-900 border-slate-800 text-slate-500 hover:border-slate-700"
          }`;
          btn.textContent = skill.name;
          btn.addEventListener("click", () => {
            availableSkills[index].active = !availableSkills[index].active;
            renderSkillSelectors();
            updateAll();
          });
          techStackContainer.appendChild(btn);
        });
      }

      // Theme Selection
      const themeButtons = document.querySelectorAll(".theme-option");
      themeButtons.forEach((btn) => {
        btn.addEventListener("click", () => {
          themeButtons.forEach((b) => b.classList.remove("border-indigo-500/50", "ring-1", "ring-indigo-500/40"));
          btn.classList.add("border-indigo-500/50", "ring-1", "ring-indigo-500/40");
          currentThemeKey = btn.dataset.theme;
          document.getElementById("currentThemeBadge").textContent = themes[currentThemeKey].name;
          updateAll();
        });
      });

      // Core Update & Markdown Compiler
      function updateAll() {
        const theme = themes[currentThemeKey];
        const name = inputs.name.value.trim() || "Aryan Agrawal";
        const user = inputs.githubUser.value.trim() || "aryananilagrawal-source";
        const edu = inputs.edu.value.trim();
        const bio = inputs.bio.value.trim();
        const linkedin = inputs.linkedin.value.trim();
        const email = inputs.email.value.trim();

        document.getElementById("previewHeaderUser").textContent = user;
        document.getElementById("previewBio").textContent = bio;
        document.getElementById("previewEdu").textContent = edu;

        const encodedName = encodeURIComponent(`Hi there, I'm ${name} 👋`);
        const waveUrl = `https://capsule-render.vercel.app/api?type=waving&color=${theme.waveGradient}&height=180§ion=header&text=${encodedName}&fontSize=32&fontAlign=50&fontAlignY=38&animation=twinkling&fontColor=ffffff`;
        const typingLines = [
          encodeURIComponent(edu || "B.Tech CSE (AI & ML) @ SRM"),
          encodeURIComponent("Software Engineering & Systems Developer"),
          encodeURIComponent("Data Structures, Algorithms & Multithreading"),
          encodeURIComponent("Building Scalable Open-Source Solutions"),
        ].join(";");
        const typingUrl = `https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&duration=3000&pause=1000&color=${theme.primary}¢er=true&vCenter=true&width=550&lines=${typingLines}`;
        const statsUrl = `https://github-readme-stats.vercel.app/api?username=${user}&show_icons=true&theme=${theme.statsTheme}&hide_border=true&bg_color=${theme.bg}`;
        const langsUrl = `https://github-readme-stats.vercel.app/api/top-langs/?username=${user}&layout=compact&theme=${theme.statsTheme}&hide_border=true&bg_color=${theme.bg}`;
        const streakUrl = `https://github-readme-streak-stats.herokuapp.com/?user=${user}&theme=${theme.statsTheme}&hide_border=true&background=${theme.bg}`;
        const visitorUrl = `https://komarev.com/ghpvc/?username=${user}&color=${theme.primary}&style=flat-square`;

        toggleVisibility("previewWaveContainer", toggles.wave.checked);
        document.getElementById("previewWaveImg").src = waveUrl;

        toggleVisibility("previewTypingContainer", toggles.typing.checked);
        document.getElementById("previewTypingImg").src = typingUrl;

        toggleVisibility("previewStatsCard", toggles.stats.checked);
        document.getElementById("imgGithubStats").src = statsUrl;

        toggleVisibility("previewTopLangsCard", toggles.langs.checked);
        document.getElementById("imgTopLangs").src = langsUrl;

        toggleVisibility("previewStreakCard", toggles.streak.checked);
        document.getElementById("imgStreak").src = streakUrl;

        const anyStatsActive = toggles.stats.checked || toggles.langs.checked || toggles.streak.checked;
        toggleVisibility("previewStatsSection", anyStatsActive);

        toggleVisibility("previewVisitorContainer", toggles.visitor.checked);
        document.getElementById("imgVisitorCounter").src = visitorUrl;

        document.getElementById("matrixCanvas").style.display = toggles.matrix.checked ? "block" : "none";

        // Badges
        const badgesContainer = document.getElementById("previewBadgesContainer");
        badgesContainer.innerHTML = "";
        const activeSkills = availableSkills.filter((s) => s.active);
        const badgeMarkdownList = [];

        activeSkills.forEach((s) => {
          const logoColor = s.logoColor || "white";
          const badgeUrl = `https://img.shields.io/badge/${encodeURIComponent(s.name)}-${s.color}?style=for-the-badge&logo=${s.logo}&logoColor=${logoColor}`;
          const img = document.createElement("img");
          img.src = badgeUrl;
          img.alt = s.name;
          img.className = `h-7 rounded ${toggles.glow.checked ? "badge-shiny shadow-md" : ""}`;
          badgesContainer.appendChild(img);
          badgeMarkdownList.push(`![${s.name}](${badgeUrl})`);
        });

        // Projects
        const projectsData = [
          { title: inputs.p1Title.value, tags: inputs.p1Tags.value, desc: inputs.p1Desc.value },
          { title: inputs.p2Title.value, tags: inputs.p2Tags.value, desc: inputs.p2Desc.value },
          { title: inputs.p3Title.value, tags: inputs.p3Tags.value, desc: inputs.p3Desc.value },
        ].filter((p) => p.title.trim() !== "");

        const projectsGrid = document.getElementById("previewProjectsGrid");
        projectsGrid.innerHTML = "";

        projectsData.forEach((proj) => {
          const card = document.createElement("div");
          card.className = "p-4 rounded-xl bg-slate-900/70 border border-slate-800 glass-card-hover space-y-1.5";
          card.innerHTML = `
            <div class="flex items-center justify-between gap-2">
              <h3 class="font-bold text-sm text-white flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-indigo-400"></span>${escapeHtml(proj.title)}
              </h3>
              <span class="text-[11px] font-mono text-indigo-300 bg-indigo-500/10 px-2 py-0.5 rounded border border-indigo-500/20">${escapeHtml(proj.tags)}</span>
            </div>
            <p class="text-xs text-slate-400 leading-relaxed">${escapeHtml(proj.desc)}</p>
          `;
          projectsGrid.appendChild(card);
        });

        // Socials
        const socialsContainer = document.getElementById("previewSocialsContainer");
        socialsContainer.innerHTML = "";
        const socialMarkdownList = [];

        if (linkedin) {
          const liBadge = `https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white`;
          socialsContainer.innerHTML += `<a href="${escapeHtml(linkedin)}" target="_blank"><img src="${liBadge}" class="h-6 rounded" alt="LinkedIn"/></a>`;
          socialMarkdownList.push(`[![LinkedIn](${liBadge})](${linkedin})`);
        }
        if (email) {
          const mailBadge = `https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white`;
          socialsContainer.innerHTML += `<a href="mailto:${escapeHtml(email)}"><img src="${mailBadge}" class="h-6 rounded" alt="Email"/></a>`;
          socialMarkdownList.push(`[![Email](${mailBadge})](mailto:${email})`);
        }

        // Markdown Output
        let md = "";

        if (toggles.wave.checked) {
          md += `<div align="center">\n  <img src="${waveUrl}" width="100%" />\n</div>\n\n`;
        } else {
          md += `<h1 align="center">Hi there, I'm ${name} 👋</h1>\n\n`;
        }

        if (toggles.typing.checked) {
          md += `<div align="center">\n  <a href="https://git.io/typing-svg">\n    <img src="${typingUrl}" alt="Typing SVG" />\n  </a>\n</div>\n\n`;
        }

        md += `### 👨‍💻 About Me\n\n`;
        md += `${bio}\n\n`;
        if (edu) md += `- 🎓 **Education:** ${edu}\n`;
        if (email) md += `- 📫 **Reach me at:** [${email}](mailto:${email})\n`;
        md += `\n---\n\n`;

        if (badgeMarkdownList.length > 0) {
          md += `### 🛠️ Tech Stack & Tools\n\n`;
          md += `<p align="left">\n  ${badgeMarkdownList.join("\n  ")}\n</p>\n\n---\n\n`;
        }

        if (projectsData.length > 0) {
          md += `### 🚀 Featured Projects\n\n`;
          projectsData.forEach((p) => {
            md += `- **${p.title}** — *${p.tags}*\n  > ${p.desc}\n\n`;
          });
          md += `---\n\n`;
        }

        if (anyStatsActive) {
          md += `### 📊 GitHub Analytics\n\n<div align="center">\n`;
          if (toggles.stats.checked) {
            md += `  <img height="180em" src="${statsUrl}" />\n`;
          }
          if (toggles.langs.checked) {
            md += `  <img height="180em" src="${langsUrl}" />\n`;
          }
          if (toggles.streak.checked) {
            md += `  <br/>\n  <img src="${streakUrl}" />\n`;
          }
          md += `</div>\n\n---\n\n`;
        }

        md += `<div align="center">\n\n`;
        if (socialMarkdownList.length > 0) {
          md += `${socialMarkdownList.join(" ")}\n\n`;
        }
        if (toggles.visitor.checked) {
          md += `![Profile Views](${visitorUrl})\n`;
        }
        md += `</div>\n`;

        document.getElementById("rawMarkdownCode").textContent = md;
      }

      function toggleVisibility(elementId, isVisible) {
        const el = document.getElementById(elementId);
        if (el) el.style.display = isVisible ? "" : "none";
      }

      function escapeHtml(str) {
        return str.replace(/[&<>"']/g, (m) => ({
          "&": "&",
          "<": "<",
          ">": ">",
          '"': """,
          "'": "'",
        }[m]));
      }

      Object.values(inputs).forEach((el) => el.addEventListener("input", updateAll));
      Object.values(toggles).forEach((el) => el.addEventListener("change", updateAll));

      document.getElementById("copyMarkdownBtn").addEventListener("click", () => {
        const code = document.getElementById("rawMarkdownCode").textContent;
        navigator.clipboard.writeText(code).then(() => {
          const btnText = document.getElementById("copyBtnText");
          btnText.textContent = "Copied!";
          setTimeout(() => (btnText.textContent = "Copy README Code"), 2000);
        });
      });

      document.getElementById("downloadMarkdownBtn").addEventListener("click", () => {
        const code = document.getElementById("rawMarkdownCode").textContent;
        const blob = new Blob([code], { type: "text/markdown;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = "README.md";
        a.click();
        URL.revokeObjectURL(url);
      });

      document.getElementById("resetDefaultsBtn").addEventListener("click", () => {
        location.reload();
      });

      // Matrix Background Effect
      const canvas = document.getElementById("matrixCanvas");
      const ctx = canvas.getContext("2d");
      const fontSize = 14;
      let columns = 1;
      let drops = [];

      function resizeCanvas() {
        canvas.width = canvas.parentElement.clientWidth;
        canvas.height = canvas.parentElement.clientHeight;
        columns = Math.max(1, Math.floor(canvas.width / fontSize));
        drops = Array(columns).fill(1);
      }
      window.addEventListener("resize", resizeCanvas);
      resizeCanvas();

      const chars = "01アイウエオカキクケコサシスセソタチツテト";

      setInterval(() => {
        if (!toggles.matrix.checked) return;
        ctx.fillStyle = "rgba(2, 6, 23, 0.08)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.fillStyle = `#${themes[currentThemeKey].primary}`;
        ctx.font = `${fontSize}px JetBrains Mono`;

        for (let i = 0; i < drops.length; i++) {
          const text = chars[Math.floor(Math.random() * chars.length)];
          ctx.fillText(text, i * fontSize, drops[i] * fontSize);
          if (drops[i] * fontSize > canvas.height && Math.random() > 0.975) {
            drops[i] = 0;
          }
          drops[i]++;
        }
      }, 50);

      renderSkillSelectors();
      updateAll();
    });
  </script>
</body>
</html>
