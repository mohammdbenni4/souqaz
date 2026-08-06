<script>
  /** Slow warm motes drifting up through the scene. Purely atmospheric. */

  // Seeded so the field is identical on every load — easier to art-direct
  // than Math.random(), and no layout surprises between reloads.
  function seeded(seed) {
    let s = seed;
    return () => ((s = (s * 1664525 + 1013904223) >>> 0) / 4294967296);
  }

  const rand = seeded(20260805);
  const motes = Array.from({ length: 28 }, () => ({
    x: rand() * 100,
    size: 1.5 + rand() * 3.2,
    duration: 14 + rand() * 16,
    delay: -rand() * 30,
    drift: (rand() - 0.5) * 90,
    opacity: 0.1 + rand() * 0.26,
    warm: rand() > 0.45
  }));
</script>

<div class="motes" aria-hidden="true">
  {#each motes as m}
    <span
      class="mote"
      class:warm={m.warm}
      style="
        --x:{m.x}%;
        --size:{m.size}px;
        --dur:{m.duration}s;
        --delay:{m.delay}s;
        --drift:{m.drift}px;
        --op:{m.opacity};
      "
    ></span>
  {/each}
</div>

<style>
  .motes {
    position: absolute;
    inset: 0;
    overflow: hidden;
    pointer-events: none;
  }

  .mote {
    position: absolute;
    bottom: -8%;
    left: var(--x);
    width: var(--size);
    height: var(--size);
    border-radius: 50%;
    background: rgba(43, 66, 114, 0.6);
    box-shadow: 0 0 6px rgba(43, 66, 114, 0.2);
    opacity: 0;
    animation: rise var(--dur) linear var(--delay) infinite;
  }
  .mote.warm {
    background: rgba(234, 122, 44, 0.75);
    box-shadow: 0 0 8px rgba(234, 122, 44, 0.35);
  }

  @keyframes rise {
    0% {
      opacity: 0;
      transform: translate3d(0, 0, 0) scale(0.6);
    }
    12% {
      opacity: var(--op);
    }
    82% {
      opacity: var(--op);
    }
    100% {
      opacity: 0;
      transform: translate3d(var(--drift), -108vh, 0) scale(1);
    }
  }

  /* Half the field on phones. At this size the motes read as texture, not
     individual particles, so thinning them costs nothing visually and halves
     the number of independently animating layers. */
  @media (max-width: 560px) {
    .mote:nth-child(2n) {
      display: none;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .motes {
      display: none;
    }
  }
</style>
