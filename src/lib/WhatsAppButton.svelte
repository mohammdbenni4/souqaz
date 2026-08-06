<script>
  import { WHATSAPP_NUMBER, WHATSAPP_MESSAGE } from '../config.js';

  const href = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(WHATSAPP_MESSAGE)}`;
</script>

<a
  class="cta"
  {href}
  target="_blank"
  rel="noopener noreferrer"
  aria-label="تواصل معنا عبر واتساب"
>
  <span class="sheen" aria-hidden="true"></span>

  <svg class="glyph" viewBox="0 0 24 24" aria-hidden="true">
    <path
      fill="currentColor"
      d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413z"
    />
  </svg>

  <span class="label">تواصل معنا</span>
</a>

<style>
  .cta {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 0.6rem;
    /* Wide, but never edge-to-edge — a CTA that touches both margins reads as
       a bar, not a button. */
    width: min(340px, 78vw);
    min-height: 54px;
    /* Breaks out of the banner's uniform gap — the CTA needs to read as a
       separate act, not the next line of copy. */
    margin-top: clamp(0.6rem, 2.2vh, 1.4rem);
    padding: 0.9rem 1.5rem;
    border-radius: 999px;
    border: 1px solid rgba(255, 255, 255, 0.22);
    background:
      linear-gradient(180deg, rgba(255, 255, 255, 0.22), transparent 46%),
      linear-gradient(135deg, var(--orange-400) 0%, var(--orange-500) 48%, var(--orange-600) 100%);
    color: #ffffff;
    font-family: var(--font-ar);
    font-size: 1.06rem;
    font-weight: 700;
    letter-spacing: 0.01em;
    text-decoration: none;
    /* Two shadows: a wide warm bloom for lift, a tight dark one for the edge.
       One shadow alone reads either flat or muddy. */
    box-shadow:
      0 14px 32px rgba(234, 122, 44, 0.34),
      0 3px 8px rgba(180, 82, 14, 0.22),
      inset 0 1px 0 rgba(255, 255, 255, 0.38);
    overflow: hidden;
    isolation: isolate;
    -webkit-tap-highlight-color: transparent;
    opacity: 0;
    animation: cta-in 1.1s var(--ease-out) 3.5s forwards;
    transition:
      transform 0.35s var(--ease-out),
      box-shadow 0.35s var(--ease-out),
      filter 0.35s var(--ease-out);
  }

  .cta:hover {
    transform: translateY(-3px);
    filter: brightness(1.05);
    box-shadow:
      0 20px 40px rgba(234, 122, 44, 0.44),
      0 4px 10px rgba(180, 82, 14, 0.26),
      inset 0 1px 0 rgba(255, 255, 255, 0.45);
  }
  .cta:active {
    transform: translateY(-1px) scale(0.985);
  }

  .glyph {
    width: 21px;
    height: 21px;
    flex: none;
  }

  .label {
    line-height: 1;
  }

  /* Slow light pass across the button. Long dwell at the start so it reads as
     an occasional glint rather than a constant shimmer. */
  .sheen {
    position: absolute;
    inset: 0;
    border-radius: inherit;
    overflow: hidden;
    pointer-events: none;
    z-index: -1;
  }
  .sheen::after {
    content: '';
    position: absolute;
    inset: -50% -60%;
    background: linear-gradient(
      72deg,
      transparent 40%,
      rgba(255, 255, 255, 0.38) 50%,
      transparent 60%
    );
    transform: translateX(-100%);
    animation: sheen 6.5s var(--ease-in-out) 5s infinite;
  }

  @keyframes cta-in {
    from {
      opacity: 0;
      transform: translateY(16px) scale(0.96);
    }
    to {
      opacity: 1;
      transform: translateY(0) scale(1);
    }
  }

  @keyframes sheen {
    0%,
    58% {
      transform: translateX(-100%);
    }
    86%,
    100% {
      transform: translateX(100%);
    }
  }

  @media (max-width: 560px) {
    .cta {
      width: min(320px, 84vw);
      min-height: 52px;
      font-size: 1.02rem;
    }
  }

  @media (orientation: landscape) and (max-height: 560px) {
    .cta {
      min-height: 44px;
      padding: 0.6rem 1.4rem;
      font-size: 0.96rem;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .cta {
      opacity: 1;
      transform: none;
      animation: none;
    }
    .sheen {
      display: none;
    }
  }
</style>
