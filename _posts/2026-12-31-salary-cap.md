---
layout: post
title: "The MLB Salary Cap Lockout"
date: 2026-12-31 12:00:00 -0500
categories: sports
tags: [sports, economics, baseball]
excerpt: "Will the owners and players save the 2027 MLB season?"
---

<style>
  /* Shared styles for the salary cap visuals. Everything is scoped under .scv. */
  .scv{margin:2.25rem 0;padding:1.25rem 0;border-top:1px solid #e5e7eb;border-bottom:1px solid #e5e7eb;font-size:.95rem;line-height:1.45;color:#374151;--blue:#2563eb;--warm:#b45309;--bar:#cbd5e1;--mute:#6b7280;--ink:#111827}
  .scv *{box-sizing:border-box}
  .post-body .scv img{max-width:none;margin:0;display:block;border-radius:0}
  .scv-title{font-weight:600;color:var(--ink);margin:0 0 .15rem}
  .scv-sub{color:var(--mute);font-size:.9rem;margin:0 0 1rem}
  .scv-note{color:var(--mute);font-size:.8rem;margin:1rem 0 0;text-align:left}
  .scv-note a{color:var(--mute)}
  .scv-controls{display:flex;flex-wrap:wrap;gap:.6rem 1rem;margin:0 0 1rem}
  .scv-seg{display:inline-flex;flex-wrap:wrap;border:1px solid #d1d5db;border-radius:7px;overflow:hidden;background:#fff}
  .scv-seg button{font:inherit;font-size:.82rem;font-weight:600;color:#374151;background:#fff;border:0;border-right:1px solid #d1d5db;padding:.4rem .75rem;cursor:pointer}
  .scv-seg button:last-child{border-right:0}
  .scv-seg button:hover{background:#f3f4f6}
  .scv-seg button[aria-pressed="true"]{background:var(--ink);color:#fff}
  .scv-seg button:focus-visible{outline:2px solid var(--blue);outline-offset:2px}
  .scv-key{display:flex;flex-wrap:wrap;gap:.3rem 1.1rem;font-size:.8rem;color:var(--mute);margin:0 0 .9rem}
  .scv-key span{display:inline-flex;align-items:center;gap:.4rem}
  .scv-key i{width:12px;height:12px;border-radius:3px;display:inline-block;flex:none}
  /* horizontal bar rows */
  .scv-row{display:grid;grid-template-columns:var(--lab,120px) minmax(0,1fr) var(--val,64px);gap:.75rem;align-items:center;margin:0 0 6px}
  .scv-lab{display:flex;align-items:center;gap:.5rem;color:var(--ink);font-size:.88rem;min-width:0}
  .post-body .scv .scv-lab img{width:22px;height:22px;flex:none;object-fit:contain}
  .scv-track{position:relative;height:22px}
  .scv-fill{position:absolute;left:0;top:0;bottom:0;background:var(--bar);border-radius:0 4px 4px 0}
  .scv-fill.is-key{background:var(--blue)}
  .scv-val{font-size:.88rem;color:var(--ink);font-variant-numeric:tabular-nums;white-space:nowrap}
  @media (prefers-reduced-motion:reduce){.scv *{transition:none!important}}

  /* 1. lockout sign */
  .scv.sc-clock{border:0;padding:0;margin-top:0;display:flex;justify-content:center}
  .sc-sign{width:min(100%,400px);background:#fff;border:3px solid #166534;border-radius:10px;overflow:hidden;text-align:center;box-shadow:0 3px 0 #e5e7eb}
  .sc-sign-head{position:relative;background:#166534;color:#fff;font-family:'Archivo',Inter,sans-serif;font-weight:800;font-size:1rem;letter-spacing:.16em;text-transform:uppercase;padding:.5rem 1rem}
  .sc-sign-head::before,.sc-sign-head::after{content:"";position:absolute;top:50%;width:8px;height:8px;margin-top:-4px;border-radius:50%;background:#bbf7d0;box-shadow:inset 0 -1px 1px rgba(0,0,0,.35)}
  .sc-sign-head::before{left:12px}
  .sc-sign-head::after{right:12px}
  .sc-sign-line{font-weight:700;font-size:.82rem;letter-spacing:.08em;text-transform:uppercase;color:#111827;margin:1rem 1rem .7rem}
  .sc-sign-num{display:flex;justify-content:center;gap:8px}
  .sc-sign-num span{position:relative;width:1.2em;font-family:'Space Mono',ui-monospace,monospace;font-weight:700;font-size:3.6rem;line-height:1.4;color:#fff;background:#111827;border-radius:7px}
  .sc-sign-num span::after{content:"";position:absolute;left:0;right:0;top:50%;border-top:2px solid rgba(255,255,255,.22)}
  .sc-sign-days{font-family:'Archivo',Inter,sans-serif;font-weight:800;font-size:1.5rem;letter-spacing:.14em;text-transform:uppercase;color:#111827;margin:.55rem 0 .2rem}
  .sc-sign-foot{font-size:.8rem;color:var(--mute);margin:0 1rem 1rem}

  /* 2. who's who */
  .sc-roles-grid{display:grid;grid-template-columns:1fr auto 1fr;gap:1rem;align-items:stretch}
  .sc-side{border:1px solid #e5e7eb;border-radius:8px;padding:1rem 1.1rem;background:#fff}
  .sc-side-tag{font-size:.7rem;font-weight:600;text-transform:uppercase;letter-spacing:.06em;color:var(--mute);margin:0 0 .15rem}
  .sc-side-name{font-size:1.15rem;font-weight:700;color:var(--ink);margin:0 0 .7rem}
  .sc-side dl{margin:0;display:grid;gap:.6rem}
  .sc-side dt{font-size:.72rem;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--mute);margin:0}
  .sc-side dd{margin:0;color:#374151;font-size:.9rem}
  .sc-side dd b{color:var(--ink)}
  .sc-side{position:relative;overflow:hidden}
  .sc-side-art{position:absolute;right:12px;top:10px;width:74px;height:74px;pointer-events:none}
  .sc-side-art *{fill:none;stroke:#cbd5e1;stroke-width:2.2;stroke-linecap:round;stroke-linejoin:round}
  .sc-side > :not(.sc-side-art){position:relative}
  .sc-cba{align-self:center;width:10.5rem;position:relative}
  .sc-cba::before,.sc-cba::after{content:"";position:absolute;top:50%;width:1rem;border-top:1px dashed #cbd5e1}
  .sc-cba::before{right:100%}
  .sc-cba::after{left:100%}
  .sc-paper{position:relative;background:#fffdf7;border:1px solid #d6d3c8;border-radius:2px;padding:1rem .9rem .9rem;box-shadow:2px 3px 0 #f1efe8;font-family:Georgia,'Times New Roman',serif;color:#44403c}
  .sc-paper-head{text-align:center;font-size:.62rem;letter-spacing:.12em;text-transform:uppercase;color:#78716c;margin-bottom:.15rem}
  .sc-paper b{display:block;text-align:center;font-size:1.35rem;letter-spacing:.06em;color:#1c1917;line-height:1.1}
  .sc-paper-sub{text-align:center;font-size:.72rem;font-style:italic;margin:.15rem 0 .6rem}
  .sc-paper-lines{display:grid;gap:5px;margin-bottom:.8rem}
  .sc-paper-lines i{height:2px;background:#e7e5dc;border-radius:1px}
  .sc-paper-lines i:last-child{width:62%}
  .sc-paper-sign{display:grid;grid-template-columns:1fr 1fr;gap:.7rem;font-size:.62rem;letter-spacing:.06em;text-transform:uppercase;color:#78716c}
  .sc-paper-sign span{border-top:1px solid #a8a29e;padding-top:.2rem;margin-top:2rem}
  .sc-paper-stamp{position:absolute;right:.6rem;bottom:2.15rem;transform:rotate(-9deg);border:1.5px solid #b45309;color:#b45309;border-radius:3px;padding:.05rem .35rem;font-family:Inter,system-ui,sans-serif;font-size:.6rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;background:#fffdf7}
  @media (max-width:700px){
    .sc-roles-grid{grid-template-columns:1fr}
    .sc-cba{width:13rem;justify-self:center}
    .sc-cba::before,.sc-cba::after{display:none}
  }

  /* 3. timeline */
  .sc-time-list{list-style:none;margin:0!important;padding:0!important;position:relative}
  .sc-time-list::before{content:"";position:absolute;left:5px;top:8px;bottom:8px;width:2px;background:#e5e7eb}
  .sc-time-list li{position:relative;display:grid;grid-template-columns:7.5rem minmax(0,1fr);gap:.2rem 1rem;padding:0 0 1rem 1.6rem;margin:0}
  .sc-time-list li:last-child{padding-bottom:0}
  .sc-time-list li::before{content:"";position:absolute;left:0;top:.35rem;width:12px;height:12px;border-radius:50%;background:#fff;border:2px solid #9ca3af}
  .sc-time-list li.is-now::before{background:var(--blue);border-color:var(--blue)}
  .sc-time-when{font-weight:600;color:var(--ink);font-size:.9rem}
  .sc-time-what{font-size:.92rem;color:#374151}
  @media (max-width:600px){.sc-time-list li{grid-template-columns:1fr}}

  /* 4 + 5. payroll and wins */
  .sc-r2 .scv-track{background:#f1f5f9;border-radius:0 4px 4px 0}
  .sc-r2-split{border-top:1px dashed #d1d5db;margin:.8rem 0;height:0}
  .sc-cols{display:grid;grid-template-columns:repeat(6,1fr);gap:8px;align-items:end;height:190px;border-bottom:1px solid #9ca3af;padding:0 4px}
  .sc-col{display:flex;flex-direction:column;justify-content:flex-end;align-items:center;height:100%}
  .sc-col b{font-weight:600;color:var(--ink);font-size:.9rem;margin-bottom:4px;font-variant-numeric:tabular-nums}
  .sc-col i{display:block;width:100%;max-width:84px;background:var(--bar);border-radius:4px 4px 0 0}
  .sc-col.is-key i{background:var(--blue)}
  .sc-cols-x{display:grid;grid-template-columns:repeat(6,1fr);gap:8px;padding:6px 4px 0;text-align:center;font-size:.82rem;color:var(--mute)}
  .sc-cols-axis{text-align:center;font-size:.8rem;color:var(--mute);margin-top:.3rem}

  /* 6. cap and floor */
  .sc-cap{--lab:128px;--val:78px}
  .sc-cap-head{margin-bottom:2px}
  .sc-cap-head .scv-track{height:1.2rem}
  .sc-cap-head span{position:absolute;bottom:0;font-size:.76rem;font-weight:600;color:var(--ink);white-space:nowrap}
  .sc-cap-head .f{left:39.81%;transform:translateX(-100%);padding-right:6px}
  .sc-cap-head .c{left:57.05%;padding-left:6px}
  .sc-cap-group{font-size:.8rem;font-weight:600;color:var(--ink);margin:.9rem 0 .45rem}
  .sc-cap-group span{font-weight:400;color:var(--mute)}
  .sc-cap .scv-track::before,.sc-cap .scv-track::after{content:"";position:absolute;top:-4px;bottom:-4px;border-left:1px dashed #6b7280;z-index:2}
  .sc-cap .scv-track::before{left:39.81%}
  .sc-cap .scv-track::after{left:57.05%}
  .sc-cap .scv-fill{border-radius:0}
  .sc-seg{position:absolute;top:0;bottom:0;transition:width .5s ease,background-color .3s ease,opacity .3s ease}
  .sc-seg.is-over{background:var(--warm);border-radius:0 4px 4px 0;margin-left:2px}
  .sc-seg.is-ghost{border:1px dashed #d6a77a;border-left:0;border-radius:0 4px 4px 0;opacity:0}
  .sc-seg.is-under{background:#bfdbfe;border-radius:0 4px 4px 0;margin-left:2px}
  .sc-cap[data-view="after"] .sc-seg.is-over{width:0!important}
  .sc-cap[data-view="after"] .sc-seg.is-ghost{opacity:1}
  .sc-cap[data-view="after"] .sc-seg.is-under{background:var(--blue)}
  .sc-cap[data-show="cut"] [data-g="add"],.sc-cap[data-show="add"] [data-g="cut"]{display:none}
  .sc-cap-sum{display:grid;grid-template-columns:repeat(3,1fr);gap:.75rem;margin-top:1.1rem;padding-top:.9rem;border-top:1px solid #f1f5f9}
  .sc-cap-sum div{font-size:.8rem;color:var(--mute)}
  .sc-cap-sum b{display:block;font-size:1.25rem;color:var(--ink);font-variant-numeric:tabular-nums}
  @media (max-width:560px){.sc-cap{--lab:98px;--val:66px}.sc-cap .scv-lab{font-size:.8rem;gap:.35rem}.post-body .sc-cap .scv-lab img{width:18px;height:18px}.sc-cap .scv-val{font-size:.8rem}}

  /* 7. valuations */
  .sc-val{--lab:84px;--val:48px}
  .sc-val .scv-track{height:30px}
  .sc-val .scv-lab{font-weight:600}
  .post-body .sc-val .scv-lab img{width:28px;height:28px}

  /* 9. the two offers */
  .sc-spec{position:relative;padding:60px 0 2.2rem}
  .sc-spec-strip{position:relative;height:26px;border-radius:4px;background:#e5e7eb;overflow:hidden}
  .sc-zone{position:absolute;top:0;bottom:0;transition:width .45s ease,left .45s ease}
  .sc-zone.is-off{background:#334155}
  .sc-zone.is-pen{background:repeating-linear-gradient(135deg,#e5e7eb 0 5px,#94a3b8 5px 7px)}
  .sc-spec-team{position:absolute;top:0;transform:translateX(-50%);text-align:center;font-size:.72rem;color:var(--mute);line-height:1.2;white-space:nowrap}
  .post-body .scv .sc-spec-team img{width:24px;height:24px;margin:0 auto 2px;object-fit:contain}
  .sc-spec-team::after{content:"";position:absolute;left:50%;top:100%;height:6px;border-left:1px solid #6b7280}
  .sc-spec-b{position:absolute;top:calc(60px + 26px + 5px);font-size:.76rem;font-weight:600;color:var(--ink);white-space:nowrap;transition:left .45s ease,opacity .2s}
  .sc-spec-b.lo{transform:translateX(-100%);padding-right:5px;border-right:1px solid #6b7280}
  .sc-spec-b.hi{padding-left:5px;border-left:1px solid #6b7280}
  .sc-spec-b[hidden]{display:block;opacity:0}
  .sc-plan-say{font-size:.92rem;color:#374151;margin:0 0 1.1rem;min-height:2.8em}
  .sc-plan-table{width:100%;border-collapse:collapse;font-size:.88rem;margin:0}
  .sc-plan-table th,.sc-plan-table td{text-align:left;vertical-align:top;padding:.55rem .65rem;border-bottom:1px solid #e5e7eb;transition:background-color .25s}
  .sc-plan-table thead th{font-size:.76rem;font-weight:600;color:var(--mute);border-bottom:1px solid #9ca3af}
  .sc-plan-table tbody th{font-weight:600;color:var(--ink);width:24%}
  .sc-plan[data-sel="today"] .c-today,.sc-plan[data-sel="mlb"] .c-mlb,.sc-plan[data-sel="union"] .c-union{background:#eff6ff;color:var(--ink)}
  @media (max-width:600px){
    .sc-plan-table tbody th{width:44%}
    .sc-plan[data-sel="today"] .sc-plan-table :is(.c-mlb,.c-union),.sc-plan[data-sel="mlb"] .sc-plan-table :is(.c-today,.c-union),.sc-plan[data-sel="union"] .sc-plan-table :is(.c-today,.c-mlb){display:none}
  }

  /* 10. pizza */
  .sc-pizza-body{display:grid;grid-template-columns:minmax(0,330px) minmax(0,1fr);gap:1.5rem;align-items:center}
  .sc-pizza svg{display:block;width:100%;height:auto}
  .sc-pizza svg text{font-family:inherit;font-size:11px;fill:#374151}
  .sc-pizza-extra{opacity:0;transition:opacity .4s ease}
  .sc-pizza[data-s="nocap"] .sc-pizza-extra{opacity:1}
  .sc-pizza-say{font-size:.95rem;color:#374151;margin:0 0 .9rem;min-height:4.3em}
  .sc-pizza dl{display:grid;grid-template-columns:auto 1fr;gap:.3rem 1rem;margin:0;font-size:.9rem}
  .sc-pizza dt{color:var(--mute);margin:0}
  .sc-pizza dd{color:var(--ink);font-weight:600;margin:0}
  @media (max-width:700px){.sc-pizza-body{grid-template-columns:1fr;gap:.75rem}.sc-pizza svg{max-width:330px;margin:0 auto}}
</style>

<figure class="scv sc-clock" id="sc-clock" data-start="2026-12-02" data-end="">
  <div class="sc-sign">
    <div class="sc-sign-head">Lockout notice</div>
    <div class="sc-sign-line">Baseball has been locked out for</div>
    <div class="sc-sign-num" aria-label="30"><span>3</span><span>0</span></div>
    <div class="sc-sign-days">Days</div>
    <div class="sc-sign-foot">Since December 2, 2026. No deal yet.</div>
  </div>
</figure>

As we count down the hours to 2027, there's one thing that might be missing from the new year: professional baseball. [As of Dec 2nd, 2026, the MLB has entered a lockout](https://www.mlb.com/news/featured/commissioner-letter-to-fans-december-2026), which is a work stoppage initiated by the team owners. Until the owners and players agree on a new labor deal, Major League operations are on hold. That affects everything from using team facilities to free agency to spring training, and maybe even the 2027 MLB season.

Something important to understand is that baseball, like other sports leagues, often acts like any other business - there are workers (the players), management (the owners), and disagreements between the two. The players are unionized under the MLB Players Association (MLBPA), which negotiates with the MLB (representing the 30 team owners) on the collective bargaining agreement, or CBA - the contract that governs the business, rules, and working conditions of the sport. The last CBA was agreed to and ratified in March of 2022 and expired in 2026, which is why we are in this lockout now.

<figure class="scv sc-roles">
  <div class="scv-title">Who is at the table</div>
  <div class="scv-sub">Two sides negotiating over one contract. Nothing will happen until both sides agree to a new deal.</div>
  <div class="sc-roles-grid">
    <div class="sc-side">
      <svg class="sc-side-art" viewBox="0 0 100 100" aria-hidden="true"><circle cx="50" cy="26" r="15"/><path d="M8 100 C8 70 26 56 50 56 C74 56 92 70 92 100"/><path d="M37 58 L50 80 L63 58"/><path d="M37 58 L30 74 L44 72"/><path d="M63 58 L70 74 L56 72"/><path d="M47 66 L53 66 L52 72 L48 72 Z"/><path d="M48 72 L45 94 L50 100 L55 94 L52 72"/><path d="M70 84 L80 84"/></svg>
      <div class="sc-side-tag">Management</div>
      <div class="sc-side-name">The owners</div>
      <dl>
        <div><dt>Who</dt><dd>The 30 team owners, represented by <b>MLB</b> and the commissioner</dd></div>
        <div><dt>What they want</dt><dd>A salary cap at the top and a floor at the bottom</dd></div>
        <div><dt>Their work stoppage</dt><dd>A <b>lockout</b>: owners shut the doors until there is a deal</dd></div>
      </dl>
    </div>
    <div class="sc-cba"><div class="sc-paper"><div class="sc-paper-head">Agreement</div><b>CBA</b><div class="sc-paper-sub">Collective bargaining agreement</div><div class="sc-paper-lines"><i></i><i></i><i></i><i></i></div><div class="sc-paper-stamp">Expired Dec. 2026</div><div class="sc-paper-sign"><span>Owners</span><span>Players</span></div></div></div>
    <div class="sc-side">
      <svg class="sc-side-art" viewBox="0 0 100 100" aria-hidden="true"><circle cx="44" cy="30" r="14"/><path d="M29.5 27 C29 10 59 10 58.5 27"/><path d="M29.5 27 L58.5 27 L74 30"/><path d="M4 100 C4 72 22 60 44 60 C66 60 84 72 84 100"/><path d="M36 61 L44 70 L52 61"/><path d="M44 70 L44 100"/><path d="M66 74 L72 71 L92 12 C94 7 88 5 86 10 L66 68 Z"/></svg>
      <div class="sc-side-tag">Labor</div>
      <div class="sc-side-name">The players</div>
      <dl>
        <div><dt>Who</dt><dd>Major league players, represented by their union, the <b>MLBPA</b></dd></div>
        <div><dt>What they want</dt><dd>A higher bottom, and no cap on the top</dd></div>
        <div><dt>Their work stoppage</dt><dd>A <b>strike</b>: players refuse to play until there is a deal</dd></div>
      </dl>
    </div>
  </div>
</figure>

Lockouts have happened before (owners start lockouts, players start strikes). The last agreement came out of a lockout that lasted 99 days and pushed opening day by a week, but no games were ultimately cancelled. This one feels different because the sides are so far apart. The owners are trying to do an economic overhaul of the game by introducing a salary cap - a hard limit on what each team can spend on its players - which the players are vehemently against and call a "non-starter." 

This lockout might look like a fight about a bunch of different things, but it mainly comes down to one: the salary cap. The core arguments are as follows:
- The MLB and owners want to limit the top of what teams can spend on player salaries and raise the bottom.
- The MLBPA and the players want to raise the bottom, but with no cap on the top.

<figure class="scv sc-time" id="sc-time">
  <div class="scv-title">Fifty years of fighting over a cap</div>
  <div class="scv-sub">Baseball is the only major U.S. league that does not have a cap</div>
  <ol class="sc-time-list">
    <li><div class="sc-time-when">Before 1975</div><div class="sc-time-what">The reserve system let teams <a href="https://www.axios.com/local/phoenix/2026/12/02/why-mlb-has-never-had-a-salary-cap">keep players indefinitely</a>.</div></li>
    <li><div class="sc-time-when">1975</div><div class="sc-time-what">A ruling opened the door to free agency.</div></li>
    <li><div class="sc-time-when">1980s and 1990s</div><div class="sc-time-what">The NBA, then the NFL, added caps with their unions' agreement.</div></li>
    <li><div class="sc-time-when">1994</div><div class="sc-time-what">Owners proposed a cap. Players struck for 232 days and the World Series was canceled.</div></li>
    <li><div class="sc-time-when">1995</div><div class="sc-time-what">Judge Sonia Sotomayor blocked owners from imposing a cap on their own.</div></li>
    <li><div class="sc-time-when">2005</div><div class="sc-time-what">The NHL got a cap after losing a whole season.</div></li>
    <li><div class="sc-time-when">2021 to 2022</div><div class="sc-time-what">A 99-day lockout pushed opening day by a week. No games were lost, and no cap came out of it.</div></li>
    <li class="is-now"><div class="sc-time-when">December 2, 2026</div><div class="sc-time-what">Owners locked players out, seeking a cap.</div></li>
  </ol>
</figure>

Both sides will tell you they're doing what's best for the game. Let's look at what each one actually wants, and why.

## The Owners' Argument

Owners will say that every team in every city deserves a real chance at winning, and the cap can provide that. This is the argument they want to make as public as possible because it's easy for fans to latch on to: small market teams have just as much of a right to win as big market teams. If big market teams with rich owners can outspend other teams, then the little guy never gets a fair shot. From the [MLB's lockout letter](https://www.mlb.com/news/featured/commissioner-letter-to-fans-december-2026) to the public...

> "Baseball is thriving in many ways, but we cannot allow that progress to obscure a fundamental problem that Clubs in our small and medium markets continue to operate at a profound disadvantage. That problem has existed for decades but has grown even worse in recent years, as illustrated by this year’s $451 million spending gap between our highest- and lowest-spending clubs."

The owners have a point in this regard. How much of a point is up for debate. Below is [an analysis by the Athletic](https://www.nytimes.com/athletic/7716072/2026/10/23/mlb-salary-cap-competitive-balance-analysis/), which looked at how much of a team's winning can be explained by its payroll. 

<figure class="scv sc-r2" style="--lab:150px;--val:52px">
  <div class="scv-title">Payroll explains a modest slice of winning</div>
  <div class="scv-sub">Share of the variation in team winning percentage explained by payroll. The pale part of each bar is everything else, such as luck, talent, strategy, etc.</div>
  <div class="scv-row"><div class="scv-lab">2012 to 2016</div><div class="scv-track"><div class="scv-fill" style="width:14.6%"></div></div><div class="scv-val">14.6%</div></div>
  <div class="scv-row"><div class="scv-lab">2017 to 2021</div><div class="scv-track"><div class="scv-fill" style="width:13.9%"></div></div><div class="scv-val">13.9%</div></div>
  <div class="scv-row"><div class="scv-lab">2022 to 2026</div><div class="scv-track"><div class="scv-fill is-key" style="width:17.2%"></div></div><div class="scv-val">17.2%</div></div>
  <div class="sc-r2-split"></div>
  <div class="scv-row"><div class="scv-lab">Five years of spending, added up</div><div class="scv-track"><div class="scv-fill is-key" style="width:31%"></div></div><div class="scv-val">31%</div></div>
  <figcaption class="scv-note">Source: <a href="https://www.nytimes.com/athletic/7716072/2026/10/23/mlb-salary-cap-competitive-balance-analysis/">The Athletic</a>, using salary information from Cot's Contracts. The top three rows compare payroll and wins season by season. The bottom row uses what teams spent cumulatively over the last five years.</figcaption>
</figure>

Additionally, "A different measurement — one that looks at what teams spent cumulatively over the last five years — pushes the correlation between payroll and wins up to 31 percent. That suggests sustained spending is more meaningful."

So payroll does have a modest effect on winning, and that effect is more meaningful when increased payroll spending is sustained over time. 

<figure class="scv sc-wins">
  <div class="scv-title">The five biggest payrolls average 14 more wins than the five smallest</div>
  <div class="scv-sub">Average wins per season since 1998, by payroll rank.</div>
  <div class="sc-cols">
    <div class="sc-col is-key"><b>89</b><i style="height:142px"></i></div>
    <div class="sc-col"><b>86</b><i style="height:138px"></i></div>
    <div class="sc-col"><b>81</b><i style="height:130px"></i></div>
    <div class="sc-col"><b>79</b><i style="height:126px"></i></div>
    <div class="sc-col"><b>77</b><i style="height:123px"></i></div>
    <div class="sc-col is-key"><b>75</b><i style="height:120px"></i></div>
  </div>
  <div class="sc-cols-x"><span>1-5</span><span>6-10</span><span>11-15</span><span>16-20</span><span>21-25</span><span>26-30</span></div>
  <div class="sc-cols-axis">Payroll rank, highest to lowest</div>
</figure>

And before 2026, large-market, high-payroll teams had won [ten straight World Series](https://www.espn.com/mlb/story/_/id/48901348/2026-mlb-labor-cba-mlbpa-first-proposals-lockout-salary-cap-floor).

So the owners' pitch is simple: rein in the payroll disparity, and more teams get a real shot at winning.

The MLB will also point out that a salary cap does not mean players will be paid less than they are today. First, the player minimum would be raised from $780K to $1M. Second, total player compensation could still go up. While the top players might not get paid as much, players overall *could* make more. This is showcased by the graphic below - under the MLB's May proposal, 8 teams would need to shed $578M in payroll, but 12 teams would need to add $617M. If every team moved just to the cap or the floor, that's about $39M more for players. 

<figure class="scv sc-cap" id="sc-cap" data-view="now" data-show="all">
  <div class="scv-title">Twelve teams would have to spend more and eight would have to cut</div>
  <div class="scv-sub">2026 opening-day payroll, against the cap and floor in MLB's May proposal.</div>
  <div class="scv-controls">
    <div class="scv-seg" role="group" aria-label="Payroll view"><button type="button" data-view="now" aria-pressed="true">2026 payrolls</button><button type="button" data-view="after" aria-pressed="false">Under the cap and floor</button></div>
    <div class="scv-seg" role="group" aria-label="Teams shown"><button type="button" data-show="all" aria-pressed="true">All 20</button><button type="button" data-show="cut" aria-pressed="false">Must cut</button><button type="button" data-show="add" aria-pressed="false">Must add</button></div>
  </div>
  <div class="scv-key"><span><i style="background:#cbd5e1"></i>Payroll</span><span><i style="background:#b45309"></i>Over the cap</span><span><i style="background:#bfdbfe"></i>Short of the floor</span></div>
  <div class="scv-row sc-cap-head"><div></div><div class="scv-track"><span class="f">Floor $171.2M</span><span class="c">Cap $245.3M</span></div><div></div></div>
  <div class="sc-cap-rows"></div>
  <div class="sc-cap-sum">
    <div><b>&minus;$578M</b>cut by 8 teams over the cap</div>
    <div><b>+$617M</b>added by 12 teams under the floor</div>
    <div><b>+$39M</b>net for players, if every team stops at the line</div>
  </div>
  <figcaption class="scv-note">The other 10 teams fall between the two lines and would not have to move.</figcaption>
</figure>

A second reason owners will argue for the salary cap, however, is one that they will not publicize; **a salary cap will control costs, and ultimately, will make teams more valuable**. 

If owners know roughly what players will cost each year, and that costs will only rise in step with revenue, their teams become more valuable. Again, this is similar to any other business: if you were buying a company and had more certainty on its costs and profits, you would pay a bit more because it's less risky.

The two arguments are also connected. As Derek Thompson [points out](https://www.derekthompson.org/p/the-american-sports-plutocracy-is), competitive balance is nice for fans, but it's just as nice for owners, since it can raise the value of every franchise by protecting it from the risk of decline. 

Owners will often look to other leagues to get a baseline of what their team should be worth, and right now, MLB teams are valued at the lowest multiple of revenue of the four major leagues. 

<figure class="scv sc-val">
  <div class="scv-title">Baseball teams are valued at the lowest multiple of the four leagues</div>
  <div class="scv-sub">Average team value as a multiple of yearly revenue, 2026. The other three all have a salary cap.</div>
  <div class="scv-row"><div class="scv-lab"><img src="/assets/images/logos/nba.png" alt="">NBA</div><div class="scv-track"><div class="scv-fill" style="width:92.1%"></div></div><div class="scv-val">12.9x</div></div>
  <div class="scv-row"><div class="scv-lab"><img src="/assets/images/logos/nfl.png" alt="">NFL</div><div class="scv-track"><div class="scv-fill" style="width:76.4%"></div></div><div class="scv-val">10.7x</div></div>
  <div class="scv-row"><div class="scv-lab"><img src="/assets/images/logos/nhl.png" alt="">NHL</div><div class="scv-track"><div class="scv-fill" style="width:64.3%"></div></div><div class="scv-val">9.0x</div></div>
  <div class="scv-row"><div class="scv-lab"><img src="/assets/images/logos/mlb.png" alt="">MLB</div><div class="scv-track"><div class="scv-fill is-key" style="width:50%"></div></div><div class="scv-val">7.0x</div></div>
</figure>

Average MLB team value has grown [126% since 2016, against more than 300% in the NBA and NFL](https://sports.yahoo.com/sports-business/articles/mlb-players-owners-war-team-110759801.html). An anonymous owner told The Athletic that without a cap, [values cannot rise the way they have elsewhere](https://www.spokesman.com/stories/2026/dec/07/why-did-mlb-lockout-happen-and-what-do-owners-want/). MLB [denies that this is the motive](https://img.mlbstatic.com/mlb-images/image/upload/mlb/tzk4ibcrkgpjzibpaidm.pdf).

There is an interesting nuance to call out here - all 30 owners might not agree to a salary cap and floor. For some, like Dodgers owner Mark Walter, a cap will likely hurt their chances to win. They can spend much more than a lot of other teams which today provides them with a modest competitive advantage. For others, like Marlins owner Bruce Sherman, the problem is the floor. If his club does not make enough money to cover it, he would have to pay the difference himself or think about selling the team, which he likely would not want to do. 

Fortunately for the MLB, you only need 23 of 30 owners to ratify the CBA. While different owners might oppose it for different reasons, my guess is that most will get on board.

All of this raises a key question: what is the purpose of the MLB commissioner? Is it to raise team valuations, improve competitive balance, or both?

## The Players' Argument

The MLBPA and players will argue that the problem isn't the teams that spend too much, it's the teams that spend too little. They want more money for smaller clubs but don't want to cap what big clubs can spend, since that would hurt what players can earn. They will live with a tax at the top, but not a hard stop.

<figure class="scv sc-plan" id="sc-plan" data-sel="mlb">
  <div class="scv-title">They are asking for more pay, just without a cap</div>
  <div class="scv-sub">What a team is allowed to spend on payroll under each set of rules, from $0 to $450M.</div>
  <div class="scv-controls"><div class="scv-seg" role="group" aria-label="Which rules"><button type="button" data-sel="today" aria-pressed="false">Today</button><button type="button" data-sel="mlb" aria-pressed="true">MLB's offer</button><button type="button" data-sel="union" aria-pressed="false">Union's ask</button></div></div>
  <div class="scv-key"><span><i style="background:#e5e7eb"></i>Spend freely</span><span><i style="background:repeating-linear-gradient(135deg,#e5e7eb 0 5px,#94a3b8 5px 7px)"></i>Allowed, at a price</span><span><i style="background:#334155"></i>Not allowed</span></div>
  <div class="sc-spec">
    <div class="sc-spec-team" style="left:18.18%"><img src="/assets/images/logos/146.svg" alt="">Marlins<br>$81.8M</div>
    <div class="sc-spec-team" style="left:92.27%"><img src="/assets/images/logos/119.svg" alt="">Dodgers<br>$415.2M</div>
    <div class="sc-spec-strip"><div class="sc-zone lo is-off" style="left:0;width:40.04%"></div><div class="sc-zone hi is-off" style="left:57.38%;width:42.62%"></div></div>
    <div class="sc-spec-b lo" style="left:40.04%">$180.2M floor</div>
    <div class="sc-spec-b hi" style="left:57.38%">$258.2M cap</div>
  </div>
  <p class="sc-plan-say" aria-live="polite">Every team has to land between $180.2M and $258.2M. Both the Marlins and the Dodgers are out of bounds.</p>
  <table class="sc-plan-table">
    <thead><tr><th></th><th class="c-today">Today</th><th class="c-mlb">MLB's offer, with a cap</th><th class="c-union">Union's ask, no cap</th></tr></thead>
    <tbody>
      <tr><th>Minimum salary</th><td class="c-today">$780,000</td><td class="c-mlb">$1M</td><td class="c-union">$1.5M, rising 10% a year</td></tr>
      <tr><th>Bonus pool for young players</th><td class="c-today">$50M</td><td class="c-mlb">$65M</td><td class="c-union">$180M</td></tr>
      <tr><th>Limit at the top</th><td class="c-today">Luxury tax from $244M</td><td class="c-mlb">Hard cap at $258.2M</td><td class="c-union">Luxury tax from $300M</td></tr>
      <tr><th>Pressure at the bottom</th><td class="c-today">None</td><td class="c-mlb">Hard floor at $180.2M</td><td class="c-union">Teams under about $150M lose some shared money</td></tr>
    </tbody>
  </table>
  <figcaption class="scv-note">The minimum salary is a floor for each <em>player</em>. The salary floor is for each <em>team</em>. Baseball already has the first, and both sides want to raise it. Team markers are 2026 opening-day payrolls.</figcaption>
</figure>

Key question number two: what is the point of the MLBPA? Is it their job to also work on competitive balance, or is their only goal to earn more for the players? You could make the argument that the MLB is simply there to make more money for the owners, and the MLBPA is simply there to make more money for the players, and those goals are often in conflict.

Even though the MLB's proposal could increase player pay overall, the MLBPA does not like that one player's raise would come out of another player's pocket. Picture players sharing a pizza that is always half of baseball’s revenue. If the star takes a bigger slice, everyone else gets less. Today an owner who badly wants to win can simply buy more pizza. That is what players would give up.

<figure class="scv sc-pizza" id="sc-pizza" data-s="before">
  <div class="scv-title">Whose slice pays for the star?</div>
  <div class="scv-sub">One team, eight players, one pizza. Then the star signs a much bigger contract.</div>
  <div class="scv-controls"><div class="scv-seg" role="group" aria-label="Pizza scenario"><button type="button" data-s="before" aria-pressed="true">Before the deal</button><button type="button" data-s="cap" aria-pressed="false">After, with a cap</button><button type="button" data-s="nocap" aria-pressed="false">After, no cap</button></div></div>
  <div class="sc-pizza-body">
    <svg viewBox="0 0 330 232" role="img" aria-label="A pizza cut into eight slices, one of them the star player's">
      <g class="sc-pizza-main"></g>
      <circle cx="112" cy="130" r="88" fill="none" stroke="#c8863a" stroke-width="7"/>
      <text x="112" y="24" text-anchor="middle" font-weight="600">The star's slice</text>
      <g class="sc-pizza-extra">
        <path d="M262 150 L213.1 76.8 A88 88 0 0 1 310.9 76.8 Z" fill="#d9542b" stroke="#fff" stroke-width="2" stroke-linejoin="round"/>
        <path d="M213.1 76.8 A88 88 0 0 1 310.9 76.8" fill="none" stroke="#c8863a" stroke-width="7"/>
        <text x="262" y="174" text-anchor="middle" font-weight="600">More pizza for the star,</text>
        <text x="262" y="189" text-anchor="middle">bought by the owner</text>
      </g>
    </svg>
    <div>
      <p class="sc-pizza-say" aria-live="polite">Everyone starts with an equal slice.</p>
      <dl><dt>The star gets</dt><dd data-r="star">1 slice</dd><dt>Each teammate gets</dt><dd data-r="mate">1 slice</dd><dt>The raise is paid by</dt><dd data-r="pays">Nobody yet</dd></dl>
    </div>
  </div>
  <figcaption class="scv-note">An illustration, not real salary data. Under a cap the pizza is tied to league revenue, so it only grows when revenue does.</figcaption>
</figure>

The players' argument is simpler than the owners'. Their proposal raises the minimum salary more than the MLB's does ($1.5M vs $1M) and does not cap what teams can spend. If Tarik Skubal goes out on the free market and negotiates a $450M, 9-year offer, he should be able to take it. 

Key question number three: do we need to cap how much the top teams can spend? The NFL, NBA, and NHL all do in some form. Nothing in the MLBPA's proposal stops the top teams from pulling away from everyone else. Bottom teams, like the Marlins, would lose some shared money if they spent under about $150M, but the Dodgers could pay the tax and stay above $400M. 

## Where we're headed

Unless one side makes major concessions, I do foresee an impact to the 2027 season. Each side believes it is doing what's best for the people it represents, and my guess is that it will take serious consequences, like losing regular season games, before either gets truly serious about a deal. 

In my opinion, it's not a matter of if a cap should happen, it's when. All the other major sports have one, and while spending doesn't guarantee wins, it clearly helps. Keeping the top teams from landing the best free agents every year would make a difference, and whether it's the players' or the owners' job to create better competitive balance, it does need to happen.

And if that also raises team valuations, so be it, whether the owners want to tell people that or not. Thompson argues the system is already built to make owners richer, and he has a point. But a cap can be good for owners and still be good for baseball.

I would be on board with a compromise that agrees to a cap now but doesn't start it until 2030 or beyond. Whether something like that happens in time to save baseball next year is to be determined.

<script>
(function(){
  var LOGO='/assets/images/logos/';
  function $(s,r){return (r||document).querySelector(s);}
  function $$(s,r){return Array.prototype.slice.call((r||document).querySelectorAll(s));}
  function seg(root,attr,fn){
    $$('.scv-seg button['+attr+']',root).forEach(function(b){
      b.addEventListener('click',function(){
        $$('button',b.parentNode).forEach(function(o){o.setAttribute('aria-pressed',o===b?'true':'false');});
        fn(b.getAttribute(attr));
      });
    });
  }
  var still=window.matchMedia&&window.matchMedia('(prefers-reduced-motion:reduce)').matches;
  /* 1. lockout clock. Set data-end="YYYY-MM-DD" on the figure when a deal is reached to freeze it. */
  (function(){
    var root=$('#sc-clock');if(!root)return;
    function utc(s){var p=s.split('-');return Date.UTC(+p[0],+p[1]-1,+p[2]);}
    var start=utc(root.getAttribute('data-start')),endAttr=root.getAttribute('data-end'),now=new Date();
    var end=endAttr?utc(endAttr):Date.UTC(now.getFullYear(),now.getMonth(),now.getDate());
    var day=Math.max(1,Math.round((end-start)/864e5)+1);
    var num=$('.sc-sign-num',root);
    num.setAttribute('aria-label',day);
    num.innerHTML=String(day).split('').map(function(d){return '<span>'+d+'</span>';}).join('');
    if(endAttr){$('.sc-sign-line',root).textContent='The lockout lasted';$('.sc-sign-foot',root).textContent='It began on December 2, 2026.';}
  })();
  /* 6. cap and floor */
  (function(){
    var root=$('#sc-cap');if(!root)return;
    var FLOOR=171.2,CAP=245.3,MAX=430;
    var cut=[['Dodgers',119,415.2],['Mets',121,379.2],['Yankees',147,339.6],['Blue Jays',141,319.5],['Phillies',143,315.2],['Red Sox',111,263.7],['Padres',135,260.1],['Braves',144,247.9]];
    var add=[['Reds',113,148.8],['Rockies',115,142.2],['Athletics',133,139.2],['Brewers',158,130.9],['Twins',142,125.6],['Pirates',134,122.6],['Nationals',120,119.1],['Cardinals',138,114.4],['White Sox',145,108.6],['Rays',139,108.2],['Guardians',114,95.7],['Marlins',146,81.8]];
    function pct(v){return (v/MAX*100).toFixed(2)+'%';}
    function row(t,g){
      var pay=t[2],over=g==='cut',delta=over?pay-CAP:FLOOR-pay;
      var segs=over
        ? '<div class="scv-fill" style="width:'+pct(CAP)+'"></div><div class="sc-seg is-ghost" style="left:'+pct(CAP)+';width:'+pct(delta)+'"></div><div class="sc-seg is-over" style="left:'+pct(CAP)+';width:calc('+pct(delta)+' - 2px)"></div>'
        : '<div class="scv-fill" style="width:'+pct(pay)+'"></div><div class="sc-seg is-under" style="left:'+pct(pay)+';width:calc('+pct(delta)+' - 2px)"></div>';
      return '<div class="scv-row" data-g="'+g+'"><div class="scv-lab"><img src="'+LOGO+t[1]+'.svg" alt="">'+t[0]+'</div><div class="scv-track">'+segs+'</div><div class="scv-val" data-now="$'+pay.toFixed(1)+'M" data-after="'+(over?'−':'+')+'$'+delta.toFixed(1)+'M">$'+pay.toFixed(1)+'M</div></div>';
    }
    $('.sc-cap-rows',root).innerHTML=
      '<div class="sc-cap-group" data-g="cut">Must cut <span>&middot; over the cap</span></div>'+cut.map(function(t){return row(t,'cut');}).join('')+
      '<div class="sc-cap-group" data-g="add">Must add <span>&middot; under the floor</span></div>'+add.map(function(t){return row(t,'add');}).join('');
    seg(root,'data-view',function(v){
      root.setAttribute('data-view',v);
      $$('.scv-val',root).forEach(function(el){el.textContent=el.getAttribute('data-'+v);});
    });
    seg(root,'data-show',function(v){root.setAttribute('data-show',v);});
  })();
  /* 9. the two offers */
  (function(){
    var root=$('#sc-plan');if(!root)return;
    var MAX=450,lo=$('.sc-zone.lo',root),hi=$('.sc-zone.hi',root),bl=$('.sc-spec-b.lo',root),bh=$('.sc-spec-b.hi',root),say=$('.sc-plan-say',root);
    var rules={
      today:{hi:[244,'pen','$244M luxury tax'],say:'There is no floor and no ceiling. Teams over $244M pay a luxury tax, and the Dodgers simply pay it.'},
      mlb:{lo:[180.2,'off','$180.2M floor'],hi:[258.2,'off','$258.2M cap'],say:'Every team has to land between $180.2M and $258.2M. Both the Marlins and the Dodgers are out of bounds.'},
      union:{lo:[150,'pen','About $150M'],hi:[300,'pen','$300M luxury tax'],say:'Teams under about $150M lose some shared money, and teams over $300M pay a tax. Nobody is ever stopped from spending.'}
    };
    function set(k){
      var r=rules[k];root.setAttribute('data-sel',k);
      var l=r.lo?r.lo[0]/MAX*100:0,h=r.hi[0]/MAX*100;
      lo.style.width=l+'%';lo.className='sc-zone lo is-'+(r.lo?r.lo[1]:'pen');
      hi.style.left=h+'%';hi.style.width=(100-h)+'%';hi.className='sc-zone hi is-'+r.hi[1];
      bl.hidden=!r.lo;if(r.lo){bl.style.left=l+'%';bl.textContent=r.lo[2];}
      bh.style.left=h+'%';bh.textContent=r.hi[2];
      say.textContent=r.say;
    }
    seg(root,'data-sel',set);set('mlb');
  })();
  /* 10. pizza */
  (function(){
    var root=$('#sc-pizza');if(!root)return;
    var NS='http://www.w3.org/2000/svg',g=$('.sc-pizza-main',root),CX=112,CY=130,R=88,paths=[],cur=45,raf;
    for(var i=0;i<8;i++){
      var p=document.createElementNS(NS,'path');
      p.setAttribute('fill',i===0?'#d9542b':'#f6d27a');p.setAttribute('stroke','#fff');p.setAttribute('stroke-width','2');p.setAttribute('stroke-linejoin','round');
      g.appendChild(p);paths.push(p);
    }
    function pt(a){var t=a*Math.PI/180;return (CX+R*Math.cos(t)).toFixed(1)+' '+(CY+R*Math.sin(t)).toFixed(1);}
    function wedge(a0,a1){return 'M'+CX+' '+CY+' L'+pt(a0)+' A'+R+' '+R+' 0 '+(a1-a0>180?1:0)+' 1 '+pt(a1)+' Z';}
    function draw(s){
      var a=-90-s/2,each=(360-s)/7;
      paths[0].setAttribute('d',wedge(a,a+s));a+=s;
      for(var i=1;i<8;i++){paths[i].setAttribute('d',wedge(a,a+each));a+=each;}
    }
    function tween(to){
      cancelAnimationFrame(raf);
      if(still){cur=to;draw(to);return;}
      var from=cur,t0=null;
      (function step(ts){
        if(t0===null)t0=ts;
        var k=Math.min(1,(ts-t0)/500),e=k<.5?2*k*k:1-Math.pow(-2*k+2,2)/2;
        cur=from+(to-from)*e;draw(cur);
        if(k<1)raf=requestAnimationFrame(step);
      })(performance.now());
    }
    var states={
      before:{a:45,star:'1 slice',mate:'1 slice',pays:'Nobody yet',say:'Everyone starts with an equal slice.'},
      cap:{a:112.5,star:'2.5 slices',mate:'About 0.8 of a slice',pays:'His teammates',say:'The pizza cannot get bigger, so the star’s raise comes out of everyone else’s slice.'},
      nocap:{a:45,star:'2.5 slices',mate:'1 slice',pays:'The owner',say:'The owner buys more pizza. The star eats more and nobody else’s slice shrinks. This is what players would give up.'}
    };
    function set(k){
      var s=states[k];root.setAttribute('data-s',k);tween(s.a);
      $('.sc-pizza-say',root).textContent=s.say;
      ['star','mate','pays'].forEach(function(r){$('[data-r="'+r+'"]',root).textContent=s[r];});
    }
    draw(45);seg(root,'data-s',set);
  })();
})();
</script>
