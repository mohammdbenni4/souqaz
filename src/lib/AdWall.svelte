<script>
  /**
   * The curved wall of lit "listing" cards the brand stands in front of.
   *
   * Cards are placed on a cylinder whose centre of curvature sits near the
   * camera: `rotateY(θ) translateZ(-R)` puts each card at depth R·cosθ and
   * angles it back toward the middle, so the arc is concave — the outer cards
   * come forward and wrap around the viewer.
   */

  const COUNT = 7;
  const STEP = 15; // degrees between cards

  // Deterministic skeleton shapes — no RNG, so the wall looks identical
  // on every load and can be art-directed by editing this table.
  const cards = [
    { lines: [72, 45, 60], tall: true, chip: 38 },
    { lines: [60, 80, 40], tall: false, chip: 46 },
    { lines: [82, 52, 68], tall: true, chip: 34 },
    { lines: [55, 72, 48], tall: false, chip: 42 },
    { lines: [78, 44, 62], tall: true, chip: 50 },
    { lines: [64, 86, 46], tall: false, chip: 36 },
    { lines: [70, 50, 74], tall: true, chip: 44 }
  ].slice(0, COUNT);

  const mid = (COUNT - 1) / 2;
</script>

<div class="wall" aria-hidden="true">
  <div class="rig">
    {#each cards as card, i}
      {@const angle = (i - mid) * STEP}
      <div
        class="card"
        class:tall={card.tall}
        style="--angle:{angle}deg; --i:{i}; --dist:{Math.abs(i - mid)};"
      >
        <div class="screen">
          <div class="thumb"></div>
          <div class="rows">
            {#each card.lines as w, j}
              <span class="row" style="--w:{w}%; --j:{j}"></span>
            {/each}
          </div>
          <div class="chip" style="--cw:{card.chip}%"></div>
        </div>
        <div class="sweep"></div>
      </div>
    {/each}
  </div>
</div>

<style>
  .wall {
    position: absolute;
    inset: 0;
    display: grid;
    place-items: center;
    perspective: 1500px;
    /* Shifting the vantage point with the pointer parallaxes the arc in true
       3D — the outer panels swing far more than the centre ones. */
    perspective-origin: calc(50% + var(--px, 0) * 7%) 46%;
    /* Keep the middle of the arc quiet so the logo/headline stay readable. */
    -webkit-mask-image: radial-gradient(
      66% 56% at 50% 62%,
      transparent 0%,
      rgba(0, 0, 0, 0.3) 34%,
      #000 62%
    );
    mask-image: radial-gradient(
      66% 56% at 50% 62%,
      transparent 0%,
      rgba(0, 0, 0, 0.3) 34%,
      #000 62%
    );
  }

  .rig {
    position: relative;
    transform-style: preserve-3d;
    transform: translateY(-6vh) translateZ(680px) rotateX(4deg);
  }

  .card {
    position: absolute;
    top: 0;
    left: 0;
    width: 156px;
    height: 196px;
    margin: -98px 0 0 -78px;
    /* Deliberately flat: .screen and .sweep are coplanar, so preserve-3d here
       would z-fight them. The card renders as one flat panel in the 3D rig. */
    transform: rotateY(var(--angle)) translateZ(-820px);
    opacity: 0;
    animation:
      card-in 1.5s var(--ease-out) forwards,
      card-float 8s var(--ease-in-out) infinite;
    /* fan out from the centre of the arc */
    animation-delay: calc(160ms * var(--dist)), calc(1.8s + 400ms * var(--i));
  }
  .card.tall {
    height: 232px;
    margin-top: -116px;
  }

  .screen {
    position: absolute;
    inset: 0;
    display: flex;
    flex-direction: column;
    gap: 10px;
    padding: 14px;
    border-radius: 14px;
    border: 1px solid rgba(43, 66, 114, 0.1);
    background:
      linear-gradient(180deg, rgba(234, 122, 44, 0.07), transparent 38%),
      linear-gradient(180deg, #ffffff, var(--paper-hi));
    box-shadow:
      0 24px 48px rgba(43, 66, 114, 0.14),
      0 6px 14px rgba(43, 66, 114, 0.08),
      0 0 40px rgba(234, 122, 44, 0.1),
      inset 0 1px 0 #ffffff;
    overflow: hidden;
  }

  .thumb {
    height: 46%;
    border-radius: 9px;
    background:
      radial-gradient(120% 90% at 30% 0%, rgba(234, 122, 44, 0.18), transparent 64%),
      rgba(43, 66, 114, 0.07);
  }

  .rows {
    display: flex;
    flex-direction: column;
    gap: 7px;
  }
  .row {
    height: 6px;
    width: var(--w);
    border-radius: 99px;
    background: rgba(43, 66, 114, 0.14);
  }
  .row:first-child {
    background: rgba(43, 66, 114, 0.32);
    height: 7px;
  }

  .chip {
    margin-top: auto;
    height: 13px;
    width: var(--cw);
    border-radius: 99px;
    background: linear-gradient(90deg, var(--orange-500), var(--orange-300));
    box-shadow: 0 2px 10px rgba(234, 122, 44, 0.35);
  }

  /* A slow warm pass over each panel, like light crossing glass. Tinted rather
     than white — a white sweep is invisible on a white card. */
  .sweep {
    position: absolute;
    inset: 0;
    border-radius: 14px;
    overflow: hidden;
    pointer-events: none;
  }
  .sweep::after {
    content: '';
    position: absolute;
    inset: -40% -120%;
    background: linear-gradient(
      74deg,
      transparent 38%,
      rgba(234, 122, 44, 0.13) 50%,
      transparent 62%
    );
    transform: translateX(-100%);
    animation: sweep 9s var(--ease-in-out) infinite;
    animation-delay: calc(2.4s + 700ms * var(--i));
  }

  @keyframes card-in {
    0% {
      opacity: 0;
      transform: rotateY(var(--angle)) translateZ(-1500px) scale(0.7);
      filter: blur(14px);
    }
    100% {
      opacity: 1;
      transform: rotateY(var(--angle)) translateZ(-820px) scale(1);
      filter: blur(0);
    }
  }

  @keyframes card-float {
    0%,
    100% {
      transform: rotateY(var(--angle)) translateZ(-820px) translateY(0);
    }
    50% {
      transform: rotateY(var(--angle)) translateZ(-820px) translateY(-14px);
    }
  }

  @keyframes sweep {
    0%,
    62% {
      transform: translateX(-100%);
    }
    88%,
    100% {
      transform: translateX(100%);
    }
  }

  @media (max-width: 900px) {
    .rig {
      transform: translateY(-8vh) translateZ(760px) rotateX(4deg) scale(0.82);
    }
  }
  @media (max-width: 560px) {
    .rig {
      transform: translateY(-9vh) translateZ(820px) rotateX(4deg) scale(0.64);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .card {
      opacity: 1;
      transform: rotateY(var(--angle)) translateZ(-820px);
    }
    .sweep {
      display: none;
    }
  }
</style>
