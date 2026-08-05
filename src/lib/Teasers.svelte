<script>
  import { onMount } from 'svelte';

  /** Teasing one-liners that cycle in place under the headline. */
  const phrases = [
    'سوقٌ جديد… يُبنى بهدوء',
    'كل ما تبحث عنه، في مكانٍ واحد',
    'إعلانك الأول بانتظارك',
    'شيءٌ كبير يُحضَّر لك',
    'بيعٌ وشراءٌ بثقة… قريباً'
  ];

  const INTERVAL = 3600;
  let index = $state(0);

  onMount(() => {
    const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    if (reduced) return;

    const id = setInterval(() => {
      index = (index + 1) % phrases.length;
    }, INTERVAL);
    return () => clearInterval(id);
  });
</script>

<div class="teasers" aria-live="polite">
  {#key index}
    <p class="phrase">{phrases[index]}</p>
  {/key}
</div>

<style>
  .teasers {
    position: relative;
    display: grid;
    place-items: center;
    min-height: 2.4em;
    width: 100%;
    /* The entrance lives here, not in the parent. Driving a child's base
       opacity from App via :global left this stuck at 0. */
    opacity: 0;
    animation: teasers-in 1.1s var(--ease-out) 3.1s forwards;
  }

  .phrase {
    grid-area: 1 / 1;
    margin: 0;
    font-size: clamp(0.98rem, 2.4vw, 1.22rem);
    font-weight: 500;
    letter-spacing: 0.01em;
    color: var(--text-soft);
    text-align: center;
    text-wrap: balance;
    animation: phrase-in 0.72s var(--ease-out) both;
  }

  @keyframes teasers-in {
    from {
      opacity: 0;
      transform: translateY(14px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  @keyframes phrase-in {
    0% {
      opacity: 0;
      transform: translateY(9px);
      filter: blur(5px);
    }
    100% {
      opacity: 1;
      transform: translateY(0);
      filter: blur(0);
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .teasers {
      opacity: 1;
      transform: none;
      animation: none;
    }
    .phrase {
      animation: none;
    }
  }
</style>
