<script>
  /**
   * Souq AZ mark, rebuilt as SVG so it can be animated and sit on a dark scene.
   * The phone outline draws itself, the speed lines fly in from the left,
   * then the wordmark resolves. Swap in the real asset later if you prefer —
   * only the markup inside <svg> needs to change.
   */
  let { delay = 0 } = $props();
</script>

<div class="logo" style="--base-delay:{delay}ms" aria-label="Souq AZ">
  <div class="halo" aria-hidden="true"></div>

  <svg viewBox="0 0 340 212" role="img" aria-hidden="true">
    <!-- speed lines -->
    <g class="lines" stroke-linecap="round" stroke-width="9" fill="none">
      <line class="l l1" x1="80" y1="68" x2="128" y2="68" />
      <line class="l l2 accent" x1="50" y1="90" x2="120" y2="90" />
      <line class="l l3" x1="36" y1="112" x2="134" y2="112" />
      <line class="l l4 accent" x1="60" y1="134" x2="114" y2="134" />
      <line class="l l5" x1="92" y1="156" x2="130" y2="156" />
    </g>

    <!-- phone -->
    <path
      class="phone"
      pathLength="1"
      d="M156 15 H219 A26 26 0 0 1 245 41 V169 A26 26 0 0 1 219 195 H156 A26 26 0 0 1 130 169 V41 A26 26 0 0 1 156 15 Z"
      fill="none"
      stroke-width="8"
      stroke-linejoin="round"
    />
    <g class="notch">
      <rect x="172" y="28" width="26" height="5" rx="2.5" />
      <circle cx="207" cy="30.5" r="3.4" />
    </g>

    <!-- wordmark -->
    <text class="word" x="188" y="132" text-anchor="middle" direction="ltr">
      <tspan>Sou</tspan><tspan class="accent-fill">q</tspan>
    </text>
    <text class="az accent-fill" x="205" y="170" text-anchor="middle" direction="ltr">AZ</text>

    <g class="arrow accent" stroke-width="7" stroke-linecap="round" stroke-linejoin="round" fill="none">
      <line x1="180" y1="186" x2="222" y2="186" />
      <polyline points="211,177 222,186 211,195" />
    </g>
  </svg>
</div>

<style>
  .logo {
    position: relative;
    width: min(340px, 74vw);
    aspect-ratio: 340 / 212;
  }

  svg {
    position: relative;
    width: 100%;
    height: 100%;
    overflow: visible;
  }

  /* Soft orange bloom sitting behind the mark — the "light source". */
  .halo {
    position: absolute;
    inset: -35% -20%;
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

  .word,
  .az {
    font-family: var(--font-lat);
    font-weight: 600;
    fill: var(--navy-500);
  }
  .word {
    font-size: 76px;
    letter-spacing: -2px;
  }
  .az {
    font-size: 30px;
    letter-spacing: 1px;
  }

  /* ---- entrance choreography ---- */

  .phone {
    stroke-dasharray: 1;
    stroke-dashoffset: 1;
    animation: draw 1.5s var(--ease-out) forwards;
    animation-delay: var(--base-delay);
  }

  .notch,
  .word,
  .az,
  .arrow {
    opacity: 0;
    animation: rise 0.9s var(--ease-out) forwards;
  }
  .notch {
    animation-delay: calc(var(--base-delay) + 1.05s);
  }
  .word {
    animation: word-in 1.1s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 0.65s);
    transform-origin: 188px 118px;
  }
  .az {
    animation-delay: calc(var(--base-delay) + 1.15s);
  }
  .arrow {
    animation: arrow-in 0.9s var(--ease-out) forwards;
    animation-delay: calc(var(--base-delay) + 1.35s);
  }

  .lines .l {
    opacity: 0;
    animation: line-in 1s var(--ease-out) forwards,
      line-shimmer 3.4s var(--ease-in-out) infinite;
  }
  .l1 { animation-delay: calc(var(--base-delay) + 0.85s), calc(var(--base-delay) + 2.2s); }
  .l2 { animation-delay: calc(var(--base-delay) + 0.95s), calc(var(--base-delay) + 2.4s); }
  .l3 { animation-delay: calc(var(--base-delay) + 1.05s), calc(var(--base-delay) + 2.6s); }
  .l4 { animation-delay: calc(var(--base-delay) + 1.15s), calc(var(--base-delay) + 2.8s); }
  .l5 { animation-delay: calc(var(--base-delay) + 1.25s), calc(var(--base-delay) + 3s); }

  @keyframes draw {
    from { stroke-dashoffset: 1; }
    to { stroke-dashoffset: 0; }
  }
  @keyframes rise {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  @keyframes word-in {
    0% { opacity: 0; transform: scale(0.86); filter: blur(6px); }
    100% { opacity: 1; transform: scale(1); filter: blur(0); }
  }
  @keyframes arrow-in {
    0% { opacity: 0; transform: translateX(-14px); }
    100% { opacity: 1; transform: translateX(0); }
  }
  @keyframes line-in {
    0% { opacity: 0; transform: translateX(-46px) scaleX(0.4); }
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

  @media (prefers-reduced-motion: reduce) {
    .phone { stroke-dashoffset: 0; }
    .halo,
    .notch,
    .word,
    .az,
    .arrow,
    .lines .l {
      opacity: 1;
      transform: none;
      filter: none;
    }
  }
</style>
