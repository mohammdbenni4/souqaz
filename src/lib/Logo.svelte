<script>
  /**
   * Souq AZ mark — mobile classifieds: a phone showing a listing, moving fast.
   *
   * Same idea as before, rebuilt as a horizontal lockup so the parts stop
   * fighting. Previously the wordmark was set at 72px across a 115-wide phone
   * box, so "Souq" burst out of the frame on both sides, collided with the
   * speed lines, and dropped its descender onto the AZ. Now the trail, the
   * device and the wordmark each own a band of the canvas and never overlap:
   *
   *   ≡  [phone]  Souq
   *               ───→
   *
   * The phone also carries a listing on its screen — thumbnail, two rows, an
   * orange chip — so it reads as a device showing an ad rather than an empty
   * outline, and it echoes the wall of cards behind the logo at 1/8 scale.
   *
   * The A / Z monogram above is the keystone of the lockup, which is why the
   * mark itself no longer repeats "AZ".
   */
  let { delay = 0 } = $props();
</script>

<div class="logo" style="--base-delay:{delay}ms" aria-label="Souq AZ">
  <!-- monogram crest -->
  <div class="crest" aria-hidden="true">
    <span class="letter a">A</span>
    <span class="spark"></span>
    <span class="letter z">Z</span>
  </div>

  <div class="mark">
    <div class="halo" aria-hidden="true"></div>

    <svg viewBox="0 0 310 136" role="img" aria-hidden="true">
      <defs>
        <linearGradient id="logo-chip" x1="0" y1="0" x2="1" y2="0">
          <stop offset="0%" stop-color="#ea7a2c" />
          <stop offset="100%" stop-color="#ffb27a" />
        </linearGradient>
      </defs>

      <!-- motion trail, right-aligned to the device so it reads as speed -->
      <g class="lines" stroke-linecap="round" stroke-width="8" fill="none">
        <line class="l l1" x1="16" y1="42" x2="44" y2="42" />
        <line class="l l2 accent" x1="0" y1="68" x2="44" y2="68" />
        <line class="l l3" x1="22" y1="94" x2="44" y2="94" />
      </g>

      <!-- device -->
      <path
        class="phone"
        pathLength="1"
        fill="none"
        stroke-width="8"
        stroke-linejoin="round"
        d="M78 6 H118 A22 22 0 0 1 140 28 V108 A22 22 0 0 1 118 130 H78 A22 22 0 0 1 56 108 V28 A22 22 0 0 1 78 6 Z"
      />
      <g class="notch">
        <rect x="87" y="18" width="22" height="4.5" rx="2.25" />
        <circle cx="115" cy="20.3" r="2.8" />
      </g>

      <!-- the listing on the screen -->
      <g class="screen">
        <rect class="thumb" style="--k:0" x="68" y="34" width="60" height="32" rx="7" />
        <rect class="row" style="--k:1" x="68" y="74" width="60" height="6.5" rx="3.25" />
        <rect class="row dim" style="--k:2" x="68" y="86" width="38" height="5" rx="2.5" />
        <rect class="chip" style="--k:3" x="68" y="100" width="32" height="10" rx="5" fill="url(#logo-chip)" />
      </g>

      <!-- wordmark -->
      <text class="word" x="156" y="74" text-anchor="start" direction="ltr">
        <tspan>Sou</tspan><tspan class="accent-fill">q</tspan>
      </text>

      <!-- the A-to-Z run, drawn under the wordmark -->
      <g class="arrow accent" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" fill="none">
        <path class="shaft" pathLength="1" d="M159 102 H284" />
        <polyline class="head" points="274,94.5 284,102 274,109.5" />
      </g>
    </svg>
  </div>
</div>

<style>
  .logo {
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: clamp(0.2rem, 1.3vh, 0.7rem);
    width: min(340px, 76vw);
  }

  .mark {
    position: relative;
    width: 100%;
    aspect-ratio: 310 / 136;
  }

  svg {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: visible;
  }

  /* Soft bloom sitting behind the mark — the "light source". */
  .halo {
    position: absolute;
    inset: -45% -15%;
    background: radial-gradient(
      50% 50% at 50% 55%,
      rgba(255, 255, 255, 0.95),
      rgba(255, 244, 234, 0.6) 42%,
      transparent 72%
    );
    filter: blur(26px);
    opacity: 0;
    animation: halo-in 2.4s var(--ease-out) forwards,
      halo-breathe 7s var(--ease-in-out) 2.4s infinite;
    animation-delay: var(--base-delay), calc(var(--base-delay) + 2.4s);
  }

  /* ---- A / Z monogram ---- */

  .crest {
    position: relative;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: clamp(0.5rem, 3.2vw, 1.05rem);
    /* Latin monogram inside an RTL document — pin the reading order so the A
       always sits on the left. */
    direction: ltr;
    font-family: var(--font-lat);
    font-weight: 700;
    font-size: clamp(2rem, 8.4vw, 2.9rem);
    line-height: 1;
    letter-spacing: 0.06em;
    /* Real depth for the fly-in: the letters swing in on their own Y axis. */
    perspective: 700px;
  }

  /* Light pooling behind the monogram, same language as the mark's halo. */
  .crest::before {
    content: '';
    position: absolute;
    inset: -70% -18%;
    background: radial-gradient(
      50% 50% at 50% 52%,
      rgba(255, 255, 255, 0.92),
      rgba(255, 233, 213, 0.5) 44%,
      transparent 74%
    );
    filter: blur(20px);
    opacity: 0;
    pointer-events: none;
    animation: halo-in 1.8s var(--ease-out) forwards,
      halo-breathe 6.5s var(--ease-in-out) infinite;
    animation-delay: calc(var(--base-delay) + 0.1s), calc(var(--base-delay) + 1.9s);
  }

  /* Gradient-filled glyphs: background-size > 100% leaves room for the sheen
     to travel across them without the resting fill colour changing. */
  .letter {
    display: inline-block;
    background-size: 260% 100%;
    background-position: 100% 0;
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    -webkit-text-fill-color: transparent;
    opacity: 0;
    will-change: transform, opacity;
  }

  .a {
    background-image: linear-gradient(
      116deg,
      var(--navy-700) 30%,
      var(--navy-500) 44%,
      #8ea0c2 50%,
      var(--navy-500) 56%,
      var(--navy-700) 70%
    );
    animation:
      crest-in-left 1.2s var(--ease-out) forwards,
      crest-float 6.5s var(--ease-in-out) infinite,
      sheen 6.5s var(--ease-in-out) infinite;
    animation-delay:
      calc(var(--base-delay) + 0.05s),
      calc(var(--base-delay) + 1.35s),
      calc(var(--base-delay) + 2.2s);
  }

  .z {
    background-image: linear-gradient(
      116deg,
      var(--orange-600) 30%,
      var(--orange-500) 44%,
      #ffd7b4 50%,
      var(--orange-500) 56%,
      var(--orange-600) 70%
    );
    animation:
      crest-in-right 1.2s var(--ease-out) forwards,
      crest-float 6.5s var(--ease-in-out) infinite,
      sheen 6.5s var(--ease-in-out) infinite;
    /* half a cycle behind the A, so the pair breathes instead of bobbing */
    animation-delay:
      calc(var(--base-delay) + 0.2s),
      calc(var(--base-delay) + 4.6s),
      calc(var(--base-delay) + 2.55s);
  }

  /* The diamond the two letters converge on. Turning 180° per cycle means the
     square lands back on itself — the loop has no seam. */
  .spark {
    width: 0.3em;
    height: 0.3em;
    flex: none;
    border-radius: 3px;
    background: linear-gradient(135deg, var(--orange-400), var(--orange-600));
    box-shadow: 0 0 14px rgba(234, 122, 44, 0.55);
    opacity: 0;
    transform: rotate(45deg) scale(0);
    animation:
      spark-in 0.9s var(--ease-out) forwards,
      spark-turn 5.2s var(--ease-in-out) infinite;
    animation-delay: calc(var(--base-delay) + 0.75s), calc(var(--base-delay) + 1.7s);
  }

  /* ---- the mark ---- */

  .phone,
  .lines .l {
    stroke: var(--navy-500);
  }
  .notch {
    fill: var(--navy-500);
  }
  .accent {
    stroke: var(--orange-500);
  }
  .accent-fill {
    fill: var(--orange-500);
  }

  .thumb {
    fill: rgba(43, 66, 114, 0.11);
  }
  .row {
    fill: rgba(43, 66, 114, 0.34);
  }
  .row.dim {
    fill: rgba(43, 66, 114, 0.16);
  }

  .word {
    font-family: var(--font-lat);
    font-weight: 600;
    font-size: 54px;
    letter-spacing: -1.5px;
    fill: var(--navy-500);
  }

  /* ---- entrance choreography ---- */

  .phone {
    stroke-dasharray: 1;
    stroke-dashoffset: 1;
    animation: draw 1.5s var(--ease-out) forwards;
    animation-delay: var(--base-delay);
  }

  .notch {
    opacity: 0;
    animation: rise 0.9s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 0.95s);
  }

  /* The screen fills in only once the outline has closed around it. */
  .screen > * {
    opacity: 0;
    transform-box: fill-box;
    transform-origin: left center;
    animation: screen-in 0.75s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 1.05s + var(--k) * 90ms);
  }
  .chip {
    animation:
      screen-in 0.75s var(--ease-out) forwards,
      chip-glow 4.5s var(--ease-in-out) infinite;
    animation-delay: calc(var(--base-delay) + 1.32s), calc(var(--base-delay) + 2.6s);
  }

  .word {
    opacity: 0;
    transform-box: fill-box;
    transform-origin: center;
    animation: word-in 1.1s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 1.35s);
  }

  /* The shaft draws itself left to right and the head lands at the end of the
     run — the A-to-Z journey, not a shape sliding into place. */
  .shaft {
    stroke-dasharray: 1;
    stroke-dashoffset: 1;
    animation: draw 0.9s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 1.65s);
  }
  .head {
    opacity: 0;
    transform-box: fill-box;
    transform-origin: center;
    animation: head-in 0.55s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 2.35s);
  }

  .lines .l {
    opacity: 0;
    animation: line-in 1s var(--ease-out) forwards,
      line-shimmer 3.4s var(--ease-in-out) infinite;
  }
  .l1 { animation-delay: calc(var(--base-delay) + 0.55s), calc(var(--base-delay) + 2.2s); }
  .l2 { animation-delay: calc(var(--base-delay) + 0.65s), calc(var(--base-delay) + 2.45s); }
  .l3 { animation-delay: calc(var(--base-delay) + 0.75s), calc(var(--base-delay) + 2.7s); }

  /* ---- keyframes ---- */

  @keyframes draw {
    from { stroke-dashoffset: 1; }
    to { stroke-dashoffset: 0; }
  }
  @keyframes rise {
    from { opacity: 0; transform: translateY(8px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes screen-in {
    0% { opacity: 0; transform: translateY(6px) scaleX(0.75); }
    100% { opacity: 1; transform: translateY(0) scaleX(1); }
  }
  @keyframes chip-glow {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.6; }
  }
  @keyframes word-in {
    0% { opacity: 0; transform: translateX(-10px) scale(0.9); filter: blur(6px); }
    100% { opacity: 1; transform: translateX(0) scale(1); filter: blur(0); }
  }
  @keyframes head-in {
    0% { opacity: 0; transform: translateX(-10px); }
    100% { opacity: 1; transform: translateX(0); }
  }
  @keyframes line-in {
    0% { opacity: 0; transform: translateX(-40px) scaleX(0.4); }
    100% { opacity: 1; transform: translateX(0) scaleX(1); }
  }
  @keyframes line-shimmer {
    0%, 100% { opacity: 1; }
    50% { opacity: 0.45; }
  }
  @keyframes halo-in {
    from { opacity: 0; transform: scale(0.7); }
    to { opacity: 1; transform: scale(1); }
  }
  @keyframes halo-breathe {
    0%, 100% { opacity: 0.85; transform: scale(1); }
    50% { opacity: 1; transform: scale(1.09); }
  }

  /* The letters swing in from the outside on their own Y axis and overshoot
     the centre by a hair before settling — the tilt is what sells the weight. */
  @keyframes crest-in-left {
    0% {
      opacity: 0;
      transform: translateX(-0.85em) rotateY(-72deg) scale(0.82);
      filter: blur(9px);
    }
    62% {
      opacity: 1;
      transform: translateX(0.05em) rotateY(9deg) scale(1.04);
      filter: blur(0);
    }
    100% {
      opacity: 1;
      transform: translateX(0) rotateY(0deg) scale(1);
      filter: blur(0);
    }
  }
  @keyframes crest-in-right {
    0% {
      opacity: 0;
      transform: translateX(0.85em) rotateY(72deg) scale(0.82);
      filter: blur(9px);
    }
    62% {
      opacity: 1;
      transform: translateX(-0.05em) rotateY(-9deg) scale(1.04);
      filter: blur(0);
    }
    100% {
      opacity: 1;
      transform: translateX(0) rotateY(0deg) scale(1);
      filter: blur(0);
    }
  }
  @keyframes crest-float {
    0%, 100% { transform: translateY(0) rotateY(0deg); }
    50% { transform: translateY(-5px) rotateY(6deg); }
  }
  /* Long dwell at each end so the highlight reads as an occasional pass of
     light, not a constant shimmer. */
  @keyframes sheen {
    0%, 18% { background-position: 100% 0; }
    64%, 100% { background-position: -40% 0; }
  }
  @keyframes spark-in {
    0% { opacity: 0; transform: rotate(45deg) scale(0); }
    70% { opacity: 1; transform: rotate(45deg) scale(1.35); }
    100% { opacity: 1; transform: rotate(45deg) scale(1); }
  }
  @keyframes spark-turn {
    0% { transform: rotate(45deg) scale(1); }
    50% { transform: rotate(135deg) scale(1.28); }
    100% { transform: rotate(225deg) scale(1); }
  }

  @media (prefers-reduced-motion: reduce) {
    .phone,
    .shaft {
      stroke-dashoffset: 0;
      animation: none;
    }
    .halo,
    .crest::before,
    .notch,
    .screen > *,
    .chip,
    .word,
    .head,
    .lines .l,
    .letter {
      opacity: 1;
      transform: none;
      filter: none;
      animation: none;
    }
    .spark {
      opacity: 1;
      transform: rotate(45deg) scale(1);
      animation: none;
    }
  }

  /* ---------- responsive ---------- */

  /* The mark carries a lot of fine detail (6px screen rows, a 4.5px arrow).
     Below ~260px wide those stop resolving, so the logo steps down in size
     rather than scaling to mush. */
  @media (max-width: 560px) {
    .logo {
      width: min(272px, 68vw);
      gap: 0.15rem;
    }
    .crest {
      font-size: clamp(1.55rem, 7vw, 2.1rem);
      gap: clamp(0.4rem, 2.6vw, 0.7rem);
    }
  }

  @media (max-width: 380px) {
    .logo {
      width: 70vw;
    }
    .crest {
      font-size: 1.45rem;
    }
  }

  /* Landscape phones: the logo competes with the headline for height, so it
     gives way. */
  @media (orientation: landscape) and (max-height: 560px) {
    .logo {
      width: min(250px, 38vw);
      gap: 0.1rem;
    }
    .crest {
      font-size: clamp(1.3rem, 5.5vh, 1.9rem);
    }
  }
</style>
