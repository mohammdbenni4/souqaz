<script>
  import { WHATSAPP_NUMBER, WHATSAPP_MESSAGE } from '../config.js';

  const href = `https://wa.me/${WHATSAPP_NUMBER}?text=${encodeURIComponent(WHATSAPP_MESSAGE)}`;
</script>

<a
  class="wa"
  {href}
  target="_blank"
  rel="noopener noreferrer"
  aria-label="تواصل معنا عبر واتساب"
  title="تواصل معنا عبر واتساب"
>
  <span class="ring" aria-hidden="true"></span>

  <svg class="glyph" viewBox="0 0 24 24" aria-hidden="true">
    <path
      fill="currentColor"
      d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.872.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 0 1-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 0 1-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 0 1 2.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0 0 12.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 0 0 5.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 0 0-3.48-8.413z"
    />
  </svg>

  <!-- The visible button is icon-only; the name still reaches assistive tech
       and search, so nothing is lost by dropping the visual label. -->
  <span class="sr-only">تواصل معنا</span>
</a>

<style>
  /* Icon-only chip sized for the corner. 30px keeps it discreet on desktop;
     touch gets the full 44px target via the coarse-pointer rule below. */
  .wa {
    position: relative;
    display: inline-flex;
    align-items: center;
    justify-content: center;
    width: 30px;
    height: 30px;
    border-radius: 99px;
    border: 1px solid rgba(255, 255, 255, 0.2);
    background: linear-gradient(135deg, var(--wa-500), var(--wa-700));
    color: #fff;
    text-decoration: none;
    box-shadow:
      0 6px 16px rgba(11, 127, 67, 0.32),
      inset 0 1px 0 rgba(255, 255, 255, 0.3);
    transition:
      transform 0.35s var(--ease-out),
      box-shadow 0.35s var(--ease-out),
      filter 0.35s var(--ease-out);
    -webkit-tap-highlight-color: transparent;
  }

  .wa:hover {
    transform: translateY(-2px) scale(1.06);
    filter: brightness(1.07);
    box-shadow:
      0 10px 22px rgba(11, 127, 67, 0.45),
      inset 0 1px 0 rgba(255, 255, 255, 0.36);
  }
  .wa:active {
    transform: translateY(0) scale(0.96);
  }

  .glyph {
    width: 15px;
    height: 15px;
    flex: none;
  }

  /* Apple's and Google's floor for a tap target. The visual chip stays modest;
     the hit area is what grows. */
  @media (pointer: coarse) {
    .wa {
      width: 44px;
      height: 44px;
    }
    .glyph {
      width: 21px;
      height: 21px;
    }
  }

  /* Quiet halo so the CTA stays findable without shouting. */
  .ring {
    position: absolute;
    inset: -2px;
    border-radius: 99px;
    border: 1px solid rgba(37, 211, 102, 0.7);
    opacity: 0;
    animation: ping 3.6s var(--ease-out) 3s infinite;
    pointer-events: none;
  }

  @keyframes ping {
    0% {
      opacity: 0.75;
      transform: scale(1);
    }
    60%,
    100% {
      opacity: 0;
      transform: scale(1.42);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .ring {
      display: none;
    }
  }
</style>
