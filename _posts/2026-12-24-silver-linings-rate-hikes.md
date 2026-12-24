---
layout: post
title: "Silver Linings Rate Hikes"
date: 2026-12-24 12:00:00 -0500
categories: economics
tags: [finance, fed, inflation]
excerpt: "I'm glad we're still doing the financial bare minimum"
---

Two weeks ago, the [Fed raised the federal funds rate 25bps](https://www.federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm) (1/4 of a percentage point) to 4 - 4.25%.

Just days earlier, President Trump took to Truth Social demanding a *decrease* in rates. 

<figure class="post-figure">
  <img src="/assets/images/silver-linings-rate-hikes-1.png" alt="Truth Social Post Dec-06-2026">
  <figcaption>Truth Social Post Dec-06-2026</figcaption>
</figure>

Trump says there is no real inflation. The numbers disagree: [by most estimates](https://www.axios.com/2026/11/10/cpi-october-inflation-fed), prices are up roughly 4% over the past year, about double the Fed's 2% target. Even stripping out food and energy, it's close to 3%. The Fed, in their press release, discussed this as why they raised rates, even as other parts of the economy are strong.

> "Economic activity is expanding at a strong pace...[but] Inflation remains elevated. Today's policy action will help support a timely return of inflation to the Committee's 2 percent goal. The Committee will deliver price stability."

Even though the data pointed toward implementing a rate hike (the decision was unanimous 12-0, in fact), I'm still relieved *that's what we actually did*. When Trump picked Kevin Warsh to replace Jerome Powell as Fed Chair, I worried he was getting a '[lackey](https://www.noahpinion.blog/p/worst-case-scenarios-and-endgames)' - someone that would do his bidding, even when it went against the betterment of the country. That could have meant the end of U.S. central bank independence. But this hasn't played out, at least not yet. 

Trump has been 'at war' with the Fed about interest rates across both his terms. During his first term, [he attacked the Fed for not reducing interest rates](https://www.wsj.com/articles/trump-says-fed-should-reduce-rates-to-zero-or-less-11568201306). This September, [he wanted them slashed to 1% or less](https://www.cnbc.com/2026/09/16/trump-fed-interest-rate-warsh.html).

He has even gone after members of the board directly. He moved to fire Governor Lisa Cook back in 2025, which the Supreme Court [blocked 5-4, at least for now](https://www.cbsnews.com/news/supreme-court-federal-reserve-lisa-cook-firing/). Then [Powell revealed the Trump Justice Department was investigating him](https://www.federalreserve.gov/newsevents/speech/powell20260111a.htm), officially over his testimony about renovations to the Fed's buildings. Powell argued the real goal was to pressure the Fed on rates.

So what happens if the Fed caves to Trump's demand to lower rates even when it doesn't make sense? It helps to start with the fundamentals.

Raising rates is a core component to battling inflation. It makes borrowing more expensive and saving more attractive, so people spend less. Jobs follow all of this ... with weaker sales, companies hire slower or lay people off. So there is short-term pain, but for longer-term benefit.

<figure class="ratesviz" id="ratesviz" data-tone="cool">
  <style>
    .ratesviz{margin:2rem 0;padding:1.25rem 0;border-top:1px solid #e5e7eb;border-bottom:1px solid #e5e7eb;--rv:#2563eb}
    .ratesviz[data-tone="warm"]{--rv:#b45309}
    .ratesviz-title{font-weight:600;color:#111827;margin:0 0 .15rem}
    .ratesviz-sub{color:#6b7280;font-size:.9rem;margin:0 0 1rem}
    .ratesviz-body{display:grid;grid-template-columns:minmax(0,340px) minmax(0,1fr);gap:1.75rem;align-items:center}
    .ratesviz-ring{position:relative;width:100%;max-width:340px;aspect-ratio:340/300;margin:0 auto}
    .ratesviz-ring svg{position:absolute;inset:0;width:100%;height:100%}
    .ratesviz-node{position:absolute;transform:translate(-50%,-50%);width:6.5rem;padding:.4rem .3rem;font:inherit;font-size:.8rem;font-weight:600;line-height:1.25;text-align:center;color:#374151;background:#fff;border:1px solid #d1d5db;border-radius:6px;cursor:pointer}
    .ratesviz-node:hover{border-color:#9ca3af}
    .ratesviz-node[aria-pressed="true"]{background:var(--rv);border-color:var(--rv);color:#fff}
    .ratesviz-node:focus-visible,.ratesviz-next:focus-visible{outline:2px solid #111827;outline-offset:2px}
    .ratesviz-center{position:absolute;left:50%;top:50%;transform:translate(-50%,-50%);text-align:center;line-height:1.2}
    .ratesviz-center span{display:block;color:#6b7280;font-size:.7rem;text-transform:uppercase;letter-spacing:.05em}
    .ratesviz-center strong{display:block;color:var(--rv);font-size:1.15rem}
    .ratesviz-here{font-size:.7rem;font-weight:600;text-transform:uppercase;letter-spacing:.05em;color:var(--rv);margin:0 0 .25rem}
    .ratesviz-stack{display:grid}
    .ratesviz-pane{grid-area:1/1;visibility:hidden}
    .ratesviz-pane.is-on{visibility:visible}
    .ratesviz-stage{font-weight:600;font-size:1.1rem;color:#111827;margin:0 0 .4rem}
    .ratesviz-text{color:#374151;font-size:.95rem;margin:0 0 .8rem}
    .ratesviz-stats{display:grid;grid-template-columns:auto 1fr;gap:.2rem .9rem;margin:0 0 .9rem;font-size:.9rem}
    .ratesviz-stats dt{color:#6b7280;margin:0}
    .ratesviz-stats dd{color:#111827;font-weight:600;margin:0;display:flex;align-items:center;gap:.55rem}
    .ratesviz-meter{display:inline-flex;align-items:flex-end;gap:2px;height:12px;flex:none}
    .ratesviz-meter i{width:5px;border-radius:1px;background:#e5e7eb}
    .ratesviz-meter i:nth-child(1){height:5px}
    .ratesviz-meter i:nth-child(2){height:8px}
    .ratesviz-meter i:nth-child(3){height:12px}
    .ratesviz-meter[data-l="1"] i:nth-child(-n+1),.ratesviz-meter[data-l="2"] i:nth-child(-n+2),.ratesviz-meter[data-l="3"] i{background:#4b5563}
    .ratesviz-next{font:inherit;font-size:.9rem;font-weight:600;color:#2563eb;background:none;border:0;padding:0;cursor:pointer}
    .ratesviz-next:hover{text-decoration:underline}
    .ratesviz-note{color:#6b7280;font-size:.8rem;margin:1rem 0 0;text-align:left}
    @media (max-width:700px){
      .ratesviz-body{grid-template-columns:1fr;gap:1rem}
    }
  </style>
  <div class="ratesviz-title">The interest rate cycle</div>
  <div class="ratesviz-sub">Why the Fed raises and lowers rates, and what each move does. Click a stage or step through the loop.</div>
  <div class="ratesviz-body">
    <div class="ratesviz-ring">
      <svg viewBox="0 0 340 300" aria-hidden="true"></svg>
      <button type="button" class="ratesviz-node" data-i="0" aria-pressed="false" style="left:50%;top:13.33%">Economy runs hot</button>
      <button type="button" class="ratesviz-node" data-i="1" aria-pressed="true" style="left:82.35%;top:50%">Fed raises rates</button>
      <button type="button" class="ratesviz-node" data-i="2" aria-pressed="false" style="left:50%;top:86.67%">Economy cools</button>
      <button type="button" class="ratesviz-node" data-i="3" aria-pressed="false" style="left:17.65%;top:50%">Fed cuts rates</button>
      <div class="ratesviz-center"><span>Rates</span><strong>Rising</strong></div>
    </div>
    <div class="ratesviz-panel">
      <div class="ratesviz-stack" aria-live="polite">
        <div class="ratesviz-pane">
          <div class="ratesviz-here">Stage 1 of 4</div>
          <div class="ratesviz-stage">The economy runs hot</div>
          <div class="ratesviz-text">Borrowing is cheap, so people spend and businesses expand and hire. Eventually demand outruns what the economy can produce, and prices start climbing faster.</div>
          <dl class="ratesviz-stats"><dt>Spending</dt><dd><span class="ratesviz-meter" data-l="3" aria-hidden="true"><i></i><i></i><i></i></span>Strong</dd><dt>Jobs</dt><dd><span class="ratesviz-meter" data-l="3" aria-hidden="true"><i></i><i></i><i></i></span>Plentiful</dd><dt>Inflation</dt><dd><span class="ratesviz-meter" data-l="2" aria-hidden="true"><i></i><i></i><i></i></span>Rising</dd></dl>
        </div>
        <div class="ratesviz-pane is-on">
          <div class="ratesviz-here">Stage 2 of 4 &middot; We are here</div>
          <div class="ratesviz-stage">The Fed raises rates</div>
          <div class="ratesviz-text">To cool things off, the Fed makes borrowing more expensive and saving more attractive. Mortgages, car loans and business loans all cost more, so people and companies pull back.</div>
          <dl class="ratesviz-stats"><dt>Spending</dt><dd><span class="ratesviz-meter" data-l="2" aria-hidden="true"><i></i><i></i><i></i></span>Slowing</dd><dt>Jobs</dt><dd><span class="ratesviz-meter" data-l="2" aria-hidden="true"><i></i><i></i><i></i></span>Hiring slows</dd><dt>Inflation</dt><dd><span class="ratesviz-meter" data-l="3" aria-hidden="true"><i></i><i></i><i></i></span>Still high</dd></dl>
        </div>
        <div class="ratesviz-pane">
          <div class="ratesviz-here">Stage 3 of 4</div>
          <div class="ratesviz-stage">The economy cools</div>
          <div class="ratesviz-text">With less spending, businesses can no longer keep raising prices, and inflation comes back down. This is the painful part: sales weaken and some people lose their jobs.</div>
          <dl class="ratesviz-stats"><dt>Spending</dt><dd><span class="ratesviz-meter" data-l="1" aria-hidden="true"><i></i><i></i><i></i></span>Weak</dd><dt>Jobs</dt><dd><span class="ratesviz-meter" data-l="1" aria-hidden="true"><i></i><i></i><i></i></span>Layoffs</dd><dt>Inflation</dt><dd><span class="ratesviz-meter" data-l="2" aria-hidden="true"><i></i><i></i><i></i></span>Falling</dd></dl>
        </div>
        <div class="ratesviz-pane">
          <div class="ratesviz-here">Stage 4 of 4</div>
          <div class="ratesviz-stage">The Fed cuts rates</div>
          <div class="ratesviz-text">Once inflation is under control, or the economy is slumping, the Fed makes borrowing cheaper again. Spending and hiring pick back up, and the loop starts over.</div>
          <dl class="ratesviz-stats"><dt>Spending</dt><dd><span class="ratesviz-meter" data-l="2" aria-hidden="true"><i></i><i></i><i></i></span>Picking up</dd><dt>Jobs</dt><dd><span class="ratesviz-meter" data-l="2" aria-hidden="true"><i></i><i></i><i></i></span>Hiring returns</dd><dt>Inflation</dt><dd><span class="ratesviz-meter" data-l="1" aria-hidden="true"><i></i><i></i><i></i></span>Low</dd></dl>
        </div>
      </div>
      <button type="button" class="ratesviz-next">Next: Economy cools &rarr;</button>
    </div>
  </div>
  <figcaption class="ratesviz-note">A simplified loop. Real cycles are messier, but the Fed's job is to keep the swings from going too far in either direction.</figcaption>
  <script>
  (function(){
    var root=document.getElementById('ratesviz'),svg=root.querySelector('svg'),NS='http://www.w3.org/2000/svg';
    var stages=[{name:'Economy runs hot',tone:'warm',rates:'Low'},{name:'Fed raises rates',tone:'cool',rates:'Rising'},{name:'Economy cools',tone:'cool',rates:'High'},{name:'Fed cuts rates',tone:'warm',rates:'Falling'}];
    var segs=[[-57,-16],[16,57],[123,164],[196,237]],R=110,CX=170,CY=150,arcs=[];
    function pt(a,r){var t=a*Math.PI/180;return [CX+(r||R)*Math.cos(t),CY+(r||R)*Math.sin(t)];}
    segs.forEach(function(s){
      var a=pt(s[0]),b=pt(s[1]),t=s[1]*Math.PI/180,tx=-Math.sin(t),ty=Math.cos(t),i=pt(s[1],R-5),o=pt(s[1],R+5);
      var g=document.createElementNS(NS,'g'),p=document.createElementNS(NS,'path'),h=document.createElementNS(NS,'polygon');
      p.setAttribute('d','M'+a[0].toFixed(1)+' '+a[1].toFixed(1)+' A'+R+' '+R+' 0 0 1 '+b[0].toFixed(1)+' '+b[1].toFixed(1));
      p.setAttribute('fill','none');p.setAttribute('stroke','currentColor');p.setAttribute('stroke-width','2');
      h.setAttribute('points',i.map(function(v){return v.toFixed(1);}).join(',')+' '+o.map(function(v){return v.toFixed(1);}).join(',')+' '+(b[0]+tx*9).toFixed(1)+','+(b[1]+ty*9).toFixed(1));
      h.setAttribute('fill','currentColor');
      g.appendChild(p);g.appendChild(h);svg.appendChild(g);arcs.push(g);
    });
    var nodes=root.querySelectorAll('.ratesviz-node'),panes=root.querySelectorAll('.ratesviz-pane'),rates=root.querySelector('.ratesviz-center strong'),next=root.querySelector('.ratesviz-next'),cur=1;
    function set(n){
      cur=n;var s=stages[n];
      root.setAttribute('data-tone',s.tone);
      for(var i=0;i<nodes.length;i++){nodes[i].setAttribute('aria-pressed',i===n?'true':'false');arcs[i].style.color=i===n?'var(--rv)':'#d1d5db';panes[i].className='ratesviz-pane'+(i===n?' is-on':'');}
      rates.textContent=s.rates;
      next.textContent='Next: '+stages[(n+1)%4].name+' →';
    }
    for(var k=0;k<nodes.length;k++)nodes[k].addEventListener('click',function(){set(+this.getAttribute('data-i'));});
    next.addEventListener('click',function(){set((cur+1)%4);});
    set(1);
  })();
  </script>
</figure>

Our elections run on short-term cycles, so presidents and politicians will typically hope they are in office during the 'good-times' when rates are low and spending is strong. That's why it's important that an independent central bank can focus on *long-term* economic health and price stability, even when it hurts. But that only works if people believe no politician can stop the Fed from doing what is in the best interest overall. If people start believing the Fed takes orders from politicians, they stop trusting it to control prices. Businesses then raise prices to get ahead of inflation, lenders charge more on long-term loans like mortgages, and inflation gets much harder to bring down.

<figure class="fedviz" id="fedviz">
  <style>
    .fedviz{margin:2rem 0;padding:1.25rem 0;border-top:1px solid #e5e7eb;border-bottom:1px solid #e5e7eb}
    .fedviz-title{font-weight:600;color:#111827;margin:0 0 .15rem}
    .fedviz-sub{color:#6b7280;font-size:.9rem;margin:0 0 .75rem}
    .fedviz svg{display:block;width:100%;height:auto;overflow:visible}
    .fedviz svg text{font-family:inherit;font-size:12px;fill:#6b7280}
    .fedviz-ctl{margin-top:.75rem}
    .fedviz-ctl label{display:block;font-weight:600;color:#111827;font-size:.95rem;margin-bottom:.35rem}
    .fedviz-ctl input{width:100%;accent-color:#2563eb;margin:0}
    .fedviz-ends{display:flex;justify-content:space-between;color:#6b7280;font-size:.8rem}
    .fedviz-read{margin:.85rem 0 0;color:#374151;font-size:.95rem;min-height:4.8em}
    .fedviz-why{margin-top:1.1rem;padding-top:1rem;border-top:1px solid #f3f4f6}
    .fedviz .fedviz-why p{color:#374151;font-size:.92rem;margin:0 0 .6rem}
    .fedviz-why strong{color:#111827}
    .fedviz .fedviz-why .fedviz-why-head{font-weight:600;color:#111827;font-size:.95rem}
    .fedviz-note{color:#6b7280;font-size:.8rem;margin:.5rem 0 0;text-align:left}
  </style>
  <div class="fedviz-title">Same price shock, different endings</div>
  <div class="fedviz-sub">Inflation jumps from 2% to 4%. What happens next depends on what people expect the Fed to do about it.</div>
  <svg id="fedviz-chart" role="img" aria-label="Line chart of inflation over the six years after a price shock, at the chosen level of trust in the Fed"></svg>
  <div class="fedviz-ctl">
    <label for="fedviz-slider">How much do people trust the Fed to bring inflation back down?</label>
    <input type="range" id="fedviz-slider" min="0" max="100" value="100" step="1">
    <div class="fedviz-ends"><span>Completely</span><span>Not at all</span></div>
  </div>
  <div class="fedviz-read" id="fedviz-read" aria-live="polite"></div>
  <div class="fedviz-why">
    <div class="fedviz-why-head">Why the line behaves this way</div>
    <p><strong>Prices are set by guessing the future.</strong> A business setting next year's prices, a worker asking for a raise, and a bank writing a 30-year mortgage all have to guess where inflation is headed. Those guesses are what economists call inflation expectations.</p>
    <p><strong>With trust, the guess stays at 2%.</strong> If people believe the Fed will do whatever it takes, a price shock looks like a one-time bump. Nobody builds it into next year's prices or wages, so it fades. Expectations are "anchored."</p>
    <p><strong>Without trust, the guess follows the last number, plus a cushion.</strong> Businesses raise prices because they expect their costs to rise. Workers ask for bigger raises because they expect prices to rise. Those raises are the higher costs businesses were bracing for. Each decision is reasonable on its own; together they create the inflation everyone was afraid of.</p>
    <p><strong>Trust is cheap to keep and expensive to win back.</strong> A trusted Fed can calm inflation with small rate hikes. A doubted one has to prove itself the hard way: in the early 1980s it took interest rates near 20% and unemployment near 11% to convince people the Fed was serious.</p>
  </div>
  <figcaption class="fedviz-note">A simplified illustration of how expectations feed into prices, not a forecast.</figcaption>
  <script>
  (function(){
    var svg=document.getElementById('fedviz-chart'),slider=document.getElementById('fedviz-slider'),read=document.getElementById('fedviz-read');
    var YEARS=6,YMAX=10,NS='http://www.w3.org/2000/svg';
    function factor(d){return 0.15+d*1.1;}
    function infl(f,t){return t<0?2:2+2*Math.pow(f,t);}
    function el(name,attrs,text){var e=document.createElementNS(NS,name);for(var k in attrs)e.setAttribute(k,attrs[k]);if(text!=null)e.textContent=text;svg.appendChild(e);return e;}
    function draw(){
      var W=svg.clientWidth||600,H=W<480?220:260,m={l:34,r:14,t:14,b:26};
      svg.setAttribute('viewBox','0 0 '+W+' '+H);
      while(svg.firstChild)svg.removeChild(svg.firstChild);
      var x=function(t){return m.l+(t+1)/(YEARS+1)*(W-m.l-m.r);},y=function(v){return H-m.b-v/YMAX*(H-m.t-m.b);};
      for(var v=0;v<=YMAX;v+=2){
        el('line',{x1:m.l,x2:W-m.r,y1:y(v),y2:y(v),stroke:v===2?'#9ca3af':'#f3f4f6','stroke-dasharray':v===2?'4 4':'none'});
        el('text',{x:m.l-6,y:y(v)+4,'text-anchor':'end'},v+'%');
      }
      el('text',{x:x(0),y:H-6,'text-anchor':'middle'},'Shock');
      for(var t=2;t<=YEARS;t+=2)el('text',{x:x(t),y:H-6,'text-anchor':'middle'},'+'+t+' yrs');
      function path(f){var p='M'+x(-1)+' '+y(2)+' L'+x(0)+' '+y(2);for(var t=0;t<=YEARS+0.001;t+=0.1)p+=' L'+x(t).toFixed(1)+' '+y(infl(f,t)).toFixed(1);return p;}
      var d=slider.value/100,f=factor(d),end=infl(f,YEARS);
      var color=f>=1?'#dc2626':f>=0.5?'#b45309':'#2563eb';
      el('path',{d:path(factor(0)),fill:'none',stroke:'#9ca3af','stroke-width':2});
      el('path',{d:path(f),fill:'none',stroke:color,'stroke-width':3,'stroke-linejoin':'round'});
      el('circle',{cx:x(YEARS),cy:y(end),r:4,fill:color});
      el('text',{x:x(YEARS),y:y(end)-10,'text-anchor':'end',style:'fill:'+color+';font-weight:600;font-size:13px'},end.toFixed(1)+'% inflation');
      if(end>3.5)el('text',{x:x(YEARS),y:y(2)+16,'text-anchor':'end'},'If the Fed is fully trusted');
      el('text',{x:m.l+4,y:y(2)-6},'2% target');
      var lead,body;
      if(f>=1){lead='A spiral.';body='People assume the Fed will not act, so they expect prices to keep climbing. Businesses raise prices to get ahead of it, workers ask for raises to keep up, and the expectation makes itself true.';}
      else if(f>=0.5){lead='A long hangover.';body='Some doubt creeps in. Businesses pad their prices just in case, and inflation that should have faded quickly takes years to come down.';}
      else{lead='A blip.';body='People expect the Fed to do its job, so nobody rushes to raise prices or demand bigger raises. The shock fades on its own within a year or two.';}
      read.innerHTML='<strong style="color:'+color+'">'+lead+'</strong> '+body;
    }
    slider.addEventListener('input',draw);
    window.addEventListener('resize',draw);
    draw();
  })();
  </script>
</figure>

Let's look at an extreme example - Turkey: its president pushed the central bank to keep rates low, and inflation topped 80%. The [worst case scenario](https://www.noahpinion.blog/p/worst-case-scenarios-and-endgames) is hyperinflation. That's very unlikely here, but it doesn't need to get anywhere near that bad to affect your wallet for years to come.

All this to say that I've been pleasantly surprised at the pushback from Warsh and the Fed. It is the bare minimum to expect the Fed to act independently, [but we've seen pressure from this administration work before](https://npr.org/2025/09/19/nx-s1-5546764/fcc-brendan-carr-kimmel-trump-free-speech). 

But the pressure hasn't stopped, and Trump is ["already disappointed in Warsh"](https://www.benzinga.com/news/politics/26/12/64383402/disappointed-so-far-trump-sours-on-fed-chair-kevin-warsh-his-own-pick-after-second-rate-hike).

Pressure doesn't have to succeed completely to do damage, it only needs to make people doubt the Fed's ability to act.  So remember, while sticks and stones may break some bones, words can indeed hurt the economy.
