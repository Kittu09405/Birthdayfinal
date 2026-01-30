# <link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Plus+Jakarta+Sans:wght@300;400;600;700&display=swap" rel="stylesheet">

<script src="https://cdn.tailwindcss.com"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>

<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.2/gsap.min.js"></script>

<script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

<style>
    /* --- Global Reset & Variables --- */
    :root {
        --font-heading: 'Playfair Display', serif;
        --font-body: 'Plus Jakarta Sans', sans-serif;
        --glass-bg: rgba(12, 10, 9, 0.65);
        --glass-border: rgba(255, 255, 255, 0.1);
        --glass-shadow: 0 8px 32px 0 rgba(0, 0, 0, 0.37);
    }

    body {
        margin: 0;
        overflow: hidden; /* Prevent scroll */
        font-family: var(--font-body);
        background-color: #0c0a09;
        color: #f3f4f6;
        height: 100vh;
        width: 100vw;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    /* --- Aurora Background Animation --- */
    .aurora-bg {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: -2;
        background: radial-gradient(circle at 15% 50%, hsla(333,70%,55%,.4), transparent 25%),
                    radial-gradient(circle at 85% 30%, hsla(282, 82%, 54%, .3), transparent 25%),
                    radial-gradient(circle at 50% 50%, hsla(210, 89%, 60%, .3), transparent 50%),
                    radial-gradient(circle at 50% 80%, hsla(35, 90%, 60%, .3), transparent 50%);
        background-size: 200% 200%;
        animation: auroraBreath 15s ease infinite alternate;
        filter: blur(40px);
    }

    @keyframes auroraBreath {
        0% { background-position: 0% 50%; transform: scale(1); }
        50% { background-position: 100% 50%; transform: scale(1.1); }
        100% { background-position: 0% 50%; transform: scale(1); }
    }

    /* --- Three.js Canvas --- */
    #heart-canvas {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: -1;
        pointer-events: none;
    }

    /* --- Glassmorphism Card Styles --- */
    .glass-card {
        background: var(--glass-bg);
        backdrop-filter: blur(20px);
        -webkit-backdrop-filter: blur(20px);
        border: 1px solid var(--glass-border);
        box-shadow: var(--glass-shadow);
        border-radius: 24px;
        padding: 2.5rem;
        width: 90%;
        max-width: 600px; /* Standard width */
        position: relative;
        transform-style: preserve-3d;
        overflow: hidden;
    }

    /* For the Bento Grid step, we might need a bit more width on desktop */
    .glass-card.wide {
        max-width: 800px;
    }

    /* --- Typography & Gradients --- */
    h1, h2 {
        font-family: var(--font-heading);
        background: linear-gradient(to right, #fbcfe8, #fff, #f472b6);
        -webkit-background-clip: text;
        background-clip: text;
        color: transparent;
        line-height: 1.2;
    }

    .pulsate {
        animation: pulse-animation 2s infinite;
    }

    @keyframes pulse-animation {
        0% { transform: scale(1); opacity: 1; text-shadow: 0 0 10px rgba(244, 114, 182, 0.5); }
        50% { transform: scale(1.1); opacity: 0.9; text-shadow: 0 0 20px rgba(244, 114, 182, 0.8); }
        100% { transform: scale(1); opacity: 1; text-shadow: 0 0 10px rgba(244, 114, 182, 0.5); }
    }

    /* --- Button Styles --- */
    .btn-primary {
        background: linear-gradient(135deg, #ec4899, #ef4444);
        color: white;
        font-weight: 700;
        padding: 12px 36px;
        border-radius: 9999px; /* Pill shape */
        border: none;
        cursor: pointer;
        font-family: var(--font-body);
        transition: all 0.3s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        box-shadow: 0 0 15px rgba(236, 72, 153, 0.5);
        position: relative;
        overflow: hidden;
        letter-spacing: 0.5px;
    }

    .btn-primary:hover {
        transform: scale(1.05) translateY(-2px);
        box-shadow: 0 0 25px rgba(236, 72, 153, 0.8);
    }

    .btn-primary:active {
        transform: scale(0.98) translateY(0);
    }

    .btn-primary:disabled {
        opacity: 0.6;
        cursor: not-allowed;
        filter: grayscale(100%);
    }

    /* --- Progress Bar --- */
    .progress-container {
        position: fixed;
        top: 0;
        left: 0;
        width: 100%;
        height: 6px;
        background: rgba(255, 255, 255, 0.1);
        z-index: 50;
    }
    
    .progress-bar {
        height: 100%;
        width: 0%;
        background: linear-gradient(90deg, #ec4899, #ef4444);
        transition: width 0.8s ease-in-out;
        box-shadow: 0 0 10px rgba(236, 72, 153, 0.7);
    }

    /* --- Utility & Layout --- */
    .step {
        display: none; /* Hidden by default */
        flex-direction: column;
        align-items: center;
        text-align: center;
        gap: 1.5rem;
        width: 100%;
    }

    .step.active {
        display: flex;
    }

    /* Bento Grid Specifics */
    .bento-grid {
        display: grid;
        grid-template-columns: 1fr;
        gap: 1rem;
        width: 100%;
        text-align: left;
    }
    
    @media (min-width: 768px) {
        .bento-grid {
            grid-template-columns: repeat(2, 1fr);
        }
    }

    .bento-card {
        background: rgba(255,255,255,0.03);
        border: 1px solid rgba(255,255,255,0.05);
        border-radius: 16px;
        padding: 1.5rem;
        transition: transform 0.3s ease;
    }
    
    .bento-card:hover {
        transform: translateY(-3px);
        background: rgba(255,255,255,0.05);
    }

    .bento-span-2 {
        grid-column: span 1;
    }
    
    @media (min-width: 768px) {
        .bento-span-2 {
            grid-column: span 2;
        }
    }

    .hidden-final-message {
        opacity: 0;
        transform: translateY(20px);
        pointer-events: none;
        transition: all 1s ease;
    }
    
    .visible-final-message {
        opacity: 1;
        transform: translateY(0);
        pointer-events: auto;
    }

</style>
