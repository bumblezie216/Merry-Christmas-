<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Merry Christmas, Liliana</title>
<meta name="color-scheme" content="dark">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:ital,opsz,wght@0,9..144,400;0,9..144,600;1,9..144,400&family=Figtree:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root {
    --deep: #0d211d;
    --canopy: #1f4a41;
    --sage: #6f9f8a;
    --mist: #d3e8da;
    --sand: #f3ead9;
    --ink: #13302a;
    --bark: #5b4233;
    --gold: #e8c27a;
    --serif: "Fraunces", Georgia, serif;
    --sans: "Figtree", system-ui, sans-serif;
  }
  * { box-sizing: border-box; margin: 0; }
  html { color-scheme: dark; }
  body {
    background: var(--deep); color: var(--sand); font-family: var(--sans); line-height: 1.6;
    padding: env(safe-area-inset-top, 0) 0 env(safe-area-inset-bottom, 0); min-height: 100vh;
  }
  button { font: inherit; cursor: pointer; }
  :focus-visible { outline: 3px solid var(--gold); outline-offset: 4px; }

  /* ---------- Intro ---------- */
  #intro {
    position: fixed; inset: 0; z-index: 10; display: grid; place-items: center; text-align: center; padding: 2rem;
    background: radial-gradient(ellipse at 50% 110%, var(--canopy), var(--deep) 65%);
    transition: opacity 1.2s ease, transform 1.4s ease;
  }
  #intro.gone { opacity: 0; transform: scale(1.08); pointer-events: none; }
  #intro h1 {
    font-family: var(--serif); font-weight: 400; font-optical-sizing: auto;
    font-size: clamp(2rem, 7vw, 3.6rem); line-height: 1.15; max-width: 16ch; margin: 0 auto 1rem;
  }
  #intro p { color: var(--mist); opacity: .85; max-width: 32ch; margin: 0 auto 2.2rem; }
  #open {
    background: var(--gold); color: var(--ink); border: 0; border-radius: 999px;
    padding: .95rem 2.2rem; font-weight: 500; font-size: 1.05rem; animation: bob 3.2s ease-in-out infinite;
  }
  .glow { position: absolute; width: 6px; height: 6px; border-radius: 50%; background: var(--gold); opacity: 0; animation: firefly 7s ease-in-out infinite; }
  .glow:nth-child(1) { left: 18%; bottom: 22%; }
  .glow:nth-child(2) { left: 74%; bottom: 30%; animation-delay: 2.3s; }
  .glow:nth-child(3) { left: 52%; bottom: 14%; animation-delay: 4.6s; }
  @keyframes bob { 50% { transform: translateY(-6px); } }
  @keyframes firefly { 0%, 100% { opacity: 0; transform: translate(0, 0); } 50% { opacity: .9; transform: translate(14px, -50px); box-shadow: 0 0 14px 4px rgba(232, 194, 122, .6); } }

  /* ---------- Reveal ---------- */
  main { opacity: 0; transition: opacity 1.2s ease .5s; }
  main.show { opacity: 1; }

  .hero {
    --kw: clamp(190px, 54vw, 280px);
    min-height: 100svh; display: flex; flex-direction: column; justify-content: space-between;
    padding: 4rem 0 0; position: relative; overflow: hidden; text-align: center;
    background:
      radial-gradient(circle at 82% 16%, rgba(232, 194, 122, .35), transparent 42%),
      linear-gradient(180deg, var(--deep) 0%, var(--canopy) 48%, var(--sage) 100%);
  }
  .hero-text {
    position: relative; z-index: 2; flex: 1; display: grid; place-content: center; padding: 0 1.5rem 1rem;
    text-shadow: 0 2px 14px rgba(13, 33, 29, .85);
  }
  .hero h2 {
    font-family: var(--serif); font-weight: 600; font-optical-sizing: auto;
    font-size: clamp(2.4rem, 9vw, 5rem); line-height: 1.05; margin-bottom: 1rem;
  }
  .hero p { font-size: 1.15rem; max-width: 30ch; margin: 0 auto; color: var(--mist); }
  .koala-name { font-family: var(--serif); font-style: italic; font-size: clamp(1.8rem, 6vw, 2.8rem); color: var(--sand); margin-top: 1.4rem; }

  /* falling eucalyptus leaves */
  .fall { position: absolute; top: -15%; left: var(--x); width: var(--s); z-index: 1; opacity: .7; pointer-events: none;
          animation: fall var(--d) linear var(--dl) infinite paused; }
  main.show .fall { animation-play-state: running; }
  .f1 { --x: 8%;  --s: 22px; --d: 17s; --dl: 1s; }
  .f2 { --x: 24%; --s: 16px; --d: 21s; --dl: 6s; }
  .f3 { --x: 41%; --s: 26px; --d: 19s; --dl: 3s; }
  .f4 { --x: 58%; --s: 15px; --d: 23s; --dl: 9s; }
  .f5 { --x: 72%; --s: 24px; --d: 18s; --dl: 5s; }
  .f6 { --x: 86%; --s: 18px; --d: 22s; --dl: 11s; }
  .f7 { --x: 33%; --s: 13px; --d: 25s; --dl: 14s; }
  @keyframes fall {
    0%   { transform: translate(0, 0) rotate(-20deg); }
    25%  { transform: translate(36px, 28vh) rotate(25deg); }
    50%  { transform: translate(-24px, 58vh) rotate(-30deg); }
    75%  { transform: translate(30px, 86vh) rotate(30deg); }
    100% { transform: translate(-10px, 118vh) rotate(-15deg); }
  }

  /* branch + koala */
  .stage { position: relative; z-index: 2; height: calc(var(--kw) * 1.1 + 150px); }
  .bough {
    position: absolute; left: -4%; right: -4%; bottom: 100px; height: 28px; border-radius: 14px;
    background: linear-gradient(180deg, #7d5d47, var(--bark) 60%, #3f2b20); box-shadow: 0 6px 14px rgba(13, 33, 29, .35);
  }
  .sprig { position: absolute; width: clamp(110px, 30vw, 170px); bottom: calc(114px - clamp(110px, 30vw, 170px) * .85); }
  .sprig svg { display: block; width: 100%; height: auto; transform-origin: 50% 0; animation: sway 6s ease-in-out infinite; }
  .sprig.l { left: 2%; }
  .sprig.r { right: 2%; }
  .sprig.r svg { animation-delay: -3s; }
  @keyframes sway { 50% { transform: rotate(3deg); } }

  .koala {
    position: absolute; left: 50%; bottom: 120px; width: var(--kw); margin-left: calc(var(--kw) / -2);
    opacity: 0; transform: translateY(40px) scale(.94);
  }
  main.show .koala { animation: arrive 1.8s cubic-bezier(.2, .7, .2, 1) .9s forwards; }
  @keyframes arrive { to { opacity: 1; transform: none; } }
  .koala svg { display: block; width: 100%; height: auto; overflow: visible; }
  .koala .body { transform-box: fill-box; transform-origin: 50% 100%; animation: breathe 4.5s ease-in-out 2.8s infinite; }
  .koala .head { transform-box: fill-box; transform-origin: 50% 100%; animation: nod 7s ease-in-out 3s infinite; }
  .koala .eye { transform-box: fill-box; transform-origin: center; animation: blink 6s linear 3s infinite; }
  .koala .ear { transform-box: fill-box; transform-origin: 50% 85%; }
  .koala .ear-l { animation: twitchL 11s ease-in-out 4s infinite; }
  .koala .ear-r { animation: twitchR 13s ease-in-out 8s infinite; }
  @keyframes breathe { 50% { transform: scaleY(1.015); } }
  @keyframes nod { 40%, 60% { transform: rotate(-1.6deg); } }
  @keyframes blink { 0%, 93%, 100% { transform: scaleY(1); } 96% { transform: scaleY(.08); } }
  @keyframes twitchL { 0%, 90%, 100% { transform: rotate(0); } 93% { transform: rotate(-9deg); } 96% { transform: rotate(2deg); } }
  @keyframes twitchR { 0%, 90%, 100% { transform: rotate(0); } 93% { transform: rotate(9deg); } 96% { transform: rotate(-2deg); } }


  /* ---------- Tap interaction ---------- */
  button.koala { background: none; border: 0; padding: 0; cursor: pointer; font: inherit; color: inherit; -webkit-tap-highlight-color: transparent; border-radius: 40%; }
  .koala svg { transform-origin: 50% 100%; }
  .koala.bounce svg { animation: hop .65s ease-out; }
  @keyframes hop {
    0%   { transform: none; }
    30%  { transform: translateY(-16px) scale(.97, 1.04); }
    62%  { transform: translateY(0) scale(1.05, .94); }
    100% { transform: none; }
  }
  .koala .cheek { opacity: 0; transition: opacity .3s; }
  .koala.happy .cheek { opacity: .55; }
  .koala.happy .eye { animation: none; transform: scaleY(.15); }
  .koala .arm-r { transform-box: view-box; transform-origin: 204px 206px; }
  .koala.wave .arm-r { animation: wave 1.7s ease-in-out; }
  @keyframes wave {
    0%, 100% { transform: rotate(0); }
    18% { transform: rotate(-112deg); } 32% { transform: rotate(-96deg); } 46% { transform: rotate(-114deg); }
    60% { transform: rotate(-96deg); } 74% { transform: rotate(-112deg); } 88% { transform: rotate(-60deg); }
  }
  .hearts { position: absolute; inset: 0; z-index: 4; pointer-events: none; }
  .heart { position: absolute; color: #f28b82; animation: heartUp 1.6s ease-out forwards; }
  .heart svg { display: block; width: 100%; height: auto; fill: currentColor; }
  @keyframes heartUp {
    0%   { opacity: 0; transform: translate(0, 10px) scale(.4); }
    15%  { opacity: 1; }
    100% { opacity: 0; transform: translate(var(--dx), -90px) scale(1); }
  }
  .bubble {
    position: absolute; z-index: 5; left: 50%; bottom: calc(120px + var(--kw) * 1.1 + 4px); width: max-content; max-width: min(80vw, 18rem);
    transform: translate(-50%, 8px) scale(.92); opacity: 0; pointer-events: none; transition: opacity .25s, transform .25s;
    background: var(--sand); color: var(--ink); font-family: var(--serif); font-size: 1.05rem; line-height: 1.35;
    padding: .7rem 1.1rem; border-radius: 18px; text-shadow: none; box-shadow: 0 10px 24px -10px rgba(13, 33, 29, .7);
  }
  .bubble::after { content: ""; position: absolute; left: 50%; bottom: -8px; width: 16px; height: 16px; background: var(--sand); transform: translateX(-50%) rotate(45deg); border-radius: 3px; }
  .bubble.on { opacity: 1; transform: translate(-50%, 0) scale(1); }
  .hero .hint {
    display: inline-block; justify-self: center; margin-top: 1.4rem; font-size: .95rem; padding: .35rem 1rem;
    border: 1px solid rgba(211, 232, 218, .55); border-radius: 999px; animation: pulse 2.4s ease-in-out infinite;
  }
  .hint.gone { opacity: 0; animation: none; transition: opacity .4s; }
  @keyframes pulse { 50% { opacity: .5; } }
  @media (prefers-reduced-motion: reduce) {
    .koala.bounce svg, .koala.wave .arm-r, .hint { animation: none; }
    .heart { display: none; }
  }

  /* ---------- Certificate ---------- */
  .cert-wrap { background: var(--sage); padding: 1rem 1.2rem 5rem; }
  .cert {
    max-width: 34rem; margin: 0 auto; background: var(--sand); color: var(--ink); padding: 2.6rem 1.8rem; text-align: center;
    border: 2px solid var(--ink); outline: 1px solid var(--ink); outline-offset: -10px; border-radius: 4px;
    box-shadow: 0 24px 50px -20px rgba(13, 33, 29, .7);
  }
  .cert h3 { font-family: var(--serif); font-weight: 600; font-size: 1.7rem; margin-bottom: 1.4rem; }
  .cert .line { font-size: 1rem; margin: .2rem 0; }
  .cert .big { font-family: var(--serif); font-size: clamp(1.9rem, 7vw, 2.6rem); line-height: 1.15; margin: .3rem 0 1rem; }
  .cert dl { display: grid; grid-template-columns: auto 1fr; gap: .5rem 1.2rem; text-align: left; max-width: 20rem; margin: 1.6rem auto 0; font-size: .95rem; }
  .cert dt { opacity: .65; }
  .cert dd { margin: 0; font-weight: 500; }
  .photo { max-width: 34rem; margin: 0 auto 1.8rem; display: none; }
  .photo img { width: 100%; border-radius: 4px; display: block; }

  /* ---------- Note ---------- */
  .note { background: var(--deep); padding: 5rem 1.5rem 6rem; }
  .note > div { max-width: 32rem; margin: 0 auto; }
  .note h3 { font-family: var(--serif); font-weight: 400; font-size: 2rem; margin-bottom: 1.2rem; }
  .note p { font-family: var(--serif); font-size: 1.2rem; line-height: 1.75; margin-bottom: 1.1rem; max-width: 60ch; }
  .note .sign { font-style: italic; color: var(--gold); }

  @media (prefers-reduced-motion: reduce) {
    #open, .glow, .sprig svg, .koala .body, .koala .head, .koala .eye, .koala .ear { animation: none; }
    .leaves { display: none; }
    #intro, main { transition: none; }
    main.show .koala { animation: none; opacity: 1; transform: none; }
  }
</style>
</head>
<body>
<svg width="0" height="0" style="position:absolute" aria-hidden="true" focusable="false">
  <defs>
    <linearGradient id="leafgrad" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stop-color="#b3d6c3"/><stop offset="1" stop-color="#5a8f7d"/></linearGradient>
    <g id="leafg"><path d="M30 2 C52 30 54 90 30 138 C6 90 8 30 30 2Z" fill="url(#leafgrad)"/><path d="M30 8 L30 130" stroke="#fff" stroke-opacity=".35" stroke-width="1.2" fill="none"/></g>
    <symbol id="sprig" viewBox="0 0 200 170"><use href="#leafg" transform="translate(100 8) rotate(-62) scale(0.8) translate(-30 0)"/><use href="#leafg" transform="translate(100 8) rotate(-38) scale(1) translate(-30 0)"/><use href="#leafg" transform="translate(100 8) rotate(-14) scale(1.1) translate(-30 0)"/><use href="#leafg" transform="translate(100 8) rotate(12) scale(1.05) translate(-30 0)"/><use href="#leafg" transform="translate(100 8) rotate(36) scale(0.95) translate(-30 0)"/><use href="#leafg" transform="translate(100 8) rotate(60) scale(0.75) translate(-30 0)"/><use href="#leafg" transform="translate(100 8) rotate(-26) scale(0.7) translate(-30 0)"/><use href="#leafg" transform="translate(100 8) rotate(24) scale(0.7) translate(-30 0)"/></symbol>
  </defs>
</svg>

<section id="intro" aria-label="Opening">
  <span class="glow" aria-hidden="true"></span><span class="glow" aria-hidden="true"></span><span class="glow" aria-hidden="true"></span>
  <div>
    <h1 id="introTitle">Merry Christmas, Liliana</h1>
    <p>Someone new has joined your family, and they live up in a eucalyptus tree.</p>
    <button id="open" type="button">Tap to meet them</button>
  </div>
</section>

<main id="main" aria-live="polite">
  <section class="hero">
    <div class="leaves" aria-hidden="true"><svg class="fall f1" viewBox="0 0 60 140" aria-hidden="true"><use href="#leafg"/></svg><svg class="fall f2" viewBox="0 0 60 140" aria-hidden="true"><use href="#leafg"/></svg><svg class="fall f3" viewBox="0 0 60 140" aria-hidden="true"><use href="#leafg"/></svg><svg class="fall f4" viewBox="0 0 60 140" aria-hidden="true"><use href="#leafg"/></svg><svg class="fall f5" viewBox="0 0 60 140" aria-hidden="true"><use href="#leafg"/></svg><svg class="fall f6" viewBox="0 0 60 140" aria-hidden="true"><use href="#leafg"/></svg><svg class="fall f7" viewBox="0 0 60 140" aria-hidden="true"><use href="#leafg"/></svg></div>
    <div class="hero-text">
      <h2 id="headline">You’re a koala parent now.</h2>
      <p>We adopted a koala in your name.</p>
      <p class="koala-name" id="koalaName">Maree</p>
      <p class="hint" id="hint">Tap Maree to say hi</p>
    </div>
    <div class="stage">
      <div class="bough" aria-hidden="true"></div>
      <div class="sprig l" aria-hidden="true"><svg viewBox="0 0 200 170"><use href="#sprig"/></svg></div>
      <div class="sprig r" aria-hidden="true"><svg viewBox="0 0 200 170"><use href="#sprig"/></svg></div>
      <button class="koala" id="koala" type="button" aria-label="Say hi to Maree"><svg viewBox="0 0 300 330" aria-hidden="true" focusable="false">
  <defs>
    <radialGradient id="fur" cx=".45" cy=".35" r=".75"><stop offset="0" stop-color="#c1c6c9"/><stop offset=".6" stop-color="#979da3"/><stop offset="1" stop-color="#6d747b"/></radialGradient>
    <radialGradient id="furd" cx=".5" cy=".4" r=".8"><stop offset="0" stop-color="#a5abaf"/><stop offset="1" stop-color="#686f75"/></radialGradient>
    <radialGradient id="ear" cx=".5" cy=".5" r=".55"><stop offset="0" stop-color="#fdfbf7"/><stop offset=".7" stop-color="#ece8de"/><stop offset="1" stop-color="#cdc8bd"/></radialGradient>
    <radialGradient id="chest" cx=".5" cy=".4" r=".65"><stop offset="0" stop-color="#f8f5ef"/><stop offset="1" stop-color="#d9d5ca"/></radialGradient>
    <clipPath id="hc"><ellipse cx="150" cy="120" rx="90" ry="76"/></clipPath>
    <clipPath id="bc"><path d="M68 252 C58 202 94 166 150 166 C206 166 242 202 232 252 C226 298 192 316 150 316 C108 316 74 298 68 252Z"/></clipPath>
  </defs>
  <g class="ear ear-l"><circle cx="64" cy="86" r="46" fill="url(#furd)"/><path d="M56.7 45.5L62.7 39.4M99.0 111.3L99.3 120.6M97.9 115.1L96.9 124.2M62.8 127.8L55.7 131.8M86.8 49.2L94.3 50.3M105.1 91.4L109.8 99.2M81.1 125.7L76.0 131.8M47.6 46.7L52.8 41.3M94.6 55.6L103.4 57.1M80.0 44.2L87.6 44.4M41.2 120.8L32.9 120.7M94.9 54.4L101.8 57.4M82.3 126.3L77.6 134.1M30.5 112.8L23.7 109.3M88.0 50.8L97.4 50.0M32.3 59.5L33.8 51.8M73.4 129.6L67.1 135.8M104.1 97.3L106.0 105.0M21.6 94.7L16.2 88.5M39.1 118.6L30.7 118.2M43.4 121.5L35.3 121.8M105.0 82.5L108.7 88.9M43.9 49.0L48.3 42.6M22.0 86.0L17.2 78.9M19.9 78.1L14.9 69.4M106.3 95.2L110.1 103.6M94.7 54.3L103.5 55.9M35.9 54.2L38.7 46.9M76.5 43.3L85.6 39.5M46.3 47.7L50.6 39.6M61.2 43.1L68.1 37.6M38.5 120.9L30.3 120.0M103.3 101.7L104.2 109.6M106.8 82.9L111.3 89.7M65.7 127.9L59.0 132.1M91.0 116.9L89.6 126.0M23.1 98.4L16.4 92.9M50.5 125.4L43.3 125.9M50.6 126.0L42.0 128.8M21.6 71.8L20.3 63.7M102.1 65.4L107.9 70.2M82.8 125.1L78.7 134.1M36.5 120.5L28.2 119.2M91.9 55.6L100.0 57.0M97.9 61.1L104.8 64.5M105.2 92.0L107.8 99.3M52.2 45.8L57.7 40.0M77.3 127.3L72.0 135.2M39.0 52.5L41.5 43.9M106.2 76.0L110.6 82.2M80.2 44.6L88.4 43.7M91.3 117.6L89.0 125.7M94.9 55.3L104.5 56.3M73.9 127.1L68.2 134.1M38.7 51.7L41.5 43.2M42.4 121.1L34.4 121.1M105.7 98.3L107.4 106.2M20.6 87.5L16.9 80.6M24.0 95.4L16.4 89.8M22.7 68.4L23.0 60.7M30.9 57.2L32.8 49.3M98.7 109.1L97.5 116.4M68.5 44.9L76.1 40.0M25.8 106.0L18.1 101.8M22.9 71.2L20.9 62.7M42.6 124.4L34.7 124.0M53.4 43.2L59.4 36.1M48.0 127.1L38.6 130.2M23.7 98.2L17.3 92.8M102.7 70.9L107.5 76.2M20.9 92.6L14.3 86.1M34.8 120.2L27.1 118.0M65.7 44.7L72.5 42.3M91.4 116.8L89.3 124.7M24.8 71.8L21.4 62.9M36.4 117.1L29.2 115.0M60.6 41.4L67.5 37.8M107.4 94.0L109.4 101.7M106.7 81.2L112.5 87.9M39.3 122.7L30.9 122.1" stroke="#8d949a" stroke-opacity=".75" stroke-width="2" stroke-linecap="round"/><circle cx="64" cy="88" r="31" fill="url(#ear)"/><path d="M49.9 114.3L46.8 108.0M61.1 57.9L66.0 64.7M38.3 104.2L38.3 97.4M36.7 74.4L46.6 74.0M92.7 75.7L89.9 82.2M63.6 115.0L59.1 108.9M67.4 114.6L62.2 107.2M45.8 63.2L54.8 68.0M70.3 115.6L64.3 112.3M84.5 62.1L85.2 69.5M64.3 54.7L69.5 60.0M49.3 112.1L49.9 102.3M80.2 112.1L72.4 108.6M35.0 94.8L42.1 88.1M71.9 116.5L65.4 112.3M69.9 55.1L74.3 60.7M85.0 61.9L85.6 69.4M92.1 90.3L82.4 92.8M95.6 87.9L90.8 93.1M61.5 57.7L66.7 61.8M52.4 60.1L58.9 63.3M90.9 70.9L85.5 79.1M91.9 82.4L87.7 87.7M72.0 56.3L76.3 61.4M35.1 85.1L41.3 80.7M86.2 103.2L76.5 100.5M51.2 114.8L47.9 108.7M35.5 88.3L41.2 83.2M77.3 113.7L70.5 112.0M61.8 56.1L67.3 59.9M45.8 109.9L47.9 100.2M47.1 109.4L49.3 99.6M87.0 65.3L86.6 72.6M76.8 112.1L70.5 110.8M92.9 94.1L85.9 97.2M36.4 75.7L41.6 72.1M52.4 57.7L59.4 62.1M34.7 76.7L44.9 75.4M85.7 64.0L85.2 71.8M51.7 113.0L51.7 102.9M41.6 105.2L43.0 97.7M83.9 111.0L77.2 111.8M39.3 66.1L46.6 65.1M41.4 67.1L48.4 66.4M73.1 113.0L66.5 106.2M70.7 55.1L75.4 60.1M53.9 58.5L60.6 63.8M36.1 77.1L46.1 76.1M95.0 86.2L86.4 90.7M33.7 84.1L43.3 80.4M67.0 116.4L61.6 108.9M41.7 107.3L42.4 99.6M34.0 81.0L42.2 77.7M50.6 113.4L49.3 105.3M69.1 116.0L63.2 111.8" stroke="#fff" stroke-opacity=".6" stroke-width="1.6" stroke-linecap="round"/></g>
  <g class="ear ear-r"><circle cx="236" cy="86" r="46" fill="url(#furd)"/><path d="M272.0 62.7L280.5 66.0M193.5 80.1L191.1 72.7M264.0 120.8L261.1 129.0M193.4 79.5L188.8 71.4M239.0 127.6L232.2 133.8M193.8 96.8L186.4 91.0M271.0 58.5L277.4 62.5M203.4 116.1L194.1 114.4M265.8 115.1L263.5 122.4M269.9 111.5L270.0 120.8M193.6 80.3L191.7 73.1M200.4 113.5L191.6 110.6M195.2 99.4L187.6 94.2M238.3 44.5L245.6 39.7M207.1 118.0L199.6 115.8M206.9 116.7L199.0 114.8M277.5 90.7L281.5 98.2M275.0 100.8L277.5 109.3M229.5 127.8L222.1 130.1M256.9 50.3L265.4 49.5M262.4 53.6L270.4 54.8M247.4 44.1L255.4 42.1M277.2 97.6L279.0 105.5M226.2 45.0L232.0 39.4M209.6 50.5L213.1 43.1M203.4 114.6L193.9 113.0M252.1 127.9L246.9 135.5M205.6 117.4L197.9 115.1M275.7 104.9L276.2 113.2M193.6 79.1L188.8 70.8M237.8 44.9L245.0 40.4M194.3 96.0L187.0 90.2M199.1 107.9L190.2 104.6M196.1 101.9L189.2 96.9M255.8 47.0L264.8 45.6M202.4 109.8L194.2 107.1M194.4 71.4L191.7 62.5M266.9 114.3L264.4 121.2M253.0 48.3L260.3 48.4M236.9 42.8L243.9 40.2M217.6 46.2L222.3 39.2M277.2 100.8L278.6 109.0M197.1 63.4L196.1 53.9M264.8 56.0L272.4 58.0M195.2 81.3L189.7 73.5M229.5 127.5L222.1 130.2M234.6 130.4L227.0 134.8M193.4 83.1L191.2 76.0M221.1 127.9L212.0 130.7M262.1 53.1L269.5 54.7M276.9 99.9L278.3 107.9M194.1 95.6L187.8 89.6M206.6 119.0L199.1 116.7M273.8 65.0L279.5 69.8M219.1 125.7L210.9 126.6M197.2 69.2L196.6 61.4M248.0 45.6L256.4 42.6M250.0 45.0L258.2 43.3M275.2 69.0L283.6 73.4M276.0 101.2L278.1 109.7M278.4 99.5L278.8 107.1M201.7 62.3L200.7 52.8M195.0 69.5L193.6 61.0M215.9 47.2L220.6 40.7M246.8 129.0L240.5 133.7M272.4 65.4L278.2 69.8M272.5 110.9L273.3 120.7M198.5 108.3L191.8 103.9M272.3 61.6L278.8 65.8M277.0 101.3L277.1 108.8M257.7 49.9L265.4 50.5M199.2 65.2L198.6 56.7M261.3 122.8L257.4 130.0M258.6 51.1L267.7 50.2M278.2 80.7L281.7 87.1M204.2 115.8L196.9 113.0M196.3 74.3L194.1 66.4M230.2 43.7L236.6 37.6M269.4 115.2L266.9 122.5M275.9 65.2L284.9 69.1" stroke="#8d949a" stroke-opacity=".75" stroke-width="2" stroke-linecap="round"/><circle cx="236" cy="88" r="31" fill="url(#ear)"/><path d="M207.2 81.2L213.5 77.4M236.1 56.0L240.3 65.0M261.0 102.5L251.4 101.4M211.4 68.6L217.7 66.6M254.6 108.4L245.8 104.3M252.3 62.1L250.6 71.8M265.8 92.1L255.9 94.5M218.3 112.4L218.3 103.4M263.9 95.1L256.6 97.6M236.5 117.0L231.1 112.4M242.9 57.6L246.9 62.6M209.6 75.7L217.4 74.1M243.2 56.5L246.5 63.7M265.4 92.3L260.3 96.6M218.8 63.3L226.4 66.1M218.2 109.5L219.1 100.9M250.8 110.6L242.7 104.9M220.6 113.3L220.9 103.5M207.6 89.5L211.0 84.1M256.6 66.4L255.1 74.1M208.3 79.6L215.4 76.6M251.5 111.9L244.0 108.7M216.7 107.4L217.2 99.9M244.2 113.3L238.2 110.0M256.8 64.3L253.8 73.6M267.6 89.0L260.7 93.5M243.7 56.7L246.2 65.2M240.0 116.7L234.1 113.0M233.5 114.0L229.5 107.8M207.0 82.7L216.2 79.6M262.2 101.3L255.3 103.3M210.3 68.5L219.3 68.9M262.8 97.0L254.6 98.5M264.0 83.0L257.4 88.0M224.8 56.8L231.7 60.2M247.1 58.3L247.7 68.2M267.7 88.1L261.4 93.0M212.3 101.6L213.9 94.9M232.9 55.4L238.6 59.3M220.0 109.7L218.6 103.1M241.6 114.8L235.8 106.5M267.2 85.5L260.9 90.6M204.9 86.5L213.7 81.9M236.3 55.5L241.5 60.2M213.8 63.8L222.9 66.3M261.8 102.9L254.3 104.1M252.7 113.1L244.5 109.3M235.2 57.5L239.5 65.7M265.2 73.8L259.7 81.3M251.5 58.9L252.2 67.4M207.2 98.4L212.9 90.8M256.1 64.8L252.7 74.3M204.8 79.7L210.1 75.1M266.5 79.9L262.6 86.0M251.2 61.4L253.0 68.0" stroke="#fff" stroke-opacity=".6" stroke-width="1.6" stroke-linecap="round"/></g>
  <g class="body">
    <path d="M68 252 C58 202 94 166 150 166 C206 166 242 202 232 252 C226 298 192 316 150 316 C108 316 74 298 68 252Z" fill="url(#fur)"/>
    <g clip-path="url(#bc)" fill="none" stroke-linecap="round" stroke-width="1.1"><path d="M204 202l6 -1M227 259l6 4M123 268l-4 7M169 224l3 0M223 252l5 4M206 240l7 5M170 234l5 -3M101 268l-7 5M184 234l4 1M101 225l-5 -2M185 215l6 -1M146 189l-1 -1M193 194l2 -4M78 244l-7 6M218 281l5 5M215 251l4 4M193 266l7 4M103 237l-5 4M218 222l5 -1M184 197l3 -1M102 195l-6 -2M195 214l4 2M211 223l3 0M216 260l6 2M164 183l-1 -4M192 194l1 -1M172 254l5 4M172 297l1 9M197 237l4 3M212 222l7 3M123 188l-3 -2M139 258l-2 10M114 297l-3 9M153 261l1 7M190 194l1 -3M165 260l3 7M149 255l0 7M131 182l-1 -4M79 270l-5 3M128 239l-5 -0M205 223l4 -0M100 239l-5 2M137 256l-2 7M178 208l4 -0M174 205l3 -2M111 285l-2 9M104 248l-5 3M109 236l-5 3M218 277l6 6M142 265l-3 8M112 203l-5 -0M127 272l-1 8M161 253l7 6M224 243l5 1M138 302l1 8M81 222l-7 2M214 259l6 6M202 250l6 6M203 272l7 7M164 239l7 2M171 231l5 -0M195 214l5 -1M127 219l-3 -4M150 244l-2 -2M79 270l-4 4M163 254l4 9M153 258l0 9M122 274l-5 9M185 260l5 3M130 267l-5 8M138 280l-4 7M84 219l-5 -3M153 177l3 -3M228 239l5 1M152 256l2 7M176 276l6 8M132 313l-0 10M218 272l4 5M150 266l1 9M165 237l3 -1" stroke="#d5dadc" stroke-opacity=".22"/><path d="M204 220l5 2M84 208l-8 2M166 225l3 -1M138 279l-0 7M213 216l7 0M99 233l-4 1M147 314l1 8M122 192l-0 -2M162 178l1 -2M120 204l-4 -0M183 223l4 -2M121 299l-3 10M151 200l-0 -2M191 207l6 1M124 204l-2 -1M153 264l3 10M127 287l-3 7M114 288l-2 9M122 255l-4 5M112 200l-6 -0M106 236l-6 -1M183 225l5 -1M190 205l5 1M176 191l0 -5M197 298l4 5M111 231l-5 4M178 191l5 -1M193 206l5 -2M221 276l5 3M189 234l7 3M176 246l6 0M136 257l-4 4M102 264l-7 2M159 205l-1 -2M132 195l-2 -1M191 289l4 6M153 244l5 4M78 268l-6 6M160 307l3 9M170 247l7 6M122 196l-4 0M140 178l-2 -3M123 189l-3 0M72 253l-5 4M181 205l2 -1M218 214l5 -1M115 192l-1 -2M124 265l-5 8M163 281l0 10M149 255l1 8M188 188l4 -4M138 193l-0 -1M207 240l6 1M153 239l2 -2M109 244l-5 2M115 247l-7 -0M185 277l5 6M179 215l4 -3M186 244l6 0M124 271l-4 8M163 234l2 -1M156 205l1 -3M95 270l-4 7M160 298l-0 7M128 189l1 -3M97 229l-6 4M93 215l-4 -1M224 268l6 8M118 308l-4 9M75 230l-7 -0" stroke="#4f565c" stroke-opacity=".18"/></g>
    <ellipse cx="150" cy="248" rx="46" ry="60" fill="url(#chest)"/>
    <path d="M96 204 C66 224 54 266 62 300" fill="none" stroke="url(#furd)" stroke-width="36" stroke-linecap="round"/>
    <path d="M50 306 l-2 9 M62 309 l0 10 M74 306 l3 9" fill="none" stroke="#efe9dc" stroke-width="3" stroke-linecap="round"/>
    <g class="arm-r"><path d="M204 204 C234 224 246 266 238 300" fill="none" stroke="url(#furd)" stroke-width="36" stroke-linecap="round"/>
    <path d="M226 306 l-3 9 M238 309 l0 10 M250 306 l2 9" fill="none" stroke="#efe9dc" stroke-width="3" stroke-linecap="round"/></g>
    <ellipse cx="108" cy="308" rx="34" ry="17" fill="url(#furd)"/><ellipse cx="192" cy="308" rx="34" ry="17" fill="url(#furd)"/>
    <g stroke="#efe9dc" stroke-width="3" stroke-linecap="round"><path d="M84 316 l-2 7 M97 322 l0 7 M110 324 l1 7"/><path d="M216 316 l2 7 M203 322 l0 7 M190 324 l-1 7"/></g>
  </g>
  <g class="head">
    <ellipse cx="150" cy="120" rx="90" ry="76" fill="url(#fur)"/>
    <g clip-path="url(#hc)" fill="none" stroke-linecap="round" stroke-width="1.1"><path d="M115 60l-1 -3M222 88l2 -2M86 146l-4 1M141 90l-0 -6M99 145l-6 3M196 88l3 -0M134 181l0 5M203 145l3 3M214 87l5 -3M66 120l-7 -0M106 113l-7 -0M85 76l-5 -2M168 83l-0 -5M70 103l-6 2M173 60l0 -4M123 55l-0 -7M119 83l-1 -3M156 59l0 -3M102 103l-6 -0M157 186l1 4M95 134l-3 1M102 169l-5 2M94 75l-4 -1M218 126l6 1M200 126l6 -1M195 64l1 -3M215 72l3 -3M98 147l-4 3M138 67l-4 -5M84 125l-5 -1M161 187l3 4M100 85l-3 -4M162 182l-1 5M74 118l-4 2M182 59l5 -4M82 116l-4 -0M89 94l-2 -2M214 82l4 -5M177 190l5 5M155 78l-1 -4M112 91l-3 -3M150 66l-0 -3M88 125l-3 -1M214 116l6 -0M101 63l-6 -3M106 78l-4 -3M82 119l-7 2M112 101l-5 0M90 131l-3 3M68 110l-3 1M111 77l-3 -4M200 162l4 5M128 95l-1 -3M195 159l6 2M78 135l-6 1M187 169l2 2M77 102l-6 1M197 80l2 -4M196 71l6 -4M203 153l3 2M79 81l-3 -3M184 168l2 4M143 54l1 -4M140 84l-4 -6M92 146l-4 4M214 132l5 3M140 90l-3 -3M100 83l-3 -2M201 159l3 1M110 178l-4 2M181 90l3 -3M149 74l3 -6M140 58l-2 -3M98 82l-5 -4M200 113l5 -1M125 98l-4 -1M104 80l-4 -3M229 125l3 0M179 183l2 5M179 91l2 -4M128 75l-1 -3M227 125l4 -1M134 81l-2 -7M187 70l5 -4M151 71l2 -4M214 76l4 -5M149 67l-1 -4M79 109l-7 1M125 96l-3 -1M106 100l-2 -3M214 116l4 -2M89 103l-2 -2M132 192l-2 3M118 84l-2 -5M102 173l-2 4M97 125l-6 -2M127 80l-3 -4M171 96l2 -4M69 130l-5 -0M97 113l-6 -1M183 54l3 -3M198 70l2 -3M151 76l2 -5M145 194l-3 6M223 120l6 -1M94 104l-4 0M101 150l-4 1M186 67l2 -4M209 140l3 -0M132 87l-4 -5M123 69l-1 -4M142 63l-3 -4M79 87l-6 -3M72 128l-7 -1M235 108l5 1M207 74l5 -4M94 110l-4 -1M175 91l3 -4M148 77l1 -6M142 66l-1 -3" stroke="#dfe3e4" stroke-opacity=".25"/><path d="M76 116l-4 2M201 62l4 -2M92 83l-4 -2M73 136l-4 0M225 141l6 2M210 83l5 -0M122 183l-1 3M214 81l6 -3M71 101l-5 0M168 71l2 -4M130 83l-5 -3M131 78l-5 -4M90 152l-5 3M112 90l-6 -1M207 173l6 2M199 123l5 1M117 180l-4 5M192 83l4 -3M208 135l6 0M102 77l-4 -6M199 95l4 -0M164 92l1 -5M119 58l-3 -2M189 177l5 3M176 87l1 -3M201 71l3 -4M107 173l-2 4M220 154l5 -0M137 185l-0 6M158 73l2 -3M148 189l1 5M107 73l-3 -4M91 83l-3 -4M97 122l-6 0M201 159l4 2M182 178l4 3M205 146l5 0M88 90l-5 -4M100 95l-3 -2M116 68l-1 -6M70 107l-5 -4M197 117l5 -2M130 188l-2 4M78 151l-5 3M232 116l6 0M134 76l-1 -6M205 170l3 5M70 114l-5 -2M176 80l2 -4M87 161l-4 1M70 145l-6 2M216 134l7 1M92 167l-4 4M105 110l-5 1M120 83l-5 -3M128 72l-4 -4M212 157l5 3M144 89l-1 -3M217 101l4 0M125 81l-2 -3M106 79l-4 -3M182 102l6 -0M181 80l1 -3M119 61l-0 -6M172 186l1 7M89 169l-5 4M161 83l0 -4M143 59l-1 -5M155 184l2 4M215 89l5 -1M151 84l0 -7M181 188l2 4M177 187l4 4M227 139l4 -1M182 188l0 5M186 73l4 -3M162 82l1 -5M212 145l3 3M132 50l-0 -4M194 78l3 -2M176 172l3 6M112 176l-2 6M127 187l-4 4M163 88l-0 -7M170 92l3 -6M211 87l2 -3M164 85l4 -5M161 189l3 5M143 71l-2 -6M208 122l6 -2" stroke="#4f565c" stroke-opacity=".2"/></g>
    <ellipse cx="150" cy="152" rx="50" ry="34" fill="#d8dbdb" opacity=".8"/>
    <g class="eyes"><ellipse class="eye" cx="110" cy="112" rx="5.6" ry="6" fill="#0b0d0f"/><ellipse class="eye" cx="190" cy="112" rx="5.6" ry="6" fill="#0b0d0f"/>
    <circle cx="108.4" cy="110" r="1.8" fill="#fff" opacity=".85"/><circle cx="188.4" cy="110" r="1.8" fill="#fff" opacity=".85"/></g>
    <ellipse class="cheek" cx="90" cy="140" rx="15" ry="9" fill="#f2a6a0"/><ellipse class="cheek" cx="210" cy="140" rx="15" ry="9" fill="#f2a6a0"/>
    <path d="M123 103 C123 94 177 94 177 103 C182 124 172 152 150 152 C128 152 118 124 123 103Z" fill="#15171a"/>
    <ellipse cx="138" cy="110" rx="10" ry="4.5" fill="#fff" opacity=".2" transform="rotate(-14 138 110)"/>
    <path d="M141 140 C144 143 147 143 149 141 M159 140 C156 143 153 143 151 141" fill="none" stroke="#3a3d41" stroke-width="1.4" stroke-linecap="round"/>
    <path d="M150 152 L150 160 M136 166 C143 171 148 166 150 160 C152 166 157 171 164 166" fill="none" stroke="#3b3f43" stroke-width="2" stroke-linecap="round"/>
  </g>
</svg></button>
      <div class="hearts" id="hearts" aria-hidden="true"></div>
      <div class="bubble" id="bubble" role="status" aria-live="polite"></div>
    </div>
  </section>

  <section class="cert-wrap" aria-label="Adoption certificate">
    <figure class="photo" id="photoBox"><img id="photo" alt=""></figure>
    <div class="cert">
      <h3>Certificate of adoption</h3>
      <p class="line">This certifies that</p>
      <p class="big" id="certName">Liliana</p>
      <p class="line">is the proud adoptive parent of</p>
      <p class="big" id="certKoala">Maree</p>
      <dl>
        <dt>Adopted by</dt><dd id="from">YOUR NAME &amp; YOUR GIRLFRIEND’S NAME</dd>
        <dt>Through</dt><dd id="org">ORGANIZATION NAME</dd>
        <dt>Lives in</dt><dd id="place">WHERE THEY LIVE</dd>
        <dt>Date</dt><dd id="date">Christmas 2026</dd>
      </dl>
    </div>
  </section>

  <section class="note" aria-label="A note for you">
    <div>
      <h3>A note for you</h3>
      <div id="noteBody"></div>
      <p class="sign" id="sign">With love</p>
    </div>
  </section>
</main>

<script>
  // ====== EDIT THIS PART ======
  const GIFT = {
    herName: "Liliana",
    koalaName: "Maree",
    from: "YOUR NAME & YOUR GIRLFRIEND’S NAME",
    organization: "ORGANIZATION NAME",
    homeRange: "WHERE THEY LIVE",
    date: "Christmas 2026",
    photo: "",            // e.g. "koala.jpg" (put the file next to index.html). Leave "" for none.
    note: [
      "Write your personal note here.",
      "Each string in this list becomes its own paragraph."
    ],
    sign: "With love, YOUR NAME"
  };
  // ============================

  const $ = id => document.getElementById(id);
  $("introTitle").textContent = "Merry Christmas, " + GIFT.herName;
  $("koalaName").textContent = GIFT.koalaName;
  $("certName").textContent = GIFT.herName;
  $("certKoala").textContent = GIFT.koalaName;
  $("from").textContent = GIFT.from;
  $("org").textContent = GIFT.organization;
  $("place").textContent = GIFT.homeRange;
  $("date").textContent = GIFT.date;
  $("sign").textContent = GIFT.sign;
  GIFT.note.forEach(t => { const p = document.createElement("p"); p.textContent = t; $("noteBody").appendChild(p); });
  if (GIFT.photo) {
    $("photo").src = GIFT.photo;
    $("photo").alt = GIFT.koalaName;
    $("photoBox").style.display = "block";
  }

  $("open").addEventListener("click", () => {
    $("intro").classList.add("gone");
    $("main").classList.add("show");
    window.scrollTo(0, 0);
    setTimeout(() => { $("intro").style.display = "none"; }, 1500);
  });

  // ---- tap the koala ----
  const koalaBtn = $("koala"), bubble = $("bubble"), hearts = $("hearts"), hint = $("hint");
  hint.textContent = "Tap " + GIFT.koalaName + " to say hi";
  koalaBtn.setAttribute("aria-label", "Say hi to " + GIFT.koalaName);
  const lines = [
    "Hi, " + GIFT.herName + "! I’m " + GIFT.koalaName + ".",
    "Merry Christmas!",
    "I hear you’re my new parent.",
    "I’m very good at napping.",
    "Is it snack time? Eucalyptus, please.",
    "Okay, one more cuddle."
  ];
  const HEART = '<svg viewBox="0 0 24 24"><path d="M12 21s-7-4.6-9.3-9.1C1 8.5 3 5 6.3 5c2 0 3.5 1.1 4.2 2.4h3C14.2 6.1 15.7 5 17.7 5 21 5 23 8.5 21.3 11.9 19 16.4 12 21 12 21z"/></svg>';
  let taps = 0, bubbleTimer, happyTimer;
  const replay = (cls, ms) => { koalaBtn.classList.remove(cls); void koalaBtn.offsetWidth; koalaBtn.classList.add(cls); setTimeout(() => koalaBtn.classList.remove(cls), ms); };
  function spawnHeart() {
    const h = hearts.getBoundingClientRect(), k = koalaBtn.getBoundingClientRect();
    const el = document.createElement("span");
    el.className = "heart";
    el.innerHTML = HEART;
    el.style.cssText = "left:" + (k.left - h.left + k.width * (.28 + Math.random() * .44)) + "px;top:" + (k.top - h.top + k.height * .1) + "px;width:" + (16 + Math.random() * 12) + "px;--dx:" + (Math.random() * 60 - 30) + "px";
    hearts.appendChild(el);
    setTimeout(() => el.remove(), 1700);
  }
  koalaBtn.addEventListener("click", () => {
    hint.classList.add("gone");
    const waves = taps % 2 === 0;
    bubble.textContent = lines[taps % lines.length];
    taps++;
    replay("bounce", 650);
    if (waves) replay("wave", 1700);
    koalaBtn.classList.add("happy");
    clearTimeout(happyTimer);
    happyTimer = setTimeout(() => koalaBtn.classList.remove("happy"), 1800);
    for (let i = 0; i < 3; i++) setTimeout(spawnHeart, i * 140);
    bubble.classList.add("on");
    clearTimeout(bubbleTimer);
    bubbleTimer = setTimeout(() => bubble.classList.remove("on"), 3400);
  });
</script>
</body>
</html>
