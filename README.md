# runing-game
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Cyber Stride 100 — Neon Runner</title>
    <!-- Load Google Fonts: Orbitron for futuristic display & Inter for clean UI -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&family=Orbitron:wght@600;800;900&display=swap" rel="stylesheet">
    <style>
        /* ==========================================================================
           CSS VARIABLES & THEME DEFINITIONS
           ========================================================================== */
        :root {
            --bg-dark: #060814;
            --panel-bg: rgba(12, 17, 38, 0.85);
            --panel-border: rgba(0, 243, 255, 0.35);
            --accent-primary: #00f3ff;
            --accent-secondary: #ff007f;
            --accent-gold: #ffd700;
            --text-main: #f0f4ff;
            --text-muted: #8a99c4;
            --font-display: 'Orbitron', sans-serif;
            --font-ui: 'Inter', sans-serif;
        }

        /* ==========================================================================
           GLOBAL RESET & BASE LAYOUT
           ========================================================================== */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: var(--bg-dark);
            color: var(--text-main);
            font-family: var(--font-ui);
        }

        /* ==========================================================================
           GAME CONTAINER & RESPONSIVE CANVAS
           ========================================================================== */
        #game-wrapper {
            position: relative;
            width: 100vw;
            height: 100vh;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            overflow: hidden;
            background: radial-gradient(circle at center, #111836 0%, #050711 100%);
        }

        canvas#gameCanvas {
            display: block;
            width: 100%;
            height: 100%;
            touch-action: none;
        }

        /* ==========================================================================
           HEADS-UP DISPLAY (HUD)
           ========================================================================== */
        #hud {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            padding: 14px 20px;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            pointer-events: none;
            z-index: 10;
        }

        .hud-group {
            display: flex;
            align-items: center;
            gap: 12px;
            pointer-events: auto;
        }

        .hud-card {
            background: var(--panel-bg);
            backdrop-filter: blur(10px);
            -webkit-backdrop-filter: blur(10px);
            border: 1px solid var(--panel-border);
            border-radius: 14px;
            padding: 8px 16px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.45), inset 0 0 12px rgba(0, 243, 255, 0.08);
            display: flex;
            flex-direction: column;
            min-width: 95px;
        }

        .hud-label {
            font-size: 0.68rem;
            text-transform: uppercase;
            letter-spacing: 1.2px;
            color: var(--text-muted);
            font-weight: 700;
        }

        .hud-value {
            font-family: var(--font-display);
            font-size: 1.15rem;
            font-weight: 800;
            color: var(--accent-primary);
            text-shadow: 0 0 10px rgba(0, 243, 255, 0.5);
        }

        .hud-value.gold {
            color: var(--accent-gold);
            text-shadow: 0 0 10px rgba(255, 215, 0, 0.5);
        }

        /* Level Progress Bar inside HUD */
        #level-progress-wrapper {
            flex: 1;
            max-width: 340px;
            min-width: 180px;
            background: var(--panel-bg);
            backdrop-filter: blur(10px);
            border: 1px solid var(--panel-border);
            border-radius: 14px;
            padding: 8px 14px;
            pointer-events: none;
        }

        .progress-header {
            display: flex;
            justify-content: space-between;
            font-size: 0.72rem;
            font-weight: 700;
            margin-bottom: 5px;
            letter-spacing: 0.5px;
        }

        .progress-track {
            width: 100%;
            height: 8px;
            background: rgba(255, 255, 255, 0.1);
            border-radius: 999px;
            overflow: hidden;
        }

        #progress-fill {
            width: 0%;
            height: 100%;
            background: linear-gradient(90deg, var(--accent-primary), var(--accent-secondary));
            border-radius: 999px;
            box-shadow: 0 0 10px var(--accent-primary);
            transition: width 0.2s ease-out;
        }

        /* Icon Buttons (Audio & Pause) */
        .icon-btn {
            width: 44px;
            height: 44px;
            border-radius: 12px;
            background: var(--panel-bg);
            border: 1px solid var(--panel-border);
            color: var(--text-main);
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
        }

        .icon-btn:hover {
            border-color: var(--accent-primary);
            transform: translateY(-2px);
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.35);
        }

        .icon-btn:active {
            transform: scale(0.94);
        }

        /* ==========================================================================
           FLOATING BANNER NOTIFICATIONS (LEVEL UP / COMBO / TASK)
           ========================================================================== */
        #banner-container {
            position: absolute;
            top: 22%;
            left: 50%;
            transform: translate(-50%, -50%);
            pointer-events: none;
            z-index: 15;
            text-align: center;
            width: 90%;
        }

        .level-banner {
            font-family: var(--font-display);
            font-size: clamp(1.8rem, 5vw, 3.2rem);
            font-weight: 900;
            letter-spacing: 3px;
            text-transform: uppercase;
            background: linear-gradient(90deg, #00f3ff, #ffffff, #ff007f);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 0 18px rgba(0, 243, 255, 0.7));
            opacity: 0;
            transform: scale(0.7) translateY(15px);
            transition: all 0.45s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .level-banner.show {
            opacity: 1;
            transform: scale(1) translateY(0);
        }

        .level-subbanner {
            font-size: 0.95rem;
            font-weight: 600;
            color: var(--accent-gold);
            letter-spacing: 1.5px;
            margin-top: 4px;
            opacity: 0;
            transition: opacity 0.4s ease 0.1s;
        }

        .level-banner.show + .level-subbanner {
            opacity: 1;
        }

        /* ==========================================================================
           ON-SCREEN TOUCH / MOBILE CONTROLS (OUTSIDE MAIN PLAY AREA)
           ========================================================================== */
        #onscreen-controls {
            position: absolute;
            bottom: 18px;
            left: 50%;
            transform: translateX(-50%);
            display: flex;
            gap: 14px;
            z-index: 12;
            padding: 8px 14px;
            border-radius: 20px;
            background: rgba(10, 14, 30, 0.55);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(255, 255, 255, 0.12);
        }

        .ctrl-btn {
            width: 56px;
            height: 56px;
            border-radius: 16px;
            border: 1px solid rgba(0, 243, 255, 0.4);
            background: linear-gradient(145deg, rgba(22, 32, 68, 0.9), rgba(10, 15, 35, 0.95));
            color: #fff;
            font-family: var(--font-display);
            font-size: 1.25rem;
            font-weight: 800;
            display: flex;
            align-items: center;
            justify-content: center;
            cursor: pointer;
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.5), inset 0 1px 1px rgba(255, 255, 255, 0.2);
            transition: transform 0.1s ease, box-shadow 0.15s ease, border-color 0.15s ease;
        }

        .ctrl-btn:active, .ctrl-btn.pressed {
            transform: scale(0.9);
            border-color: var(--accent-secondary);
            box-shadow: 0 0 18px rgba(255, 0, 127, 0.6);
        }

        /* ==========================================================================
           MODAL OVERLAYS (START MENU, LEVEL SELECT, CUSTOMIZER, PAUSE, GAME OVER)
           ========================================================================== */
        .overlay {
            position: absolute;
            inset: 0;
            background: rgba(5, 8, 20, 0.82);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            z-index: 30;
            opacity: 1;
            transition: opacity 0.3s ease;
        }

        .overlay.hidden {
            opacity: 0;
            pointer-events: none;
        }

        .modal-card {
            width: 100%;
            max-width: 540px;
            max-height: 90vh;
            overflow-y: auto;
            background: linear-gradient(165deg, rgba(18, 25, 56, 0.95) 0%, rgba(9, 13, 30, 0.98) 100%);
            border: 1px solid rgba(0, 243, 255, 0.4);
            border-radius: 24px;
            padding: 28px 24px;
            box-shadow: 0 24px 60px rgba(0, 0, 0, 0.75), 0 0 40px rgba(0, 243, 255, 0.15);
            text-align: center;
            animation: modalPop 0.35s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        @keyframes modalPop {
            0% { transform: scale(0.9) translateY(20px); opacity: 0; }
            100% { transform: scale(1) translateY(0); opacity: 1; }
        }

        .game-title {
            font-family: var(--font-display);
            font-size: clamp(1.9rem, 5vw, 2.7rem);
            font-weight: 900;
            letter-spacing: 2px;
            line-height: 1.1;
            background: linear-gradient(135deg, #00f3ff 0%, #ffffff 50%, #ff007f 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 8px;
        }

        .game-subtitle {
            color: var(--text-muted);
            font-size: 0.95rem;
            margin-bottom: 22px;
            line-height: 1.5;
        }

        /* Primary & Secondary Action Buttons */
        .btn-stack {
            display: flex;
            flex-direction: column;
            gap: 12px;
            margin-top: 16px;
        }

        .btn-row {
            display: flex;
            gap: 12px;
            justify-content: center;
            flex-wrap: wrap;
        }

        .btn {
            padding: 14px 24px;
            border-radius: 14px;
            border: none;
            font-family: var(--font-display);
            font-size: 0.95rem;
            font-weight: 800;
            letter-spacing: 1.2px;
            text-transform: uppercase;
            cursor: pointer;
            transition: all 0.2s ease;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
        }

        .btn-primary {
            background: linear-gradient(135deg, #00f3ff 0%, #0099ff 100%);
            color: #040814;
            box-shadow: 0 8px 25px rgba(0, 243, 255, 0.4);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 30px rgba(0, 243, 255, 0.6);
        }

        .btn-secondary {
            background: rgba(255, 255, 255, 0.08);
            color: var(--text-main);
            border: 1px solid rgba(255, 255, 255, 0.2);
        }

        .btn-secondary:hover {
            background: rgba(255, 255, 255, 0.14);
            border-color: var(--accent-primary);
            transform: translateY(-2px);
        }

        .btn-danger {
            background: linear-gradient(135deg, #ff007f 0%, #cc0052 100%);
            color: #ffffff;
            box-shadow: 0 8px 25px rgba(255, 0, 127, 0.35);
        }

        /* ==========================================================================
           LEVEL SELECT GRID (1 TO 100 STRICT CAP)
           ========================================================================== */
        .level-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(54px, 1fr));
            gap: 8px;
            max-height: 300px;
            overflow-y: auto;
            padding: 10px;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 16px;
            border: 1px solid rgba(255, 255, 255, 0.08);
            margin: 14px 0;
        }

        .lvl-cell {
            aspect-ratio: 1;
            border-radius: 10px;
            font-family: var(--font-display);
            font-size: 0.85rem;
            font-weight: 700;
            border: 1px solid rgba(0, 243, 255, 0.3);
            background: rgba(16, 24, 52, 0.9);
            color: var(--text-main);
            cursor: pointer;
            transition: all 0.15s ease;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .lvl-cell:hover:not(.locked) {
            background: var(--accent-primary);
            color: #050814;
            transform: scale(1.08);
        }

        .lvl-cell.active {
            border-color: var(--accent-gold);
            box-shadow: 0 0 12px rgba(255, 215, 0, 0.5);
            color: var(--accent-gold);
        }

        .lvl-cell.locked {
            opacity: 0.35;
            cursor: not-allowed;
            border-color: rgba(255, 255, 255, 0.1);
        }

        /* ==========================================================================
           CHARACTER & THEME CUSTOMIZER ("NORMAL EDITING")
           ========================================================================== */
        .custom-section {
            text-align: left;
            margin-bottom: 16px;
            background: rgba(0, 0, 0, 0.25);
            padding: 14px;
            border-radius: 14px;
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .custom-title {
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: var(--accent-primary);
            font-weight: 700;
            margin-bottom: 10px;
        }

        .swatch-row {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
        }

        .swatch-btn {
            flex: 1;
            min-width: 90px;
            padding: 10px;
            border-radius: 10px;
            border: 2px solid rgba(255, 255, 255, 0.15);
            background: rgba(255, 255, 255, 0.05);
            color: #fff;
            font-size: 0.8rem;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            transition: all 0.2s ease;
        }

        .swatch-btn.selected {
            border-color: var(--accent-primary);
            background: rgba(0, 243, 255, 0.15);
            box-shadow: 0 0 12px rgba(0, 243, 255, 0.3);
        }

        .color-dot {
            width: 14px;
            height: 14px;
            border-radius: 50%;
            display: inline-block;
        }

        /* Controls Legend */
        .controls-hint {
            display: flex;
            justify-content: center;
            gap: 16px;
            flex-wrap: wrap;
            font-size: 0.78rem;
            color: var(--text-muted);
            margin-top: 16px;
            padding-top: 14px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
        }

        .key-badge {
            background: rgba(255, 255, 255, 0.1);
            padding: 2px 7px;
            border-radius: 6px;
            color: #fff;
            font-weight: 600;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 6px;
        }
        ::-webkit-scrollbar-track {
            background: rgba(0, 0, 0, 0.2);
        }
        ::-webkit-scrollbar-thumb {
            background: rgba(0, 243, 255, 0.4);
            border-radius: 999px;
        }

        @media (max-width: 600px) {
            #hud {
                padding: 10px 12px;
            }
            .hud-card {
                padding: 6px 10px;
                min-width: 75px;
            }
            .hud-value {
                font-size: 0.95rem;
            }
            .ctrl-btn {
                width: 50px;
                height: 50px;
            }
        }
    </style>
</head>
<body>

<div id="game-wrapper">
    <!-- Main 2.5D/3D Perspective Game Canvas -->
    <canvas id="gameCanvas"></canvas>

    <!-- Heads-Up Display (HUD) -->
    <div id="hud">
        <div class="hud-group">
            <div class="hud-card">
                <span class="hud-label">Level</span>
                <span class="hud-value gold" id="hud-level">1 / 100</span>
            </div>
            <div class="hud-card">
                <span class="hud-label">Score</span>
                <span class="hud-value" id="hud-score">0</span>
            </div>
        </div>

        <!-- Level Task Progress Bar -->
        <div id="level-progress-wrapper">
            <div class="progress-header">
                <span id="task-label">CLEAR OBSTACLES: 0 / 5</span>
                <span id="task-percent">0%</span>
            </div>
            <div class="progress-track">
                <div id="progress-fill"></div>
            </div>
        </div>

        <div class="hud-group">
            <button class="icon-btn" id="btn-mute" title="Toggle Sound" aria-label="Toggle Sound">
                <!-- Speaker Icon SVG -->
                <svg id="icon-sound-on" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                    <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
                    <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
                </svg>
                <svg id="icon-sound-off" style="display:none;" width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="#ff007f" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                    <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
                    <line x1="23" y1="9" x2="17" y2="15"></line>
                    <line x1="17" y1="9" x2="23" y2="15"></line>
                </svg>
            </button>
            <button class="icon-btn" id="btn-pause" title="Pause Game" aria-label="Pause Game">
                <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
                    <rect x="6" y="4" width="4" height="16"></rect>
                    <rect x="14" y="4" width="4" height="16"></rect>
                </svg>
            </button>
        </div>
    </div>

    <!-- Floating Level Up / Announcement Banner -->
    <div id="banner-container">
        <div class="level-banner" id="level-banner">LEVEL 1</div>
        <div class="level-subbanner" id="level-subbanner">CLEAR 5 OBSTACLES</div>
    </div>

    <!-- On-Screen Touch / Click Controls -->
    <div id="onscreen-controls">
        <button class="ctrl-btn" id="ctrl-left" aria-label="Move Left">&#9664;</button>
        <button class="ctrl-btn" id="ctrl-up" aria-label="Jump">&#9650;</button>
        <button class="ctrl-btn" id="ctrl-down" aria-label="Slide">&#9660;</button>
        <button class="ctrl-btn" id="ctrl-right" aria-label="Move Right">&#9654;</button>
    </div>

    <!-- ======================================================================
         START MENU OVERLAY
         ====================================================================== -->
    <div class="overlay" id="menu-start">
        <div class="modal-card">
            <h1 class="game-title">CYBER STRIDE 100</h1>
            <p class="game-subtitle">
                Sprint through the neon highway, dodge incoming barriers, jump low walls, and slide under laser gates across <strong>100 intense levels</strong>!
            </p>
            <div class="btn-stack">
                <button class="btn btn-primary" id="btn-play-start">Start Run (Level 1)</button>
                <div class="btn-row">
                    <button class="btn btn-secondary" id="btn-open-levels">Select Level (1-100)</button>
                    <button class="btn btn-secondary" id="btn-open-customize">Customize Runner</button>
                </div>
            </div>
            <div class="controls-hint">
                <span><span class="key-badge">A / D</span> or <span class="key-badge">&#9664; / &#9654;</span> Dodge</span>
                <span><span class="key-badge">W / &#9650;</span> Jump</span>
                <span><span class="key-badge">S / &#9660;</span> Slide</span>
                <span><span class="key-badge">Swipe</span> on Touchscreens</span>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         LEVEL SELECT OVERLAY (STRICTLY 1 TO 100)
         ====================================================================== -->
    <div class="overlay hidden" id="menu-levels">
        <div class="modal-card">
            <h2 class="game-title" style="font-size: 1.8rem;">SELECT LEVEL</h2>
            <p class="game-subtitle" style="margin-bottom: 10px;">
                Maximum Level: <strong>100</strong> &bull; Unlocked up to Level <strong id="unlocked-display">1</strong>
            </p>
            <div class="level-grid" id="level-grid"></div>
            <div class="btn-row">
                <button class="btn btn-secondary" id="btn-close-levels">Back to Menu</button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         CHARACTER & THEME CUSTOMIZER OVERLAY ("NORMAL EDITING")
         ====================================================================== -->
    <div class="overlay hidden" id="menu-customize">
        <div class="modal-card">
            <h2 class="game-title" style="font-size: 1.8rem;">RUNNER STUDIO</h2>
            <p class="game-subtitle" style="margin-bottom: 14px;">
                Customize your runner's cyber suit, energy trail, and world theme.
            </p>

            <!-- Suit Color Selector -->
            <div class="custom-section">
                <div class="custom-title">1. Runner Suit Color</div>
                <div class="swatch-row" id="suit-options">
                    <button class="swatch-btn selected" data-suit="#00f3ff">
                        <span class="color-dot" style="background:#00f3ff;"></span> Cyber Cyan
                    </button>
                    <button class="swatch-btn" data-suit="#ff007f">
                        <span class="color-dot" style="background:#ff007f;"></span> Neon Crimson
                    </button>
                    <button class="swatch-btn" data-suit="#ffd700">
                        <span class="color-dot" style="background:#ffd700;"></span> Solar Gold
                    </button>
                    <button class="swatch-btn" data-suit="#00ff88">
                        <span class="color-dot" style="background:#00ff88;"></span> Emerald Pulse
                    </button>
                </div>
            </div>

            <!-- Trail Effect Selector -->
            <div class="custom-section">
                <div class="custom-title">2. Energy Trail Effect</div>
                <div class="swatch-row" id="trail-options">
                    <button class="swatch-btn selected" data-trail="sparks">Neon Sparks</button>
                    <button class="swatch-btn" data-trail="rings">Pulse Rings</button>
                    <button class="swatch-btn" data-trail="rainbow">Prism Stream</button>
                </div>
            </div>

            <!-- World Theme Selector -->
            <div class="custom-section">
                <div class="custom-title">3. Track & Environment Theme</div>
                <div class="swatch-row" id="theme-options">
                    <button class="swatch-btn selected" data-theme="cyber">Neon Cyber</button>
                    <button class="swatch-btn" data-theme="synthwave">Sunset Synthwave</button>
                    <button class="swatch-btn" data-theme="matrix">Emerald Matrix</button>
                </div>
            </div>

            <div class="btn-row">
                <button class="btn btn-primary" id="btn-save-customize">Save & Apply</button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         PAUSE OVERLAY
         ====================================================================== -->
    <div class="overlay hidden" id="menu-pause">
        <div class="modal-card">
            <h2 class="game-title" style="font-size: 2rem;">GAME PAUSED</h2>
            <p class="game-subtitle">Take a breather. Your progress in Level <span id="pause-lvl-num">1</span> is saved.</p>
            <div class="btn-stack">
                <button class="btn btn-primary" id="btn-resume">Resume Run</button>
                <button class="btn btn-secondary" id="btn-pause-customize">Customize Runner</button>
                <button class="btn btn-secondary" id="btn-pause-levels">Level Select</button>
                <button class="btn btn-danger" id="btn-quit-menu">Main Menu</button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         GAME OVER / COLLISION OVERLAY
         ====================================================================== -->
    <div class="overlay hidden" id="menu-gameover">
        <div class="modal-card">
            <h2 class="game-title" style="font-size: 2rem; background: linear-gradient(135deg, #ff007f, #ffae00); -webkit-background-clip: text;">SYSTEM CRASH</h2>
            <p class="game-subtitle" id="gameover-reason">You collided with an obstacle on Level 1!</p>
            <div class="hud-card" style="margin: 0 auto 18px auto; max-width: 240px;">
                <span class="hud-label">Final Score</span>
                <span class="hud-value gold" id="gameover-score">0</span>
            </div>
            <div class="btn-stack">
                <button class="btn btn-primary" id="btn-retry">Retry Level</button>
                <button class="btn btn-secondary" id="btn-gameover-levels">Select Level</button>
                <button class="btn btn-secondary" id="btn-gameover-menu">Main Menu</button>
            </div>
        </div>
    </div>

    <!-- ======================================================================
         GRAND VICTORY OVERLAY (LEVEL 100 COMPLETED)
         ====================================================================== -->
    <div class="overlay hidden" id="menu-victory">
        <div class="modal-card">
            <h2 class="game-title" style="font-size: 2.1rem; background: linear-gradient(135deg, #ffd700, #ffffff, #00f3ff); -webkit-background-clip: text;">LEVEL 100 MASTERED!</h2>
            <p class="game-subtitle">
                Congratulations! You have conquered all <strong>100 levels</strong> of Cyber Stride 100 and mastered the neon grid!
            </p>
            <div class="hud-card" style="margin: 0 auto 18px auto; max-width: 260px;">
                <span class="hud-label">Champion Score</span>
                <span class="hud-value gold" id="victory-score">0</span>
            </div>
            <div class="btn-stack">
                <button class="btn btn-primary" id="btn-victory-replay">Play Again from Level 1</button>
                <button class="btn btn-secondary" id="btn-victory-levels">Browse All 100 Levels</button>
            </div>
        </div>
    </div>
</div>

<script>
/**
 * ============================================================================
 * CYBER STRIDE 100 — COMPLETE 2.5D/3D PERSPECTIVE NEON RUNNER GAME
 * ============================================================================
 * Features:
 * - Strictly capped at Maximum Level 100 (Levels 1 to 100).
 * - Each level defines a specific obstacle-clearance target & rising velocity.
 * - Full 3-lane perspective highway with Low Barriers (Jump), High Laser Gates
 *   (Slide/Duck), and Full Blocks (Dodge Left/Right).
 * - Synthesized Web Audio API sound effects (no external audio assets required).
 * - Character & Theme Customizer with localStorage persistence.
 * - Responsive Canvas & Multi-Input (Keyboard, Touch Swipe, On-Screen Buttons).
 */

(() => {
    "use strict";

    /* ========================================================================
       1. CONSTANTS & GAME CONFIGURATION
       ======================================================================== */
    const MAX_LEVEL = 100; // Strictly capped at 100 levels
    const STORAGE_KEY = "cyber_stride_100_save_v1";

    // Theme Color Palettes for the World & Highway
    const WORLD_THEMES = {
        cyber: {
            skyTop: "#050817",
            skyBottom: "#121c42",
            horizonGlow: "#00f3ff",
            roadFill: "#0a0f26",
            gridLine: "rgba(0, 243, 255, 0.35)",
            railColor: "#00f3ff",
            buildingFill: "#080d21",
            buildingEdge: "rgba(0, 243, 255, 0.25)"
        },
        synthwave: {
            skyTop: "#14051e",
            skyBottom: "#42113c",
            horizonGlow: "#ff007f",
            roadFill: "#160824",
            gridLine: "rgba(255, 0, 127, 0.38)",
            railColor: "#ffae00",
            buildingFill: "#12061f",
            buildingEdge: "rgba(255, 174, 0, 0.28)"
        },
        matrix: {
            skyTop: "#020d06",
            skyBottom: "#082914",
            horizonGlow: "#00ff88",
            roadFill: "#04140a",
            gridLine: "rgba(0, 255, 136, 0.35)",
            railColor: "#00ff88",
            buildingFill: "#031208",
            buildingEdge: "rgba(0, 255, 136, 0.25)"
        }
    };

    /* ========================================================================
       2. WEB AUDIO API SOUND SYNTHESIZER
       ======================================================================== */
    class SoundEngine {
        constructor() {
            this.ctx = null;
            this.muted = false;
        }

        init() {
            if (!this.ctx) {
                const AudioCtx = window.AudioContext || window.webkitAudioContext;
                if (AudioCtx) {
                    this.ctx = new AudioCtx();
                }
            }
            if (this.ctx && this.ctx.state === "suspended") {
                this.ctx.resume();
            }
        }

        toggleMute() {
            this.muted = !this.muted;
            return this.muted;
        }

        playTone(freqStart, freqEnd, duration, type = "sine", gainVal = 0.15) {
            if (this.muted) return;
            this.init();
            if (!this.ctx) return;

            try {
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();

                osc.type = type;
                osc.frequency.setValueAtTime(freqStart, now);
                osc.frequency.exponentialRampToValueAtTime(Math.max(20, freqEnd), now + duration);

                gain.gain.setValueAtTime(gainVal, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

                osc.connect(gain);
                gain.connect(this.ctx.destination);

                osc.start(now);
                osc.stop(now + duration);
            } catch (e) {
                // Fail silently if audio context is restricted
            }
        }

        playJump() {
            this.playTone(240, 620, 0.22, "triangle", 0.18);
        }

        playSlide() {
            this.playTone(360, 110, 0.24, "sawtooth", 0.12);
        }

        playLaneSwitch() {
            this.playTone(300, 460, 0.11, "sine", 0.12);
        }

        playClearObstacle() {
            this.playTone(520, 780, 0.12, "sine", 0.1);
        }

        playLevelUp() {
            if (this.muted) return;
            this.init();
            const notes = [440, 554.37, 659.25, 880];
            notes.forEach((freq, idx) => {
                setTimeout(() => this.playTone(freq, freq * 1.05, 0.22, "triangle", 0.16), idx * 75);
            });
        }

        playCrash() {
            this.playTone(160, 38, 0.45, "sawtooth", 0.25);
        }

        playVictory() {
            if (this.muted) return;
            this.init();
            const fanfare = [523.25, 659.25, 783.99, 1046.5, 783.99, 1046.5];
            fanfare.forEach((freq, idx) => {
                setTimeout(() => this.playTone(freq, freq, 0.28, "triangle", 0.2), idx * 110);
            });
        }
    }

    const sound = new SoundEngine();

    /* ========================================================================
       3. PERSISTENT SAVE & GAME STATE
       ======================================================================== */
    const defaultSave = {
        unlockedLevel: 1,
        highScore: 0,
        suitColor: "#00f3ff",
        trailType: "sparks",
        themeName: "cyber"
    };

    let saveData = loadSaveData();

    function loadSaveData() {
        try {
            const raw = localStorage.getItem(STORAGE_KEY);
            if (raw) {
                const parsed = JSON.parse(raw);
                return {
                    unlockedLevel: Math.min(MAX_LEVEL, Math.max(1, Number(parsed.unlockedLevel) || 1)),
                    highScore: Number(parsed.highScore) || 0,
                    suitColor: parsed.suitColor || "#00f3ff",
                    trailType: parsed.trailType || "sparks",
                    themeName: WORLD_THEMES[parsed.themeName] ? parsed.themeName : "cyber"
                };
            }
        } catch (err) {
            console.warn("Could not read save data:", err);
        }
        return { ...defaultSave };
    }

    function persistSaveData() {
        try {
            localStorage.setItem(STORAGE_KEY, JSON.stringify(saveData));
        } catch (err) {
            console.warn("Could not write save data:", err);
        }
    }

    /* ========================================================================
       4. DOM REFERENCES & UI HELPERS
       ======================================================================== */
    const canvas = document.getElementById("gameCanvas");
    const ctx = canvas.getContext("2d");

    const hudLevel = document.getElementById("hud-level");
    const hudScore = document.getElementById("hud-score");
    const taskLabel = document.getElementById("task-label");
    const taskPercent = document.getElementById("task-percent");
    const progressFill = document.getElementById("progress-fill");

    const levelBanner = document.getElementById("level-banner");
    const levelSubbanner = document.getElementById("level-subbanner");

    const overlays = {
        start: document.getElementById("menu-start"),
        levels: document.getElementById("menu-levels"),
        customize: document.getElementById("menu-customize"),
        pause: document.getElementById("menu-pause"),
        gameover: document.getElementById("menu-gameover"),
        victory: document.getElementById("menu-victory")
    };

    function showOverlay(name) {
        Object.keys(overlays).forEach(key => {
            if (key === name) {
                overlays[key].classList.remove("hidden");
            } else {
                overlays[key].classList.add("hidden");
            }
        });
    }

    function hideAllOverlays() {
        Object.values(overlays).forEach(el => el.classList.add("hidden"));
    }

    let bannerTimeout = null;
    function triggerBanner(title, subtitle) {
        levelBanner.textContent = title;
        levelSubbanner.textContent = subtitle;
        levelBanner.classList.add("show");
        if (bannerTimeout) clearTimeout(bannerTimeout);
        bannerTimeout = setTimeout(() => {
            levelBanner.classList.remove("show");
        }, 2100);
    }

    /* ========================================================================
       5. CORE GAMEPLAY STATE & LEVEL PROGRESSION FORMULA
       ======================================================================== */
    const state = {
        mode: "MENU", // MENU, PLAYING, PAUSED, GAMEOVER, VICTORY
        level: 1,
        score: 0,
        combo: 0,
        obstaclesClearedInLevel: 0,
        obstaclesTargetInLevel: 5,
        trackDistance: 0,
        baseSpeed: 0.68, // Normalized Z units per second
        spawnTimer: 0,
        screenShake: 0,
        lastTime: 0,
        returnFromCustomizeTo: "start"
    };

    // Runner Player Object (3 lanes: -1 = Left, 0 = Center, 1 = Right)
    const player = {
        lane: 0,
        visualLane: 0,
        y: 0,           // Vertical height above road (0 = grounded)
        vy: 0,          // Vertical velocity
        isJumping: false,
        isSliding: false,
        slideTimer: 0,
        runCycle: 0
    };

    // Active Obstacles, Particles, Floating Popups, and Parallax Skyline
    let obstacles = [];
    let particles = [];
    let popups = [];
    let skylineBuildings = [];

    /**
     * Calculates level parameters for levels 1 through 100.
     * Ensures smooth progression up to Level 100 without exceeding MAX_LEVEL.
     */
    function getLevelConfig(lvl) {
        const clamped = Math.min(MAX_LEVEL, Math.max(1, lvl));
        // Obstacles required to clear the level: scales from 5 (Lvl 1) up to 35 (Lvl 100)
        const target = Math.min(35, 4 + Math.ceil(clamped * 0.31));
        // Speed scales smoothly from 0.65 at Lvl 1 up to 1.48 at Lvl 100
        const speed = 0.65 + (clamped - 1) * 0.0084;
        // Minimum spawn interval decreases as speed rises
        const spawnInterval = Math.max(0.58, 1.35 - (clamped - 1) * 0.0078);
        return { level: clamped, target, speed, spawnInterval };
    }

    function updateHUD() {
        hudLevel.textContent = `${state.level} / ${MAX_LEVEL}`;
        hudScore.textContent = Math.floor(state.score).toLocaleString();

        const pct = Math.min(100, Math.round((state.obstaclesClearedInLevel / state.obstaclesTargetInLevel) * 100));
        taskLabel.textContent = `CLEAR OBSTACLES: ${state.obstaclesClearedInLevel} / ${state.obstaclesTargetInLevel}`;
        taskPercent.textContent = `${pct}%`;
        progressFill.style.width = `${pct}%`;
    }

    function startLevel(lvl, resetScore = false) {
        const cfg = getLevelConfig(lvl);
        state.level = cfg.level;
        state.obstaclesTargetInLevel = cfg.target;
        state.obstaclesClearedInLevel = 0;
        state.baseSpeed = cfg.speed;
        state.spawnTimer = 0.5;
        state.screenShake = 0;

        if (resetScore) {
            state.score = 0;
            state.combo = 0;
        }

        // Reset runner position cleanly
        player.lane = 0;
        player.visualLane = 0;
        player.y = 0;
        player.vy = 0;
        player.isJumping = false;
        player.isSliding = false;
        player.slideTimer = 0;

        obstacles = [];
        particles = [];
        popups = [];

        state.mode = "PLAYING";
        hideAllOverlays();
        updateHUD();
        triggerBanner(`LEVEL ${state.level}`, `TASK: CLEAR ${state.obstaclesTargetInLevel} OBSTACLES`);
    }

    function advanceToNextLevel() {
        // Check if Level 100 was just completed!
        if (state.level >= MAX_LEVEL) {
            state.mode = "VICTORY";
            sound.playVictory();
            if (state.score > saveData.highScore) {
                saveData.highScore = Math.floor(state.score);
            }
            persistSaveData();
            document.getElementById("victory-score").textContent = Math.floor(state.score).toLocaleString();
            showOverlay("victory");
            return;
        }

        const nextLvl = Math.min(MAX_LEVEL, state.level + 1);
        if (nextLvl > saveData.unlockedLevel) {
            saveData.unlockedLevel = nextLvl;
            persistSaveData();
        }

        sound.playLevelUp();
        spawnCelebrationBurst();

        const cfg = getLevelConfig(nextLvl);
        state.level = cfg.level;
        state.obstaclesTargetInLevel = cfg.target;
        state.obstaclesClearedInLevel = 0;
        state.baseSpeed = cfg.speed;

        // Clear close obstacles so player isn't ambushed during level transition
        obstacles = obstacles.filter(obs => obs.z > 0.45);

        updateHUD();
        triggerBanner(`LEVEL ${state.level}!`, `NEW TASK: CLEAR ${state.obstaclesTargetInLevel} OBSTACLES`);
    }

    /* ========================================================================
       6. OBSTACLE GENERATION & COLLISION LOGIC
       ======================================================================== */
    /**
     * Obstacle Types:
     * - "LOW"  : Low laser barrier -> Player must JUMP over it.
     * - "HIGH" : Elevated laser gate -> Player must SLIDE / DUCK under it.
     * - "FULL" : Tall monolith pillar -> Player must DODGE Left or Right.
     */
    function spawnObstacleWave() {
        const types = ["LOW", "HIGH", "FULL"];
        const lanes = [-1, 0, 1];

        // Choose how many lanes are blocked (1 or 2; never block all 3 with FULL blocks)
        const blockTwoLanes = state.level >= 4 && Math.random() < Math.min(0.65, 0.22 + state.level * 0.004);
        const shuffledLanes = lanes.sort(() => Math.random() - 0.5);

        const firstLane = shuffledLanes[0];
        const firstType = types[Math.floor(Math.random() * types.length)];

        obstacles.push({
            lane: firstLane,
            type: firstType,
            z: 1.0, // Spawns at far horizon (1.0) and moves toward camera (0.0)
            cleared: false,
            hueOffset: Math.random() * 40
        });

        if (blockTwoLanes) {
            const secondLane = shuffledLanes[1];
            const secondType = types[Math.floor(Math.random() * types.length)];
            obstacles.push({
                lane: secondLane,
                type: secondType,
                z: 1.0,
                cleared: false,
                hueOffset: Math.random() * 40
            });
        }
    }

    function handleObstacleCollision(obs) {
        state.mode = "GAMEOVER";
        state.screenShake = 18;
        sound.playCrash();
        spawnCrashExplosion();

        if (state.score > saveData.highScore) {
            saveData.highScore = Math.floor(state.score);
            persistSaveData();
        }

        const typeDescriptions = {
            LOW: "Hit a Low Barrier! Jump (Up / W) to clear it.",
            HIGH: "Hit an Overhead Laser Gate! Slide (Down / S) under it.",
            FULL: "Crashed into a Cyber Pylon! Dodge Left or Right."
        };

        document.getElementById("gameover-reason").textContent =
            `Level ${state.level}: ${typeDescriptions[obs.type]}`;
        document.getElementById("gameover-score").textContent = Math.floor(state.score).toLocaleString();

        setTimeout(() => {
            if (state.mode === "GAMEOVER") {
                showOverlay("gameover");
            }
        }, 550);
    }

    /* ========================================================================
       7. PARTICLE & POPUP EFFECTS
       ======================================================================== */
    function spawnTrailParticle(x, y) {
        const type = saveData.trailType;
        let color = saveData.suitColor;

        if (type === "rainbow") {
            const hue = (performance.now() * 0.25) % 360;
            color = `hsl(${hue}, 100%, 60%)`;
        }

        particles.push({
            x: x + (Math.random() - 0.5) * 16,
            y: y + (Math.random() - 0.5) * 8,
            vx: (Math.random() - 0.5) * 45,
            vy: 25 + Math.random() * 45,
            size: type === "rings" ? 7 : 3 + Math.random() * 3.5,
            life: 1.0,
            decay: 2.2 + Math.random(),
            color,
            isRing: type === "rings"
        });
    }

    function spawnClearSparks(x, y) {
        for (let i = 0; i < 14; i++) {
            const angle = (Math.PI * 2 * i) / 14;
            const speed = 70 + Math.random() * 110;
            particles.push({
                x,
                y,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed - 30,
                size: 3 + Math.random() * 3,
                life: 1.0,
                decay: 2.0,
                color: saveData.suitColor,
                isRing: false
            });
        }
    }

    function spawnCrashExplosion() {
        const cx = canvas.width * 0.5 + player.visualLane * (canvas.width * 0.16);
        const cy = canvas.height * 0.78 - player.y;
        for (let i = 0; i < 38; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 90 + Math.random() * 240;
            particles.push({
                x: cx,
                y: cy,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed - 50,
                size: 4 + Math.random() * 5,
                life: 1.0,
                decay: 1.2 + Math.random() * 0.8,
                color: i % 2 === 0 ? "#ff007f" : "#ffd700",
                isRing: false
            });
        }
    }

    function spawnCelebrationBurst() {
        const cx = canvas.width * 0.5;
        const cy = canvas.height * 0.45;
        const colors = ["#00f3ff", "#ff007f", "#ffd700", "#00ff88"];
        for (let i = 0; i < 45; i++) {
            const angle = Math.random() * Math.PI * 2;
            const speed = 100 + Math.random() * 280;
            particles.push({
                x: cx,
                y: cy,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed,
                size: 4 + Math.random() * 4,
                life: 1.0,
                decay: 0.9 + Math.random() * 0.6,
                color: colors[i % colors.length],
                isRing: false
            });
        }
    }

    function addScorePopup(x, y, text, color = "#00f3ff") {
        popups.push({
            x,
            y,
            text,
            color,
            life: 1.0
        });
    }

    /* ========================================================================
       8. PLAYER CONTROLS (KEYBOARD, SWIPE GESTURES & ON-SCREEN BUTTONS)
       ======================================================================== */
    function moveLeft() {
        if (state.mode !== "PLAYING") return;
        if (player.lane > -1) {
            player.lane -= 1;
            sound.playLaneSwitch();
        }
    }

    function moveRight() {
        if (state.mode !== "PLAYING") return;
        if (player.lane < 1) {
            player.lane += 1;
            sound.playLaneSwitch();
        }
    }

    function triggerJump() {
        if (state.mode !== "PLAYING") return;
        if (!player.isJumping) {
            player.isJumping = true;
            player.isSliding = false;
            player.slideTimer = 0;
            player.vy = 620; // Upward impulse
            sound.playJump();
        }
    }

    function triggerSlide() {
        if (state.mode !== "PLAYING") return;
        if (player.isJumping) {
            // Fast-drop slam into slide
            player.vy = -850;
        }
        player.isSliding = true;
        player.slideTimer = 0.62;
        sound.playSlide();
    }

    // Keyboard Listener
    window.addEventListener("keydown", (e) => {
        if (["ArrowLeft", "ArrowRight", "ArrowUp", "ArrowDown", "Space"].includes(e.code)) {
            e.preventDefault();
        }

        if (e.code === "Escape" || e.code === "KeyP") {
            if (state.mode === "PLAYING") {
                pauseGame();
            } else if (state.mode === "PAUSED") {
                resumeGame();
            }
            return;
        }

        if (state.mode !== "PLAYING") return;

        switch (e.code) {
            case "ArrowLeft":
            case "KeyA":
                moveLeft();
                break;
            case "ArrowRight":
            case "KeyD":
                moveRight();
                break;
            case "ArrowUp":
            case "KeyW":
            case "Space":
                triggerJump();
                break;
            case "ArrowDown":
            case "KeyS":
                triggerSlide();
                break;
        }
    });

    // Touch / Swipe Gestures on Canvas
    let touchStartX = 0;
    let touchStartY = 0;

    canvas.addEventListener("touchstart", (e) => {
        if (e.touches.length > 0) {
            touchStartX = e.touches[0].clientX;
            touchStartY = e.touches[0].clientY;
        }
    }, { passive: true });

    canvas.addEventListener("touchend", (e) => {
        if (state.mode !== "PLAYING" || e.changedTouches.length === 0) return;
        const dx = e.changedTouches[0].clientX - touchStartX;
        const dy = e.changedTouches[0].clientY - touchStartY;
        const absX = Math.abs(dx);
        const absY = Math.abs(dy);

        if (Math.max(absX, absY) < 24) return; // Ignore tiny taps

        if (absX > absY) {
            if (dx < 0) moveLeft();
            else moveRight();
        } else {
            if (dy < 0) triggerJump();
            else triggerSlide();
        }
    }, { passive: true });

    // On-Screen Touch/Mouse Buttons
    function bindControlButton(id, actionFn) {
        const btn = document.getElementById(id);
        const handler = (e) => {
            e.preventDefault();
            sound.init();
            actionFn();
        };
        btn.addEventListener("touchstart", handler, { passive: false });
        btn.addEventListener("mousedown", handler);
    }

    bindControlButton("ctrl-left", moveLeft);
    bindControlButton("ctrl-right", moveRight);
    bindControlButton("ctrl-up", triggerJump);
    bindControlButton("ctrl-down", triggerSlide);

    /* ========================================================================
       9. PARALLAX SKYLINE & CANVAS RESIZING
       ======================================================================== */
    function initSkyline() {
        skylineBuildings = [];
        const count = 26;
        for (let i = 0; i < count; i++) {
            skylineBuildings.push({
                xNorm: i / count,
                wNorm: 0.03 + Math.random() * 0.04,
                hNorm: 0.08 + Math.random() * 0.22,
                hasAntenna: Math.random() > 0.55
            });
        }
    }

    function resizeCanvas() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
    }

    window.addEventListener("resize", resizeCanvas);

    /* ========================================================================
       10. UPDATE SIMULATION LOOP
       ======================================================================== */
    function update(dt) {
        // Decay screen shake smoothly
        if (state.screenShake > 0) {
            state.screenShake = Math.max(0, state.screenShake - dt * 45);
        }

        // Update particles even during Game Over / Victory
        for (let i = particles.length - 1; i >= 0; i--) {
            const p = particles[i];
            p.x += p.vx * dt;
            p.y += p.vy * dt;
            p.life -= p.decay * dt;
            if (p.life <= 0) {
                particles.splice(i, 1);
            }
        }

        // Update floating score popups
        for (let i = popups.length - 1; i >= 0; i--) {
            const pop = popups[i];
            pop.y -= 45 * dt;
            pop.life -= 1.15 * dt;
            if (pop.life <= 0) {
                popups.splice(i, 1);
            }
        }

        if (state.mode !== "PLAYING") {
            // Subtle idle track movement on Start Menu
            state.trackDistance = (state.trackDistance + dt * 0.25) % 1;
            player.runCycle += dt * 7;
            return;
        }

        // Advance highway scrolling & score
        state.trackDistance = (state.trackDistance + state.baseSpeed * dt * 2.4) % 1;
        state.score += state.baseSpeed * dt * 120;

        // Smooth lane interpolation
        player.visualLane += (player.lane - player.visualLane) * Math.min(1, dt * 15);

        // Jump physics
        if (player.isJumping) {
            player.y += player.vy * dt;
            player.vy -= 1750 * dt; // Gravity
            if (player.y <= 0) {
                player.y = 0;
                player.vy = 0;
                player.isJumping = false;
            }
        }

        // Slide timer
        if (player.isSliding) {
            player.slideTimer -= dt;
            if (player.slideTimer <= 0) {
                player.isSliding = false;
                player.slideTimer = 0;
            }
        }

        // Running stride cycle
        player.runCycle += dt * (11 + state.baseSpeed * 6);

        // Spawn runner energy trail particles
        if (Math.random() < 0.75) {
            const rx = canvas.width * 0.5 + player.visualLane * (canvas.width * 0.17);
            const ry = canvas.height * 0.80 - player.y;
            spawnTrailParticle(rx, ry);
        }

        // Obstacle Spawner
        const cfg = getLevelConfig(state.level);
        state.spawnTimer -= dt;
        if (state.spawnTimer <= 0) {
            spawnObstacleWave();
            state.spawnTimer = cfg.spawnInterval;
        }

        // Update Obstacles & Check Collisions
        const playerZ = 0.13; // Player's fixed depth plane near bottom of screen
        for (let i = obstacles.length - 1; i >= 0; i--) {
            const obs = obstacles[i];
            obs.z -= state.baseSpeed * dt;

            // Check collision window around playerZ
            if (!obs.cleared && Math.abs(obs.z - playerZ) < 0.036) {
                const sameLane = Math.abs(player.visualLane - obs.lane) < 0.42;
                if (sameLane) {
                    let hit = false;
                    if (obs.type === "FULL") {
                        hit = true;
                    } else if (obs.type === "LOW" && player.y < 52) {
                        hit = true;
                    } else if (obs.type === "HIGH" && !player.isSliding && player.y < 85) {
                        hit = true;
                    }

                    if (hit) {
                        handleObstacleCollision(obs);
                        return;
                    }
                }
            }

            // Obstacle successfully passed behind player
            if (!obs.cleared && obs.z < playerZ - 0.04) {
                obs.cleared = true;
                state.obstaclesClearedInLevel += 1;
                state.combo += 1;
                const bonus = 50 + Math.min(200, state.combo * 10);
                state.score += bonus;

                sound.playClearObstacle();

                const px = canvas.width * 0.5 + obs.lane * (canvas.width * 0.18);
                const py = canvas.height * 0.76;
                spawnClearSparks(px, py);
                addScorePopup(px, py - 25, `+${bonus}`, saveData.suitColor);

                // Check Level Completion
                if (state.obstaclesClearedInLevel >= state.obstaclesTargetInLevel) {
                    advanceToNextLevel();
                    break;
                }
            }

            // Remove off-screen obstacles
            if (obs.z < -0.1) {
                obstacles.splice(i, 1);
            }
        }

        updateHUD();
    }

    /* ========================================================================
       11. 2.5D/3D PERSPECTIVE RENDERER
       ======================================================================== */
    function projectPoint(laneOffset, zDepth, heightOffset = 0) {
        // Perspective projection: zDepth = 1.0 (horizon) -> 0.0 (camera)
        const w = canvas.width;
        const h = canvas.height;
        const horizonY = h * 0.36;
        const groundY = h * 0.94;

        // Non-linear perspective curve for realistic 3D depth feel
        const t = Math.pow(1 - zDepth, 1.55);
        const screenY = horizonY + (groundY - horizonY) * t - heightOffset * (0.25 + t * 0.95);

        const roadHalfWidthHorizon = w * 0.045;
        const roadHalfWidthBottom = w * 0.44;
        const currentHalfWidth = roadHalfWidthHorizon + (roadHalfWidthBottom - roadHalfWidthHorizon) * t;

        const laneWidth = (currentHalfWidth * 2) / 3;
        const screenX = w * 0.5 + laneOffset * laneWidth;

        return { x: screenX, y: screenY, scale: 0.2 + t * 0.95, laneWidth };
    }

    function render() {
        const w = canvas.width;
        const h = canvas.height;
        const theme = WORLD_THEMES[saveData.themeName] || WORLD_THEMES.cyber;
        const horizonY = h * 0.36;

        ctx.save();

        // Apply screen shake on crash
        if (state.screenShake > 0) {
            const sx = (Math.random() - 0.5) * state.screenShake;
            const sy = (Math.random() - 0.5) * state.screenShake;
            ctx.translate(sx, sy);
        }

        // 1. Sky Gradient Background
        const skyGrad = ctx.createLinearGradient(0, 0, 0, horizonY);
        skyGrad.addColorStop(0, theme.skyTop);
        skyGrad.addColorStop(1, theme.skyBottom);
        ctx.fillStyle = skyGrad;
        ctx.fillRect(0, 0, w, horizonY + 4);

        // 2. Retro Sun / Core Orb on Horizon
        const sunRadius = Math.min(w, h) * 0.14;
        const sunGrad = ctx.createLinearGradient(0, horizonY - sunRadius * 1.4, 0, horizonY);
        sunGrad.addColorStop(0, theme.horizonGlow);
        sunGrad.addColorStop(1, "rgba(255, 255, 255, 0.05)");
        ctx.fillStyle = sunGrad;
        ctx.beginPath();
        ctx.arc(w * 0.5, horizonY - sunRadius * 0.15, sunRadius, Math.PI, 0);
        ctx.fill();

        // 3. Futuristic Parallax City Skyline
        skylineBuildings.forEach((b) => {
            const bx = b.xNorm * w;
            const bw = b.wNorm * w;
            const bh = b.hNorm * h;
            ctx.fillStyle = theme.buildingFill;
            ctx.fillRect(bx, horizonY - bh, bw, bh);

            ctx.strokeStyle = theme.buildingEdge;
            ctx.lineWidth = 1;
            ctx.strokeRect(bx, horizonY - bh, bw, bh);

            if (b.hasAntenna) {
                ctx.beginPath();
                ctx.moveTo(bx + bw * 0.5, horizonY - bh);
                ctx.lineTo(bx + bw * 0.5, horizonY - bh - 14);
                ctx.stroke();
            }
        });

        // 4. Highway Ground Base
        ctx.fillStyle = "#040610";
        ctx.fillRect(0, horizonY, w, h - horizonY);

        const farLeft = projectPoint(-1.5, 1.0);
        const farRight = projectPoint(1.5, 1.0);
        const nearLeft = projectPoint(-1.5, 0.0);
        const nearRight = projectPoint(1.5, 0.0);

        // Road Surface Polygon
        ctx.fillStyle = theme.roadFill;
        ctx.beginPath();
        ctx.moveTo(farLeft.x, farLeft.y);
        ctx.lineTo(farRight.x, farRight.y);
        ctx.lineTo(nearRight.x, nearRight.y);
        ctx.lineTo(nearLeft.x, nearLeft.y);
        ctx.closePath();
        ctx.fill();

        // 5. Scrolling Horizontal Grid Lines
        ctx.strokeStyle = theme.gridLine;
        ctx.lineWidth = 1.5;
        const gridSlices = 14;
        for (let i = 0; i < gridSlices; i++) {
            const z = ((i + (1 - state.trackDistance)) / gridSlices);
            const pL = projectPoint(-1.5, z);
            const pR = projectPoint(1.5, z);
            ctx.beginPath();
            ctx.moveTo(pL.x, pL.y);
            ctx.lineTo(pR.x, pR.y);
            ctx.stroke();
        }

        // 6. Lane Dividers & Outer Glowing Guard Rails
        const laneDividers = [-0.5, 0.5];
        ctx.strokeStyle = theme.gridLine;
        ctx.setLineDash([14, 14]);
        laneDividers.forEach((ld) => {
            const topP = projectPoint(ld, 1.0);
            const botP = projectPoint(ld, 0.0);
            ctx.beginPath();
            ctx.moveTo(topP.x, topP.y);
            ctx.lineTo(botP.x, botP.y);
            ctx.stroke();
        });
        ctx.setLineDash([]);

        // Outer Neon Guard Rails
        ctx.strokeStyle = theme.railColor;
        ctx.lineWidth = 3.5;
        ctx.shadowColor = theme.railColor;
        ctx.shadowBlur = 14;
        [-1.5, 1.5].forEach((edge) => {
            const topP = projectPoint(edge, 1.0);
            const botP = projectPoint(edge, 0.0);
            ctx.beginPath();
            ctx.moveTo(topP.x, topP.y);
            ctx.lineTo(botP.x, botP.y);
            ctx.stroke();
        });
        ctx.shadowBlur = 0;

        // Horizon Glow Line
        ctx.strokeStyle = theme.horizonGlow;
        ctx.lineWidth = 2.5;
        ctx.beginPath();
        ctx.moveTo(0, horizonY);
        ctx.lineTo(w, horizonY);
        ctx.stroke();

        // 7. Sort Obstacles Far-to-Near (Painter's Algorithm)
        const sortedObstacles = [...obstacles].sort((a, b) => b.z - a.z);
        const playerZ = 0.13;

        // Render obstacles behind the player first
        sortedObstacles.filter(o => o.z >= playerZ).forEach(renderObstacle);

        // 8. Render Runner Character
        renderRunner(playerZ);

        // Render obstacles that have passed in front of the player
        sortedObstacles.filter(o => o.z < playerZ).forEach(renderObstacle);

        // 9. Render Particles
        particles.forEach((p) => {
            ctx.save();
            ctx.globalAlpha = Math.max(0, p.life);
            ctx.strokeStyle = p.color;
            ctx.fillStyle = p.color;
            if (p.isRing) {
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size * (1.8 - p.life), 0, Math.PI * 2);
                ctx.stroke();
            } else {
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size * p.life, 0, Math.PI * 2);
                ctx.fill();
            }
            ctx.restore();
        });

        // 10. Render Floating Score Popups
        popups.forEach((pop) => {
            ctx.save();
            ctx.globalAlpha = Math.max(0, pop.life);
            ctx.font = "800 18px Orbitron, sans-serif";
            ctx.textAlign = "center";
            ctx.fillStyle = pop.color;
            ctx.shadowColor = pop.color;
            ctx.shadowBlur = 10;
            ctx.fillText(pop.text, pop.x, pop.y);
            ctx.restore();
        });

        ctx.restore();
    }

    /**
     * Draws an individual 3D-styled Neon Obstacle
     */
    function renderObstacle(obs) {
        const base = projectPoint(obs.lane, obs.z, 0);
        const obsW = base.laneWidth * 0.78;

        ctx.save();
        if (obs.type === "LOW") {
            // Low Barrier (Jump Over) - Bright Amber/Red Laser Hurdle
            const obsH = 44 * base.scale;
            const x = base.x - obsW * 0.5;
            const y = base.y - obsH;

            ctx.fillStyle = "rgba(255, 85, 0, 0.85)";
            ctx.strokeStyle = "#ffd700";
            ctx.lineWidth = 2.5 * base.scale;
            ctx.shadowColor = "#ff5500";
            ctx.shadowBlur = 12 * base.scale;

            ctx.beginPath();
            ctx.roundRect(x, y, obsW, obsH, 6 * base.scale);
            ctx.fill();
            ctx.stroke();

            // Upward Chevron Hint
            ctx.fillStyle = "#ffffff";
            ctx.font = `900 ${Math.max(9, Math.round(13 * base.scale))}px Orbitron, sans-serif`;
            ctx.textAlign = "center";
            ctx.fillText("JUMP ▲", base.x, y + obsH * 0.65);

        } else if (obs.type === "HIGH") {
            // High Overhead Gate (Slide Under) - Elevated Neon Magenta Beam
            const beamBottom = 46 * base.scale;
            const beamH = 54 * base.scale;
            const totalH = beamBottom + beamH;
            const x = base.x - obsW * 0.5;
            const y = base.y - totalH;

            // Side support pillars
            ctx.fillStyle = "#1e294b";
            ctx.fillRect(x, y, 8 * base.scale, totalH);
            ctx.fillRect(x + obsW - 8 * base.scale, y, 8 * base.scale, totalH);

            // Overhead Laser Block
            ctx.fillStyle = "rgba(255, 0, 127, 0.88)";
            ctx.strokeStyle = "#ff80bf";
            ctx.lineWidth = 2.5 * base.scale;
            ctx.shadowColor = "#ff007f";
            ctx.shadowBlur = 14 * base.scale;

            ctx.beginPath();
            ctx.roundRect(x, y, obsW, beamH, 6 * base.scale);
            ctx.fill();
            ctx.stroke();

            ctx.fillStyle = "#ffffff";
            ctx.font = `900 ${Math.max(9, Math.round(12 * base.scale))}px Orbitron, sans-serif`;
            ctx.textAlign = "center";
            ctx.fillText("SLIDE ▼", base.x, y + beamH * 0.62);

        } else {
            // FULL Tall Monolith Block (Dodge Left/Right)
            const obsH = 105 * base.scale;
            const x = base.x - obsW * 0.5;
            const y = base.y - obsH;

            const grad = ctx.createLinearGradient(x, y, x, base.y);
            grad.addColorStop(0, "#ff0055");
            grad.addColorStop(1, "#3b0722");

            ctx.fillStyle = grad;
            ctx.strokeStyle = "#ff4d88";
            ctx.lineWidth = 2.5 * base.scale;
            ctx.shadowColor = "#ff0055";
            ctx.shadowBlur = 14 * base.scale;

            ctx.beginPath();
            ctx.roundRect(x, y, obsW, obsH, 8 * base.scale);
            ctx.fill();
            ctx.stroke();

            // Hazard Diagonal Stripes
            ctx.strokeStyle = "rgba(255, 255, 255, 0.35)";
            ctx.beginPath();
            ctx.moveTo(x + 8 * base.scale, y + 12 * base.scale);
            ctx.lineTo(x + obsW - 8 * base.scale, y + obsH - 12 * base.scale);
            ctx.moveTo(x + obsW - 8 * base.scale, y + 12 * base.scale);
            ctx.lineTo(x + 8 * base.scale, y + obsH - 12 * base.scale);
            ctx.stroke();
        }
        ctx.restore();
    }

    /**
     * Draws the Animated Cyber Runner Character (Stride, Jump, and Slide poses)
     */
    function renderRunner(playerZ) {
        const groundPos = projectPoint(player.visualLane, playerZ, 0);
        const bodyPos = projectPoint(player.visualLane, playerZ, player.y);
        const s = bodyPos.scale;
        const suit = saveData.suitColor;

        ctx.save();

        // Ground Contact Shadow (shrinks as runner jumps higher)
        const shadowScale = Math.max(0.35, 1 - player.y / 220);
        ctx.fillStyle = "rgba(0, 0, 0, 0.55)";
        ctx.beginPath();
        ctx.ellipse(groundPos.x, groundPos.y, 26 * s * shadowScale, 9 * s * shadowScale, 0, 0, Math.PI * 2);
        ctx.fill();

        ctx.translate(bodyPos.x, bodyPos.y);

        // Tilt runner slightly into lane turns
        const leanAngle = (player.lane - player.visualLane) * 0.25;
        ctx.rotate(leanAngle);

        if (player.isSliding) {
            // SLIDING POSE (Low profile to pass under HIGH laser gates)
            ctx.fillStyle = "#101833";
            ctx.strokeStyle = suit;
            ctx.lineWidth = 3 * s;
            ctx.shadowColor = suit;
            ctx.shadowBlur = 14;

            // Sleek horizontal sliding capsule body
            ctx.beginPath();
            ctx.roundRect(-24 * s, -28 * s, 48 * s, 24 * s, 12 * s);
            ctx.fill();
            ctx.stroke();

            // Glowing Visor
            ctx.fillStyle = "#ffffff";
            ctx.fillRect(6 * s, -23 * s, 14 * s, 7 * s);
        } else {
            // RUNNING / JUMPING POSE
            const swing = player.isJumping ? 0.55 : Math.sin(player.runCycle) * 0.65;

            ctx.lineCap = "round";
            ctx.lineWidth = 7 * s;

            // Left & Right Animated Legs
            ctx.strokeStyle = "#1d2b53";
            ctx.beginPath();
            ctx.moveTo(-7 * s, -34 * s);
            ctx.lineTo((-7 - Math.sin(swing) * 14) * s, (-6 - Math.max(0, Math.cos(swing)) * 8) * s);
            ctx.stroke();

            ctx.strokeStyle = suit;
            ctx.beginPath();
            ctx.moveTo(7 * s, -34 * s);
            ctx.lineTo((7 + Math.sin(swing) * 14) * s, (-6 - Math.max(0, -Math.cos(swing)) * 8) * s);
            ctx.stroke();

            // Torso Armor
            ctx.fillStyle = "#0e1630";
            ctx.strokeStyle = suit;
            ctx.lineWidth = 2.8 * s;
            ctx.shadowColor = suit;
            ctx.shadowBlur = 15;

            ctx.beginPath();
            ctx.roundRect(-16 * s, -68 * s, 32 * s, 36 * s, 9 * s);
            ctx.fill();
            ctx.stroke();

            // Glowing Chest Core
            ctx.fillStyle = suit;
            ctx.beginPath();
            ctx.arc(0, -51 * s, 5 * s, 0, Math.PI * 2);
            ctx.fill();

            // Animated Arms
            ctx.lineWidth = 5.5 * s;
            ctx.strokeStyle = suit;
            ctx.beginPath();
            ctx.moveTo(-17 * s, -62 * s);
            ctx.lineTo((-22 + Math.sin(swing) * 10) * s, (-40 - Math.cos(swing) * 6) * s);
            ctx.moveTo(17 * s, -62 * s);
            ctx.lineTo((22 - Math.sin(swing) * 10) * s, (-40 + Math.cos(swing) * 6) * s);
            ctx.stroke();

            // Cyber Helmet & Neon Visor
            ctx.fillStyle = "#0e1630";
            ctx.strokeStyle = suit;
            ctx.lineWidth = 2.5 * s;
            ctx.beginPath();
            ctx.arc(0, -82 * s, 13 * s, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();

            // Glowing Visor Strip
            ctx.fillStyle = "#ffffff";
            ctx.fillRect(-9 * s, -85 * s, 18 * s, 5 * s);
        }

        ctx.restore();
    }

    /* ========================================================================
       12. MAIN ANIMATION LOOP
       ======================================================================== */
    function gameLoop(timestamp) {
        if (!state.lastTime) state.lastTime = timestamp;
        const dt = Math.min(0.05, (timestamp - state.lastTime) / 1000);
        state.lastTime = timestamp;

        update(dt);
        render();

        requestAnimationFrame(gameLoop);
    }

    /* ========================================================================
       13. UI EVENT WIRING (MENUS, LEVEL GRID 1-100, CUSTOMIZER)
       ======================================================================== */
    function buildLevelGrid() {
        const grid = document.getElementById("level-grid");
        document.getElementById("unlocked-display").textContent = `${saveData.unlockedLevel} / ${MAX_LEVEL}`;
        grid.innerHTML = "";

        for (let lvl = 1; lvl <= MAX_LEVEL; lvl++) {
            const btn = document.createElement("button");
            btn.className = "lvl-cell";
            btn.textContent = lvl;

            if (lvl > saveData.unlockedLevel) {
                btn.classList.add("locked");
                btn.title = `Locked — Complete Level ${lvl - 1} first`;
            } else {
                if (lvl === saveData.unlockedLevel) {
                    btn.classList.add("active");
                }
                btn.title = `Play Level ${lvl}`;
                btn.addEventListener("click", () => {
                    sound.init();
                    startLevel(lvl, true);
                });
            }
            grid.appendChild(btn);
        }
    }

    function syncCustomizerUI() {
        document.querySelectorAll("#suit-options .swatch-btn").forEach(btn => {
            btn.classList.toggle("selected", btn.dataset.suit === saveData.suitColor);
        });
        document.querySelectorAll("#trail-options .swatch-btn").forEach(btn => {
            btn.classList.toggle("selected", btn.dataset.trail === saveData.trailType);
        });
        document.querySelectorAll("#theme-options .swatch-btn").forEach(btn => {
            btn.classList.toggle("selected", btn.dataset.theme === saveData.themeName);
        });
    }

    // Swatch Click Handlers
    document.querySelectorAll("#suit-options .swatch-btn").forEach(btn => {
        btn.addEventListener("click", () => {
            saveData.suitColor = btn.dataset.suit;
            syncCustomizerUI();
            sound.playLaneSwitch();
        });
    });

    document.querySelectorAll("#trail-options .swatch-btn").forEach(btn => {
        btn.addEventListener("click", () => {
            saveData.trailType = btn.dataset.trail;
            syncCustomizerUI();
            sound.playLaneSwitch();
        });
    });

    document.querySelectorAll("#theme-options .swatch-btn").forEach(btn => {
        btn.addEventListener("click", () => {
            saveData.themeName = btn.dataset.theme;
            syncCustomizerUI();
            sound.playLaneSwitch();
        });
    });

    // Pause / Resume Controls
    function pauseGame() {
        if (state.mode !== "PLAYING") return;
        state.mode = "PAUSED";
        document.getElementById("pause-lvl-num").textContent = state.level;
        showOverlay("pause");
    }

    function resumeGame() {
        if (state.mode !== "PAUSED") return;
        state.mode = "PLAYING";
        state.lastTime = performance.now();
        hideAllOverlays();
    }

    // HUD Buttons
    document.getElementById("btn-mute").addEventListener("click", () => {
        const isMuted = sound.toggleMute();
        document.getElementById("icon-sound-on").style.display = isMuted ? "none" : "block";
        document.getElementById("icon-sound-off").style.display = isMuted ? "block" : "none";
    });

    document.getElementById("btn-pause").addEventListener("click", () => {
        if (state.mode === "PLAYING") pauseGame();
        else if (state.mode === "PAUSED") resumeGame();
    });

    // Start Menu Buttons
    document.getElementById("btn-play-start").addEventListener("click", () => {
        sound.init();
        startLevel(saveData.unlockedLevel, true);
    });

    document.getElementById("btn-open-levels").addEventListener("click", () => {
        buildLevelGrid();
        showOverlay("levels");
    });

    document.getElementById("btn-open-customize").addEventListener("click", () => {
        state.returnFromCustomizeTo = "start";
        syncCustomizerUI();
        showOverlay("customize");
    });

    // Level Select Back Button
    document.getElementById("btn-close-levels").addEventListener("click", () => {
        if (state.mode === "PAUSED") showOverlay("pause");
        else if (state.mode === "GAMEOVER") showOverlay("gameover");
        else showOverlay("start");
    });

    // Customizer Save Button
    document.getElementById("btn-save-customize").addEventListener("click", () => {
        persistSaveData();
        sound.playLevelUp();
        if (state.returnFromCustomizeTo === "pause") {
            showOverlay("pause");
        } else {
            showOverlay("start");
        }
    });

    // Pause Menu Buttons
    document.getElementById("btn-resume").addEventListener("click", resumeGame);

    document.getElementById("btn-pause-customize").addEventListener("click", () => {
        state.returnFromCustomizeTo = "pause";
        syncCustomizerUI();
        showOverlay("customize");
    });

    document.getElementById("btn-pause-levels").addEventListener("click", () => {
        buildLevelGrid();
        showOverlay("levels");
    });

    document.getElementById("btn-quit-menu").addEventListener("click", () => {
        state.mode = "MENU";
        document.getElementById("btn-play-start").textContent = `Continue (Level ${saveData.unlockedLevel})`;
        showOverlay("start");
    });

    // Game Over Buttons
    document.getElementById("btn-retry").addEventListener("click", () => {
        sound.init();
        startLevel(state.level, true);
    });

    document.getElementById("btn-gameover-levels").addEventListener("click", () => {
        buildLevelGrid();
        showOverlay("levels");
    });

    document.getElementById("btn-gameover-menu").addEventListener("click", () => {
        state.mode = "MENU";
        document.getElementById("btn-play-start").textContent = `Continue (Level ${saveData.unlockedLevel})`;
        showOverlay("start");
    });

    // Victory Buttons
    document.getElementById("btn-victory-replay").addEventListener("click", () => {
        sound.init();
        startLevel(1, true);
    });

    document.getElementById("btn-victory-levels").addEventListener("click", () => {
        buildLevelGrid();
        showOverlay("levels");
    });

    /* ========================================================================
       14. INITIALIZATION ON WINDOW LOAD
       ======================================================================== */
    window.onload = () => {
        resizeCanvas();
        initSkyline();
        syncCustomizerUI();
        updateHUD();

        if (saveData.unlockedLevel > 1) {
            document.getElementById("btn-play-start").textContent = `Continue (Level ${saveData.unlockedLevel})`;
        }

        requestAnimationFrame(gameLoop);
    };
})();
</script>
</body>
</html>
