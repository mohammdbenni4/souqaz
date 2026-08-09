<script>
  import { onMount } from 'svelte';
  import Logo from './lib/Logo.svelte';
  import CornerMark from './lib/CornerMark.svelte';
  import AdWall from './lib/AdWall.svelte';
  import Particles from './lib/Particles.svelte';
  import Teasers from './lib/Teasers.svelte';
  import Doodles from './lib/Doodles.svelte';
  import WhatsAppButton from './lib/WhatsAppButton.svelte';
  import { OWNER } from './config.js';

  let stage;

  /**
   * Pointer parallax. Written straight to CSS variables on the stage node
   * instead of through $state so the rAF loop never touches the component
   * graph — every layer below just reads --px / --py.
   */
  onMount(() => {
    const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    const fine = window.matchMedia('(pointer: fine)').matches;
    if (reduced || !fine || !stage) return;

    let targetX = 0;
    let targetY = 0;
    let x = 0;
    let y = 0;
    let raf;

    const onMove = (e) => {
      targetX = (e.clientX / window.innerWidth - 0.5) * 2;
      targetY = (e.clientY / window.innerHeight - 0.5) * 2;
    };

    const tick = () => {
      x += (targetX - x) * 0.055;
      y += (targetY - y) * 0.055;
      stage.style.setProperty('--px', x.toFixed(4));
      stage.style.setProperty('--py', y.toFixed(4));
      raf = requestAnimationFrame(tick);
    };

    window.addEventListener('pointermove', onMove, { passive: true });
    raf = requestAnimationFrame(tick);

    return () => {
      window.removeEventListener('pointermove', onMove);
      cancelAnimationFrame(raf);
    };
  });
</script>

<main class="stage" bind:this={stage}>
  <!-- ---------- atmosphere ---------- -->
  <div class="scene" aria-hidden="true">
    <!-- Bottom-most layer: everything else washes over the wallpaper. -->
    <Doodles />
    <div class="skyglow"></div>
    <div class="rays"></div>
    <div class="wall-layer"><AdWall /></div>
    <div class="horizon"></div>
    <div class="floor"></div>
    <Particles />
    <div class="scrim"></div>
    <div class="vignette"></div>
    <div class="grain"></div>
  </div>

  <!-- Pinned to the opposite corner from the signature line: the mark holds
       the top-left, the credit holds the bottom-right. -->
  <CornerMark delay={900} />

  <!-- ---------- the one banner ---------- -->
  <section class="banner">
    <Logo delay={450} />

    <h1 class="headline"><span class="shine">قريباً</span></h1>

    <div class="rule"></div>

    <p class="sub">منصّة الإعلانات المبوّبة</p>

    <Teasers />

    <WhatsAppButton />
  </section>

  <!-- Signature line: pinned to the corner, deliberately quiet. -->
  <footer class="footer">
    <p class="credit">
      مبرمج ومملوك لـ <span class="lat owner">{OWNER}</span>
    </p>
  </footer>
</main>

<style>
  .stage {
    --px: 0;
    --py: 0;

    position: relative;
    display: grid;
    /* One row: the banner owns the viewport. The signature line is pinned to
       the viewport, not stacked. */
    grid-template-rows: 1fr;
    min-height: 100svh;
    overflow: hidden;
    background:
      radial-gradient(100% 70% at 50% 40%, rgba(255, 216, 182, 0.62) 0%, transparent 68%),
      radial-gradient(120% 80% at 50% 0%, #ffffff 0%, transparent 55%),
      linear-gradient(180deg, var(--paper-hi) 0%, var(--paper) 52%, var(--paper-lo) 100%);
    /* slow camera push-in on load */
    animation: push-in 3s var(--ease-out) both;
  }

  /* ---------- atmosphere layers ---------- */

  .scene {
    position: absolute;
    inset: 0;
    pointer-events: none;
  }
  .scene > :global(*) {
    position: absolute;
    inset: 0;
  }

  /* The warm light source sitting behind the arc. Soft, never blazing. */
  .skyglow {
    background:
      radial-gradient(
        42% 32% at 50% 44%,
        rgba(234, 122, 44, 0.3) 0%,
        rgba(255, 178, 122, 0.16) 40%,
        transparent 72%
      ),
      radial-gradient(
        72% 48% at 50% 38%,
        rgba(43, 66, 114, 0.09) 0%,
        transparent 74%
      );
    filter: blur(18px);
    opacity: 0;
    transform: translate3d(calc(var(--px) * -14px), calc(var(--py) * -9px), 0);
    animation:
      fade-in 2.6s var(--ease-out) 0.15s forwards,
      breathe 9s var(--ease-in-out) 2.8s infinite;
  }

  /* Faint god-rays fanning out from the light. On a light ground they read as
     brighter shafts cutting the warm bloom, so they're white rather than warm. */
  .rays {
    background: conic-gradient(
      from 200deg at 50% 46%,
      transparent 0deg,
      rgba(255, 255, 255, 0.62) 8deg,
      transparent 16deg,
      transparent 26deg,
      rgba(255, 255, 255, 0.45) 33deg,
      transparent 41deg,
      transparent 56deg,
      rgba(255, 255, 255, 0.58) 63deg,
      transparent 72deg,
      transparent 96deg,
      rgba(255, 255, 255, 0.4) 103deg,
      transparent 112deg,
      transparent 320deg
    );
    -webkit-mask-image: radial-gradient(58% 52% at 50% 46%, #000 8%, transparent 78%);
    mask-image: radial-gradient(58% 52% at 50% 46%, #000 8%, transparent 78%);
    filter: blur(6px);
    opacity: 0;
    animation:
      fade-in 3.4s var(--ease-out) 1.2s forwards,
      turn 90s linear 1.2s infinite;
  }

  .wall-layer {
    transform: translate3d(calc(var(--px) * 20px), calc(var(--py) * 11px), 0);
  }

  /* Warm seam where the wall meets the floor. */
  .horizon {
    top: auto;
    bottom: 24%;
    height: 2px;
    background: linear-gradient(
      90deg,
      transparent,
      rgba(234, 122, 44, 0.35) 28%,
      rgba(234, 122, 44, 0.62) 50%,
      rgba(234, 122, 44, 0.35) 72%,
      transparent
    );
    filter: blur(2px);
    opacity: 0;
    transform: translate3d(0, calc(var(--py) * 6px), 0);
    animation: fade-in 2.4s var(--ease-out) 1.5s forwards;
  }

  /* Wet-floor reflection under the horizon. */
  .floor {
    top: auto;
    bottom: 0;
    height: 26%;
    background:
      radial-gradient(
        58% 100% at 50% 0%,
        rgba(234, 122, 44, 0.18),
        rgba(234, 122, 44, 0.05) 45%,
        transparent 74%
      ),
      /* Starts transparent and deepens downward. Beginning at full alpha put a
         hard horizontal seam across the page at this layer's top edge. */
      linear-gradient(
        180deg,
        transparent 0%,
        rgba(43, 66, 114, 0.05) 55%,
        rgba(43, 66, 114, 0.11) 100%
      );
    filter: blur(14px);
    opacity: 0;
    transform: translate3d(calc(var(--px) * 10px), 0, 0);
    animation: fade-in 2.8s var(--ease-out) 1.5s forwards;
  }

  /* Washes the middle back to white so the navy type keeps its contrast
     against the arc behind it. */
  .scrim {
    background: radial-gradient(
      48% 42% at 50% 58%,
      rgba(255, 255, 255, 0.9) 0%,
      rgba(253, 252, 250, 0.56) 44%,
      transparent 74%
    );
  }

  .vignette {
    background:
      radial-gradient(86% 76% at 50% 48%, transparent 46%, rgba(43, 66, 114, 0.13) 100%),
      linear-gradient(180deg, rgba(255, 255, 255, 0.55) 0%, transparent 18%);
  }

  .grain {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='180' height='180'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
    opacity: 0.035;
    /* multiply, not overlay — on a light ground this reads as paper tooth
       instead of blowing the noise out to white. */
    mix-blend-mode: multiply;
  }

  /* ---------- banner ---------- */

  .banner {
    position: relative;
    z-index: 1;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: clamp(0.5rem, 1.6vh, 1rem);
    /* Bottom padding keeps the CTA clear of the pinned credit line on short
       viewports; the side padding respects notch insets in landscape. */
    padding: clamp(1.25rem, 4vh, 2.5rem) max(1.25rem, env(safe-area-inset-right))
      clamp(2.75rem, 7vh, 4rem) max(1.25rem, env(safe-area-inset-left));
    text-align: center;
    transform: translate3d(calc(var(--px) * -9px), calc(var(--py) * -5px), 0);
  }

  .headline {
    margin: clamp(0.6rem, 2.4vh, 1.4rem) 0 0;
    /* Sized off the *smaller* axis so the word can't outgrow a short landscape
       viewport the way a pure-vw clamp did. */
    font-size: clamp(2.9rem, min(14vw, 20vh), 8.5rem);
    font-weight: 900;
    /* Room for the tanween above the alef — 0.95 clipped it. */
    line-height: 1.1;
    letter-spacing: -0.01em;
    opacity: 0;
    animation: headline-in 1.4s var(--ease-out) 2s forwards;
  }

  /* Arabic is cursive — the word is animated whole, never split per letter. */
  .shine {
    display: inline-block;
    padding: 0 0.12em;
    background: linear-gradient(
      100deg,
      var(--navy-800) 32%,
      var(--orange-500) 45%,
      var(--orange-400) 50%,
      var(--orange-500) 55%,
      var(--navy-800) 68%
    );
    background-size: 260% 100%;
    background-position: 130% 0;
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
    animation: shine 7s var(--ease-in-out) 3.4s infinite;
  }

  .rule {
    width: min(230px, 52vw);
    height: 1px;
    background: linear-gradient(90deg, transparent, rgba(234, 122, 44, 0.85), transparent);
    box-shadow: 0 0 14px rgba(234, 122, 44, 0.5);
    transform: scaleX(0);
    animation: rule-in 1.3s var(--ease-out) 2.5s forwards;
  }

  .sub {
    margin: 0;
    font-size: clamp(1.05rem, 3.1vw, 1.5rem);
    font-weight: 700;
    letter-spacing: 0.02em;
    color: var(--text);
    opacity: 0;
    animation: rise-in 1.1s var(--ease-out) 2.75s forwards;
  }

  /* ---------- footer ---------- */

  .footer {
    position: fixed;
    z-index: 3;
    right: max(0.75rem, env(safe-area-inset-right));
    bottom: max(0.7rem, env(safe-area-inset-bottom));
    opacity: 0;
    /* Lands after the CTA — the last thing to arrive should be the quietest. */
    animation: rise-in 1.2s var(--ease-out) 4.2s forwards;
  }

  .credit {
    margin: 0;
    font-size: 0.63rem;
    font-weight: 500;
    line-height: 1;
    letter-spacing: 0.01em;
    white-space: nowrap;
    color: var(--text-dim);
  }
  .owner {
    font-weight: 600;
    color: var(--text-soft);
  }

  /* ---------- keyframes ---------- */

  /* Compositor-only (transform + opacity) — a full-viewport blur here would
     cost far more than the focus-pull is worth. The individual blur-ins on the
     wordmark, cards and headline carry that feel where it actually reads. */
  @keyframes push-in {
    from {
      transform: scale(1.06);
      opacity: 0;
    }
    to {
      transform: scale(1);
      opacity: 1;
    }
  }
  @keyframes fade-in {
    to {
      opacity: 1;
    }
  }
  @keyframes breathe {
    0%,
    100% {
      opacity: 0.88;
    }
    50% {
      opacity: 1;
    }
  }
  @keyframes turn {
    to {
      transform: rotate(360deg);
    }
  }
  @keyframes headline-in {
    0% {
      opacity: 0;
      transform: translateY(26px) scale(0.94);
      filter: blur(12px);
    }
    100% {
      opacity: 1;
      transform: translateY(0) scale(1);
      filter: blur(0);
    }
  }
  @keyframes rule-in {
    to {
      transform: scaleX(1);
    }
  }
  @keyframes rise-in {
    from {
      opacity: 0;
      transform: translateY(14px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }
  @keyframes shine {
    0% {
      background-position: 130% 0;
    }
    45%,
    100% {
      background-position: -60% 0;
    }
  }

  /* ---------- responsive ---------- */

  @media (max-width: 700px) {
    /* A blurred, full-viewport conic gradient rotating forever is the single
       most expensive thing on the page. Keep the look, drop the rotation —
       it's barely legible at this size anyway. */
    .rays {
      filter: blur(4px);
      animation: fade-in 3.4s var(--ease-out) 1.2s forwards;
    }
  }

  @media (max-width: 560px) {
    .horizon {
      bottom: 30%;
    }
    .sub {
      font-size: clamp(1rem, 4.4vw, 1.2rem);
    }
    .rule {
      width: min(200px, 46vw);
    }
    .credit {
      font-size: 0.58rem;
    }
  }

  /* Landscape phones: height, not width, is the constraint. Everything
     tightens vertically so the banner still fits above the fold. */
  @media (orientation: landscape) and (max-height: 560px) {
    .banner {
      gap: 0.25rem;
      padding-top: 0.75rem;
      padding-bottom: 3.25rem;
    }
    .headline {
      margin-top: 0.35rem;
      font-size: clamp(2rem, 11vh, 3.6rem);
    }
    .sub {
      font-size: 1rem;
    }
    .horizon,
    .floor {
      display: none;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .stage,
    .skyglow,
    .rays,
    .horizon,
    .floor,
    .headline,
    .sub,
    .footer {
      opacity: 1;
      animation: none;
      transform: none;
      filter: none;
    }
    .rule {
      transform: scaleX(1);
      animation: none;
    }
    .shine {
      animation: none;
      background: none;
      -webkit-text-fill-color: var(--navy-800);
      color: var(--navy-800);
    }
  }
</style>
