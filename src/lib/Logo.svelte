<script>
  /**
   * Souq AZ — one lockup, one coordinate system.
   *
   * The wordmark used to live in an SVG and the A / Z monogram in a separate
   * HTML row underneath, so the two halves could only ever be *approximately*
   * aligned and drifted apart at every breakpoint. Everything now shares a
   * single 284×158 viewBox:
   *
   *   ≡  [phone]  S o u q
   *               A  ⌒→  Z
   *
   * The A and the Z are set flush to the wordmark's own edges — textLength
   * pins "Souq" to exactly 126 units, so the two lines stay justified as a
   * block even if Poppins hasn't loaded yet — and the decorative diamond that
   * used to sit between them is gone. In its place is the actual idea: a curve
   * running A → Z, navy where the A is and orange where the Z is. Everything,
   * from A to Z.
   */
  let { delay = 0 } = $props();
</script>

<div class="logo" style="--base-delay:{delay}ms" role="img" aria-label="Souq AZ">
  <div class="halo" aria-hidden="true"></div>

  <svg viewBox="0 0 284 158" aria-hidden="true">
    <defs>
      <linearGradient id="logo-chip" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stop-color="#ea7a2c" />
        <stop offset="100%" stop-color="#ffb27a" />
      </linearGradient>

      <!-- Letter fills are shaded top-to-bottom so the pair has weight without
           needing an outline. Each averages out to its brand tone. -->
      <linearGradient id="logo-a" gradientUnits="userSpaceOnUse" x1="156" y1="96" x2="186" y2="128">
        <stop offset="0%" stop-color="#344d80" />
        <stop offset="100%" stop-color="#1b2f5b" />
      </linearGradient>
      <linearGradient id="logo-z" gradientUnits="userSpaceOnUse" x1="254" y1="96" x2="284" y2="128">
        <stop offset="0%" stop-color="#f59248" />
        <stop offset="100%" stop-color="#d9651a" />
      </linearGradient>

      <!-- The journey itself. Laid along the chord of the arc rather than the
           bounding box, so the colour turns over exactly as the curve does. -->
      <linearGradient id="logo-arrow" gradientUnits="userSpaceOnUse" x1="190" y1="119" x2="252" y2="102">
        <stop offset="0%" stop-color="#2b4272" />
        <stop offset="100%" stop-color="#ea7a2c" />
      </linearGradient>
    </defs>

    <!-- motion trail, right-aligned to the device so it reads as speed -->
    <g class="lines" stroke-linecap="round" stroke-width="8" fill="none">
      <line class="l l1" x1="16" y1="53" x2="44" y2="53" />
      <line class="l l2 accent" x1="0" y1="79" x2="44" y2="79" />
      <line class="l l3" x1="22" y1="105" x2="44" y2="105" />
    </g>

    <!-- device -->
    <path
      class="phone"
      pathLength="1"
      fill="none"
      stroke-width="8"
      stroke-linejoin="round"
      d="M78 17 H118 A22 22 0 0 1 140 39 V119 A22 22 0 0 1 118 141 H78 A22 22 0 0 1 56 119 V39 A22 22 0 0 1 78 17 Z"
    />
    <g class="notch">
      <rect x="87" y="29" width="22" height="4.5" rx="2.25" />
      <circle cx="115" cy="31.3" r="2.8" />
    </g>

    <!-- the listing on the screen -->
    <g class="screen">
      <rect class="thumb" style="--k:0" x="68" y="45" width="60" height="32" rx="7" />
      <rect class="row" style="--k:1" x="68" y="85" width="60" height="6.5" rx="3.25" />
      <rect class="row dim" style="--k:2" x="68" y="97" width="38" height="5" rx="2.5" />
      <rect class="chip" style="--k:3" x="68" y="111" width="32" height="10" rx="5" fill="url(#logo-chip)" />
    </g>

    <!-- ---- the two-line text block ---- -->

    <text
      class="word"
      x="156"
      y="70"
      textLength="126"
      lengthAdjust="spacingAndGlyphs"
      text-anchor="start"
      direction="ltr"
    >
      <tspan>Sou</tspan><tspan class="accent-fill">q</tspan>
    </text>

    <!-- A and Z pinned to the wordmark's left and right edges -->
    <text class="az-letter a" x="156" y="126" text-anchor="start" direction="ltr">A</text>
    <text class="az-letter z" x="282" y="126" text-anchor="end" direction="ltr">Z</text>

    <!-- A → Z: the arc leaves the foot of the A, rises to the cap line and
         lands pointing down into the Z. Shaft and head are separate paths so
         the head can arrive only once the line has finished drawing, and so
         the arc keeps clear of the "q" descender directly above it. -->
    <g class="arrow" fill="none" stroke-width="6" stroke-linecap="round" stroke-linejoin="round">
      <path class="shaft" pathLength="1" d="M190 119 C 203 97, 233 93, 250 108" />
      <path class="head" d="M234.2 104.7 L250 108 L244.8 92.7" />
      <!-- a single glint that runs the length of the arc now and then — the
           old monogram's spark, put to work -->
      <path class="glint" pathLength="1" d="M190 119 C 203 97, 233 93, 250 108" />
    </g>
  </svg>
</div>

<style>
  .logo {
    position: relative;
    width: min(360px, 78vw);
    aspect-ratio: 284 / 158;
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
    inset: -38% -14%;
    background: radial-gradient(
      50% 50% at 50% 52%,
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

  /* ---- ink ---- */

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
    fill: var(--navy-500);
  }

  .az-letter {
    font-family: var(--font-lat);
    font-weight: 700;
    font-size: 40px;
    letter-spacing: 0;
  }
  .az-letter.a {
    fill: url(#logo-a);
  }
  .az-letter.z {
    fill: url(#logo-z);
  }

  .arrow .shaft,
  .arrow .head {
    stroke: url(#logo-arrow);
  }
  .glint {
    stroke: #ffd0a4;
    stroke-width: 6;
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

  .lines .l {
    opacity: 0;
    animation: line-in 1s var(--ease-out) forwards,
      line-shimmer 3.4s var(--ease-in-out) infinite;
  }
  .l1 { animation-delay: calc(var(--base-delay) + 0.55s), calc(var(--base-delay) + 2.2s); }
  .l2 { animation-delay: calc(var(--base-delay) + 0.65s), calc(var(--base-delay) + 2.45s); }
  .l3 { animation-delay: calc(var(--base-delay) + 0.75s), calc(var(--base-delay) + 2.7s); }

  /* The two letters arrive from the outside — they are the ends of the range,
     so they should look like they came from opposite directions. */
  .az-letter {
    opacity: 0;
    transform-box: fill-box;
    transform-origin: center;
  }
  .az-letter.a {
    animation: az-in-left 1s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 1.7s);
  }
  .az-letter.z {
    animation: az-in-right 1s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 1.85s);
  }

  /* Then the line is drawn between them, and only then does it get its point. */
  .shaft {
    stroke-dasharray: 1;
    stroke-dashoffset: 1;
    animation: draw 0.95s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 2.25s);
  }
  .head {
    opacity: 0;
    transform-box: fill-box;
    /* the tip, which is also where the shaft ends — the point unfolds out of
       the line rather than appearing beside it */
    transform-origin: 100% 100%;
    animation: head-in 0.5s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 3s);
  }

  /* Long dwell between passes — an occasional glint, not a running light. */
  .glint {
    stroke-dasharray: 0.16 0.84;
    stroke-dashoffset: 0.16;
    opacity: 0;
    animation: az-glint 6.4s var(--ease-in-out) infinite;
    animation-delay: calc(var(--base-delay) + 4s);
  }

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
  @keyframes az-in-left {
    0% { opacity: 0; transform: translateX(-14px) scale(0.86); filter: blur(7px); }
    100% { opacity: 1; transform: translateX(0) scale(1); filter: blur(0); }
  }
  @keyframes az-in-right {
    0% { opacity: 0; transform: translateX(14px) scale(0.86); filter: blur(7px); }
    100% { opacity: 1; transform: translateX(0) scale(1); filter: blur(0); }
  }
  @keyframes head-in {
    0% { opacity: 0; transform: scale(0.4); }
    70% { opacity: 1; transform: scale(1.18); }
    100% { opacity: 1; transform: scale(1); }
  }
  @keyframes az-glint {
    0%, 14% { stroke-dashoffset: 0.16; opacity: 0; }
    24% { opacity: 0.95; }
    54% { opacity: 0.95; }
    64%, 100% { stroke-dashoffset: -0.84; opacity: 0; }
  }

  @media (prefers-reduced-motion: reduce) {
    .phone,
    .shaft {
      stroke-dasharray: none;
      stroke-dashoffset: 0;
      animation: none;
    }
    .halo,
    .notch,
    .screen > *,
    .chip,
    .word,
    .lines .l,
    .az-letter,
    .head {
      opacity: 1;
      transform: none;
      filter: none;
      animation: none;
    }
    .glint {
      display: none;
    }
  }

  /* ---------- responsive ---------- */

  /* The mark carries a lot of fine detail (6px screen rows, a 5px notch).
     Below ~270px wide those stop resolving, so the logo steps down in size
     rather than scaling to mush. */
  @media (max-width: 560px) {
    .logo {
      width: min(300px, 74vw);
    }
  }

  @media (max-width: 380px) {
    .logo {
      width: 76vw;
    }
  }

  /* Landscape phones: the logo competes with the headline for height, so it
     gives way. */
  @media (orientation: landscape) and (max-height: 560px) {
    .logo {
      width: min(268px, 40vw);
    }
  }
</style>
