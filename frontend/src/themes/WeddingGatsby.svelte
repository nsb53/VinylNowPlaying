<script lang="ts">
  // "Gatsby Gold" (Wedding): Stephanie & Nate's New Year's Eve wedding.
  // Black and gold Art Deco: fans along the top and bottom, a cut-corner gold
  // frame on the cover, an S&N medallion, and two champagne flutes clinking
  // with bubbles rising.
  import Cover from '../lib/Cover.svelte';
  import VuMeter from '../lib/VuMeter.svelte';
  import { fit } from '../lib/fit';
  import { seeded } from '../lib/seeded';
  import { credits, factView, headline, lyricView } from '../lib/store.svelte';

  const head = $derived(headline());
  const info = $derived(credits());
  const lyrics = $derived(lyricView(1, 1));
  const fact = $derived(factView());
  const status = $derived(head.playing ? 'NOW PLAYING' : head.stopped ? 'STOPPED' : 'LISTENING');

  const G = '#c9a24b';
  const G2 = '#ebcb7e';
  const f = (n: number) => n.toFixed(1);

  // Alternate wedges of a fan/sunburst between two angles (degrees).
  function rays(cx: number, cy: number, r: number, n: number, start: number, end: number, inner = 0) {
    const out: string[] = [];
    const span = (end - start) / n;
    for (let i = 0; i < n; i += 2) {
      const a1 = ((start + i * span) * Math.PI) / 180;
      const a2 = ((start + (i + 1) * span) * Math.PI) / 180;
      out.push(
        `M${f(cx + inner * Math.cos(a1))} ${f(cy + inner * Math.sin(a1))} ` +
          `L${f(cx + r * Math.cos(a1))} ${f(cy + r * Math.sin(a1))} ` +
          `L${f(cx + r * Math.cos(a2))} ${f(cy + r * Math.sin(a2))} ` +
          `L${f(cx + inner * Math.cos(a2))} ${f(cy + inner * Math.sin(a2))} Z`,
      );
    }
    return out.join(' ');
  }
  const star4 = (x: number, y: number, s: number) =>
    `M${x} ${y - s} Q${x + s * 0.18} ${y - s * 0.18} ${x + s} ${y} Q${x + s * 0.18} ${y + s * 0.18} ${x} ${y + s} ` +
    `Q${x - s * 0.18} ${y + s * 0.18} ${x - s} ${y} Q${x - s * 0.18} ${y - s * 0.18} ${x} ${y - s} Z`;

  const topFans = Array.from({ length: 26 }, (_, i) => i * 80);
  const bottomArcs = Array.from({ length: 25 }, (_, i) => 40 + i * 80);
  const chevrons = Array.from({ length: 21 }, (_, i) => 660 + i * 60);
  const rand = seeded(26);
  const bubbles = Array.from({ length: 14 }, () => ({
    x: Math.round(rand() * 32 - 16),
    r: [3, 4, 5, 6][Math.floor(rand() * 4)],
    delay: (rand() * 6).toFixed(1),
    dur: (4 + rand() * 3).toFixed(1),
  }));
  const medallion = rays(0, 0, 80, 24, 0, 360, 55);
  const burst = rays(0, 0, 360, 40, 180, 360, 40);
  const fan = rays(0, 0, 60, 12, 0, 180);
</script>

<div class="gatsby">
  <svg class="scene" viewBox="0 0 1920 1080" aria-hidden="true">
    {#each topFans as x}
      <path d={fan} transform="translate({x} 0)" fill={G} opacity="0.55" />
      <path d="M{x - 60} 0 A60 60 0 0 0 {x + 60} 0" fill="none" stroke={G} stroke-width="1.5" />
    {/each}
    {#each bottomArcs as x}
      <path d="M{x - 36} 1080 A36 36 0 0 1 {x + 36} 1080" fill="none" stroke={G} stroke-width="1.5" />
      <path d="M{x - 22} 1080 A22 22 0 0 1 {x + 22} 1080" fill="none" stroke={G} stroke-width="1" />
    {/each}
    {#each chevrons as x}
      <path d="M{x} 1080 L{x + 30} 1000 L{x + 60} 1080" fill="none" stroke={G} stroke-width="1" opacity="0.35" />
    {/each}
    <g opacity="0.16">
      {#each [48, 60, 1860, 1872] as x}<line x1={x} y1="60" x2={x} y2="1040" stroke={G} />{/each}
    </g>

    <path d={burst} transform="translate(1660 980)" fill={G} opacity="0.12" />

    <!-- Two flutes leaning in to clink, bubbles rising from each -->
    {#each [{ x: 1560, a: 14, bx: 1605, ba: 14 }, { x: 1750, a: -14, bx: 1705, ba: -14 }] as fl}
      <g transform="translate({fl.x} 1040) rotate({fl.a}) scale(0.78)">
        <path d="M-24 -240 L24 -240 L18 -120 Q0 -105 -18 -120 Z" fill="rgba(235,203,126,.35)" stroke={G} stroke-width="3" />
        <path d="M0 -110 L0 -20" stroke={G} stroke-width="4" />
        <path d="M-32 0 Q0 -18 32 0 Z" fill={G} />
      </g>
      <g transform="translate({fl.bx} 860) rotate({fl.ba})">
        {#each bubbles as b}
          <circle class="bubble" cx={b.x} cy="0" r={b.r} fill="none" stroke={G2} stroke-width="1.5"
            style="animation-delay: -{b.delay}s; animation-duration: {b.dur}s" />
        {/each}
      </g>
    {/each}
    <path class="twinkle" d={star4(1655, 815, 22)} fill={G2} />
    <path class="twinkle slow" d={star4(1590, 760, 10)} fill={G2} />
    <path class="twinkle quick" d={star4(1725, 770, 12)} fill={G2} />

    <!-- S&N medallion with the date -->
    <g transform="translate(1160 955)">
      <circle r="92" fill="#0b0b0c" stroke={G} stroke-width="3" />
      <circle r="80" fill="none" stroke={G} />
      <path d={medallion} fill={G} opacity="0.18" />
      <text y="12" text-anchor="middle" class="mono">S&amp;N</text>
      <text y="48" text-anchor="middle" class="date">12 · 31 · 26</text>
    </g>
  </svg>

  <div class="frame">
    <div class="inner-line"></div>
    <div class="cover"><Cover /></div>
  </div>

  <div class="meters">
    <div class="face"><VuMeter channel="L" /></div>
    <div class="face"><VuMeter channel="R" /></div>
  </div>

  <div class="header">
    <div class="label">THE WEDDING OF STEPHANIE &amp; NATE</div>
    <div class="sub"><span class="rule"></span>NEW YEAR'S EVE ✦ {status}<span class="rule"></span></div>
    <h1 class="clamp" style="--lines: 2" use:fit={{ max: 112, min: 60, lines: 2, lineHeight: 1.05, text: head.title }}>
      {head.title}
    </h1>
    <div class="artist one-line">{head.artist.toUpperCase()}</div>
    {#if info.release}<div class="credit one-line">{info.release}</div>{/if}
    {#if info.writers}<div class="credit one-line">{info.writers}</div>{/if}
  </div>

  <div class="card lyrics">
    <div class="diamonds" aria-hidden="true">◆ ◆ ◆</div>
    {#if lyrics.lines.length}
      {#each lyrics.lines as l}
        <div class={l.active ? 'line active clamp' : 'line one-line'}>{l.text}</div>
      {/each}
    {:else}
      <div class="line">{lyrics.note}</div>
    {/if}
  </div>

  {#if fact}
    <div class="trivia">
      <div class="heading"><div>DID YOU KNOW?</div><div>{fact.counter}</div></div>
      {#key fact.index}<div class="fact clamp" style="--lines: 6">{fact.text}</div>{/key}
    </div>
  {/if}
</div>

<style>
  .gatsby {
    --vu-font: 'Poiret One', sans-serif;
    --vu-scale: #ebcb7e;
    --vu-red: #e0693a;
    --vu-needle: #ebcb7e;
    --record: #0b0b0c;
    --record-groove: #3a2e12;
    --record-label: #c9a24b;
    position: relative;
    width: 1920px;
    height: 1080px;
    overflow: hidden;
    background: radial-gradient(circle at 75% 85%, #2a2211 0%, #0b0b0c 55%);
    color: #f4eedd;
    font-family: 'Inter', sans-serif;
  }
  .scene {
    position: absolute;
    inset: 0;
    width: 1920px;
    height: 1080px;
  }
  .mono {
    font: 400 52px 'Limelight', serif;
    fill: #ebcb7e;
  }
  .date {
    font: 400 15px 'Poiret One', sans-serif;
    letter-spacing: 3px;
    fill: #c9a24b;
  }

  .frame {
    --cut: polygon(30px 0, calc(100% - 30px) 0, 100% 30px, 100% calc(100% - 30px), calc(100% - 30px) 100%, 30px 100%, 0 calc(100% - 30px), 0 30px);
    position: absolute;
    left: 90px;
    top: 120px;
    width: 540px;
    box-sizing: border-box;
    padding: 24px;
    background: linear-gradient(135deg, #3a2e12, #14110a);
    clip-path: var(--cut);
  }
  .inner-line {
    position: absolute;
    inset: 8px;
    border: 2px solid #c9a24b;
    clip-path: polygon(24px 0, calc(100% - 24px) 0, 100% 24px, 100% calc(100% - 24px), calc(100% - 24px) 100%, 24px 100%, 0 calc(100% - 24px), 0 24px);
  }
  .cover {
    position: relative;
    width: 100%;
    aspect-ratio: 1;
    background: #1a1610;
    overflow: hidden;
  }

  .meters {
    position: absolute;
    left: 90px;
    top: 780px;
    width: 540px;
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }
  .face {
    background: #15120b;
    border: 2px solid #c9a24b;
    overflow: hidden;
  }

  .header {
    position: absolute;
    left: 720px;
    top: 110px;
    width: 1110px;
  }
  .label {
    font-family: 'Poiret One', sans-serif;
    font-size: 26px;
    letter-spacing: 9px;
    color: #c9a24b;
  }
  .sub {
    margin-top: 10px;
    display: flex;
    align-items: center;
    gap: 14px;
    font-family: 'Poiret One', sans-serif;
    font-size: 22px;
    letter-spacing: 8px;
    color: #ebcb7e;
  }
  .rule {
    height: 1px;
    width: 80px;
    background: #c9a24b;
  }
  h1 {
    margin-top: 14px;
    padding-bottom: 6px;
    font-family: 'Limelight', serif;
    font-size: 112px;
    line-height: 1.05;
    font-weight: 400;
    letter-spacing: 2px;
    color: #ebcb7e;
    text-shadow: 0 0 24px rgba(235, 203, 126, 0.2);
  }
  .artist {
    margin-top: 6px;
    font-family: 'Poiret One', sans-serif;
    font-size: 52px;
    letter-spacing: 6px;
    color: #f4eedd;
  }
  .credit {
    font-size: 21px;
    line-height: 1.5;
    letter-spacing: 1px;
    color: #a39780;
  }
  .artist + .credit {
    margin-top: 8px;
  }

  .card {
    position: absolute;
    left: 720px;
    top: 580px;
    width: 660px;
    box-sizing: border-box;
    padding: 30px 36px 24px;
    background: rgba(20, 17, 10, 0.9);
    border-top: 3px double #c9a24b;
    border-bottom: 3px double #c9a24b;
    text-align: center;
  }
  .diamonds {
    position: absolute;
    left: 50%;
    top: -14px;
    transform: translateX(-50%);
    padding: 0 14px;
    background: #0b0b0c;
    color: #c9a24b;
    font-size: 18px;
  }
  .line {
    min-height: 34px;
    margin: 8px 0;
    font-size: 26px;
    line-height: 1.3;
    color: #8f8570;
  }
  .line.active {
    --lines: 2;
    font-family: 'Poiret One', sans-serif;
    font-size: 44px;
    line-height: 1.15;
    font-weight: 400;
    letter-spacing: 1px;
    color: #ebcb7e;
  }

  .trivia {
    position: absolute;
    left: 1420px;
    top: 580px;
    width: 410px;
    box-sizing: border-box;
    padding: 24px 26px 22px;
    background: #c9a24b;
    color: #15120b;
    clip-path: polygon(18px 0, calc(100% - 18px) 0, 100% 18px, 100% calc(100% - 18px), calc(100% - 18px) 100%, 18px 100%, 0 calc(100% - 18px), 0 18px);
  }
  .heading {
    display: flex;
    justify-content: space-between;
    font-family: 'Limelight', serif;
    font-size: 20px;
    letter-spacing: 3px;
  }
  .fact {
    margin-top: 10px;
    font-size: 21px;
    line-height: 1.4;
    font-weight: 600;
    animation: fact-in 700ms ease-out;
  }
  @keyframes fact-in {
    from {
      opacity: 0;
    }
  }

  .bubble {
    animation: rise 5s linear infinite;
  }
  @keyframes rise {
    0% {
      transform: translateY(0);
      opacity: 0;
    }
    15% {
      opacity: 1;
    }
    100% {
      transform: translateY(-95px);
      opacity: 0;
    }
  }
  .twinkle {
    animation: twinkle 3.2s ease-in-out infinite;
  }
  .twinkle.slow {
    animation-duration: 4.1s;
    animation-delay: -1.7s;
  }
  .twinkle.quick {
    animation-duration: 2.6s;
    animation-delay: -0.9s;
  }
  @keyframes twinkle {
    0%,
    100% {
      opacity: 0.25;
    }
    50% {
      opacity: 1;
    }
  }
  @media (prefers-reduced-motion: reduce) {
    .bubble,
    .twinkle {
      animation: none;
    }
  }
</style>
