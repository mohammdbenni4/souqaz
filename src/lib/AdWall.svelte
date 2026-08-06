<script>
  /**
   * The curved wall of lit "listing" cards the brand stands in front of.
   *
   * Cards are placed on a cylinder whose centre of curvature sits near the
   * camera: `rotateY(θ) translateZ(-R)` puts each card at depth R·cosθ and
   * angles it back toward the middle, so the arc is concave — the outer cards
   * come forward and wrap around the viewer.
   *
   * The ring is *closed*: COUNT × STEP = 360°, so it can rotate forever and a
   * new card always walks in from the right as one leaves on the left. Only the
   * back half of the cylinder faces the camera; the rest is culled by
   * backface-visibility, so we paint ~10 panels, not 20.
   */

  const STEP = 18; // degrees between cards
  const COUNT = 360 / STEP; // 20 — must stay an integer for a seamless loop

  // Deterministic skeleton shapes — no RNG, so the wall looks identical
  // on every load and can be art-directed by editing this table.
  const cards = [
    { lines: [72, 45, 60], tall: true, chip: 38 },
    { lines: [60, 80, 40], tall: false, chip: 46 },
    { lines: [82, 52, 68], tall: true, chip: 34 },
    { lines: [55, 72, 48], tall: false, chip: 42 },
    { lines: [78, 44, 62], tall: true, chip: 50 },
    { lines: [64, 86, 46], tall: false, chip: 36 },
    { lines: [70, 50, 74], tall: true, chip: 44 },
    { lines: [58, 76, 52], tall: false, chip: 40 },
    { lines: [85, 48, 66], tall: true, chip: 32 },
    { lines: [62, 82, 44], tall: false, chip: 48 },
    { lines: [74, 56, 70], tall: true, chip: 36 },
    { lines: [66, 88, 50], tall: false, chip: 44 },
    { lines: [80, 46, 64], tall: true, chip: 42 },
    { lines: [56, 74, 54], tall: false, chip: 38 },
    { lines: [76, 60, 72], tall: true, chip: 46 },
    { lines: [68, 84, 42], tall: false, chip: 34 },
    { lines: [83, 50, 58], tall: true, chip: 48 },
    { lines: [61, 78, 56], tall: false, chip: 40 },
    { lines: [71, 54, 76], tall: true, chip: 36 },
    { lines: [59, 81, 47], tall: false, chip: 43 }
  ].slice(0, COUNT);
</script>

<div class="wall" aria-hidden="true">
  <div class="rig">
    <div class="ring">
      {#each cards as card, i}
        {@const angle = i * STEP}
        <!-- shortest way round to the front of the arc, so the entrance fans
             out from the centre instead of running left-to-right -->
        {@const slot = Math.min(i, COUNT - i)}
        <div
          class="card"
          class:tall={card.tall}
          style="--angle:{angle}deg; --slot:{slot};"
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
    /* Two masks, intersected: the radial keeps the middle of the arc quiet so
       the logo/headline stay readable, the linear dissolves cards at the left
       and right edges so the drift has no hard entry/exit. */
    -webkit-mask-image:
      radial-gradient(50% 46% at 50% 64%, transparent 0%, rgba(0, 0, 0, 0.38) 36%, #000 68%),
      linear-gradient(90deg, transparent 0%, #000 11%, #000 89%, transparent 100%);
    mask-image:
      radial-gradient(50% 46% at 50% 64%, transparent 0%, rgba(0, 0, 0, 0.38) 36%, #000 68%),
      linear-gradient(90deg, transparent 0%, #000 11%, #000 89%, transparent 100%);
    -webkit-mask-composite: source-in;
    mask-composite: intersect;
  }

  .rig {
    /* --r is the arc radius. At 690px with an 18° step the cards sit 216px
       apart — their own width plus a ~60px gap — so the wall reads as a row of
       separate lit panels rather than one continuous band. */
    --r: 690px;

    position: relative;
    transform-style: preserve-3d;
    transform: translateY(-7vh) translateZ(600px) rotateX(4deg);
  }

  /* The turntable. One full revolution per cycle; because the ring is closed,
     the loop point is invisible. Positive rotateY carries cards to the left. */
  .ring {
    position: relative;
    transform-style: preserve-3d;
    animation: drift 132s linear 2.2s infinite;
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
    transform: rotateY(var(--angle)) translateZ(calc(-1 * var(--r)));
    /* The front half of the cylinder is behind the camera-facing half and
       turned away from it — culling it keeps the paint cost at ~10 panels. */
    -webkit-backface-visibility: hidden;
    backface-visibility: hidden;
    opacity: 0;
    animation:
      card-in 1.5s var(--ease-out) forwards,
      card-float 8s var(--ease-in-out) infinite;
    /* fan out from the centre of the arc */
    animation-delay: calc(150ms * var(--slot)), calc(1.8s + 380ms * var(--slot));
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
    animation-delay: calc(2.4s + 700ms * var(--slot));
  }

  @keyframes drift {
    to {
      transform: rotateY(360deg);
    }
  }

  @keyframes card-in {
    0% {
      opacity: 0;
      transform: rotateY(var(--angle)) translateZ(calc(-2 * var(--r))) scale(0.7);
      filter: blur(14px);
    }
    100% {
      opacity: 1;
      transform: rotateY(var(--angle)) translateZ(calc(-1 * var(--r))) scale(1);
      filter: blur(0);
    }
  }

  @keyframes card-float {
    0%,
    100% {
      transform: rotateY(var(--angle)) translateZ(calc(-1 * var(--r))) translateY(0);
    }
    50% {
      transform: rotateY(var(--angle)) translateZ(calc(-1 * var(--r))) translateY(-14px);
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

  /* The whole rig scales as one unit rather than the radius scaling alone —
     that keeps the card-to-gap ratio identical at every size, which is the
     only way a closed ring can shrink without the panels colliding. */
  @media (max-width: 900px) {
    .rig {
      transform: translateY(-8vh) translateZ(600px) rotateX(4deg) scale(0.82);
    }
  }
  @media (max-width: 560px) {
    .rig {
      transform: translateY(-7vh) translateZ(600px) rotateX(4deg) scale(0.58);
    }
    /* Narrower viewport, so the centre clearing has to be tighter or the two
       flanking cards get masked out entirely. */
    .wall {
      -webkit-mask-image:
        radial-gradient(42% 34% at 50% 60%, transparent 0%, rgba(0, 0, 0, 0.42) 40%, #000 72%),
        linear-gradient(90deg, transparent 0%, #000 7%, #000 93%, transparent 100%);
      mask-image:
        radial-gradient(42% 34% at 50% 60%, transparent 0%, rgba(0, 0, 0, 0.42) 40%, #000 72%),
        linear-gradient(90deg, transparent 0%, #000 7%, #000 93%, transparent 100%);
    }
  }

  /* Landscape phones are wide and short — pull the arc up out of the copy. */
  @media (orientation: landscape) and (max-height: 560px) {
    .rig {
      transform: translateY(-4vh) translateZ(600px) rotateX(4deg) scale(0.5);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .ring {
      animation: none;
    }
    .card {
      opacity: 1;
      transform: rotateY(var(--angle)) translateZ(calc(-1 * var(--r)));
    }
    .sweep {
      display: none;
    }
  }
</style>
