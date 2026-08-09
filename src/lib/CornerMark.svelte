<script>
  /**
   * Corner monogram — the whole brand idea compressed into one 64px ring.
   *
   * Two arrows share a single circular track (r=33 about 50,50). The first
   * sweeps the bottom half and comes to rest pointing at the A; the second
   * picks up where it stopped and carries on over the top to the Z. The word
   * sits inside the ring they draw:
   *
   *            ╭───→───╮
   *      A     s o u q      Z
   *            ╰───←───╯
   *
   * Both arcs are ordinary SVG arcs on that circle, so the arrowheads only
   * have to be placed at the arc's end point and rotated to its tangent:
   *   point(θ) = (50 + 33·cosθ, 50 + 33·sinθ),  tangent = (−sinθ, cosθ)
   * Arc 1 runs θ 20°→160° (head at −110°), arc 2 runs θ 200°→340° (head at
   * 70°). The 40° gaps left at 0° and 180° are where the Z and the A sit.
   *
   * Everything runs off one 5.6s clock: draw, land, hold, then both arrows fly
   * on round the circle and it begins again. The letters are the exception —
   * they arrive once and stay, taking only a beat each time an arrow reaches
   * them, so the mark never blinks at the loop seam.
   */
  let { delay = 900 } = $props();
</script>

<div class="mark" style="--d:{delay}ms" role="img" aria-label="Souq — from A to Z">
  <div class="disc" aria-hidden="true"></div>

  <svg viewBox="0 0 100 100" aria-hidden="true">
    <defs>
      <!-- Colour runs continuously around the ring: orange leaving the Z,
           navy arriving at the A, then navy back out to orange again. -->
      <linearGradient id="mark-arc-1" gradientUnits="userSpaceOnUse" x1="81" y1="61.3" x2="19" y2="61.3">
        <stop offset="0%" stop-color="#ea7a2c" />
        <stop offset="100%" stop-color="#2b4272" />
      </linearGradient>
      <linearGradient id="mark-arc-2" gradientUnits="userSpaceOnUse" x1="19" y1="38.7" x2="81" y2="38.7">
        <stop offset="0%" stop-color="#2b4272" />
        <stop offset="100%" stop-color="#ea7a2c" />
      </linearGradient>
    </defs>

    <!-- the track the arrows run on, barely there -->
    <circle class="track" cx="50" cy="50" r="33" />

    <!-- arrow 1 — sweeps the bottom and finds the A -->
    <path class="arc a1" pathLength="1" d="M81.01 61.29 A33 33 0 0 1 18.99 61.29" />
    <g class="head h1" transform="translate(18.99 61.29) rotate(-110)">
      <path d="M-6.6 -4.3 L0 0 L-6.6 4.3" />
    </g>

    <!-- arrow 2 — carries on from the A over the top to the Z -->
    <path class="arc a2" pathLength="1" d="M18.99 38.71 A33 33 0 0 1 81.01 38.71" />
    <g class="head h2" transform="translate(81.01 38.71) rotate(70)">
      <path d="M-6.6 -4.3 L0 0 L-6.6 4.3" />
    </g>

    <!-- the two ends of the range, sitting in the gaps the arcs leave -->
    <text class="letter a" x="16.5" y="50">A</text>
    <text class="letter z" x="83.5" y="50">Z</text>

    <!-- and what the journey is for -->
    <text class="word" x="50" y="50.5">souq</text>
  </svg>
</div>

<style>
  .mark {
    position: fixed;
    z-index: 3;
    top: max(0.85rem, env(safe-area-inset-top));
    left: max(0.85rem, env(safe-area-inset-left));
    width: 64px;
    height: 64px;
    /* Decorative, and it sits over the scene — it should never eat a tap. */
    pointer-events: none;
    opacity: 0;
    animation: mark-in 1.1s var(--ease-out) forwards;
    animation-delay: var(--d);
  }

  svg {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: visible;
  }

  /* Keeps the ring legible where it crosses the ad wall behind it. */
  .disc {
    position: absolute;
    inset: -16%;
    background: radial-gradient(
      50% 50% at 50% 50%,
      rgba(255, 255, 255, 0.92),
      rgba(255, 250, 245, 0.55) 52%,
      transparent 76%
    );
    filter: blur(6px);
  }

  /* ---- ink ---- */

  .track {
    fill: none;
    stroke: rgba(43, 66, 114, 0.12);
    stroke-width: 1;
  }

  .arc {
    fill: none;
    stroke-width: 4.6;
    stroke-linecap: round;
  }
  .a1 {
    stroke: url(#mark-arc-1);
  }
  .a2 {
    stroke: url(#mark-arc-2);
  }

  .head path {
    fill: none;
    stroke-width: 4.6;
    stroke-linecap: round;
    stroke-linejoin: round;
  }
  .h1 path {
    stroke: #2b4272;
  }
  .h2 path {
    stroke: #ea7a2c;
  }

  .letter,
  .word {
    font-family: var(--font-lat);
    direction: ltr;
    text-anchor: middle;
    dominant-baseline: central;
  }
  .letter {
    font-size: 16px;
    font-weight: 700;
  }
  .letter.a {
    fill: var(--navy-500);
  }
  .letter.z {
    fill: var(--orange-500);
  }
  .word {
    font-size: 18px;
    font-weight: 600;
    fill: var(--navy-700);
    letter-spacing: -0.3px;
  }

  /* ---- the loop ---- */

  .arc {
    stroke-dasharray: 1;
    stroke-dashoffset: 1;
    animation-duration: 5.6s;
    animation-timing-function: var(--ease-in-out);
    animation-iteration-count: infinite;
    animation-delay: calc(var(--d) + 0.35s);
  }
  .a1 {
    animation-name: mk-run-1;
  }
  .a2 {
    animation-name: mk-run-2;
  }

  .head {
    opacity: 0;
    animation-duration: 5.6s;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
    animation-delay: calc(var(--d) + 0.35s);
  }
  .h1 {
    animation-name: mk-head-1;
  }
  .h2 {
    animation-name: mk-head-2;
  }

  /* Letters fade in once, on the pass that first reaches them, and from then
     on only pulse — hence the split between a `forwards` entrance (opacity)
     and an infinite beat (transform). */
  .letter {
    opacity: 0;
    transform-box: fill-box;
    transform-origin: center;
    animation-duration: 0.6s, 5.6s;
    animation-timing-function: var(--ease-out), var(--ease-in-out);
    animation-fill-mode: forwards, none;
    animation-iteration-count: 1, infinite;
  }
  .letter.a {
    animation-name: mk-pop, mk-beat-a;
    animation-delay: calc(var(--d) + 1.55s), calc(var(--d) + 0.35s);
  }
  .letter.z {
    animation-name: mk-pop, mk-beat-z;
    animation-delay: calc(var(--d) + 3.15s), calc(var(--d) + 0.35s);
  }

  .word {
    opacity: 0;
    transform-box: fill-box;
    transform-origin: center;
    animation: mk-word-in 0.9s var(--ease-out) forwards;
    animation-delay: calc(var(--d) + 0.15s);
  }

  /* ---- keyframes ---- */

  /* offset 1 → hidden, 0 → fully drawn, −1 → wiped off the far end, so the
     arrow leaves the way it came in: forward, around the circle. */
  @keyframes mk-run-1 {
    0% { stroke-dashoffset: 1; }
    24%, 78% { stroke-dashoffset: 0; }
    100% { stroke-dashoffset: -1; }
  }
  @keyframes mk-run-2 {
    0%, 28% { stroke-dashoffset: 1; }
    52%, 82% { stroke-dashoffset: 0; }
    100% { stroke-dashoffset: -1; }
  }
  @keyframes mk-head-1 {
    0%, 21% { opacity: 0; }
    26%, 78% { opacity: 1; }
    84%, 100% { opacity: 0; }
  }
  @keyframes mk-head-2 {
    0%, 49% { opacity: 0; }
    54%, 82% { opacity: 1; }
    88%, 100% { opacity: 0; }
  }
  @keyframes mk-pop {
    to { opacity: 1; }
  }
  @keyframes mk-beat-a {
    0%, 20% { transform: scale(1); }
    27% { transform: scale(1.2); }
    38%, 100% { transform: scale(1); }
  }
  @keyframes mk-beat-z {
    0%, 48% { transform: scale(1); }
    55% { transform: scale(1.2); }
    66%, 100% { transform: scale(1); }
  }
  @keyframes mk-word-in {
    0% { opacity: 0; transform: scale(0.7); filter: blur(3px); }
    100% { opacity: 1; transform: scale(1); filter: blur(0); }
  }
  @keyframes mark-in {
    0% { opacity: 0; transform: scale(0.8) rotate(-25deg); }
    100% { opacity: 1; transform: scale(1) rotate(0); }
  }

  /* ---------- responsive ---------- */

  @media (max-width: 560px) {
    .mark {
      top: max(0.6rem, env(safe-area-inset-top));
      left: max(0.6rem, env(safe-area-inset-left));
      width: 52px;
      height: 52px;
    }
  }

  @media (orientation: landscape) and (max-height: 560px) {
    .mark {
      width: 46px;
      height: 46px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    /* Rest state: the full ring, both arrows landed. */
    .mark,
    .word,
    .letter,
    .head {
      opacity: 1;
      transform: none;
      filter: none;
      animation: none;
    }
    .arc {
      stroke-dasharray: none;
      stroke-dashoffset: 0;
      animation: none;
    }
  }
</style>
