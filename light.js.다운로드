(() => {
  'use strict';
  const canvas = document.querySelector('canvas');
  const ctx = canvas.getContext('2d');
  const hero = document.querySelector('#home');
  const reduced = matchMedia('(prefers-reduced-motion: reduce)');
  if (!ctx) return;

  // Paths are traced in the original artwork's 2048 × 1152 coordinate system.
  const paths = [
    ['M 381 648 C 337 575 218 680 255 784 C 285 871 451 912 558 805 C 672 691 661 412 770 358 C 876 306 924 181 784 220 C 669 252 484 291 449 375 C 434 409 479 422 521 393', 5.35, .22, 1],
    ['M 1092 599 C 1170 585 1113 671 1027 731 C 952 782 881 889 791 829 C 711 777 773 648 868 609 C 965 569 1104 514 1044 414 C 1007 351 852 419 907 557 C 938 635 1048 799 1136 816', 4.6, .62, .79],
    ['M 1109 802 C 1278 899 1262 371 1373 370 C 1466 369 1444 793 1540 776 C 1645 757 1629 387 1780 389', 4.75, .32, .96],
    ['M 382 398 C 340 331 479 246 574 233 C 718 214 873 134 915 246 C 953 345 781 370 727 555 C 651 816 591 951 354 920', 6.3, .07, .46],
    ['M 773 883 C 676 825 698 668 824 603 C 908 561 998 572 1015 468 C 1025 408 953 424 950 484 C 944 624 1092 778 1156 762', 5.7, .14, .4],
    ['M 1158 871 C 1302 866 1289 468 1363 482 C 1424 493 1395 841 1510 853 C 1689 879 1662 546 1787 436', 6.1, .81, .43]
  ].map(([d, period, phase, intensity]) => {
    const path = document.createElementNS('http://www.w3.org/2000/svg','path');
    path.setAttribute('d', d);
    const length = path.getTotalLength();
    const steps = Math.ceil(length / 3);
    const points = Array.from({length: steps+1}, (_,i) => path.getPointAtLength(length*i/steps));
    function at(s) {
      const u = Math.min(steps-.00001, Math.max(0, s/length*steps));
      const i = Math.floor(u), f = u-i, a = points[i], b = points[i+1];
      return {x:a.x+(b.x-a.x)*f, y:a.y+(b.y-a.y)*f};
    }
    return {at,length,period,phase,intensity};
  });

  function glow(x,y,w,h,alpha,inner,angle=0) {
    ctx.save();
    ctx.translate(x,y);
    ctx.rotate(angle);
    ctx.scale(w,h);
    const g=ctx.createRadialGradient(0,0,0,0,0,1);
    g.addColorStop(0,inner);
    g.addColorStop(.29,'#ff9626a8');
    g.addColorStop(.65,'#ff500333');
    g.addColorStop(1,'#ff3a0000');
    ctx.fillStyle=g;
    ctx.globalAlpha=alpha;
    ctx.fillRect(-1,-1,2,2);
    ctx.restore();
  }
  function beam(path,time) {
    const {at,length,period,phase,intensity}=path;
    const t=(time/period+phase)%1, s=t*length;
    const alpha=intensity*Math.min(1,t*12,(1-t)*10);
    const p=at(s), q=at(s+2);
    const angle=Math.atan2(q.y-p.y,q.x-p.x);
    glow(p.x,p.y,149*intensity,91*intensity,alpha*.82,'#ffffa0',angle);
    // Multiple displaced, tapered filaments catch the neighbouring glass ribs.
    ctx.lineCap='round';
    ctx.lineJoin='round';
    const tail=185*intensity;
    for (const offset of [-20,20,0]) {
      const mid=offset===0;
      const extent=mid?tail:tail*.72;
      const head=s-(mid?0:offset>0?34:61);
      if(head<=0) continue;
      const start=at(head-extent), end=at(head+23);
      const gradient=ctx.createLinearGradient(start.x,start.y,end.x,end.y);
      gradient.addColorStop(0,'#ff600000');
      gradient.addColorStop(.48,'#ff9a2044');
      gradient.addColorStop(.87,'#fffacb');
      gradient.addColorStop(1,'#ffd16e00');
      ctx.beginPath();
      for(let a=Math.max(0,head-extent);a<=Math.min(length,head+23);a+=3) {
        const u=at(a), v=at(a+1);
        const dx=v.x-u.x,dy=v.y-u.y;
        const norm=Math.hypot(dx,dy)||1;
        ctx.lineTo(u.x-dy*offset/norm,u.y+dx*offset/norm);
      }
      ctx.strokeStyle=gradient;
      ctx.globalAlpha=alpha*(mid?.34:.15);
      ctx.lineWidth=mid?11:6;
      ctx.stroke();
      ctx.globalAlpha=alpha*(mid?.98:.68);
      ctx.lineWidth=mid?3.5:2;
      ctx.stroke();
    }
    ctx.globalAlpha=1;
    glow(p.x,p.y,57,15,alpha,'#fffef9',angle);
    glow(p.x,p.y,23,6,alpha,'#ffffff',angle);
    if(p.y>730)glow(p.x+43,958-(p.x-300)*.059,176,18,alpha*.5*Math.min(1,(p.y-730)/85),'#ffae25',.17);
  }
  let raf=0, visible=true, last=0, elapsed=0;
  function draw() {
    ctx.clearRect(0,0,2048,1152);
    for(const path of paths)beam(path,elapsed);
    const flash=Math.pow(.5+.5*Math.cos(elapsed*2.22),4);
    glow(1736,231,46,46,.34+flash*.6,'#ffffff');
    for(const axis of [0,Math.PI/2])glow(1736,231,88,3.7,.14+flash*.81,'#fffdf7',axis+.21*Math.sin(elapsed*1.1));
    glow(1786+44*Math.sin(elapsed*1.88),298,15,27,.68,'#fff6ce');
  }
  function resize(){
    const width=Math.round(Math.min(2400,canvas.clientWidth*devicePixelRatio));
    canvas.width=width;canvas.height=Math.round(width*9/16);
    ctx.setTransform(width/2048,0,0,canvas.height/1152,0,0);
    ctx.globalCompositeOperation='lighter';
    draw();
  }
  function tick(now){
    if(last)elapsed+=Math.min(.08,(now-last)/1000);
    last=now;
    draw();
    raf=requestAnimationFrame(tick);
  }
  function sync(){
    cancelAnimationFrame(raf);
    last=0;
    if(visible && !document.hidden && !reduced.matches)raf=requestAnimationFrame(tick);
  }
  new ResizeObserver(resize).observe(canvas);
  new IntersectionObserver(([e])=>{visible=e.isIntersecting;sync()}).observe(hero);
  document.addEventListener('visibilitychange',sync);
  reduced.addEventListener('change',sync);
  resize();
  sync();
})();
