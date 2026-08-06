<script>
  /**
   * The wallpaper — the WhatsApp-chat idea, in our language.
   *
   * A seamless tile of small line doodles scratched into the paper, each one a
   * thing the souq will carry or a thing the work is made of: megaphones,
   * price tags, cameras, phones, cars, keys, boxes. It sits at ~7% navy, so it
   * reads as texture from across the room and as content up close — the page
   * says *what this is* without spending a single line of copy on it.
   *
   * Built as a data-URI background tile rather than an inline <pattern> for two
   * reasons: the browser rasterises it once, and `background-size` then lets
   * the whole pattern step down on small screens with one declaration.
   *
   * ---- keeping the seam invisible ----
   *
   * Doodles are laid on a jittered 5×5 grid whose first row and column sit ON
   * the tile edge, so those icons are cut in half by the tile boundary. Any
   * placement within WRAP of an edge is therefore emitted a second time one
   * tile over; the copy is clipped by the opposite edge and completes the
   * halved icon exactly. Without that the tile would carry an empty gutter
   * around its border and repeat as a visible grid.
   */

  const TILE = 520;
  const WRAP = 32; // furthest an icon can reach from its own centre

  // Every doodle is drawn in the same 24×24 box centred on (12,12), so one
  // transform places, turns and sizes any of them.
  const ICONS = {
    megaphone: {
      p: [
        'M4 9.6h2.6L16.4 4.8v14.4L6.6 14.4H4a1.6 1.6 0 0 1-1.6-1.6v-1.6A1.6 1.6 0 0 1 4 9.6Z',
        'M7.4 14.6v3.6a1.7 1.7 0 0 0 3.4 0v-2',
        'M19.2 9.4a4 4 0 0 1 0 5.2'
      ],
      c: []
    },
    tag: {
      p: [
        'M12.6 2.6H19a2.4 2.4 0 0 1 2.4 2.4v6.4a2 2 0 0 1-.6 1.4l-7.4 7.4a2 2 0 0 1-2.8 0l-6-6a2 2 0 0 1 0-2.8l7.6-7.6a2 2 0 0 1 1.4-.6Z'
      ],
      c: [[16.8, 7.2, 1.5]]
    },
    phone: {
      p: [
        'M8 2.4h8a2 2 0 0 1 2 2v15.2a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2V4.4a2 2 0 0 1 2-2Z',
        'M10.4 5.4h3.2'
      ],
      c: []
    },
    camera: {
      p: [
        'M3.4 7.8h2.8l1.5-2.2h8.6l1.5 2.2h2.8a1.6 1.6 0 0 1 1.6 1.6v8.4a1.6 1.6 0 0 1-1.6 1.6H3.4a1.6 1.6 0 0 1-1.6-1.6V9.4a1.6 1.6 0 0 1 1.6-1.6Z'
      ],
      c: [[12, 13.4, 3.4]]
    },
    car: {
      p: [
        'M5 17.6H3.2v-6.2l2-5.1a1.6 1.6 0 0 1 1.5-1h10.6a1.6 1.6 0 0 1 1.5 1l2 5.1v6.2H19',
        'M9.2 17.6h5.6',
        'M3.2 11.4h17.6'
      ],
      c: [
        [7, 17.6, 2],
        [17, 17.6, 2]
      ]
    },
    house: {
      p: ['M3 10.4 12 3.2l9 7.2', 'M5.6 9.3V20.4h12.8V9.3', 'M9.8 20.4v-5.2h4.4v5.2'],
      c: []
    },
    bag: {
      p: [
        'M5.4 7.6h13.2l1 12.2a1.6 1.6 0 0 1-1.6 1.8H6a1.6 1.6 0 0 1-1.6-1.8Z',
        'M8.8 9.8V6.6a3.2 3.2 0 0 1 6.4 0v3.2'
      ],
      c: []
    },
    heart: {
      p: [
        'M12 20.6C12 20.6 3.6 15.6 3.6 10.2A4.4 4.4 0 0 1 12 8.2a4.4 4.4 0 0 1 8.4 2c0 5.4-8.4 10.4-8.4 10.4Z'
      ],
      c: []
    },
    star: {
      p: ['M12 3.2 14.7 8.9 21 9.8l-4.5 4.4 1.1 6.2-5.6-3-5.6 3 1.1-6.2L3 9.8l6.3-.9Z'],
      c: []
    },
    chat: {
      p: [
        'M4.4 4.6h15.2a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2h-8L7.4 20.4v-3.8H4.4a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2Z'
      ],
      c: []
    },
    pin: {
      p: ['M12 21.4S19 15 19 10.2a7 7 0 1 0-14 0C5 15 12 21.4 12 21.4Z'],
      c: [[12, 10, 2.6]]
    },
    box: {
      p: ['M12 2.6 20.6 7v10L12 21.4 3.4 17V7Z', 'M3.4 7 12 11.6 20.6 7', 'M12 11.6v9.8'],
      c: []
    },
    sofa: {
      p: [
        'M5 11.6V8.8a2 2 0 0 1 2-2h10a2 2 0 0 1 2 2v2.8',
        'M2.4 14.2a2 2 0 0 1 4 0v3.2h11.2v-3.2a2 2 0 0 1 4 0v5.4H2.4Z',
        'M6.4 17.4h11.2'
      ],
      c: []
    },
    laptop: {
      p: [
        'M5 6.6h14a1.4 1.4 0 0 1 1.4 1.4v7.4H3.6V8A1.4 1.4 0 0 1 5 6.6Z',
        'M2 15.4h20l-1.6 2.6H3.6Z'
      ],
      c: []
    },
    key: {
      p: ['M10.4 11.2 20 20.8', 'M16.8 17.6 19 15.4'],
      c: [[7.6, 8.4, 3.9]]
    },
    gift: {
      p: [
        'M3.8 11.8h16.4v7.8a1.6 1.6 0 0 1-1.6 1.6H5.4a1.6 1.6 0 0 1-1.6-1.6Z',
        'M2.8 7.6h18.4v4.2H2.8Z',
        'M12 7.6v13.6',
        'M12 7.6S10.6 3 8.2 3a2.3 2.3 0 0 0 0 4.6Z',
        'M12 7.6S13.4 3 15.8 3a2.3 2.3 0 0 1 0 4.6Z'
      ],
      c: []
    },
    percent: {
      p: ['M8.4 15.6 15.6 8.4'],
      c: [
        [12, 12, 9.2],
        [9.2, 9.2, 1.4],
        [14.8, 14.8, 1.4]
      ]
    },
    search: {
      p: ['M15.6 15.6 21.2 21.2'],
      c: [[10.4, 10.4, 6.8]]
    },
    money: {
      p: [
        'M2.8 6.8h18.4a1.4 1.4 0 0 1 1.4 1.4v7.6a1.4 1.4 0 0 1-1.4 1.4H2.8a1.4 1.4 0 0 1-1.4-1.4V8.2a1.4 1.4 0 0 1 1.4-1.4Z'
      ],
      c: [[12, 12, 2.8]]
    },
    watch: {
      p: ['M9.2 6.6 9.6 2.6h4.8l.4 4', 'M9.2 17.4l.4 4h4.8l.4-4', 'M12 9.4V12l1.9 1.3'],
      c: [[12, 12, 5.5]]
    },
    bell: {
      p: [
        'M12 3.2a5.6 5.6 0 0 0-5.6 5.6c0 4.8-2.2 6.4-2.2 6.4h15.6s-2.2-1.6-2.2-6.4A5.6 5.6 0 0 0 12 3.2Z',
        'M10 18.2a2.2 2.2 0 0 0 4 0'
      ],
      c: []
    },
    truck: {
      p: ['M2.6 6.8h10.6v10.4H2.6Z', 'M13.2 10.4h3.8l3.2 3.2v3.6h-7Z'],
      c: [
        [7, 18.6, 1.9],
        [17.4, 18.6, 1.9]
      ]
    }
  };

  /**
   * Hand-placed, not random: the tile has to be art-directable, and a fixed
   * table means the wallpaper is byte-identical on every load. Grid cells are
   * 104px; the jitter and the ±20° turns are what stop it reading as a grid.
   */
  const LAYOUT = [
    [14, 24, -14, 1.7, 'megaphone'],
    [126, 10, 11, 1.55, 'tag'],
    [234, 30, -7, 1.65, 'chat'],
    [338, 12, 17, 1.5, 'car'],
    [446, 26, -19, 1.6, 'star'],

    [36, 130, 15, 1.6, 'house'],
    [140, 116, -12, 1.5, 'phone'],
    [246, 138, 8, 1.7, 'bag'],
    [350, 120, -17, 1.55, 'percent'],
    [452, 134, 10, 1.6, 'camera'],

    [10, 234, -10, 1.65, 'pin'],
    [122, 220, 13, 1.55, 'box'],
    [238, 244, -16, 1.7, 'megaphone'],
    [344, 224, 9, 1.6, 'sofa'],
    [442, 240, -6, 1.5, 'heart'],

    [30, 338, 12, 1.55, 'laptop'],
    [136, 322, -14, 1.5, 'search'],
    [242, 344, 6, 1.6, 'money'],
    [352, 326, -19, 1.65, 'key'],
    [456, 340, 14, 1.55, 'tag'],

    [18, 442, -8, 1.6, 'gift'],
    [128, 456, 17, 1.55, 'truck'],
    [234, 432, -12, 1.5, 'watch'],
    [340, 452, 10, 1.6, 'bell'],
    [448, 438, -16, 1.65, 'chat']
  ];

  const shape = ([x, y, r, s, k]) => {
    const icon = ICONS[k];
    const d = [
      ...icon.p.map((path) => `<path d="${path}"/>`),
      ...icon.c.map(([cx, cy, cr]) => `<circle cx="${cx}" cy="${cy}" r="${cr}"/>`)
    ].join('');
    // Stroke is divided back out by the scale so every doodle ends up drawn
    // with the same apparent weight, whatever size it was placed at.
    return (
      `<g transform="translate(${x} ${y}) rotate(${r}) scale(${s}) translate(-12 -12)"` +
      ` stroke-width="${(1.7 / s).toFixed(2)}">${d}</g>`
    );
  };

  // Edge-straddling doodles, repeated one tile over so the seam closes.
  const placed = LAYOUT.flatMap((item) => {
    const [x, y] = item;
    const dxs = x < WRAP ? [0, TILE] : x > TILE - WRAP ? [0, -TILE] : [0];
    const dys = y < WRAP ? [0, TILE] : y > TILE - WRAP ? [0, -TILE] : [0];
    return dxs.flatMap((dx) =>
      dys.map((dy) => [x + dx, y + dy, item[2], item[3], item[4]])
    );
  });

  const tile =
    `<svg xmlns="http://www.w3.org/2000/svg" width="${TILE}" height="${TILE}" viewBox="0 0 ${TILE} ${TILE}">` +
    `<g fill="none" stroke="#2b4272" stroke-linecap="round" stroke-linejoin="round">` +
    placed.map(shape).join('') +
    `</g></svg>`;

  const url = `url("data:image/svg+xml,${encodeURIComponent(tile)}")`;
</script>

<div class="doodles" style="--tile:{url}" aria-hidden="true"></div>

<style>
  .doodles {
    position: absolute;
    inset: 0;
    /* Bleeds 90px past the viewport so the parallax can never drag a bare edge
       into view. Done with margins rather than a negative inset: App's
       `.scene > :global(*)` rule pins inset to 0 at the same specificity as
       this one, so an inset here would be a coin flip on stylesheet order. */
    margin: -90px;
    background-image: var(--tile);
    background-repeat: repeat;
    background-size: 520px 520px;
    opacity: 0;
    transform: translate3d(calc(var(--px, 0) * 9px), calc(var(--py, 0) * 6px), 0);
    animation: doodles-in 2.8s var(--ease-out) 0.3s forwards;
  }

  @keyframes doodles-in {
    to {
      opacity: 0.075;
    }
  }

  /* Smaller screens get a smaller tile, not fewer doodles — the pattern has to
     keep the same doodles-per-inch or it stops reading as texture. */
  @media (max-width: 700px) {
    .doodles {
      background-size: 400px 400px;
    }
  }

  @media (max-width: 380px) {
    .doodles {
      background-size: 330px 330px;
    }
  }

  @media (prefers-reduced-motion: reduce) {
    .doodles {
      opacity: 0.075;
      transform: none;
      animation: none;
    }
  }
</style>
