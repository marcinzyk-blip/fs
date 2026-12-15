# fs@charset "UTF-8";
/* SPIS TREŚCI (numer = wiersz w tym pliku)
     30  B1. Kolory, podstawy, układ strony i ramka telefonu
     47  B2. Ekrany, górny pasek, dolna nawigacja
     70  B3. Mapa: pinezki, auta, lokale
     93  B4. Menu lokalu i sklep
    108  B5. Dymki wiadomości, poziomy, profil, kluby
    125  B6. Przycisk statusu
    130  B7. Elementy wspólne: karty, przyciski, formularze
    161  B8. Wysuwany arkusz
    178  B9. Czat, powiadomienia, pakiety, SOS
    192  B10. Ekran startowy: podstawy
    204  B11. Ląd / woda / powietrze, oferty, gwiazdy, losowanie
    236  B12. Dolna nawigacja (nowsza wersja), samouczek, kompas
    264  B13. Wideo-rozmowa i drabinka blokad
    292  B14. Ekran startowy: sceny, animacje, przejścia
    361  B15. Garaż: wnętrze, auto, statystyki
    402  B16. Asystent AI: ikona i panel
    416  B17. Garaż: stan auta na żywo
    424  B18. Asystent AI: animacje postaci, oprowadzanie
    434  B19. Team Place'y i wyścigi
    442  B20. Przystań, hangar, nagrody
    448  B21. Eventy: pinezki, mapa stref, zwiastun
    454  B22. Widoczność i strefa prywatności domu
    458  B23. Garaż: oferty, historia, widok wszystkich aut
    477  B24. Flux Clips
    507  B25. Ekran startowy: ruch skrzydła, jachtu i auta
    530  B26. Klasy kursów, przejazd, oceny, story, preferencje
*/
/* ========== B1. Kolory, podstawy, układ strony i ramka telefonu ========== */
:root{color-scheme:dark;--a:#0A0A0D;--g:#16161C;--d:#2A2A33;--p:#F4F1EC;--s:#9A97A3;--m:#9A97A3;--ch:#D9B26F;--ru:#FF2E63;--bu:#FF8A3D;--lo:#6FD3FF;--ok:#3DDC97;--warn:#FFB020}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--a);color:var(--p);font:16px/1.5 Inter,system-ui,sans-serif;overflow-x:clip}
button{font:inherit;color:inherit;cursor:pointer;border:0;background:none}
button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--lo);outline-offset:2px}
h1,h2,h3{font-family:Unbounded,Inter,sans-serif;font-weight:700;line-height:1.1;margin:0}
.wrap{display:grid;grid-template-columns:minmax(0,1fr) 400px;gap:56px;max-width:1120px;margin:0 auto;padding:40px 24px;align-items:center;min-height:100vh}
.intro h1{font-size:44px;line-height:1.05}
.intro h1 i{font-family:'Playfair Display',serif;font-weight:500;color:var(--ch)}
.intro p{color:var(--s);max-width:60ch}
.legend{display:grid;gap:10px;margin:24px 0}
.legend div{display:flex;gap:12px;align-items:center;background:var(--g);border-radius:14px;padding:12px 14px}
.legend b{font-size:22px}
.note{font-size:13px;color:var(--s)}
.phone{width:400px;height:820px;max-height:calc(100vh - 40px);min-height:640px;background:var(--a);border:10px solid #1d1d24;border-radius:46px;position:relative;overflow:hidden;box-shadow:0 30px 80px #000a,0 0 0 1px #333}
@media(max-width:860px){.wrap{grid-template-columns:1fr;padding:0;gap:0}.intro{order:2;padding:32px 20px}.phone{width:100%;height:100svh;max-height:none;border:0;border-radius:0;box-shadow:none}.intro h1{font-size:32px}}
/* ========== B2. Ekrany, górny pasek, dolna nawigacja ========== */
.scr{position:absolute;inset:0;padding-bottom:104px;display:none;flex-direction:column;overflow-y:auto}
.scr.on{display:flex}
.top{padding:18px 18px 10px;display:flex;align-items:center;justify-content:space-between;gap:10px}
.logo{font-family:Unbounded;font-size:17px;letter-spacing:-.02em}
.logo i{font-family:'Playfair Display',serif;color:var(--ch);font-weight:500}
.pill{display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:99px;background:var(--g);font-size:13px;font-weight:600}
nav.tabs{position:absolute;left:0;right:0;bottom:0;height:72px;background:#0d0d11ee;border-top:1px solid var(--d);display:grid;grid-template-columns:1fr 110px 1fr;backdrop-filter:blur(8px);z-index:5}
nav.tabs button{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;font-size:11px;color:var(--s);min-height:44px}
nav.tabs button svg{width:22px;height:22px}
nav.tabs button.on{color:var(--p)}
nav.tabs .home{position:relative;top:-26px;width:86px;height:86px;margin:0 auto;border-radius:50%;padding:0;background:radial-gradient(circle at 50% 50%,#0a0a0d 58%,transparent 60%),conic-gradient(from 0deg,#FF2E63,#FF8A3D,#D9B26F,#6FD3FF,#FF2E63);box-shadow:0 0 30px #ff2e6355,0 0 0 6px #0a0a0d;color:var(--p)}
nav.tabs .home .globe{width:66px;height:66px;border-radius:50%;position:relative;overflow:hidden;background:radial-gradient(circle at 35% 30%,#3a5a7a,#0e1a2a 70%);box-shadow:inset -10px -8px 18px #000c,inset 4px 4px 10px #6fd3ff44}
nav.tabs .home .globe svg{position:absolute;top:0;left:0;width:132px;height:66px;animation:roll 12s linear infinite}
nav.tabs .home .hl{display:none}
nav.tabs .home.on .hl{color:var(--p)}
@keyframes roll{to{transform:translateX(-66px)}}
@media(prefers-reduced-motion:reduce){nav.tabs .home .globe svg{animation:none}}
.menu{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.menu button{background:var(--g);border:1px solid var(--d);border-radius:18px;padding:16px;text-align:left;min-height:96px;display:flex;flex-direction:column;justify-content:space-between;gap:8px}
.menu button b{font-family:Unbounded;font-size:14px}.menu button span{color:var(--s);font-size:13px}
.menu button i{font-style:normal;width:36px;height:36px;border-radius:10px;display:grid;place-items:center}
nav.tabs button.on[data-t=rides]{color:var(--lo)}nav.tabs button.on[data-t=meet]{color:var(--ru)}
/* ========== B3. Mapa: pinezki, auta, lokale ========== */
/* mapa */
#map{position:relative;flex:1;overflow:hidden;background:#0c0d12}
#map svg.city{position:absolute;inset:0;width:100%;height:100%}
.mtop{position:absolute;top:0;left:0;right:0;padding:12px 12px 0;z-index:3;display:grid;gap:6px;pointer-events:none}.mtop>*{pointer-events:auto}
.mtop .chips{padding-bottom:4px}.mtop .chip:not(.on),.glass{background:#16161c99;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border-color:#ffffff1f}
.live{flex:none;display:flex;align-items:center;gap:7px;height:40px;padding:0 13px;border-radius:99px;background:#3ddc971f;border:1px solid #3ddc9799;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);color:var(--ok);font:700 15px Unbounded;box-shadow:0 0 18px #3ddc9744}
.live i{width:9px;height:9px;border-radius:50%;background:var(--ok);box-shadow:0 0 0 0 #3ddc97aa;animation:pulse 1.8s infinite}
@keyframes pulse{70%{box-shadow:0 0 0 9px #3ddc9700}100%{box-shadow:0 0 0 0 #3ddc9700}}
@media(prefers-reduced-motion:reduce){.live i{animation:none}}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:12px;scrollbar-width:none}
.chip{flex:none;padding:8px 14px;border-radius:99px;background:var(--g);border:1px solid var(--d);font-size:14px;font-weight:600;min-height:40px}
.chip.on{background:var(--p);color:var(--a);border-color:var(--p)}
.pin{position:absolute;transform:translate(-50%,-100%);z-index:2;transition:left 2.6s linear,top 2.6s linear;display:flex;flex-direction:column;align-items:center}
.pin .av{width:46px;height:46px;border-radius:50%;border:3px solid var(--c);display:grid;place-items:center;font-weight:700;font-size:17px;position:relative;box-shadow:0 0 0 6px color-mix(in srgb,var(--c) 22%,transparent)}
.pin .em{position:absolute;right:-12px;top:-12px;width:28px;height:28px;border-radius:50%;background:var(--g);border:2px solid var(--c);display:grid;place-items:center;font-size:15px}
.pin .tip{width:0;height:0;border:7px solid transparent;border-top-color:var(--c);margin-top:-1px}
.car{position:absolute;transform:translate(-50%,-50%);z-index:1;transition:left 2.6s linear,top 2.6s linear;background:var(--ch);color:var(--a);font:700 11px Unbounded;padding:6px 9px;border-radius:10px;box-shadow:0 0 18px #d9b26f88;min-height:30px}
.ven{position:absolute;transform:translate(-50%,-100%);z-index:3;display:flex;flex-direction:column;align-items:center;gap:2px}
.ven .vi{width:38px;height:38px;border-radius:12px;display:grid;place-items:center;font-size:19px;background:linear-gradient(145deg,#2a2a33,#16161c);border:1.5px solid var(--ch);box-shadow:0 0 16px #d9b26f55;transform:rotate(45deg)}
.ven .vi>span{transform:rotate(-45deg)}
.ven .vr{font:700 10px Inter;color:var(--a);background:var(--ch);border-radius:8px;padding:1px 6px;margin-top:6px;white-space:nowrap;transition:background .4s}
.ven .vr.up{background:var(--ok)}.ven .vr.dn{background:#ff8a3d}
/* ========== B4. Menu lokalu i sklep ========== */
.dish{display:grid;grid-template-columns:1fr auto;gap:4px 10px;align-items:center;padding:11px 0;border-bottom:1px solid var(--d)}
.dish small{color:var(--m);grid-column:1}.dish .pr{font:700 13px Unbounded;color:var(--ch)}
.dish .add{grid-row:1/3;grid-column:2;display:flex;align-items:center;gap:8px}
.dish .add button{width:34px;height:34px;border-radius:50%;background:var(--g);border:1px solid var(--d);font-size:18px}
.rec{display:flex;gap:10px;overflow-x:auto;padding-bottom:6px;margin:8px 0 14px}
.rec>div{min-width:150px;background:var(--g);border:1px solid var(--d);border-radius:16px;padding:12px}
.rec .e{font-size:30px}.rec b{display:block;font-size:13px;margin:6px 0 2px}
.vstars{display:flex;gap:6px;margin:8px 0}.vstars button{font-size:26px;filter:grayscale(1) opacity(.5);min-width:40px;min-height:40px}.vstars button.on{filter:none}
.prod{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-top:10px}
.prod button{text-align:left;background:var(--g);border:1px solid var(--d);border-radius:18px;padding:10px;display:flex;flex-direction:column;gap:4px}
.prod .pv{aspect-ratio:1;border-radius:14px;display:grid;place-items:center;font-size:64px;position:relative;overflow:hidden;background:radial-gradient(circle at 50% 35%,#ffffff14,transparent 60%),linear-gradient(160deg,var(--pc),#0a0a0d)}
.prod .pv:after{content:'FLUX AND STILL';position:absolute;bottom:8px;left:0;right:0;text-align:center;font:700 8px Unbounded;letter-spacing:.25em;color:#ffffff99}
.prod b{font-size:14px}.prod .pr{font:700 13px Unbounded;color:var(--ch)}
.swatch{display:flex;gap:8px;margin:8px 0}.swatch button{width:36px;height:36px;border-radius:50%;border:2px solid var(--d)}.swatch button.on{border-color:var(--ch);box-shadow:0 0 0 2px #0a0a0d inset}
/* ========== B5. Dymki wiadomości, poziomy, profil, kluby ========== */
.msgb{position:absolute;left:-14px;top:-18px;z-index:3;min-width:26px;height:22px;padding:0 6px;border-radius:11px 11px 11px 3px;background:#FF2E63;color:#fff;font:800 11px Inter;display:grid;place-items:center;border:2px solid #0a0a0d;box-shadow:0 4px 12px #ff2e6366}
.msgb:after{content:'';position:absolute;left:3px;bottom:-6px;border:4px solid transparent;border-top-color:#FF2E63;border-left-color:#FF2E63}
.msgb.pop{animation:msgpop .5s cubic-bezier(.3,1.6,.5,1)}
@keyframes msgpop{0%{transform:scale(.4) translateY(6px)}60%{transform:scale(1.18)}100%{transform:none}}
@media(prefers-reduced-motion:reduce){.msgb.pop{animation:none}}
.lvl{position:absolute;left:-6px;bottom:-6px;z-index:2;min-width:22px;height:20px;border-radius:7px;background:linear-gradient(135deg,#D9B26F,#FF8A3D);color:#0a0a0d;font:800 10px Unbounded;display:grid;place-items:center;padding:0 4px;border:2px solid #0a0a0d}
.mph{position:relative;width:96px;height:96px;margin:4px auto 8px;border-radius:50%;border:3px solid var(--c);box-shadow:0 0 0 6px color-mix(in srgb,var(--c) 22%,transparent)}
.mph .lvl{left:-4px;bottom:-2px;height:26px;min-width:30px;font-size:12px;border-radius:9px}
.mtabs{display:grid;grid-template-columns:repeat(3,1fr);gap:4px;background:var(--g);border-radius:14px;padding:4px;margin:12px 0}
.mtabs button{padding:9px 0;border-radius:10px;font-weight:700;font-size:13px;color:var(--m);min-height:40px}.mtabs button.on{background:var(--p);color:var(--a)}
.fr{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:10px 0;border-bottom:1px solid var(--d)}
.fr .av2{width:44px;height:44px;border-radius:50%;position:relative;flex:none}.fr .av2 i{position:absolute;right:0;bottom:0;width:11px;height:11px;border-radius:50%;background:var(--ok);border:2px solid #16161c}
.crest{width:48px;height:54px;flex:none;display:grid;place-items:center;font-size:24px;clip-path:polygon(50% 0,100% 15%,100% 60%,50% 100%,0 60%,0 15%);background:linear-gradient(160deg,var(--cc),#0a0a0d)}
.xpb{height:8px;border-radius:4px;background:var(--d);overflow:hidden;margin:6px 0}.xpb i{display:block;height:100%;background:linear-gradient(90deg,#D9B26F,#FF8A3D)}
.cmsg{max-width:80%;padding:8px 12px;border-radius:14px;background:var(--g);margin:6px 0;font-size:14px}.cmsg small{display:block;color:var(--ch);font-weight:700;font-size:11px}.cmsg.me{margin-left:auto;background:#d9b26f33}
.me .av{background:var(--p);color:var(--a)}
/* ========== B6. Przycisk statusu ========== */
.statusbtn{position:absolute;left:14px;right:14px;bottom:112px;z-index:3;display:flex;align-items:center;gap:12px;background:var(--g);border:1px solid var(--d);border-radius:18px;padding:12px 14px;text-align:left;min-height:64px}
.statusbtn .big{font-size:26px;width:44px;height:44px;border-radius:12px;background:var(--d);display:grid;place-items:center;flex:none}
.statusbtn small{display:block;color:var(--s);font-size:13px}
.statusbtn .go{margin-left:auto;color:var(--ru);font-weight:700;font-size:14px;flex:none}
/* ========== B7. Elementy wspólne: karty, przyciski, formularze ========== */
/* ogólne */
.pad{padding:0 18px 24px}
.card{background:var(--g);border:1px solid var(--d);border-radius:18px;padding:16px;margin-bottom:12px}
.row{display:flex;align-items:center;gap:12px}
.mut{color:var(--s);font-size:14px}
.btn{display:block;width:100%;padding:14px;border-radius:14px;font-weight:700;min-height:48px;text-align:center}
.b-ru{background:var(--ru);color:#fff}.b-ch{background:var(--ch);color:var(--a)}.b-lo{background:var(--lo);color:var(--a)}.b-gh{background:var(--d)}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:10px 0}
.seg button{padding:12px;border-radius:14px;background:var(--g);border:1px solid var(--d);text-align:left;min-height:48px}
.seg button.on{border-color:var(--ch);background:#d9b26f1a}
.seg button b{display:block}
.price{font-family:Unbounded;font-size:34px;color:var(--ch)}
label.f{display:block;font-size:13px;color:var(--s);margin:10px 0 4px}
select,textarea{width:100%;font:15px Inter;color:var(--p);background:var(--g);border:1px solid var(--d);border-radius:12px;padding:12px;min-height:96px;resize:vertical}
.adbg{position:absolute;inset:0;background:radial-gradient(circle at 50% 38%,#ff8a3d55,#0a0a0d 70%),linear-gradient(160deg,#2a1a12,#0a0a0d)}
.adbg .ae{position:absolute;left:50%;top:30%;font-size:120px;transform:translate(-50%,-50%);animation:aeb 3s ease-in-out infinite alternate;filter:drop-shadow(0 10px 30px #ff8a3d88)}
@keyframes aeb{to{transform:translate(-50%,-56%) scale(1.08) rotate(-4deg)}}
.adtag{position:absolute;left:14px;top:62px;z-index:3;background:#ffffffe6;color:#0a0a0d;font:700 11px Inter;border-radius:6px;padding:3px 8px}
.aiprop{display:block;width:100%;text-align:left;background:var(--g);border:1.5px solid var(--d);border-radius:16px;padding:14px;margin-top:10px}
.aiprop.on{border-color:var(--ch);box-shadow:0 0 18px #d9b26f44}
.aiprop .sc{display:flex;gap:6px;margin-top:8px}.aiprop .sc span{flex:1;font-size:11px;color:var(--m);background:var(--a);border-radius:8px;padding:6px}
.need{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0}.need span{font-size:12px;border-radius:8px;padding:4px 8px;background:var(--d);color:var(--m)}.need span.ok{background:#3ddc9722;color:var(--ok)}
.rk{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:12px 0;border-bottom:1px solid var(--d)}.rk .n{font:700 18px Unbounded;width:30px;color:var(--ch)}
input[type=text]{width:100%;font:16px Inter;color:var(--p);background:var(--g);border:1px solid var(--d);border-radius:12px;padding:12px;min-height:48px}
.hero{margin:4px 18px 16px;border-radius:22px;padding:20px;min-height:150px;display:flex;flex-direction:column;justify-content:flex-end;gap:6px}
.hero h2{font-size:24px}
.badge{font-size:12px;font-weight:700;padding:3px 8px;border-radius:99px;background:var(--d);color:var(--p)}
.ok{color:var(--ok)}
.avs{width:52px;height:52px;border-radius:16px;display:grid;place-items:center;font-weight:700;font-size:20px;flex:none}
h3{font-size:16px;margin:18px 0 10px}
/* ========== B8. Wysuwany arkusz ========== */
/* arkusz */
#sheet{position:absolute;inset:0;z-index:50;display:none;background:#000a;align-items:flex-end}
#sheet.on{display:flex}
#sheet .in{width:100%;max-height:88%;overflow-y:auto;background:var(--a);border-top:1px solid var(--d);border-radius:26px 26px 0 0;padding:10px 18px 22px}
#sheet .grab{width:44px;height:5px;border-radius:9px;background:var(--d);margin:0 auto}
#sheet .shd{position:sticky;top:-10px;z-index:2;margin:-10px -18px 10px;padding:12px 18px 8px;background:var(--a);display:flex;align-items:center;justify-content:center;touch-action:none;cursor:grab}
#sheet .x{position:absolute;right:12px;top:6px;width:40px;height:40px;border-radius:50%;background:var(--g);border:1px solid var(--d);font-size:16px;color:var(--p)}
#sheet .in{touch-action:pan-y}
.opt{display:flex;align-items:center;gap:14px;width:100%;text-align:left;padding:14px;border-radius:16px;background:var(--g);border:2px solid transparent;margin-bottom:10px;min-height:64px}
.opt .big{font-size:28px;width:50px;height:50px;border-radius:14px;display:grid;place-items:center;flex:none}
.opt.on{border-color:var(--c)}
.opt small{display:block;color:var(--s);font-size:13px}
.photo{height:230px;border-radius:20px;display:flex;align-items:flex-end;padding:16px;position:relative;font-family:Unbounded;font-size:72px;color:#ffffff30;justify-content:flex-end}
.photo .lab{position:absolute;left:16px;bottom:14px;font:600 22px Unbounded;color:var(--p)}
.photo .lab small{display:block;font:500 13px Inter;color:#f4f1ecc0}
.photo .st{position:absolute;top:14px;left:14px;background:#0a0a0dcc;padding:6px 12px;border-radius:99px;font:600 14px Inter;color:var(--p)}
/* ========== B9. Czat, powiadomienia, pakiety, SOS ========== */
/* czat */
.msgs{flex:1;padding:10px 18px;display:flex;flex-direction:column;gap:8px}
.m{max-width:78%;padding:10px 14px;border-radius:18px;background:var(--g);font-size:15px}
.m.me{align-self:flex-end;background:var(--ru);color:#fff}
.m.sys{align-self:center;background:none;color:var(--s);font-size:13px;text-align:center}
.compose{display:flex;gap:8px;padding:10px 14px;border-top:1px solid var(--d);position:sticky;bottom:0;background:var(--a)}
.compose button{flex:none;padding:0 16px;border-radius:12px;background:var(--ru);color:#fff;font-weight:700}
#toast{position:absolute;left:50%;top:18px;transform:translateX(-50%);z-index:60;background:var(--p);color:var(--a);padding:10px 16px;border-radius:12px;font-weight:600;font-size:14px;display:none;width:max-content;max-width:90%}
.plan{border:2px solid var(--d)}
.plan.cur{border-color:var(--ch)}
.plan ul{margin:8px 0 0;padding-left:18px;color:var(--s);font-size:14px}
.sos{background:#ff2e6320;border:2px solid var(--ru);color:var(--ru);font-weight:800}
.bar{height:6px;border-radius:9px;background:var(--d);overflow:hidden}.bar i{display:block;height:100%;background:var(--ok)}
/* ========== B10. Ekran startowy: podstawy ========== */
#splash{position:absolute;inset:0;z-index:30;background:radial-gradient(120% 70% at 80% 10%,#3a1020 0,#0a0a0d 55%),#0a0a0d;display:flex;flex-direction:column;justify-content:flex-end;gap:14px;padding:28px 24px 30px;overflow:hidden}
#splash.off{display:none}
#splash .glow{position:absolute;width:520px;height:520px;right:-220px;top:-160px;border-radius:50%;background:conic-gradient(from 200deg,#FF2E63,#FF8A3D,#D9B26F,#6FD3FF,#FF2E63);filter:blur(70px);opacity:.45;animation:spin 14s linear infinite}
@keyframes spin{to{transform:rotate(1turn)}}
#splash>*{position:relative}
.sl{font-size:52px;line-height:1;letter-spacing:-.03em}.sl i{font-family:'Playfair Display',serif;font-weight:500;color:var(--ch)}
.tag{font-family:'Playfair Display',serif;font-style:italic;font-size:22px;margin:0;color:var(--p)}
.perks{list-style:none;padding:0;margin:4px 0;display:grid;gap:8px}.perks li{background:#16161ccc;border:1px solid var(--d);border-radius:14px;padding:10px 14px;font-size:14px;color:var(--s)}.perks b{color:var(--p);margin-right:6px}
@media(prefers-reduced-motion:reduce){#splash .glow{animation:none}}
@media(prefers-reduced-motion:reduce){.pin,.car{transition:none}}

/* ========== B11. Ląd / woda / powietrze, oferty, gwiazdy, losowanie ========== */
.modes{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;background:var(--g);border:1px solid var(--d);border-radius:16px;padding:5px;margin-bottom:12px}
.modes button{min-height:44px;border-radius:12px;font:700 13px Unbounded;color:var(--s)}
.modes button.on{background:color-mix(in srgb,var(--c) 30%,var(--g));box-shadow:inset 0 0 0 2px var(--c)}
.alt{border-radius:22px;padding:22px 18px;min-height:150px;display:flex;flex-direction:column;justify-content:flex-end;margin-bottom:12px;border:1px solid var(--d)}
.alt h2{font-size:26px}.alt p{margin:6px 0 0;color:#f4f1ecb0;font-size:14px}
.offer{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:14px;border-radius:16px;background:var(--g);border:1px solid var(--d);margin-bottom:8px;min-height:72px}
.offer small{display:block;color:var(--s);font-size:13px;margin-top:2px}
.offer .cp{text-align:right;font:700 15px Unbounded;flex:none}.offer .cp small{font:500 12px Inter}
.draw{display:flex;gap:14px;align-items:center;width:100%;text-align:left;padding:16px;border-radius:20px;margin:4px 0 6px;background:linear-gradient(120deg,#ff8a3d33,#ff2e6322),var(--g);border:1px solid #ff8a3d66;min-height:80px}
.draw .dice{font-size:30px;width:54px;height:54px;border-radius:16px;background:#0a0a0d88;display:grid;place-items:center;flex:none}
.draw small{display:block;color:var(--s);font-size:13px;margin-top:2px}
.star{flex:none;width:62%;height:250px;border-radius:20px;scroll-snap-align:start;display:flex;flex-direction:column;justify-content:space-between;align-items:flex-start;padding:12px;text-align:left;border:1px solid var(--d)}
.star b{display:block;font:700 17px Unbounded}.star small{display:block;color:#f4f1ecc0;font-size:13px}.star .sp{display:inline-block;margin-top:6px;font-weight:700;color:var(--ch)}
.slot{width:180px;height:220px;margin:16px auto;border-radius:24px;padding:4px;background:conic-gradient(from 0deg,#FF2E63,#FF8A3D,#D9B26F,#6FD3FF,#FF2E63)}
.slot .slotimg{width:100%;height:100%;border-radius:20px;background:var(--g)}
.slot.won{box-shadow:0 0 40px #ff8a3d88}
.lk{opacity:.55;border-style:dashed!important}
.cmp{display:grid;gap:0;font-size:13px}
.cmp>div{display:grid;grid-template-columns:minmax(0,1fr) 54px 54px 54px;align-items:center;gap:4px;padding:8px 0;border-bottom:1px solid var(--d)}
.cmp .ch b{text-align:center;font:700 11px Unbounded;padding:6px 0;border-radius:10px}.cmp .ch b small{display:block;font:500 11px Inter;color:var(--s)}
.cmp .ch b.cur{background:var(--ch);color:var(--a)}.cmp .ch b.cur small{color:var(--a)}
.cmp i{font-style:normal;text-align:center;color:var(--d);font-weight:700}.cmp i.y{color:var(--ok)}
.orbs{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:6px 0 4px}
.orb{aspect-ratio:1;border-radius:24px;position:relative;display:grid;place-items:center;background:radial-gradient(circle at 30% 25%,color-mix(in srgb,var(--c) 45%,transparent),#16161ccc 70%);border:1px solid color-mix(in srgb,var(--c) 55%,transparent);box-shadow:0 0 24px color-mix(in srgb,var(--c) 35%,transparent);overflow:hidden;animation:bob 3s ease-in-out var(--d) infinite}
.orb::after{content:'';position:absolute;inset:-40%;background:conic-gradient(from 0deg,transparent 0 70%,color-mix(in srgb,var(--c) 70%,transparent) 80%,transparent 90%);animation:spin 4s linear var(--d) infinite;opacity:.55}
.orb span{position:relative;z-index:1;font-size:34px;filter:drop-shadow(0 4px 10px #000a);transition:transform .25s}
.orb:hover span,.orb:focus-visible span{transform:scale(1.25) rotate(-8deg)}
.orb:active{transform:scale(.92)}
@keyframes bob{50%{transform:translateY(-6px)}}
.modes button span{font-size:22px;display:inline-block;transition:transform .25s}.modes button.on span{transform:scale(1.2);animation:bob 2.4s ease-in-out infinite}
@media(prefers-reduced-motion:reduce){.orb,.orb::after,.modes button.on span{animation:none}}
/* ========== B12. Dolna nawigacja (nowsza wersja), samouczek, kompas ========== */
#s-map{padding-bottom:0}
nav.tabs{background:none!important;border-top:0!important;backdrop-filter:none!important;height:100px!important;pointer-events:none;align-items:center}
nav.tabs button{pointer-events:auto}
nav.tabs .side{width:62px;height:62px;margin:0 auto;border-radius:50%;padding:0;background:#16161c8c;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border:1px solid #ffffff24;box-shadow:0 8px 24px #000a;display:grid;place-items:center;transition:transform .2s,box-shadow .2s}
nav.tabs .side:active{transform:scale(.9)}
nav.tabs .side.on{box-shadow:0 0 0 2px var(--c),0 0 26px color-mix(in srgb,var(--c) 60%,transparent)}
nav.tabs .car3{font-size:30px;filter:drop-shadow(0 3px 6px #000c);transform:scaleX(-1)}
nav.tabs .me3{width:50px;height:50px;border-radius:50%;display:grid;place-items:center;font:700 20px Unbounded;color:var(--a);background:radial-gradient(circle at 35% 30%,#fff,#f4f1ec 40%,#d9b26f);position:relative}
nav.tabs .me3::after{content:'';position:absolute;right:-1px;bottom:1px;width:13px;height:13px;border-radius:50%;background:var(--ok);border:2px solid #0a0a0d}
nav.tabs .home{top:0!important}
#tut{position:absolute;inset:0;z-index:40}
#tut .tmask{position:absolute;inset:0;transition:background .3s}
#tut .tbox{position:absolute;left:16px;right:16px;background:var(--g);border:1px solid #d9b26f66;border-radius:20px;padding:16px;box-shadow:0 20px 50px #000c}
.cmpw{position:relative;width:52px;height:52px}
.compass{width:52px;height:52px;border-radius:50%;padding:6px;background:#16161c99;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border:1px solid #ffffff24;box-shadow:0 8px 24px #000a;position:relative;z-index:2}
.compass .rose{width:100%;height:100%;transition:transform .5s cubic-bezier(.3,1.6,.5,1)}
.cmpw.open .rose{transform:rotate(225deg)}
.compass .cf{position:absolute;right:-4px;bottom:-4px;font-size:16px}
.petals{position:absolute;left:0;top:0;width:52px;height:52px}
.petal{position:absolute;left:4px;top:4px;width:44px;height:44px;border-radius:50%;background:#16161ccc;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border:1px solid #ffffff2a;display:grid;place-items:center;opacity:0;pointer-events:none;transform:scale(.3);transition:transform .35s cubic-bezier(.3,1.5,.5,1) calc(var(--i)*40ms),opacity .2s calc(var(--i)*40ms)}
.petal span{font-size:20px}.petal small{position:absolute;top:100%;margin-top:3px;font-size:10px;font-weight:600;color:var(--p);white-space:nowrap;text-shadow:0 1px 4px #000}
.petal.on{border-color:var(--ok);box-shadow:0 0 14px #3ddc9766}
.cmpw.open .petal{opacity:1;pointer-events:auto;transform:rotate(calc(var(--i)*22.5deg)) translateX(74px) rotate(calc(var(--i)*-22.5deg))}
nav.tabs .ring{border:3px solid var(--c)!important;box-shadow:0 0 18px color-mix(in srgb,var(--c) 55%,transparent),0 8px 24px #000a;position:relative}
nav.tabs .ring .bdg{position:absolute;right:-6px;top:-6px;z-index:2;width:24px;height:24px;border-radius:50%;background:var(--c);color:var(--a);font:800 15px Inter;display:grid;place-items:center;border:2px solid #0a0a0d}
nav.tabs .me3::after{display:none}
@media(prefers-reduced-motion:reduce){.petal,.compass .rose{transition:none}}
/* ========== B13. Wideo-rozmowa i drabinka blokad ========== */
#vc{position:absolute;inset:0;z-index:35;background:#000;overflow:hidden}
.vcin{position:absolute;inset:0;padding:60px 24px 30px;display:flex;flex-direction:column;justify-content:center;background:radial-gradient(90% 60% at 50% 0,#ff2e6344,#0a0a0d 70%)}
.vrules{display:grid;gap:8px;margin:14px 0 18px}.vrules span{background:var(--g);border:1px solid var(--d);border-radius:12px;padding:10px 12px;font-size:14px}
.vx{position:absolute;right:14px;top:14px;width:42px;height:42px;border-radius:50%;background:#16161c99;border:1px solid #ffffff2a;backdrop-filter:blur(10px);font-size:16px;z-index:3}
.vcwait{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;background:#0a0a0d}
.radar{width:120px;height:120px;border-radius:50%;margin-bottom:18px;background:radial-gradient(circle,#ff2e63 0 8px,transparent 9px);box-shadow:0 0 0 0 #ff2e6388;animation:radar 1.4s infinite}
@keyframes radar{to{box-shadow:0 0 0 60px #ff2e6300}}
.vremote{position:absolute;inset:0;background-size:cover;background-position:center 25%;animation:kb 12s ease-in-out infinite alternate;touch-action:pan-y}
@keyframes kb{from{transform:scale(1.05)}to{transform:scale(1.15) translate(-2%,1%)}}
.vshade{position:absolute;inset:0;background:linear-gradient(#000a,transparent 25%,transparent 65%,#000c);pointer-events:none}
.vtop{position:absolute;top:14px;left:14px;right:64px;display:flex;gap:8px;align-items:center;z-index:2;flex-wrap:wrap}
.vtop .vx{top:0;right:-50px}
.vrec{display:flex;align-items:center;gap:6px;background:#0008;padding:6px 10px;border-radius:99px;font-size:13px}.vrec i{width:8px;height:8px;border-radius:50%;background:var(--ok);animation:pulse 1.8s infinite}
.vself{position:absolute;right:14px;top:70px;width:96px;height:132px;border-radius:16px;border:2px solid #ffffff55;z-index:2;display:grid;place-items:center;font-size:12px;box-shadow:0 8px 24px #000a}
.vself.off{background:#16161c!important;color:var(--s)!important}
.vbub{position:absolute;left:16px;bottom:120px;max-width:70%;background:#16161ccc;backdrop-filter:blur(10px);padding:10px 14px;border-radius:18px 18px 18px 4px;opacity:0;transform:translateY(10px);transition:.3s;z-index:2}
.vbub.on{opacity:1;transform:none}
.vbar{position:absolute;left:0;right:0;bottom:24px;display:flex;justify-content:center;gap:10px;z-index:2;padding:0 12px}
.vbar button{width:54px;height:54px;border-radius:50%;background:#16161ccc;backdrop-filter:blur(10px);border:1px solid #ffffff2a;font-size:22px}
.vbar button.off{background:#ff2e6355}
.vbar .next{width:auto;padding:0 18px;border-radius:99px;background:var(--ru);color:#fff;font:700 15px Inter;border:0}
.livedot{width:10px;height:10px;border-radius:50%;background:var(--ok);animation:pulse 1.8s infinite;flex:none}
@media(prefers-reduced-motion:reduce){.vremote,.radar{animation:none}}
.ladder{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin:14px 0}
.ladder div{background:var(--g);border:1px solid var(--d);border-radius:12px;padding:10px 4px;text-align:center;display:grid;gap:4px}
.ladder b{font:700 13px Unbounded;color:var(--s)}.ladder span{font-size:12px;font-weight:600}
.ladder div.hit{border-color:var(--warn);background:#ffb0201a}.ladder div.perm span{color:var(--ru)}
/* ========== B14. Ekran startowy: sceny, animacje, przejścia ========== */
#splash{justify-content:space-between!important;background:#0a0a0d!important;padding:34px 22px 26px!important}
:root{--bgAir:url(data:image/...(zdjęcie usunięte dla czytelności));--bgSea:url(data:image/...(zdjęcie usunięte dla czytelności));--bgLand:url(data:image/...(zdjęcie usunięte dla czytelności))}
#splash{container-type:size}
#splash>.scene2{position:absolute;inset:0;overflow:hidden;background:#0a0a0d}
.corner{margin:10px 0 0;font:600 13px Inter;letter-spacing:.08em;color:#f4f1ecd9;text-shadow:0 1px 8px #000;display:inline-flex;align-items:center;gap:8px}.corner:before{content:"";width:22px;height:1px;background:#d9b26f}
.grade{position:absolute;inset:0;pointer-events:none;background:linear-gradient(180deg,#ffb27a2e 0,transparent 38%,transparent 62%,#ff9a5a26 100%),radial-gradient(120% 80% at 50% 45%,transparent 55%,#05050a99 100%);mix-blend-mode:soft-light}
.grain{position:absolute;inset:-20%;pointer-events:none;opacity:.07;background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 .5 0 0 0 0 .5 0 0 0 0 .5 0 0 0 .9 0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");animation:grain 1.2s steps(4) infinite;mix-blend-mode:overlay}
@keyframes grain{25%{transform:translate(-3%,2%)}50%{transform:translate(2%,-3%)}75%{transform:translate(-1%,3%)}}
#splash .b1{translate:calc(var(--tx,0)*-16px) calc(var(--ty,0)*-10px)}#splash .b2{translate:calc(var(--tx,0)*-9px) calc(var(--ty,0)*-6px)}#splash .b3{translate:calc(var(--tx,0)*-4px) calc(var(--ty,0)*-3px)}#splash .clouds{translate:calc(var(--tx,0)*-22px) calc(var(--ty,0)*-12px)}
#splash .stop{translate:calc(var(--tx,0)*6px) calc(var(--ty,0)*4px);transition:translate .2s}
@media(prefers-reduced-motion:reduce){.grain{animation:none}#splash .b1,#splash .b2,#splash .b3,#splash .clouds,#splash .stop{translate:none}}

.band{position:absolute;left:0;right:0;background-size:cover;background-repeat:no-repeat;animation:kb2 20s ease-in-out infinite alternate;will-change:transform}
.b1{top:0;height:calc((100cqh - 215px)*.5);background-image:var(--bgAir);background-position:center 45%;-webkit-mask-image:linear-gradient(#000 72%,transparent);mask-image:linear-gradient(#000 72%,transparent)}
.b2{top:calc((100cqh - 215px)*.3);height:calc((100cqh - 215px)*.42);background-image:var(--bgSea);background-position:center 62%;filter:brightness(.82) saturate(.9) sepia(.12);-webkit-mask-image:linear-gradient(transparent,#000 28%,#000 72%,transparent);mask-image:linear-gradient(transparent,#000 28%,#000 72%,transparent);animation-duration:26s;animation-direction:alternate-reverse}
.b3::before{content:'';position:absolute;left:0;right:0;top:calc(125cqw - 30px);bottom:0;background:var(--bgLand) center bottom/100% calc(125cqw*3) no-repeat;filter:blur(1.2px);-webkit-mask-image:linear-gradient(transparent,#000 30px);mask-image:linear-gradient(transparent,#000 30px)}
.b3{top:calc(100cqh - 215px - 100cqw);bottom:0;background-size:100% auto!important;background-repeat:no-repeat!important;background-image:var(--bgLand);background-position:center top;filter:brightness(.9) contrast(1.05);-webkit-mask-image:linear-gradient(transparent 30%,#000 46%);mask-image:linear-gradient(transparent 30%,#000 46%);animation-duration:22s;transform-origin:50% 75%}
#splash>.scene2::after{content:'';position:absolute;left:0;right:0;bottom:0;height:160px;background:linear-gradient(#0a0a0d00,#0a0a0d40)}
@keyframes kb2{from{transform:scale(1.02)}to{transform:scale(1.1) translateX(-2%)}}
.glare{position:absolute;inset:0;background:linear-gradient(#0a0a0dd9,#0a0a0d55 22%,transparent 36%),linear-gradient(115deg,transparent 40%,#ffd08a22 50%,transparent 60%);background-size:100% 100%,300% 100%;animation:glare 9s ease-in-out infinite}
@keyframes glare{0%,60%{background-position:0 0,120% 0}100%{background-position:0 0,-120% 0}}
@media(prefers-reduced-motion:reduce){.band,.glare{animation:none}}

#splash .stop,#splash .sbot{position:relative;display:flex;flex-direction:column;gap:10px}
#splash .stop{text-shadow:0 2px 18px #000a}
#splash .sbot{gap:10px;padding-top:10px}
#splash .sbot .orb{background:radial-gradient(circle at 30% 25%,color-mix(in srgb,var(--c) 45%,transparent),#16161ccc 70%);backdrop-filter:blur(8px)}
.scene .cl{animation:drift 40s linear infinite}.scene .c2{animation-duration:55s;animation-direction:reverse}.scene .c3{animation-duration:70s}
@keyframes drift{0%{transform:translateX(-30px)}50%{transform:translateX(30px)}100%{transform:translateX(-30px)}}
.scene .plane{animation:fly 16s linear infinite;animation-delay:1s}
@keyframes fly{0%{transform:translate(-80px,120px) rotate(-4deg)}35%{transform:translate(480px,80px) rotate(-4deg)}100%{transform:translate(480px,80px)}}
.scene .blink{animation:blk 1s steps(2) infinite}@keyframes blk{50%{opacity:0}}
.scene .boat{animation:sail 30s ease-in-out infinite alternate}@keyframes sail{from{transform:translate(70px,404px)}to{transform:translate(330px,412px)}}
.scene .bob{animation:bob2 3s ease-in-out infinite}@keyframes bob2{50%{transform:translateY(2px) rotate(1.5deg)}}
.scene .sh{animation:shim 3s ease-in-out infinite}.scene .s2{animation-delay:1s}.scene .s3{animation-delay:2s}@keyframes shim{50%{opacity:.08}}
.scene .wv{animation:shim 4s ease-in-out infinite}
.scene .palm{animation:sway 5s ease-in-out infinite}@keyframes sway{50%{transform:rotate(2.5deg)}}
@media(prefers-reduced-motion:reduce){.scene *{animation:none!important}}
#splash>.hots{position:absolute;inset:0;pointer-events:none;z-index:2}
.hot{position:absolute;width:62px;height:62px;border-radius:50%;pointer-events:auto;background:color-mix(in srgb,var(--c) 18%,#0a0a0d55);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border:1.5px solid color-mix(in srgb,var(--c) 70%,transparent);display:grid;place-items:center;animation:bob 3s ease-in-out var(--d) infinite}
.hot::before,.hot::after{content:'';position:absolute;inset:-2px;border-radius:50%;border:2px solid var(--c);opacity:0;animation:ping 2.4s ease-out var(--d) infinite}
.hot::after{animation-delay:calc(var(--d) + 1.2s)}
@keyframes ping{0%{transform:scale(1);opacity:.7}100%{transform:scale(1.9);opacity:0}}
.hot span{font-size:30px;filter:drop-shadow(0 3px 8px #000b);transition:transform .25s}
.hot:hover span{transform:scale(1.2) rotate(-8deg)}
#splash .sbot{position:relative;z-index:3}
.cta{display:flex;flex-direction:column;gap:2px;padding:12px 14px!important;box-shadow:0 10px 30px #d9b26f55}
.cta b{font:700 17px Unbounded}.cta small{font-weight:500;font-size:12px;opacity:.8}
#login{background:#0a0a0d66!important;backdrop-filter:blur(8px);color:var(--p)!important;border:1px solid #ffffff22}
.age{display:flex;gap:10px;align-items:center;margin:0;padding:10px 12px;border-radius:14px;background:#0a0a0d99;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border:1px solid #ffffff22;font-size:13px;line-height:1.35}
.age b{flex:none;width:40px;height:40px;border-radius:50%;display:grid;place-items:center;background:var(--ru);color:#fff;font:800 13px Unbounded}
#fx{position:absolute;inset:0;pointer-events:none;z-index:5}
#splash.go-air .b1{animation:wing 1.3s cubic-bezier(.5,0,.3,1) forwards;z-index:4}
@keyframes wing{0%{transform:scale(1.05)}40%{transform:scale(1.8) translate(10%,8%) rotate(-6deg)}100%{transform:scale(3) translate(-60%,30%) rotate(-14deg);opacity:0}}
#splash.go-air #fx{animation:cloudfx 1.3s ease-in forwards;background:radial-gradient(circle at 70% 40%,#fff,#f4f1ecdd 30%,transparent 70%)}
@keyframes cloudfx{0%{opacity:0}60%{opacity:.95}100%{opacity:1;background-color:#f4f1ec}}
#splash.go-water .b2{animation:board 1.3s cubic-bezier(.5,0,.3,1) forwards;z-index:4;-webkit-mask-image:none;mask-image:none}
@keyframes board{to{transform:scale(2.6) translateY(-6%);filter:brightness(1.1)}}
#splash.go-water #fx{animation:tide 1.3s ease-in forwards;background:linear-gradient(transparent 0,#6fd3ffaa 8%,#12324a 30%,#06131f);background-size:100% 300%;background-position:0 -100%}
@keyframes tide{0%{background-position:0 -200%}100%{background-position:0 100%}}
#splash.go-land .b3{animation:drive 1.2s cubic-bezier(.6,0,.4,1) forwards;z-index:4}
@keyframes drive{30%{transform:scale(1.05) translateX(-3%)}100%{transform:scale(1.4) translate(70%,-4%);filter:blur(6px) brightness(1.2);opacity:0}}
#splash.go-land #fx{animation:streak 1.2s ease-in forwards;background:repeating-linear-gradient(90deg,transparent 0 40px,#ffd08a33 40px 46px)}
@keyframes streak{0%{opacity:0;background-position:0 0}100%{opacity:1;background-position:-600px 0;background-color:#0a0a0d}}
#splash.go-meet .scene2{animation:zoomout 1s ease-in forwards}
@keyframes zoomout{to{transform:scale(1.3);opacity:0}}
#splash[class*=go-] .stop,#splash[class*=go-] .sbot,#splash[class*=go-] .hots{transition:opacity .3s;opacity:0}
@media(prefers-reduced-motion:reduce){.hot,.hot::before,.hot::after{animation:none}}
/* ========== B15. Garaż: wnętrze, auto, statystyki ========== */
#feed{position:absolute;inset:0;z-index:36;background:#000}
#garage{position:absolute;inset:0;z-index:36;overflow:hidden;background:radial-gradient(120% 60% at 50% 62%,#1b1d26 0,#0b0c10 60%,#050507 100%);color:var(--p);touch-action:pan-y}
.gceil{position:absolute;left:0;right:0;top:0;height:22%;background:linear-gradient(#08090c,#12131a);border-bottom:1px solid #ffffff0d}
.glamp{position:absolute;top:12%;height:6px;width:30%;border-radius:4px;background:#e9f3ff;box-shadow:0 0 18px #cfe6ff,0 18px 60px 10px #9cc8ff33;opacity:.08;transition:opacity .25s}
#garage.lit .glamp{opacity:1}#garage.lit .glamp:nth-child(2){transition-delay:.25s}#garage.lit .glamp:nth-child(3){transition-delay:.5s}
.gwall{position:absolute;left:0;right:0;top:22%;height:38%;background:repeating-linear-gradient(90deg,#ffffff05 0 1px,transparent 1px 25%),linear-gradient(#14151c,#0e0f14)}
.gwall i{position:absolute;bottom:0;width:14%;height:100%;background:linear-gradient(90deg,#1a1b22,#24252e 40%,#16171d);box-shadow:0 0 30px #000}
.gwall b{position:absolute;right:8%;top:26%;font:700 11px Unbounded;color:#d9b26f;letter-spacing:.2em;border:1px solid #d9b26f66;border-radius:6px;padding:4px 8px}
.gfloor{position:absolute;left:0;right:0;bottom:0;height:40%;background:linear-gradient(#181920,#0c0d11);perspective:400px;overflow:hidden}
.gfloor:before{content:'';position:absolute;left:-20%;right:-20%;top:0;bottom:-40%;transform:rotateX(62deg);transform-origin:50% 0;background:repeating-linear-gradient(90deg,transparent 0 23%,#d9b26f55 23% 23.6%,transparent 23.6% 50%)}
.gspot{position:absolute;left:50%;top:44%;width:120%;height:46%;transform:translate(-50%,-30%);background:radial-gradient(closest-side,#9cc8ff26,transparent);opacity:0;transition:opacity 1s .6s}
#garage.lit .gspot{opacity:1}
.gstage{position:absolute;left:0;right:0;top:43%;height:32%;perspective:1100px;cursor:grab}
.gcar{position:absolute;left:50%;top:50%;width:118%;transform:translate(-50%,-50%) rotateY(var(--ry,0deg)) scaleX(var(--sx,1));transform-style:preserve-3d;transition:transform .08s linear}
.gcar img{display:block;width:100%;-webkit-mask-image:radial-gradient(60% 58% at 50% 54%,#000 62%,transparent 100%);mask-image:radial-gradient(60% 58% at 50% 54%,#000 62%,transparent 100%)}
.gcar .refl{position:absolute;left:0;right:0;top:92%;transform:scaleY(-1);opacity:.16;filter:blur(2px);-webkit-mask-image:linear-gradient(transparent 55%,#000);mask-image:linear-gradient(transparent 55%,#000)}
.gcar .ph{display:grid;place-items:center;height:180px;font-size:110px;filter:drop-shadow(0 20px 30px #000)}
.ghint{position:absolute;left:0;right:0;top:77%;text-align:center;font-size:12px;color:var(--m);letter-spacing:.06em}
.ginfo{position:absolute;left:16px;top:52px;right:16px;z-index:3;pointer-events:none}
.ginfo h2{font:700 19px Unbounded;margin:0;line-height:1.15;text-shadow:0 2px 10px #000}
.gcls{display:inline-flex;align-items:center;gap:6px;margin:6px 0 8px;font-size:11px;font-weight:700;color:var(--a);background:var(--ch);border-radius:8px;padding:3px 8px}
.gstats{display:grid;gap:5px;width:62%}
.gst{display:grid;grid-template-columns:1fr auto;gap:2px 8px;font-size:11px}.gst b{font:700 11px Inter;color:var(--p)}.gst span{color:var(--m)}
.gst i{grid-column:1/3;height:4px;border-radius:3px;background:#ffffff14;overflow:hidden}.gst i u{display:block;height:100%;width:0;border-radius:3px;background:linear-gradient(90deg,#6FD3FF,#D9B26F,#FF2E63);transition:width 1.2s cubic-bezier(.2,.8,.2,1)}
.gval{margin-top:8px;font-size:12px;color:var(--m)}.gval b{color:var(--ch);font:700 14px Unbounded}
.gbar{position:absolute;left:14px;right:14px;bottom:22px;z-index:3;display:grid;grid-template-columns:1fr 1fr;gap:10px}
.gdots{position:absolute;left:0;right:0;bottom:84px;display:flex;justify-content:center;gap:8px;z-index:3}
.gdots button{width:9px;height:9px;border-radius:50%;background:#ffffff30;min-height:0;padding:0}.gdots button.on{background:var(--ch);width:22px;border-radius:5px}
.gdoor{position:absolute;inset:0;z-index:5;background:repeating-linear-gradient(#2a2c34 0 26px,#1a1b21 26px 28px,#23252c 28px 52px,#101115 52px 54px);box-shadow:inset 0 -30px 60px #000;transform:translateY(0);transition:transform 1.7s cubic-bezier(.65,0,.25,1) .35s}
.gdoor:after{content:'';position:absolute;left:44%;right:44%;bottom:8%;height:10px;border-radius:5px;background:#3a3c45;box-shadow:inset 0 2px 3px #0008}
.gdoor .gled{position:absolute;left:50%;top:-6px;width:60px;height:6px;transform:translateX(-50%);border-radius:3px;background:#ffb020;box-shadow:0 0 14px #ffb020;animation:gled .6s steps(2) 3}
@keyframes gled{50%{opacity:.2}}
#garage.open .gdoor{transform:translateY(-104%)}
#garage .gcar{opacity:0;transform:translate(-50%,-46%) scale(1.12)}
#garage.open .gcar{opacity:1;transform:translate(-50%,-50%) rotateY(var(--ry,0deg)) scaleX(var(--sx,1));transition:opacity 1.2s .9s,transform 1.6s cubic-bezier(.2,.8,.2,1) .8s}
#garage.ready .gcar{transition:transform .08s linear}
.gx{position:absolute;right:12px;top:10px;z-index:6}
.ghist{position:absolute;right:60px;top:10px;z-index:6;width:40px;height:40px;border-radius:12px;background:#16161c99;border:1px solid #d9b26f88;display:grid;place-items:center;font-size:20px;backdrop-filter:blur(8px)}
.ghist b{position:absolute;right:-5px;bottom:-5px;width:16px;height:16px;border-radius:50%;background:var(--ok);color:#0a0a0d;font-size:10px;display:grid;place-items:center;border:2px solid #0a0a0d}
.glist{display:inline-block;margin-top:8px;padding:5px 10px;border-radius:10px;background:#d9b26f26;border:1px solid #d9b26f66;color:#f4f1ec;font-size:12px;font-weight:700}
/* ========== B16. Asystent AI: ikona i panel ========== */
.asst{position:absolute;right:14px;top:78px;z-index:34;width:54px;height:54px;border-radius:50%;padding:3px;background:conic-gradient(from 200deg,#d9b26f,#ff8a3d,#ff2e63,#6fd3ff,#d9b26f);box-shadow:0 8px 26px #000b,0 0 0 1px #0008;animation:asIdle 5s ease-in-out infinite}
.asst .asImg{display:block;width:100%;height:100%;border-radius:50%;background:#16161c center/cover;border:2px solid #0a0a0d}
.asst .asW{position:absolute;left:-8px;bottom:-2px;display:none;gap:2px;align-items:flex-end;height:14px;padding:2px 4px;border-radius:8px;background:#0a0a0dcc}
.asst .asW b{width:3px;height:4px;border-radius:2px;background:#3ddc97;animation:asBar .5s ease-in-out infinite alternate}.asst .asW b:nth-child(2){animation-delay:.15s}.asst .asW b:nth-child(3){animation-delay:.3s}
.asst.talk{animation:asTalk .22s ease-in-out infinite alternate}.asst.talk .asW{display:flex}.asst.talk::after{content:'';position:absolute;inset:-6px;border-radius:50%;border:2px solid #d9b26f88;animation:asRing 1s ease-out infinite}
@keyframes asIdle{50%{transform:translateY(-3px)}}@keyframes asTalk{from{transform:rotate(-3deg) scale(1)}to{transform:rotate(3deg) scale(1.05)}}@keyframes asBar{to{height:11px}}@keyframes asRing{from{opacity:1;transform:scale(.95)}to{opacity:0;transform:scale(1.25)}}
.asP{position:absolute;right:78px;top:78px;z-index:34;width:min(250px,calc(100% - 96px));padding:12px;border-radius:16px 4px 16px 16px;background:#16161cf2;border:1px solid #d9b26f55;box-shadow:0 14px 40px #000c;backdrop-filter:blur(12px);animation:asIn .3s ease-out}
@keyframes asIn{from{opacity:0;transform:translateX(10px) scale(.96)}}
.asH{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--ch)}.asH b{flex:1}.asH button{width:28px;height:28px;border-radius:8px;font-size:13px;color:var(--m)}
.asP p{margin:6px 0 8px;font-size:14px;line-height:1.4}.asChips{display:flex;flex-wrap:wrap;gap:6px}.asChips button{padding:6px 10px;border-radius:99px;background:#2a2a33;border:1px solid #ffffff1a;font-size:12px;font-weight:600;min-height:30px}
.asF{display:flex;gap:6px;margin-top:10px}.asF input{flex:1;min-width:0;height:36px;padding:0 10px;border-radius:10px;background:#0a0a0d;border:1px solid #2a2a33;color:var(--p);font-size:13px}.asF button{width:36px;height:36px;border-radius:10px;background:#2a2a33}.asF #asGo{background:var(--ch);color:#0a0a0d;font-weight:800}.asF .rec{background:#ff2e63;animation:asTalk .3s infinite alternate}
.asHi{outline:3px solid #d9b26f!important;outline-offset:4px;border-radius:14px;animation:asPulse 1.2s ease-in-out infinite!important}@keyframes asPulse{50%{outline-color:#d9b26f44}}
.asPick{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.asPick button{display:flex;flex-direction:column;align-items:center;gap:4px;padding:10px 6px;border-radius:14px;background:var(--g);border:1px solid var(--d);text-align:center}.asPick button.on{border-color:var(--ch);box-shadow:0 0 0 3px #d9b26f33}.asPick span{width:64px;height:64px;border-radius:50%;background:center/cover}.asPick small{font-size:11px;color:var(--m);line-height:1.25}.asPick em{font-style:normal;font-size:10px;font-weight:800;color:var(--ch);text-transform:uppercase;letter-spacing:.05em}
/* ========== B17. Garaż: stan auta na żywo ========== */
.gwho{display:flex;align-items:center;gap:6px;margin-bottom:6px;font-size:12px;font-weight:700;color:var(--ch)}.gwho span{width:22px;height:22px;border-radius:50%;background-size:cover;background-position:center}
.glive{position:absolute;right:108px;top:10px;z-index:6;width:40px;height:40px;border-radius:12px;background:#16161c99;border:1px solid #6fd3ff88;display:grid;place-items:center;font-size:19px;backdrop-filter:blur(8px)}.glive b{position:absolute;right:-4px;top:-4px;width:12px;height:12px;border-radius:50%;background:var(--ok);border:2px solid #0a0a0d;animation:asPulse 1.4s infinite}
.lvg{display:grid;grid-template-columns:1fr 1fr;gap:8px}.lvt{padding:10px;border-radius:14px;background:var(--g);border:1px solid var(--d);display:flex;flex-direction:column;gap:2px;min-width:0}.lvt.w{grid-column:span 2}.lvt span{font-size:12px;color:var(--m)}.lvt b{font:700 17px Unbounded}.lvt small{font-size:11px;color:var(--m);line-height:1.3}
.lvb{display:block;height:5px;border-radius:3px;background:#2a2a33;margin-top:6px;overflow:hidden}.lvb u{display:block;height:100%;border-radius:3px;transition:width .6s}
.lvtp{display:grid;grid-template-columns:1fr 1fr;gap:4px 40px;margin-top:6px;padding:6px 20px;background:radial-gradient(closest-side,#2a2a33 40%,transparent 41%) center/34px 60px no-repeat}.lvtp b{font-size:15px;text-align:center}
.lvdot{width:9px;height:9px;border-radius:50%;background:var(--ok);box-shadow:0 0 0 0 #3ddc9788;animation:lvP 1.4s infinite}@keyframes lvP{70%{box-shadow:0 0 0 8px #3ddc9700}}
.lvspin{font-size:40px;width:84px;height:84px;margin:0 auto;border-radius:50%;display:grid;place-items:center;border:3px solid #2a2a33;border-top-color:var(--ch);animation:lvR 1s linear infinite}@keyframes lvR{to{transform:rotate(360deg)}}
/* ========== B18. Asystent AI: animacje postaci, oprowadzanie ========== */
.asv{width:100%;height:100%;display:block;border-radius:50%}.asv .hd{animation:avBob 4.5s ease-in-out infinite;transform-origin:50% 95%}
.asv .eye{transform-box:fill-box;transform-origin:center;animation:avBlink 5.5s infinite}.av g.eye:nth-of-type(2){animation-delay:.02s}
@keyframes avBlink{0%,93%,100%{transform:scaleY(1)}96%{transform:scaleY(.08)}}@keyframes avBob{50%{transform:translateY(-1.2px) rotate(-1.5deg)}}
.asv .mo{opacity:0;transform-box:fill-box;transform-origin:center top}.talk .asv .mo{animation:avTalk .15s ease-in-out infinite alternate}.talk .asv .mth{opacity:0}
@keyframes avTalk{from{opacity:1;transform:scaleY(.2)}to{opacity:1;transform:scaleY(1)}}
.talk .asv .hd{animation:avNod .45s ease-in-out infinite alternate}@keyframes avNod{from{transform:rotate(-2.5deg)}to{transform:rotate(2.5deg) translateY(-1px)}}
.asv .earL,.asv .earR{transform-box:fill-box;transform-origin:50% 0}.talk .asv .earL{animation:avEar .28s infinite alternate}.talk .asv .earR{animation:avEar .28s infinite alternate-reverse}@keyframes avEar{to{transform:rotate(9deg)}}
.asPick .asPa{display:block;width:64px;height:64px;border-radius:50%;overflow:hidden}
.asTourOn .asst,.asTourOn .asP{z-index:70}.asTourOn .asP{top:auto;bottom:92px;left:12px;right:12px;width:auto;border-radius:16px}.asCap{display:block;margin-top:6px;font-size:13px;color:var(--p);opacity:.85;line-height:1.4}
/* ========== B19. Team Place'y i wyścigi ========== */
.tpl{position:absolute;transform:translate(-50%,-50%);z-index:3;display:flex;flex-direction:column;align-items:center;gap:2px}.tpl b{font-size:10px;font-weight:800;padding:2px 7px;border-radius:8px;background:#0a0a0dd9;color:var(--p);white-space:nowrap;border:1px solid var(--cc)}
.tph{width:40px;height:44px;display:grid;place-items:center;clip-path:polygon(50% 0,100% 25%,100% 75%,50% 100%,0 75%,0 25%);background:var(--cc);font-size:18px;filter:drop-shadow(0 4px 10px #000a)}.tph>span{width:34px;height:38px;display:grid;place-items:center;clip-path:inherit;background:linear-gradient(145deg,#2a2a33,#0a0a0d)}.tph.big{width:56px;height:62px;font-size:26px}.tph.big>span{width:48px;height:54px}
.tpl.mine .tph{animation:tpG 2.4s ease-in-out infinite}@keyframes tpG{50%{filter:drop-shadow(0 0 12px #d9b26f)}}.tpl small{font-size:9px;font-weight:800;color:#0a0a0d;background:var(--ch);padding:1px 5px;border-radius:6px}
.tpd{display:flex;align-items:center;gap:10px;padding:8px 10px;border-radius:12px;background:var(--g);border:1px solid var(--d);margin-bottom:6px;flex-wrap:wrap}.tpd span{width:22px;height:22px;border-radius:50%;display:grid;place-items:center;background:#2a2a33;font-size:12px;font-weight:800}.tpd b{flex:1;font-size:13px}.tpd small{width:100%;padding-left:32px;font-size:11px;color:var(--m);margin-top:-4px}
.tpPush{position:absolute;left:10px;right:10px;top:10px;z-index:75;padding:12px 14px;border-radius:16px;background:#1a0d12f5;border:1px solid #ff2e63;box-shadow:0 14px 40px #000c,0 0 24px #ff2e6355;animation:asIn .35s ease-out}.tpPush b{display:block;font-size:14px}.tpPush>span{font-size:12px;color:var(--m)}
.race{position:relative;padding:8px 0;border-radius:14px;background:repeating-linear-gradient(90deg,#1b1c25 0 30px,#16161c 30px 60px);overflow:hidden}.ln{position:relative;height:44px;border-bottom:1px dashed #ffffff22}.ln small{position:absolute;left:44px;top:13px;font-size:11px;color:var(--m)}.rc{position:absolute;left:4px;top:6px;font-size:26px;transform:scaleX(-1);filter:drop-shadow(0 0 6px var(--cc,#d9b26f))}.race .fin{position:absolute;right:8px;top:0;bottom:0;width:6px;background:repeating-linear-gradient(#fff 0 6px,#000 6px 12px)}
.lights{display:flex;justify-content:center;gap:12px;margin:12px 0}.lights b{width:26px;height:26px;border-radius:50%;background:#2a2a33}.lights b.r{background:#ff2e63;box-shadow:0 0 14px #ff2e63}.lights b.g{background:#3ddc97;box-shadow:0 0 18px #3ddc97}
/* ========== B20. Przystań, hangar, nagrody ========== */
.gfl{position:absolute;left:50%;transform:translateX(-50%);bottom:136px;z-index:6;padding:6px 12px;border-radius:99px;background:#16161ccc;border:1px solid #ffffff22;font-size:12px;font-weight:700;backdrop-filter:blur(8px)}
#garage[data-f=sea]{background:radial-gradient(120% 60% at 50% 62%,#10283c 0,#08131d 60%,#040609 100%)}#garage[data-f=sea] .gfloor{background:linear-gradient(#0f2c44,#06121c)}#garage[data-f=sea] .gwall{background:repeating-linear-gradient(90deg,#6fd3ff08 0 1px,transparent 1px 20%),linear-gradient(#0d1a26,#0a141d)}
#garage[data-f=air]{background:radial-gradient(120% 60% at 50% 62%,#24232b 0,#111015 60%,#060608 100%)}#garage[data-f=air] .gwall{background:repeating-linear-gradient(90deg,#ffffff0a 0 2px,transparent 2px 12.5%),linear-gradient(#1c1b22,#121117)}#garage[data-f=air] .gfloor{background:repeating-linear-gradient(90deg,#d9b26f22 0 2px,transparent 2px 33%),linear-gradient(#1a1a20,#0c0c10)}
.flp{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.flp button{display:flex;flex-direction:column;align-items:center;gap:4px;padding:14px 6px;border-radius:16px;background:var(--g);border:1px solid var(--d)}.flp button.on{border-color:var(--ch);box-shadow:0 0 0 3px #d9b26f33}.flp span{font-size:32px}.flp small{font-size:11px;color:var(--m)}
.prz{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin:0 0 10px}.prz div{display:flex;flex-direction:column;align-items:center;gap:2px;padding:10px 4px;border-radius:12px;background:linear-gradient(160deg,#2a2a33,#16161c);border:1px solid #d9b26f44;text-align:center}.prz span{font-size:26px}.prz b{font-size:12px}
/* ========== B21. Eventy: pinezki, mapa stref, zwiastun ========== */
.evp{position:absolute;transform:translate(-50%,-50%);z-index:3;display:flex;flex-direction:column;align-items:center;gap:2px}.evp span{width:40px;height:40px;border-radius:50%;display:grid;place-items:center;font-size:20px;background:radial-gradient(#ff8a3d55,#16161c 70%);border:1.5px solid #ff8a3d;box-shadow:0 0 16px #ff8a3d66;animation:tpG 3s infinite}.evp b{font-size:10px;font-weight:800;padding:2px 7px;border-radius:8px;background:#0a0a0dd9;border:1px solid #ff8a3d;white-space:nowrap}
.zmap{width:100%;border-radius:14px;display:block;touch-action:none;border:1px solid var(--d)}.zls{display:flex;flex-wrap:wrap;gap:6px;margin-top:6px}.zl{font-size:11px;padding:3px 8px;border-radius:99px;border:1px solid var(--c);background:#16161c}
.ztb{display:grid;grid-template-columns:repeat(7,1fr);gap:4px}.ztb button{display:flex;flex-direction:column;align-items:center;padding:6px 2px;border-radius:10px;background:var(--g);border:1px solid var(--d);font-size:18px}.ztb button.on{border-color:var(--c);box-shadow:0 0 0 2px var(--c)}.ztb small{font-size:9px;color:var(--m)}
.trl{position:relative;height:150px;border-radius:16px;overflow:hidden;background:#0a0a0d}.trbg{position:absolute;inset:-20%;background:radial-gradient(40% 50% at 30% 40%,var(--c),transparent 70%),radial-gradient(40% 50% at 75% 60%,#6fd3ff88,transparent 70%),radial-gradient(30% 40% at 50% 90%,#d9b26f88,transparent 70%);filter:blur(10px);animation:trM 9s ease-in-out infinite alternate}.trl.play .trbg{animation-duration:2.5s}@keyframes trM{to{transform:translate(8%,-6%) scale(1.15) rotate(6deg)}}
.trtx{position:absolute;left:14px;bottom:12px;right:60px}.trtx small{font-size:10px;letter-spacing:.2em;color:var(--ch)}.trtx b{display:block;font:700 18px Unbounded}.trtx span{font-size:12px;color:#f4f1eccc}.trp{position:absolute;right:14px;bottom:14px;width:44px;height:44px;border-radius:50%;background:#f4f1ec;color:#0a0a0d;font-size:16px}.lockc{text-align:center;color:var(--m);font-size:13px;border-style:dashed}
/* ========== B22. Widoczność i strefa prywatności domu ========== */
.hzone{position:absolute;transform:translate(-50%,-50%);aspect-ratio:1;border-radius:50%;border:1.5px dashed #6fd3ff99;background:radial-gradient(#6fd3ff1f,#6fd3ff08 70%);z-index:1;pointer-events:none;display:grid;place-items:center}.hzone b{font-size:10px;font-weight:800;color:#6fd3ff;background:#0a0a0dcc;padding:2px 6px;border-radius:8px}
.pin.me.ghost{opacity:.45;filter:grayscale(1)}.pin.me.inz::before{content:'';position:absolute;left:50%;top:50%;width:120px;height:120px;transform:translate(-50%,-60%);border-radius:50%;background:radial-gradient(#6fd3ff33,#6fd3ff00 70%);pointer-events:none}.pin.me.inz::after{content:'🏠 inni widzą tylko obszar';position:absolute;top:100%;margin-top:4px;font-size:10px;font-weight:800;white-space:nowrap;background:#0a0a0dcc;padding:2px 6px;border-radius:8px}.fuzz{position:absolute;transform:translate(-50%,-50%);width:86px;height:86px;border-radius:50%;background:radial-gradient(#f4f1ec26,#f4f1ec08 65%,transparent 70%);border:1px dashed #f4f1ec44;z-index:2;display:grid;place-items:center}.fuzz b{font-size:9px;font-weight:800;background:#0a0a0dcc;padding:2px 6px;border-radius:8px;white-space:nowrap}.pin.me.ghost::after{content:'👻 ghost';position:absolute;top:100%;margin-top:4px;font-size:10px;font-weight:800;white-space:nowrap;background:#0a0a0dcc;padding:2px 6px;border-radius:8px}.live.offl{background:#9a97a31f;border-color:#9a97a399;color:#9a97a3;box-shadow:none;font-size:12px}
.sw{position:relative;width:44px;height:26px;flex:none}.sw input{position:absolute;opacity:0;width:100%;height:100%;margin:0;cursor:pointer;z-index:1}.sw i{position:absolute;inset:0;border-radius:99px;background:#2a2a33;transition:.2s}.sw i::after{content:'';position:absolute;left:3px;top:3px;width:20px;height:20px;border-radius:50%;background:#f4f1ec;transition:.2s}.sw input:checked+i{background:var(--ok)}.sw input:checked+i::after{left:21px}
/* ========== B23. Garaż: oferty, historia, widok wszystkich aut ========== */
.gpub{position:absolute;left:14px;bottom:84px;z-index:4;padding:7px 11px;border-radius:12px;background:#16161c99;border:1px solid #ffffff1a;font-size:12px;font-weight:700;backdrop-filter:blur(8px);min-height:34px}
.goff{position:absolute;right:14px;bottom:84px;z-index:4;padding:7px 11px;border-radius:12px;background:#d9b26f;color:#0a0a0d;font-size:12px;font-weight:800;min-height:34px}
.vh{display:grid;grid-template-columns:auto 1fr;gap:8px 12px;align-items:center;font-size:14px}.vh i{font-style:normal;color:var(--ok);font-weight:800}
.odo{display:flex;align-items:flex-end;gap:6px;height:70px;margin:10px 0 4px}.odo span{flex:1;background:linear-gradient(#6FD3FF,#6FD3FF44);border-radius:4px 4px 0 0;position:relative}.odo span small{position:absolute;bottom:-18px;left:50%;transform:translateX(-50%);font-size:9px;color:var(--m)}
.gnav{position:absolute;top:52%;z-index:4;width:40px;height:56px;border-radius:14px;background:#16161c99;border:1px solid #ffffff1a;font-size:26px;color:var(--p);backdrop-filter:blur(8px)}
.gnav.l{left:8px}.gnav.r{right:8px}
.gall{position:absolute;left:0;right:0;top:34%;height:46%;display:flex;align-items:center;justify-content:center;gap:0;padding:0;z-index:2;animation:gallin .7s cubic-bezier(.2,.8,.2,1)}
@keyframes gallin{from{transform:scale(1.6);opacity:0}}
.gall button{flex:0 0 38%;margin:0 -3%;transition:transform .4s;display:flex;flex-direction:column;align-items:center;gap:6px;padding:0;min-height:0;position:relative}
.gall .gi{width:100%;aspect-ratio:16/9;background-size:cover;background-position:center;border-radius:10px;-webkit-mask-image:radial-gradient(62% 60% at 50% 55%,#000 60%,transparent 100%);mask-image:radial-gradient(62% 60% at 50% 55%,#000 60%,transparent 100%)}
.gall .gi.ph{display:grid;place-items:center;font-size:40px}
.gall small{font-size:10px;font-weight:700;color:var(--p);text-align:center;line-height:1.2}
.gall button:before{content:'';position:absolute;bottom:22px;left:5%;right:5%;height:10px;border-radius:50%;background:radial-gradient(#9cc8ff55,transparent 70%)}
.gall button.on small{color:var(--ch)}.gall button:nth-child(2){transform:translateY(-14%) scale(.92);z-index:0}.gall button:nth-child(odd){z-index:1}.gall button:hover{transform:scale(1.05)}
.gview{position:absolute;right:12px;top:150px;z-index:6;padding:8px 12px;border-radius:12px;background:#16161c99;border:1px solid #ffffff1a;font-size:12px;font-weight:700;backdrop-filter:blur(8px);min-height:36px}
nav.tabs .gtab{width:64px;height:34px;border-radius:12px;background-size:cover;background-position:center;box-shadow:0 4px 14px #000c,0 0 0 2px #6FD3FF66;display:block}
@media(prefers-reduced-motion:reduce){.gdoor,#garage .gcar,.gst i u{transition:none!important}}

/* ========== B24. Flux Clips ========== */
.fhead{position:absolute;top:0;left:0;right:0;z-index:3;display:flex;justify-content:space-between;align-items:center;padding:12px;background:linear-gradient(#000a,transparent)}
.ftabs{display:flex;gap:4px;background:#16161c99;backdrop-filter:blur(10px);border-radius:99px;padding:4px}
.ftabs button{padding:7px 12px;border-radius:99px;font-weight:700;font-size:14px;color:#f4f1ecb0;min-height:36px}.ftabs button.on{background:var(--p);color:var(--a)}
.fscroll{position:absolute;inset:0;overflow-y:auto;scroll-snap-type:y mandatory;scrollbar-width:none}
.clip{position:relative;height:100%;scroll-snap-align:start;overflow:hidden}
.clip.intro{display:flex;align-items:flex-end;background:radial-gradient(80% 50% at 80% 10%,#ff2e6355,transparent),radial-gradient(70% 50% at 0 90%,#d9b26f44,transparent),#0a0a0d}
.ci2{display:flex;flex-direction:column;gap:12px;padding:24px 22px 40px}.ci2 h2{font-size:34px;line-height:1.05}.ci2 p{margin:0;color:#f4f1ecd0}
.cbg{position:absolute;inset:-4%;background-size:cover;background-position:center;animation:kb3 9s ease-in-out infinite alternate}
@keyframes kb3{from{transform:scale(1)}to{transform:scale(1.14) translate(-3%,2%)}}
.cshade{position:absolute;inset:0;background:linear-gradient(transparent 50%,#000d)}
.cprog{position:absolute;left:12px;right:12px;bottom:10px;height:3px;border-radius:9px;background:#ffffff33;overflow:hidden}.cprog i{display:block;height:100%;width:100%;background:var(--p);transform-origin:left;animation:prog 9s linear infinite}
@keyframes prog{from{transform:scaleX(0)}to{transform:scaleX(1)}}
.cside{position:absolute;right:10px;bottom:90px;display:flex;flex-direction:column;gap:14px;align-items:center;z-index:2}
.cside button{display:flex;flex-direction:column;align-items:center;gap:2px;min-width:52px}.cside span{font-size:28px;filter:drop-shadow(0 2px 6px #000)}.cside small{font-size:12px;font-weight:700;text-shadow:0 1px 4px #000}
.cside button.liked span{animation:pop .35s}@keyframes pop{50%{transform:scale(1.4)}}
.cav{width:50px!important;height:50px;border-radius:50%;border:2px solid #fff;position:relative}.cav b{position:absolute;bottom:-9px;left:50%;transform:translateX(-50%);width:20px;height:20px;border-radius:50%;background:var(--ru);color:#fff;font-size:14px;display:grid;place-items:center}
.cinfo{position:absolute;left:14px;right:80px;bottom:26px;z-index:2;text-shadow:0 1px 6px #000}.cinfo p{margin:4px 0 8px;font-size:15px}
.cai{display:inline-block;font-size:12px;background:#16161ccc;padding:5px 10px;border-radius:99px;text-shadow:none}
.mth{width:56px;height:72px;border-radius:10px;background-size:cover;background-position:center;flex:none}
nav.tabs .home.press{transform:scale(.88);transition:transform .5s}
@media(prefers-reduced-motion:reduce){.cbg,.cprog i{animation:none}}
.portal{position:absolute;z-index:37;width:66px;height:66px;margin:-33px 0 0 -33px;border-radius:50%;pointer-events:none;background:radial-gradient(circle at 35% 30%,#3a5a7a,#0e1a2a 70%);box-shadow:0 0 0 4px #ff2e63,0 0 40px #ff2e63,0 0 80px #6fd3ff;animation:portal .9s cubic-bezier(.7,0,.3,1) forwards;overflow:hidden}
.portal .pg{position:absolute;inset:-50%;background:repeating-linear-gradient(0deg,#6fd3ff55 0 1px,transparent 1px 8px),repeating-linear-gradient(90deg,#ff2e6344 0 1px,transparent 1px 8px);animation:spin 1.2s linear infinite}
@keyframes portal{0%{transform:scale(1)}35%{transform:scale(1.4);filter:hue-rotate(0)}100%{transform:scale(28);filter:hue-rotate(90deg) brightness(1.4)}}
#feed.fin{animation:fin .7s ease-out}@keyframes fin{from{opacity:0;transform:scale(1.15);filter:blur(8px)}to{opacity:1;transform:none;filter:none}}
.cdur{position:absolute;top:64px;left:12px;z-index:2;background:#0008;padding:4px 9px;border-radius:99px;font-size:12px;font-weight:700}
.cmute{position:absolute;top:60px;right:12px;z-index:2;width:36px;height:36px;border-radius:50%;background:#0008;font-size:16px}
.anon{filter:blur(5px) saturate(.6)}
nav.tabs .me3.anon{filter:blur(3px)}
/* ========== B25. Ekran startowy: ruch skrzydła, jachtu i auta ========== */
#splash .stop{pointer-events:none}#splash .stop *{pointer-events:none}
#splash>.scene2{cursor:pointer}
.b1{animation:wingfly 16s ease-in-out infinite!important;transform-origin:80% 40%}
@keyframes wingfly{0%,100%{transform:scale(1.05) translateY(0) rotate(0)}50%{transform:scale(1.07) translateY(-3px) rotate(-.35deg)}}
.b2{animation:yacht 11s ease-in-out infinite!important;transform-origin:50% 70%}
@keyframes yacht{0%,100%{transform:scale(1.05) translateY(0) rotate(0)}25%{transform:scale(1.055) translateY(1.5px) rotate(.25deg)}75%{transform:scale(1.055) translateY(-1.5px) rotate(-.25deg)}}
.b3{animation:carrun 14s ease-in-out infinite!important}
@keyframes carrun{0%,100%{transform:scale(1.02) translateX(0)}50%{transform:scale(1.05) translateX(-4px)}}
.clouds{position:absolute;left:0;right:0;top:0;height:calc((100cqh - 215px)*.45);pointer-events:none;background:radial-gradient(40% 30% at 20% 40%,#ffffff55,transparent 70%),radial-gradient(30% 20% at 70% 70%,#ffffff40,transparent 70%),radial-gradient(35% 25% at 120% 30%,#ffffff45,transparent 70%);background-size:200% 100%;animation:cloudsrun 60s linear infinite;opacity:.7;filter:blur(6px);mix-blend-mode:screen}
@keyframes cloudsrun{from{background-position:0 0}to{background-position:-200% 0}}
.waves{position:absolute;left:0;right:0;top:calc((100cqh - 215px)*.52);height:calc((100cqh - 215px)*.2);pointer-events:none;background:repeating-linear-gradient(170deg,transparent 0 14px,#ffffff16 14px 16px,transparent 16px 30px);background-size:200% 100%;animation:wav 18s linear infinite;mix-blend-mode:overlay;-webkit-mask-image:linear-gradient(transparent,#000 30%,#000 70%,transparent);mask-image:linear-gradient(transparent,#000 30%,#000 70%,transparent)}
@keyframes wav{from{background-position:0 0}to{background-position:-200% 0}}
.speed{position:absolute;left:0;right:0;top:calc(100cqh - 215px - 60cqw);bottom:0;pointer-events:none;background:repeating-linear-gradient(90deg,transparent 0 60px,#ffffff30 60px 61px,transparent 61px 140px),repeating-linear-gradient(90deg,transparent 0 90px,#ffd08a28 90px 92px,transparent 92px 220px);background-size:600px 100%,900px 100%;animation:speedrun 5s linear infinite;opacity:.35;-webkit-mask-image:linear-gradient(transparent 20%,#000 55%);mask-image:linear-gradient(transparent 20%,#000 55%);mix-blend-mode:screen}
@keyframes speedrun{from{background-position:0 0,0 0}to{background-position:600px 0,900px 0}}
.cta{background:linear-gradient(100deg,#D9B26F,#f3d9a4,#e9a56a,#f3d9a4,#D9B26F) !important;background-size:300% 100%!important;animation:ctaflow 10s linear infinite,ctaglow 6s ease-in-out infinite;position:relative;overflow:hidden;color:#0a0a0d!important}
.cta::after{content:'';position:absolute;top:-50%;bottom:-50%;width:40px;left:-60px;background:linear-gradient(90deg,transparent,#ffffff4d,transparent);transform:rotate(20deg);animation:ctashine 7s ease-in-out infinite}
@keyframes ctaflow{to{background-position:300% 0}}
@keyframes ctaglow{0%,100%{box-shadow:0 0 14px #d9b26f44}50%{box-shadow:0 0 26px #e9a56a66}}
@keyframes ctashine{0%{left:-60px}40%,100%{left:110%}}
.age{background:#0a0a0d55!important}
#login{background:#0a0a0d44!important}
@media(prefers-reduced-motion:reduce){.b1,.b2,.b3,.clouds,.waves,.speed,.cta,.cta::after{animation:none!important}}
/* ========== B26. Klasy kursów, przejazd, oceny, story, preferencje ========== */
#city,#cityLive{position:absolute;inset:0;width:100%;height:100%;display:block}#cityLive{pointer-events:none}
.pin .em{color:var(--p)}
.cls{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:12px 14px;border-radius:16px;background:var(--g);border:2px solid var(--d);margin-bottom:8px;min-height:64px}
.cls.on{border-color:var(--c);background:color-mix(in srgb,var(--c) 10%,var(--g))}
.cls .ci{width:44px;height:44px;border-radius:12px;display:grid;place-items:center;flex:none;font:700 11px Unbounded}
.cls small{display:block;color:var(--s);font-size:13px}
.cls .cp{margin-left:auto;text-align:right;font:700 16px Unbounded;flex:none}
.cls .cp small{font:500 12px Inter}
.tog{display:flex;align-items:center;gap:12px;padding:12px 14px;border-radius:14px;background:var(--g);border:1px solid var(--d);margin-bottom:8px;cursor:pointer;min-height:52px}
.tog input{width:22px;height:22px;flex:none;accent-color:var(--ch)}
.lines div{display:flex;justify-content:space-between;font-size:14px;color:var(--s);padding:3px 0}
.lines div.t{color:var(--p);font-weight:700;border-top:1px solid var(--d);margin-top:6px;padding-top:8px}
.lock{display:inline-flex;gap:6px;align-items:center;font-size:12px;font-weight:700;color:var(--ok);background:#3ddc9718;padding:4px 10px;border-radius:99px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.grid2 button{background:var(--g);border:1px solid var(--d);border-radius:14px;padding:12px;font-weight:600;font-size:14px;min-height:52px;text-align:left}
.pinbox{display:flex;gap:6px}.pinbox b{font:700 26px Unbounded;background:var(--d);border-radius:10px;width:44px;height:52px;display:grid;place-items:center;color:var(--ch)}
.qr{display:flex;gap:6px;overflow-x:auto;padding:8px 14px 0;scrollbar-width:none}
.qr button{flex:none;padding:8px 12px;border-radius:99px;background:var(--g);border:1px solid var(--d);font-size:13px;min-height:36px}
.prop{align-self:flex-end;max-width:84%;background:var(--g);border:1px solid var(--ru);border-radius:18px;padding:12px 14px}
.prop b{display:block;font-family:Unbounded;font-size:14px}
.rules{display:flex;gap:6px;flex-wrap:wrap;margin:8px 0}
.rules span{font-size:12px;padding:4px 8px;border-radius:8px;background:var(--d);color:var(--s)}
.rules span.no{text-decoration:line-through;opacity:.6}
.ev{display:flex;gap:10px;overflow-x:auto;scroll-snap-type:x mandatory;padding-bottom:6px;scrollbar-width:none}
.ev .card{flex:none;width:78%;scroll-snap-align:start;margin:0}
.stars{display:flex;gap:6px}.stars button{font-size:30px;color:var(--d);min-width:44px;min-height:44px}.stars button.on{color:var(--ch)}
.story{aspect-ratio:9/14;border-radius:22px;padding:22px;display:flex;flex-direction:column;justify-content:space-between;background:radial-gradient(90% 60% at 80% 0,#ff2e6366,transparent),radial-gradient(80% 50% at 0 100%,#d9b26f55,transparent),#0a0a0d;border:1px solid var(--d)}
.story .big{font:700 30px/1.05 Unbounded}
.tl{display:grid;gap:0;margin:8px 0}
.tl div{display:flex;gap:10px;align-items:flex-start;font-size:14px;color:var(--s);padding-bottom:10px;position:relative}
.tl div i{width:12px;height:12px;border-radius:50%;background:var(--d);margin-top:4px;flex:none}
.tl div.done{color:var(--p)}.tl div.done i{background:var(--ok)}
.prefs .seg{grid-template-columns:repeat(3,1fr)}
.prefs .seg button{text-align:center;padding:10px 6px;font-size:14px}
.prefs .seg button.on{border-color:var(--lo);background:#6fd3ff1a}
.thumb{width:100%;max-height:140px;object-fit:cover;border-radius:12px;margin-top:8px;display:none}
.file{display:block;padding:12px;border-radius:12px;border:1px dashed var(--d);color:var(--s);font-size:14px;text-align:center;cursor:pointer;margin-top:8px}
.file input{display:none}
@charset "UTF-8";
/* SPIS TREŚCI (numer = wiersz w tym pliku)
     30  B1. Kolory, podstawy, układ strony i ramka telefonu
     47  B2. Ekrany, górny pasek, dolna nawigacja
     70  B3. Mapa: pinezki, auta, lokale
     93  B4. Menu lokalu i sklep
    108  B5. Dymki wiadomości, poziomy, profil, kluby
    125  B6. Przycisk statusu
    130  B7. Elementy wspólne: karty, przyciski, formularze
    161  B8. Wysuwany arkusz
    178  B9. Czat, powiadomienia, pakiety, SOS
    192  B10. Ekran startowy: podstawy
    204  B11. Ląd / woda / powietrze, oferty, gwiazdy, losowanie
    236  B12. Dolna nawigacja (nowsza wersja), samouczek, kompas
    264  B13. Wideo-rozmowa i drabinka blokad
    292  B14. Ekran startowy: sceny, animacje, przejścia
    361  B15. Garaż: wnętrze, auto, statystyki
    402  B16. Asystent AI: ikona i panel
    416  B17. Garaż: stan auta na żywo
    424  B18. Asystent AI: animacje postaci, oprowadzanie
    434  B19. Team Place'y i wyścigi
    442  B20. Przystań, hangar, nagrody
    448  B21. Eventy: pinezki, mapa stref, zwiastun
    454  B22. Widoczność i strefa prywatności domu
    458  B23. Garaż: oferty, historia, widok wszystkich aut
    477  B24. Flux Clips
    507  B25. Ekran startowy: ruch skrzydła, jachtu i auta
    530  B26. Klasy kursów, przejazd, oceny, story, preferencje
*/
/* ========== B1. Kolory, podstawy, układ strony i ramka telefonu ========== */
:root{color-scheme:dark;--a:#0A0A0D;--g:#16161C;--d:#2A2A33;--p:#F4F1EC;--s:#9A97A3;--m:#9A97A3;--ch:#D9B26F;--ru:#FF2E63;--bu:#FF8A3D;--lo:#6FD3FF;--ok:#3DDC97;--warn:#FFB020}
*{box-sizing:border-box;min-width:0}
body{margin:0;background:var(--a);color:var(--p);font:16px/1.5 Inter,system-ui,sans-serif;overflow-x:clip}
button{font:inherit;color:inherit;cursor:pointer;border:0;background:none}
button:focus-visible,input:focus-visible,select:focus-visible{outline:2px solid var(--lo);outline-offset:2px}
h1,h2,h3{font-family:Unbounded,Inter,sans-serif;font-weight:700;line-height:1.1;margin:0}
.wrap{display:grid;grid-template-columns:minmax(0,1fr) 400px;gap:56px;max-width:1120px;margin:0 auto;padding:40px 24px;align-items:center;min-height:100vh}
.intro h1{font-size:44px;line-height:1.05}
.intro h1 i{font-family:'Playfair Display',serif;font-weight:500;color:var(--ch)}
.intro p{color:var(--s);max-width:60ch}
.legend{display:grid;gap:10px;margin:24px 0}
.legend div{display:flex;gap:12px;align-items:center;background:var(--g);border-radius:14px;padding:12px 14px}
.legend b{font-size:22px}
.note{font-size:13px;color:var(--s)}
.phone{width:400px;height:820px;max-height:calc(100vh - 40px);min-height:640px;background:var(--a);border:10px solid #1d1d24;border-radius:46px;position:relative;overflow:hidden;box-shadow:0 30px 80px #000a,0 0 0 1px #333}
@media(max-width:860px){.wrap{grid-template-columns:1fr;padding:0;gap:0}.intro{order:2;padding:32px 20px}.phone{width:100%;height:100svh;max-height:none;border:0;border-radius:0;box-shadow:none}.intro h1{font-size:32px}}
/* ========== B2. Ekrany, górny pasek, dolna nawigacja ========== */
.scr{position:absolute;inset:0;padding-bottom:104px;display:none;flex-direction:column;overflow-y:auto}
.scr.on{display:flex}
.top{padding:18px 18px 10px;display:flex;align-items:center;justify-content:space-between;gap:10px}
.logo{font-family:Unbounded;font-size:17px;letter-spacing:-.02em}
.logo i{font-family:'Playfair Display',serif;color:var(--ch);font-weight:500}
.pill{display:inline-flex;align-items:center;gap:6px;padding:6px 12px;border-radius:99px;background:var(--g);font-size:13px;font-weight:600}
nav.tabs{position:absolute;left:0;right:0;bottom:0;height:72px;background:#0d0d11ee;border-top:1px solid var(--d);display:grid;grid-template-columns:1fr 110px 1fr;backdrop-filter:blur(8px);z-index:5}
nav.tabs button{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:2px;font-size:11px;color:var(--s);min-height:44px}
nav.tabs button svg{width:22px;height:22px}
nav.tabs button.on{color:var(--p)}
nav.tabs .home{position:relative;top:-26px;width:86px;height:86px;margin:0 auto;border-radius:50%;padding:0;background:radial-gradient(circle at 50% 50%,#0a0a0d 58%,transparent 60%),conic-gradient(from 0deg,#FF2E63,#FF8A3D,#D9B26F,#6FD3FF,#FF2E63);box-shadow:0 0 30px #ff2e6355,0 0 0 6px #0a0a0d;color:var(--p)}
nav.tabs .home .globe{width:66px;height:66px;border-radius:50%;position:relative;overflow:hidden;background:radial-gradient(circle at 35% 30%,#3a5a7a,#0e1a2a 70%);box-shadow:inset -10px -8px 18px #000c,inset 4px 4px 10px #6fd3ff44}
nav.tabs .home .globe svg{position:absolute;top:0;left:0;width:132px;height:66px;animation:roll 12s linear infinite}
nav.tabs .home .hl{display:none}
nav.tabs .home.on .hl{color:var(--p)}
@keyframes roll{to{transform:translateX(-66px)}}
@media(prefers-reduced-motion:reduce){nav.tabs .home .globe svg{animation:none}}
.menu{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.menu button{background:var(--g);border:1px solid var(--d);border-radius:18px;padding:16px;text-align:left;min-height:96px;display:flex;flex-direction:column;justify-content:space-between;gap:8px}
.menu button b{font-family:Unbounded;font-size:14px}.menu button span{color:var(--s);font-size:13px}
.menu button i{font-style:normal;width:36px;height:36px;border-radius:10px;display:grid;place-items:center}
nav.tabs button.on[data-t=rides]{color:var(--lo)}nav.tabs button.on[data-t=meet]{color:var(--ru)}
/* ========== B3. Mapa: pinezki, auta, lokale ========== */
/* mapa */
#map{position:relative;flex:1;overflow:hidden;background:#0c0d12}
#map svg.city{position:absolute;inset:0;width:100%;height:100%}
.mtop{position:absolute;top:0;left:0;right:0;padding:12px 12px 0;z-index:3;display:grid;gap:6px;pointer-events:none}.mtop>*{pointer-events:auto}
.mtop .chips{padding-bottom:4px}.mtop .chip:not(.on),.glass{background:#16161c99;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border-color:#ffffff1f}
.live{flex:none;display:flex;align-items:center;gap:7px;height:40px;padding:0 13px;border-radius:99px;background:#3ddc971f;border:1px solid #3ddc9799;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);color:var(--ok);font:700 15px Unbounded;box-shadow:0 0 18px #3ddc9744}
.live i{width:9px;height:9px;border-radius:50%;background:var(--ok);box-shadow:0 0 0 0 #3ddc97aa;animation:pulse 1.8s infinite}
@keyframes pulse{70%{box-shadow:0 0 0 9px #3ddc9700}100%{box-shadow:0 0 0 0 #3ddc9700}}
@media(prefers-reduced-motion:reduce){.live i{animation:none}}
.chips{display:flex;gap:8px;overflow-x:auto;padding-bottom:12px;scrollbar-width:none}
.chip{flex:none;padding:8px 14px;border-radius:99px;background:var(--g);border:1px solid var(--d);font-size:14px;font-weight:600;min-height:40px}
.chip.on{background:var(--p);color:var(--a);border-color:var(--p)}
.pin{position:absolute;transform:translate(-50%,-100%);z-index:2;transition:left 2.6s linear,top 2.6s linear;display:flex;flex-direction:column;align-items:center}
.pin .av{width:46px;height:46px;border-radius:50%;border:3px solid var(--c);display:grid;place-items:center;font-weight:700;font-size:17px;position:relative;box-shadow:0 0 0 6px color-mix(in srgb,var(--c) 22%,transparent)}
.pin .em{position:absolute;right:-12px;top:-12px;width:28px;height:28px;border-radius:50%;background:var(--g);border:2px solid var(--c);display:grid;place-items:center;font-size:15px}
.pin .tip{width:0;height:0;border:7px solid transparent;border-top-color:var(--c);margin-top:-1px}
.car{position:absolute;transform:translate(-50%,-50%);z-index:1;transition:left 2.6s linear,top 2.6s linear;background:var(--ch);color:var(--a);font:700 11px Unbounded;padding:6px 9px;border-radius:10px;box-shadow:0 0 18px #d9b26f88;min-height:30px}
.ven{position:absolute;transform:translate(-50%,-100%);z-index:3;display:flex;flex-direction:column;align-items:center;gap:2px}
.ven .vi{width:38px;height:38px;border-radius:12px;display:grid;place-items:center;font-size:19px;background:linear-gradient(145deg,#2a2a33,#16161c);border:1.5px solid var(--ch);box-shadow:0 0 16px #d9b26f55;transform:rotate(45deg)}
.ven .vi>span{transform:rotate(-45deg)}
.ven .vr{font:700 10px Inter;color:var(--a);background:var(--ch);border-radius:8px;padding:1px 6px;margin-top:6px;white-space:nowrap;transition:background .4s}
.ven .vr.up{background:var(--ok)}.ven .vr.dn{background:#ff8a3d}
/* ========== B4. Menu lokalu i sklep ========== */
.dish{display:grid;grid-template-columns:1fr auto;gap:4px 10px;align-items:center;padding:11px 0;border-bottom:1px solid var(--d)}
.dish small{color:var(--m);grid-column:1}.dish .pr{font:700 13px Unbounded;color:var(--ch)}
.dish .add{grid-row:1/3;grid-column:2;display:flex;align-items:center;gap:8px}
.dish .add button{width:34px;height:34px;border-radius:50%;background:var(--g);border:1px solid var(--d);font-size:18px}
.rec{display:flex;gap:10px;overflow-x:auto;padding-bottom:6px;margin:8px 0 14px}
.rec>div{min-width:150px;background:var(--g);border:1px solid var(--d);border-radius:16px;padding:12px}
.rec .e{font-size:30px}.rec b{display:block;font-size:13px;margin:6px 0 2px}
.vstars{display:flex;gap:6px;margin:8px 0}.vstars button{font-size:26px;filter:grayscale(1) opacity(.5);min-width:40px;min-height:40px}.vstars button.on{filter:none}
.prod{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;margin-top:10px}
.prod button{text-align:left;background:var(--g);border:1px solid var(--d);border-radius:18px;padding:10px;display:flex;flex-direction:column;gap:4px}
.prod .pv{aspect-ratio:1;border-radius:14px;display:grid;place-items:center;font-size:64px;position:relative;overflow:hidden;background:radial-gradient(circle at 50% 35%,#ffffff14,transparent 60%),linear-gradient(160deg,var(--pc),#0a0a0d)}
.prod .pv:after{content:'FLUX AND STILL';position:absolute;bottom:8px;left:0;right:0;text-align:center;font:700 8px Unbounded;letter-spacing:.25em;color:#ffffff99}
.prod b{font-size:14px}.prod .pr{font:700 13px Unbounded;color:var(--ch)}
.swatch{display:flex;gap:8px;margin:8px 0}.swatch button{width:36px;height:36px;border-radius:50%;border:2px solid var(--d)}.swatch button.on{border-color:var(--ch);box-shadow:0 0 0 2px #0a0a0d inset}
/* ========== B5. Dymki wiadomości, poziomy, profil, kluby ========== */
.msgb{position:absolute;left:-14px;top:-18px;z-index:3;min-width:26px;height:22px;padding:0 6px;border-radius:11px 11px 11px 3px;background:#FF2E63;color:#fff;font:800 11px Inter;display:grid;place-items:center;border:2px solid #0a0a0d;box-shadow:0 4px 12px #ff2e6366}
.msgb:after{content:'';position:absolute;left:3px;bottom:-6px;border:4px solid transparent;border-top-color:#FF2E63;border-left-color:#FF2E63}
.msgb.pop{animation:msgpop .5s cubic-bezier(.3,1.6,.5,1)}
@keyframes msgpop{0%{transform:scale(.4) translateY(6px)}60%{transform:scale(1.18)}100%{transform:none}}
@media(prefers-reduced-motion:reduce){.msgb.pop{animation:none}}
.lvl{position:absolute;left:-6px;bottom:-6px;z-index:2;min-width:22px;height:20px;border-radius:7px;background:linear-gradient(135deg,#D9B26F,#FF8A3D);color:#0a0a0d;font:800 10px Unbounded;display:grid;place-items:center;padding:0 4px;border:2px solid #0a0a0d}
.mph{position:relative;width:96px;height:96px;margin:4px auto 8px;border-radius:50%;border:3px solid var(--c);box-shadow:0 0 0 6px color-mix(in srgb,var(--c) 22%,transparent)}
.mph .lvl{left:-4px;bottom:-2px;height:26px;min-width:30px;font-size:12px;border-radius:9px}
.mtabs{display:grid;grid-template-columns:repeat(3,1fr);gap:4px;background:var(--g);border-radius:14px;padding:4px;margin:12px 0}
.mtabs button{padding:9px 0;border-radius:10px;font-weight:700;font-size:13px;color:var(--m);min-height:40px}.mtabs button.on{background:var(--p);color:var(--a)}
.fr{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:10px 0;border-bottom:1px solid var(--d)}
.fr .av2{width:44px;height:44px;border-radius:50%;position:relative;flex:none}.fr .av2 i{position:absolute;right:0;bottom:0;width:11px;height:11px;border-radius:50%;background:var(--ok);border:2px solid #16161c}
.crest{width:48px;height:54px;flex:none;display:grid;place-items:center;font-size:24px;clip-path:polygon(50% 0,100% 15%,100% 60%,50% 100%,0 60%,0 15%);background:linear-gradient(160deg,var(--cc),#0a0a0d)}
.xpb{height:8px;border-radius:4px;background:var(--d);overflow:hidden;margin:6px 0}.xpb i{display:block;height:100%;background:linear-gradient(90deg,#D9B26F,#FF8A3D)}
.cmsg{max-width:80%;padding:8px 12px;border-radius:14px;background:var(--g);margin:6px 0;font-size:14px}.cmsg small{display:block;color:var(--ch);font-weight:700;font-size:11px}.cmsg.me{margin-left:auto;background:#d9b26f33}
.me .av{background:var(--p);color:var(--a)}
/* ========== B6. Przycisk statusu ========== */
.statusbtn{position:absolute;left:14px;right:14px;bottom:112px;z-index:3;display:flex;align-items:center;gap:12px;background:var(--g);border:1px solid var(--d);border-radius:18px;padding:12px 14px;text-align:left;min-height:64px}
.statusbtn .big{font-size:26px;width:44px;height:44px;border-radius:12px;background:var(--d);display:grid;place-items:center;flex:none}
.statusbtn small{display:block;color:var(--s);font-size:13px}
.statusbtn .go{margin-left:auto;color:var(--ru);font-weight:700;font-size:14px;flex:none}
/* ========== B7. Elementy wspólne: karty, przyciski, formularze ========== */
/* ogólne */
.pad{padding:0 18px 24px}
.card{background:var(--g);border:1px solid var(--d);border-radius:18px;padding:16px;margin-bottom:12px}
.row{display:flex;align-items:center;gap:12px}
.mut{color:var(--s);font-size:14px}
.btn{display:block;width:100%;padding:14px;border-radius:14px;font-weight:700;min-height:48px;text-align:center}
.b-ru{background:var(--ru);color:#fff}.b-ch{background:var(--ch);color:var(--a)}.b-lo{background:var(--lo);color:var(--a)}.b-gh{background:var(--d)}
.seg{display:grid;grid-template-columns:1fr 1fr;gap:8px;margin:10px 0}
.seg button{padding:12px;border-radius:14px;background:var(--g);border:1px solid var(--d);text-align:left;min-height:48px}
.seg button.on{border-color:var(--ch);background:#d9b26f1a}
.seg button b{display:block}
.price{font-family:Unbounded;font-size:34px;color:var(--ch)}
label.f{display:block;font-size:13px;color:var(--s);margin:10px 0 4px}
select,textarea{width:100%;font:15px Inter;color:var(--p);background:var(--g);border:1px solid var(--d);border-radius:12px;padding:12px;min-height:96px;resize:vertical}
.adbg{position:absolute;inset:0;background:radial-gradient(circle at 50% 38%,#ff8a3d55,#0a0a0d 70%),linear-gradient(160deg,#2a1a12,#0a0a0d)}
.adbg .ae{position:absolute;left:50%;top:30%;font-size:120px;transform:translate(-50%,-50%);animation:aeb 3s ease-in-out infinite alternate;filter:drop-shadow(0 10px 30px #ff8a3d88)}
@keyframes aeb{to{transform:translate(-50%,-56%) scale(1.08) rotate(-4deg)}}
.adtag{position:absolute;left:14px;top:62px;z-index:3;background:#ffffffe6;color:#0a0a0d;font:700 11px Inter;border-radius:6px;padding:3px 8px}
.aiprop{display:block;width:100%;text-align:left;background:var(--g);border:1.5px solid var(--d);border-radius:16px;padding:14px;margin-top:10px}
.aiprop.on{border-color:var(--ch);box-shadow:0 0 18px #d9b26f44}
.aiprop .sc{display:flex;gap:6px;margin-top:8px}.aiprop .sc span{flex:1;font-size:11px;color:var(--m);background:var(--a);border-radius:8px;padding:6px}
.need{display:flex;flex-wrap:wrap;gap:6px;margin:8px 0}.need span{font-size:12px;border-radius:8px;padding:4px 8px;background:var(--d);color:var(--m)}.need span.ok{background:#3ddc9722;color:var(--ok)}
.rk{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:12px 0;border-bottom:1px solid var(--d)}.rk .n{font:700 18px Unbounded;width:30px;color:var(--ch)}
input[type=text]{width:100%;font:16px Inter;color:var(--p);background:var(--g);border:1px solid var(--d);border-radius:12px;padding:12px;min-height:48px}
.hero{margin:4px 18px 16px;border-radius:22px;padding:20px;min-height:150px;display:flex;flex-direction:column;justify-content:flex-end;gap:6px}
.hero h2{font-size:24px}
.badge{font-size:12px;font-weight:700;padding:3px 8px;border-radius:99px;background:var(--d);color:var(--p)}
.ok{color:var(--ok)}
.avs{width:52px;height:52px;border-radius:16px;display:grid;place-items:center;font-weight:700;font-size:20px;flex:none}
h3{font-size:16px;margin:18px 0 10px}
/* ========== B8. Wysuwany arkusz ========== */
/* arkusz */
#sheet{position:absolute;inset:0;z-index:50;display:none;background:#000a;align-items:flex-end}
#sheet.on{display:flex}
#sheet .in{width:100%;max-height:88%;overflow-y:auto;background:var(--a);border-top:1px solid var(--d);border-radius:26px 26px 0 0;padding:10px 18px 22px}
#sheet .grab{width:44px;height:5px;border-radius:9px;background:var(--d);margin:0 auto}
#sheet .shd{position:sticky;top:-10px;z-index:2;margin:-10px -18px 10px;padding:12px 18px 8px;background:var(--a);display:flex;align-items:center;justify-content:center;touch-action:none;cursor:grab}
#sheet .x{position:absolute;right:12px;top:6px;width:40px;height:40px;border-radius:50%;background:var(--g);border:1px solid var(--d);font-size:16px;color:var(--p)}
#sheet .in{touch-action:pan-y}
.opt{display:flex;align-items:center;gap:14px;width:100%;text-align:left;padding:14px;border-radius:16px;background:var(--g);border:2px solid transparent;margin-bottom:10px;min-height:64px}
.opt .big{font-size:28px;width:50px;height:50px;border-radius:14px;display:grid;place-items:center;flex:none}
.opt.on{border-color:var(--c)}
.opt small{display:block;color:var(--s);font-size:13px}
.photo{height:230px;border-radius:20px;display:flex;align-items:flex-end;padding:16px;position:relative;font-family:Unbounded;font-size:72px;color:#ffffff30;justify-content:flex-end}
.photo .lab{position:absolute;left:16px;bottom:14px;font:600 22px Unbounded;color:var(--p)}
.photo .lab small{display:block;font:500 13px Inter;color:#f4f1ecc0}
.photo .st{position:absolute;top:14px;left:14px;background:#0a0a0dcc;padding:6px 12px;border-radius:99px;font:600 14px Inter;color:var(--p)}
/* ========== B9. Czat, powiadomienia, pakiety, SOS ========== */
/* czat */
.msgs{flex:1;padding:10px 18px;display:flex;flex-direction:column;gap:8px}
.m{max-width:78%;padding:10px 14px;border-radius:18px;background:var(--g);font-size:15px}
.m.me{align-self:flex-end;background:var(--ru);color:#fff}
.m.sys{align-self:center;background:none;color:var(--s);font-size:13px;text-align:center}
.compose{display:flex;gap:8px;padding:10px 14px;border-top:1px solid var(--d);position:sticky;bottom:0;background:var(--a)}
.compose button{flex:none;padding:0 16px;border-radius:12px;background:var(--ru);color:#fff;font-weight:700}
#toast{position:absolute;left:50%;top:18px;transform:translateX(-50%);z-index:60;background:var(--p);color:var(--a);padding:10px 16px;border-radius:12px;font-weight:600;font-size:14px;display:none;width:max-content;max-width:90%}
.plan{border:2px solid var(--d)}
.plan.cur{border-color:var(--ch)}
.plan ul{margin:8px 0 0;padding-left:18px;color:var(--s);font-size:14px}
.sos{background:#ff2e6320;border:2px solid var(--ru);color:var(--ru);font-weight:800}
.bar{height:6px;border-radius:9px;background:var(--d);overflow:hidden}.bar i{display:block;height:100%;background:var(--ok)}
/* ========== B10. Ekran startowy: podstawy ========== */
#splash{position:absolute;inset:0;z-index:30;background:radial-gradient(120% 70% at 80% 10%,#3a1020 0,#0a0a0d 55%),#0a0a0d;display:flex;flex-direction:column;justify-content:flex-end;gap:14px;padding:28px 24px 30px;overflow:hidden}
#splash.off{display:none}
#splash .glow{position:absolute;width:520px;height:520px;right:-220px;top:-160px;border-radius:50%;background:conic-gradient(from 200deg,#FF2E63,#FF8A3D,#D9B26F,#6FD3FF,#FF2E63);filter:blur(70px);opacity:.45;animation:spin 14s linear infinite}
@keyframes spin{to{transform:rotate(1turn)}}
#splash>*{position:relative}
.sl{font-size:52px;line-height:1;letter-spacing:-.03em}.sl i{font-family:'Playfair Display',serif;font-weight:500;color:var(--ch)}
.tag{font-family:'Playfair Display',serif;font-style:italic;font-size:22px;margin:0;color:var(--p)}
.perks{list-style:none;padding:0;margin:4px 0;display:grid;gap:8px}.perks li{background:#16161ccc;border:1px solid var(--d);border-radius:14px;padding:10px 14px;font-size:14px;color:var(--s)}.perks b{color:var(--p);margin-right:6px}
@media(prefers-reduced-motion:reduce){#splash .glow{animation:none}}
@media(prefers-reduced-motion:reduce){.pin,.car{transition:none}}

/* ========== B11. Ląd / woda / powietrze, oferty, gwiazdy, losowanie ========== */
.modes{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;background:var(--g);border:1px solid var(--d);border-radius:16px;padding:5px;margin-bottom:12px}
.modes button{min-height:44px;border-radius:12px;font:700 13px Unbounded;color:var(--s)}
.modes button.on{background:color-mix(in srgb,var(--c) 30%,var(--g));box-shadow:inset 0 0 0 2px var(--c)}
.alt{border-radius:22px;padding:22px 18px;min-height:150px;display:flex;flex-direction:column;justify-content:flex-end;margin-bottom:12px;border:1px solid var(--d)}
.alt h2{font-size:26px}.alt p{margin:6px 0 0;color:#f4f1ecb0;font-size:14px}
.offer{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:14px;border-radius:16px;background:var(--g);border:1px solid var(--d);margin-bottom:8px;min-height:72px}
.offer small{display:block;color:var(--s);font-size:13px;margin-top:2px}
.offer .cp{text-align:right;font:700 15px Unbounded;flex:none}.offer .cp small{font:500 12px Inter}
.draw{display:flex;gap:14px;align-items:center;width:100%;text-align:left;padding:16px;border-radius:20px;margin:4px 0 6px;background:linear-gradient(120deg,#ff8a3d33,#ff2e6322),var(--g);border:1px solid #ff8a3d66;min-height:80px}
.draw .dice{font-size:30px;width:54px;height:54px;border-radius:16px;background:#0a0a0d88;display:grid;place-items:center;flex:none}
.draw small{display:block;color:var(--s);font-size:13px;margin-top:2px}
.star{flex:none;width:62%;height:250px;border-radius:20px;scroll-snap-align:start;display:flex;flex-direction:column;justify-content:space-between;align-items:flex-start;padding:12px;text-align:left;border:1px solid var(--d)}
.star b{display:block;font:700 17px Unbounded}.star small{display:block;color:#f4f1ecc0;font-size:13px}.star .sp{display:inline-block;margin-top:6px;font-weight:700;color:var(--ch)}
.slot{width:180px;height:220px;margin:16px auto;border-radius:24px;padding:4px;background:conic-gradient(from 0deg,#FF2E63,#FF8A3D,#D9B26F,#6FD3FF,#FF2E63)}
.slot .slotimg{width:100%;height:100%;border-radius:20px;background:var(--g)}
.slot.won{box-shadow:0 0 40px #ff8a3d88}
.lk{opacity:.55;border-style:dashed!important}
.cmp{display:grid;gap:0;font-size:13px}
.cmp>div{display:grid;grid-template-columns:minmax(0,1fr) 54px 54px 54px;align-items:center;gap:4px;padding:8px 0;border-bottom:1px solid var(--d)}
.cmp .ch b{text-align:center;font:700 11px Unbounded;padding:6px 0;border-radius:10px}.cmp .ch b small{display:block;font:500 11px Inter;color:var(--s)}
.cmp .ch b.cur{background:var(--ch);color:var(--a)}.cmp .ch b.cur small{color:var(--a)}
.cmp i{font-style:normal;text-align:center;color:var(--d);font-weight:700}.cmp i.y{color:var(--ok)}
.orbs{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:6px 0 4px}
.orb{aspect-ratio:1;border-radius:24px;position:relative;display:grid;place-items:center;background:radial-gradient(circle at 30% 25%,color-mix(in srgb,var(--c) 45%,transparent),#16161ccc 70%);border:1px solid color-mix(in srgb,var(--c) 55%,transparent);box-shadow:0 0 24px color-mix(in srgb,var(--c) 35%,transparent);overflow:hidden;animation:bob 3s ease-in-out var(--d) infinite}
.orb::after{content:'';position:absolute;inset:-40%;background:conic-gradient(from 0deg,transparent 0 70%,color-mix(in srgb,var(--c) 70%,transparent) 80%,transparent 90%);animation:spin 4s linear var(--d) infinite;opacity:.55}
.orb span{position:relative;z-index:1;font-size:34px;filter:drop-shadow(0 4px 10px #000a);transition:transform .25s}
.orb:hover span,.orb:focus-visible span{transform:scale(1.25) rotate(-8deg)}
.orb:active{transform:scale(.92)}
@keyframes bob{50%{transform:translateY(-6px)}}
.modes button span{font-size:22px;display:inline-block;transition:transform .25s}.modes button.on span{transform:scale(1.2);animation:bob 2.4s ease-in-out infinite}
@media(prefers-reduced-motion:reduce){.orb,.orb::after,.modes button.on span{animation:none}}
/* ========== B12. Dolna nawigacja (nowsza wersja), samouczek, kompas ========== */
#s-map{padding-bottom:0}
nav.tabs{background:none!important;border-top:0!important;backdrop-filter:none!important;height:100px!important;pointer-events:none;align-items:center}
nav.tabs button{pointer-events:auto}
nav.tabs .side{width:62px;height:62px;margin:0 auto;border-radius:50%;padding:0;background:#16161c8c;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border:1px solid #ffffff24;box-shadow:0 8px 24px #000a;display:grid;place-items:center;transition:transform .2s,box-shadow .2s}
nav.tabs .side:active{transform:scale(.9)}
nav.tabs .side.on{box-shadow:0 0 0 2px var(--c),0 0 26px color-mix(in srgb,var(--c) 60%,transparent)}
nav.tabs .car3{font-size:30px;filter:drop-shadow(0 3px 6px #000c);transform:scaleX(-1)}
nav.tabs .me3{width:50px;height:50px;border-radius:50%;display:grid;place-items:center;font:700 20px Unbounded;color:var(--a);background:radial-gradient(circle at 35% 30%,#fff,#f4f1ec 40%,#d9b26f);position:relative}
nav.tabs .me3::after{content:'';position:absolute;right:-1px;bottom:1px;width:13px;height:13px;border-radius:50%;background:var(--ok);border:2px solid #0a0a0d}
nav.tabs .home{top:0!important}
#tut{position:absolute;inset:0;z-index:40}
#tut .tmask{position:absolute;inset:0;transition:background .3s}
#tut .tbox{position:absolute;left:16px;right:16px;background:var(--g);border:1px solid #d9b26f66;border-radius:20px;padding:16px;box-shadow:0 20px 50px #000c}
.cmpw{position:relative;width:52px;height:52px}
.compass{width:52px;height:52px;border-radius:50%;padding:6px;background:#16161c99;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px);border:1px solid #ffffff24;box-shadow:0 8px 24px #000a;position:relative;z-index:2}
.compass .rose{width:100%;height:100%;transition:transform .5s cubic-bezier(.3,1.6,.5,1)}
.cmpw.open .rose{transform:rotate(225deg)}
.compass .cf{position:absolute;right:-4px;bottom:-4px;font-size:16px}
.petals{position:absolute;left:0;top:0;width:52px;height:52px}
.petal{position:absolute;left:4px;top:4px;width:44px;height:44px;border-radius:50%;background:#16161ccc;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border:1px solid #ffffff2a;display:grid;place-items:center;opacity:0;pointer-events:none;transform:scale(.3);transition:transform .35s cubic-bezier(.3,1.5,.5,1) calc(var(--i)*40ms),opacity .2s calc(var(--i)*40ms)}
.petal span{font-size:20px}.petal small{position:absolute;top:100%;margin-top:3px;font-size:10px;font-weight:600;color:var(--p);white-space:nowrap;text-shadow:0 1px 4px #000}
.petal.on{border-color:var(--ok);box-shadow:0 0 14px #3ddc9766}
.cmpw.open .petal{opacity:1;pointer-events:auto;transform:rotate(calc(var(--i)*22.5deg)) translateX(74px) rotate(calc(var(--i)*-22.5deg))}
nav.tabs .ring{border:3px solid var(--c)!important;box-shadow:0 0 18px color-mix(in srgb,var(--c) 55%,transparent),0 8px 24px #000a;position:relative}
nav.tabs .ring .bdg{position:absolute;right:-6px;top:-6px;z-index:2;width:24px;height:24px;border-radius:50%;background:var(--c);color:var(--a);font:800 15px Inter;display:grid;place-items:center;border:2px solid #0a0a0d}
nav.tabs .me3::after{display:none}
@media(prefers-reduced-motion:reduce){.petal,.compass .rose{transition:none}}
/* ========== B13. Wideo-rozmowa i drabinka blokad ========== */
#vc{position:absolute;inset:0;z-index:35;background:#000;overflow:hidden}
.vcin{position:absolute;inset:0;padding:60px 24px 30px;display:flex;flex-direction:column;justify-content:center;background:radial-gradient(90% 60% at 50% 0,#ff2e6344,#0a0a0d 70%)}
.vrules{display:grid;gap:8px;margin:14px 0 18px}.vrules span{background:var(--g);border:1px solid var(--d);border-radius:12px;padding:10px 12px;font-size:14px}
.vx{position:absolute;right:14px;top:14px;width:42px;height:42px;border-radius:50%;background:#16161c99;border:1px solid #ffffff2a;backdrop-filter:blur(10px);font-size:16px;z-index:3}
.vcwait{position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;background:#0a0a0d}
.radar{width:120px;height:120px;border-radius:50%;margin-bottom:18px;background:radial-gradient(circle,#ff2e63 0 8px,transparent 9px);box-shadow:0 0 0 0 #ff2e6388;animation:radar 1.4s infinite}
@keyframes radar{to{box-shadow:0 0 0 60px #ff2e6300}}
.vremote{position:absolute;inset:0;background-size:cover;background-position:center 25%;animation:kb 12s ease-in-out infinite alternate;touch-action:pan-y}
@keyframes kb{from{transform:scale(1.05)}to{transform:scale(1.15) translate(-2%,1%)}}
.vshade{position:absolute;inset:0;background:linear-gradient(#000a,transparent 25%,transparent 65%,#000c);pointer-events:none}
.vtop{position:absolute;top:14px;left:14px;right:64px;display:flex;gap:8px;align-items:center;z-index:2;flex-wrap:wrap}
.vtop .vx{top:0;right:-50px}
.vrec{display:flex;align-items:center;gap:6px;background:#0008;padding:6px 10px;border-radius:99px;font-size:13px}.vrec i{width:8px;height:8px;border-radius:50%;background:var(--ok);animation:pulse 1.8s infinite}
.vself{position:absolute;right:14px;top:70px;width:96px;height:132px;border-radius:16px;border:2px solid #ffffff55;z-index:2;display:grid;place-items:center;font-size:12px;box-shadow:0 8px 24px #000a}
.vself.off{background:#16161c!important;color:var(--s)!important}
.vbub{position:absolute;left:16px;bottom:120px;max-width:70%;background:#16161ccc;backdrop-filter:blur(10px);padding:10px 14px;border-radius:18px 18px 18px 4px;opacity:0;transform:translateY(10px);transition:.3s;z-index:2}
.vbub.on{opacity:1;transform:none}
.vbar{position:absolute;left:0;right:0;bottom:24px;display:flex;justify-content:center;gap:10px;z-index:2;padding:0 12px}
.vbar button{width:54px;height:54px;border-radius:50%;background:#16161ccc;backdrop-filter:blur(10px);border:1px solid #ffffff2a;font-size:22px}
.vbar button.off{background:#ff2e6355}
.vbar .next{width:auto;padding:0 18px;border-radius:99px;background:var(--ru);color:#fff;font:700 15px Inter;border:0}
.livedot{width:10px;height:10px;border-radius:50%;background:var(--ok);animation:pulse 1.8s infinite;flex:none}
@media(prefers-reduced-motion:reduce){.vremote,.radar{animation:none}}
.ladder{display:grid;grid-template-columns:repeat(5,1fr);gap:6px;margin:14px 0}
.ladder div{background:var(--g);border:1px solid var(--d);border-radius:12px;padding:10px 4px;text-align:center;display:grid;gap:4px}
.ladder b{font:700 13px Unbounded;color:var(--s)}.ladder span{font-size:12px;font-weight:600}
.ladder div.hit{border-color:var(--warn);background:#ffb0201a}.ladder div.perm span{color:var(--ru)}
/* ========== B14. Ekran startowy: sceny, animacje, przejścia ========== */
#splash{justify-content:space-between!important;background:#0a0a0d!important;padding:34px 22px 26px!important}
:root{--bgAir:url(data:image/...(zdjęcie usunięte dla czytelności));--bgSea:url(data:image/...(zdjęcie usunięte dla czytelności));--bgLand:url(data:image/...(zdjęcie usunięte dla czytelności))}
#splash{container-type:size}
#splash>.scene2{position:absolute;inset:0;overflow:hidden;background:#0a0a0d}
.corner{margin:10px 0 0;font:600 13px Inter;letter-spacing:.08em;color:#f4f1ecd9;text-shadow:0 1px 8px #000;display:inline-flex;align-items:center;gap:8px}.corner:before{content:"";width:22px;height:1px;background:#d9b26f}
.grade{position:absolute;inset:0;pointer-events:none;background:linear-gradient(180deg,#ffb27a2e 0,transparent 38%,transparent 62%,#ff9a5a26 100%),radial-gradient(120% 80% at 50% 45%,transparent 55%,#05050a99 100%);mix-blend-mode:soft-light}
.grain{position:absolute;inset:-20%;pointer-events:none;opacity:.07;background-image:url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 .5 0 0 0 0 .5 0 0 0 0 .5 0 0 0 .9 0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");animation:grain 1.2s steps(4) infinite;mix-blend-mode:overlay}
@keyframes grain{25%{transform:translate(-3%,2%)}50%{transform:translate(2%,-3%)}75%{transform:translate(-1%,3%)}}
#splash .b1{translate:calc(var(--tx,0)*-16px) calc(var(--ty,0)*-10px)}#splash .b2{translate:calc(var(--tx,0)*-9px) calc(var(--ty,0)*-6px)}#splash .b3{translate:calc(var(--tx,0)*-4px) calc(var(--ty,0)*-3px)}#splash .clouds{translate:calc(var(--tx,0)*-22px) calc(var(--ty,0)*-12px)}
#splash .stop{translate:calc(var(--tx,0)*6px) calc(var(--ty,0)*4px);transition:translate .2s}
@media(prefers-reduced-motion:reduce){.grain{animation:none}#splash .b1,#splash .b2,#splash .b3,#splash .clouds,#splash .stop{translate:none}}

.band{position:absolute;left:0;right:0;background-size:cover;background-repeat:no-repeat;animation:kb2 20s ease-in-out infinite alternate;will-change:transform}
.b1{top:0;height:calc((100cqh - 215px)*.5);background-image:var(--bgAir);background-position:center 45%;-webkit-mask-image:linear-gradient(#000 72%,transparent);mask-image:linear-gradient(#000 72%,transparent)}
.b2{top:calc((100cqh - 215px)*.3);height:calc((100cqh - 215px)*.42);background-image:var(--bgSea);background-position:center 62%;filter:brightness(.82) saturate(.9) sepia(.12);-webkit-mask-image:linear-gradient(transparent,#000 28%,#000 72%,transparent);mask-image:linear-gradient(transparent,#000 28%,#000 72%,transparent);animation-duration:26s;animation-direction:alternate-reverse}
.b3::before{content:'';position:absolute;left:0;right:0;top:calc(125cqw - 30px);bottom:0;background:var(--bgLand) center bottom/100% calc(125cqw*3) no-repeat;filter:blur(1.2px);-webkit-mask-image:linear-gradient(transparent,#000 30px);mask-image:linear-gradient(transparent,#000 30px)}
.b3{top:calc(100cqh - 215px - 100cqw);bottom:0;background-size:100% auto!important;background-repeat:no-repeat!important;background-image:var(--bgLand);background-position:center top;filter:brightness(.9) contrast(1.05);-webkit-mask-image:linear-gradient(transparent 30%,#000 46%);mask-image:linear-gradient(transparent 30%,#000 46%);animation-duration:22s;transform-origin:50% 75%}
#splash>.scene2::after{content:'';position:absolute;left:0;right:0;bottom:0;height:160px;background:linear-gradient(#0a0a0d00,#0a0a0d40)}
@keyframes kb2{from{transform:scale(1.02)}to{transform:scale(1.1) translateX(-2%)}}
.glare{position:absolute;inset:0;background:linear-gradient(#0a0a0dd9,#0a0a0d55 22%,transparent 36%),linear-gradient(115deg,transparent 40%,#ffd08a22 50%,transparent 60%);background-size:100% 100%,300% 100%;animation:glare 9s ease-in-out infinite}
@keyframes glare{0%,60%{background-position:0 0,120% 0}100%{background-position:0 0,-120% 0}}
@media(prefers-reduced-motion:reduce){.band,.glare{animation:none}}

#splash .stop,#splash .sbot{position:relative;display:flex;flex-direction:column;gap:10px}
#splash .stop{text-shadow:0 2px 18px #000a}
#splash .sbot{gap:10px;padding-top:10px}
#splash .sbot .orb{background:radial-gradient(circle at 30% 25%,color-mix(in srgb,var(--c) 45%,transparent),#16161ccc 70%);backdrop-filter:blur(8px)}
.scene .cl{animation:drift 40s linear infinite}.scene .c2{animation-duration:55s;animation-direction:reverse}.scene .c3{animation-duration:70s}
@keyframes drift{0%{transform:translateX(-30px)}50%{transform:translateX(30px)}100%{transform:translateX(-30px)}}
.scene .plane{animation:fly 16s linear infinite;animation-delay:1s}
@keyframes fly{0%{transform:translate(-80px,120px) rotate(-4deg)}35%{transform:translate(480px,80px) rotate(-4deg)}100%{transform:translate(480px,80px)}}
.scene .blink{animation:blk 1s steps(2) infinite}@keyframes blk{50%{opacity:0}}
.scene .boat{animation:sail 30s ease-in-out infinite alternate}@keyframes sail{from{transform:translate(70px,404px)}to{transform:translate(330px,412px)}}
.scene .bob{animation:bob2 3s ease-in-out infinite}@keyframes bob2{50%{transform:translateY(2px) rotate(1.5deg)}}
.scene .sh{animation:shim 3s ease-in-out infinite}.scene .s2{animation-delay:1s}.scene .s3{animation-delay:2s}@keyframes shim{50%{opacity:.08}}
.scene .wv{animation:shim 4s ease-in-out infinite}
.scene .palm{animation:sway 5s ease-in-out infinite}@keyframes sway{50%{transform:rotate(2.5deg)}}
@media(prefers-reduced-motion:reduce){.scene *{animation:none!important}}
#splash>.hots{position:absolute;inset:0;pointer-events:none;z-index:2}
.hot{position:absolute;width:62px;height:62px;border-radius:50%;pointer-events:auto;background:color-mix(in srgb,var(--c) 18%,#0a0a0d55);backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border:1.5px solid color-mix(in srgb,var(--c) 70%,transparent);display:grid;place-items:center;animation:bob 3s ease-in-out var(--d) infinite}
.hot::before,.hot::after{content:'';position:absolute;inset:-2px;border-radius:50%;border:2px solid var(--c);opacity:0;animation:ping 2.4s ease-out var(--d) infinite}
.hot::after{animation-delay:calc(var(--d) + 1.2s)}
@keyframes ping{0%{transform:scale(1);opacity:.7}100%{transform:scale(1.9);opacity:0}}
.hot span{font-size:30px;filter:drop-shadow(0 3px 8px #000b);transition:transform .25s}
.hot:hover span{transform:scale(1.2) rotate(-8deg)}
#splash .sbot{position:relative;z-index:3}
.cta{display:flex;flex-direction:column;gap:2px;padding:12px 14px!important;box-shadow:0 10px 30px #d9b26f55}
.cta b{font:700 17px Unbounded}.cta small{font-weight:500;font-size:12px;opacity:.8}
#login{background:#0a0a0d66!important;backdrop-filter:blur(8px);color:var(--p)!important;border:1px solid #ffffff22}
.age{display:flex;gap:10px;align-items:center;margin:0;padding:10px 12px;border-radius:14px;background:#0a0a0d99;backdrop-filter:blur(10px);-webkit-backdrop-filter:blur(10px);border:1px solid #ffffff22;font-size:13px;line-height:1.35}
.age b{flex:none;width:40px;height:40px;border-radius:50%;display:grid;place-items:center;background:var(--ru);color:#fff;font:800 13px Unbounded}
#fx{position:absolute;inset:0;pointer-events:none;z-index:5}
#splash.go-air .b1{animation:wing 1.3s cubic-bezier(.5,0,.3,1) forwards;z-index:4}
@keyframes wing{0%{transform:scale(1.05)}40%{transform:scale(1.8) translate(10%,8%) rotate(-6deg)}100%{transform:scale(3) translate(-60%,30%) rotate(-14deg);opacity:0}}
#splash.go-air #fx{animation:cloudfx 1.3s ease-in forwards;background:radial-gradient(circle at 70% 40%,#fff,#f4f1ecdd 30%,transparent 70%)}
@keyframes cloudfx{0%{opacity:0}60%{opacity:.95}100%{opacity:1;background-color:#f4f1ec}}
#splash.go-water .b2{animation:board 1.3s cubic-bezier(.5,0,.3,1) forwards;z-index:4;-webkit-mask-image:none;mask-image:none}
@keyframes board{to{transform:scale(2.6) translateY(-6%);filter:brightness(1.1)}}
#splash.go-water #fx{animation:tide 1.3s ease-in forwards;background:linear-gradient(transparent 0,#6fd3ffaa 8%,#12324a 30%,#06131f);background-size:100% 300%;background-position:0 -100%}
@keyframes tide{0%{background-position:0 -200%}100%{background-position:0 100%}}
#splash.go-land .b3{animation:drive 1.2s cubic-bezier(.6,0,.4,1) forwards;z-index:4}
@keyframes drive{30%{transform:scale(1.05) translateX(-3%)}100%{transform:scale(1.4) translate(70%,-4%);filter:blur(6px) brightness(1.2);opacity:0}}
#splash.go-land #fx{animation:streak 1.2s ease-in forwards;background:repeating-linear-gradient(90deg,transparent 0 40px,#ffd08a33 40px 46px)}
@keyframes streak{0%{opacity:0;background-position:0 0}100%{opacity:1;background-position:-600px 0;background-color:#0a0a0d}}
#splash.go-meet .scene2{animation:zoomout 1s ease-in forwards}
@keyframes zoomout{to{transform:scale(1.3);opacity:0}}
#splash[class*=go-] .stop,#splash[class*=go-] .sbot,#splash[class*=go-] .hots{transition:opacity .3s;opacity:0}
@media(prefers-reduced-motion:reduce){.hot,.hot::before,.hot::after{animation:none}}
/* ========== B15. Garaż: wnętrze, auto, statystyki ========== */
#feed{position:absolute;inset:0;z-index:36;background:#000}
#garage{position:absolute;inset:0;z-index:36;overflow:hidden;background:radial-gradient(120% 60% at 50% 62%,#1b1d26 0,#0b0c10 60%,#050507 100%);color:var(--p);touch-action:pan-y}
.gceil{position:absolute;left:0;right:0;top:0;height:22%;background:linear-gradient(#08090c,#12131a);border-bottom:1px solid #ffffff0d}
.glamp{position:absolute;top:12%;height:6px;width:30%;border-radius:4px;background:#e9f3ff;box-shadow:0 0 18px #cfe6ff,0 18px 60px 10px #9cc8ff33;opacity:.08;transition:opacity .25s}
#garage.lit .glamp{opacity:1}#garage.lit .glamp:nth-child(2){transition-delay:.25s}#garage.lit .glamp:nth-child(3){transition-delay:.5s}
.gwall{position:absolute;left:0;right:0;top:22%;height:38%;background:repeating-linear-gradient(90deg,#ffffff05 0 1px,transparent 1px 25%),linear-gradient(#14151c,#0e0f14)}
.gwall i{position:absolute;bottom:0;width:14%;height:100%;background:linear-gradient(90deg,#1a1b22,#24252e 40%,#16171d);box-shadow:0 0 30px #000}
.gwall b{position:absolute;right:8%;top:26%;font:700 11px Unbounded;color:#d9b26f;letter-spacing:.2em;border:1px solid #d9b26f66;border-radius:6px;padding:4px 8px}
.gfloor{position:absolute;left:0;right:0;bottom:0;height:40%;background:linear-gradient(#181920,#0c0d11);perspective:400px;overflow:hidden}
.gfloor:before{content:'';position:absolute;left:-20%;right:-20%;top:0;bottom:-40%;transform:rotateX(62deg);transform-origin:50% 0;background:repeating-linear-gradient(90deg,transparent 0 23%,#d9b26f55 23% 23.6%,transparent 23.6% 50%)}
.gspot{position:absolute;left:50%;top:44%;width:120%;height:46%;transform:translate(-50%,-30%);background:radial-gradient(closest-side,#9cc8ff26,transparent);opacity:0;transition:opacity 1s .6s}
#garage.lit .gspot{opacity:1}
.gstage{position:absolute;left:0;right:0;top:43%;height:32%;perspective:1100px;cursor:grab}
.gcar{position:absolute;left:50%;top:50%;width:118%;transform:translate(-50%,-50%) rotateY(var(--ry,0deg)) scaleX(var(--sx,1));transform-style:preserve-3d;transition:transform .08s linear}
.gcar img{display:block;width:100%;-webkit-mask-image:radial-gradient(60% 58% at 50% 54%,#000 62%,transparent 100%);mask-image:radial-gradient(60% 58% at 50% 54%,#000 62%,transparent 100%)}
.gcar .refl{position:absolute;left:0;right:0;top:92%;transform:scaleY(-1);opacity:.16;filter:blur(2px);-webkit-mask-image:linear-gradient(transparent 55%,#000);mask-image:linear-gradient(transparent 55%,#000)}
.gcar .ph{display:grid;place-items:center;height:180px;font-size:110px;filter:drop-shadow(0 20px 30px #000)}
.ghint{position:absolute;left:0;right:0;top:77%;text-align:center;font-size:12px;color:var(--m);letter-spacing:.06em}
.ginfo{position:absolute;left:16px;top:52px;right:16px;z-index:3;pointer-events:none}
.ginfo h2{font:700 19px Unbounded;margin:0;line-height:1.15;text-shadow:0 2px 10px #000}
.gcls{display:inline-flex;align-items:center;gap:6px;margin:6px 0 8px;font-size:11px;font-weight:700;color:var(--a);background:var(--ch);border-radius:8px;padding:3px 8px}
.gstats{display:grid;gap:5px;width:62%}
.gst{display:grid;grid-template-columns:1fr auto;gap:2px 8px;font-size:11px}.gst b{font:700 11px Inter;color:var(--p)}.gst span{color:var(--m)}
.gst i{grid-column:1/3;height:4px;border-radius:3px;background:#ffffff14;overflow:hidden}.gst i u{display:block;height:100%;width:0;border-radius:3px;background:linear-gradient(90deg,#6FD3FF,#D9B26F,#FF2E63);transition:width 1.2s cubic-bezier(.2,.8,.2,1)}
.gval{margin-top:8px;font-size:12px;color:var(--m)}.gval b{color:var(--ch);font:700 14px Unbounded}
.gbar{position:absolute;left:14px;right:14px;bottom:22px;z-index:3;display:grid;grid-template-columns:1fr 1fr;gap:10px}
.gdots{position:absolute;left:0;right:0;bottom:84px;display:flex;justify-content:center;gap:8px;z-index:3}
.gdots button{width:9px;height:9px;border-radius:50%;background:#ffffff30;min-height:0;padding:0}.gdots button.on{background:var(--ch);width:22px;border-radius:5px}
.gdoor{position:absolute;inset:0;z-index:5;background:repeating-linear-gradient(#2a2c34 0 26px,#1a1b21 26px 28px,#23252c 28px 52px,#101115 52px 54px);box-shadow:inset 0 -30px 60px #000;transform:translateY(0);transition:transform 1.7s cubic-bezier(.65,0,.25,1) .35s}
.gdoor:after{content:'';position:absolute;left:44%;right:44%;bottom:8%;height:10px;border-radius:5px;background:#3a3c45;box-shadow:inset 0 2px 3px #0008}
.gdoor .gled{position:absolute;left:50%;top:-6px;width:60px;height:6px;transform:translateX(-50%);border-radius:3px;background:#ffb020;box-shadow:0 0 14px #ffb020;animation:gled .6s steps(2) 3}
@keyframes gled{50%{opacity:.2}}
#garage.open .gdoor{transform:translateY(-104%)}
#garage .gcar{opacity:0;transform:translate(-50%,-46%) scale(1.12)}
#garage.open .gcar{opacity:1;transform:translate(-50%,-50%) rotateY(var(--ry,0deg)) scaleX(var(--sx,1));transition:opacity 1.2s .9s,transform 1.6s cubic-bezier(.2,.8,.2,1) .8s}
#garage.ready .gcar{transition:transform .08s linear}
.gx{position:absolute;right:12px;top:10px;z-index:6}
.ghist{position:absolute;right:60px;top:10px;z-index:6;width:40px;height:40px;border-radius:12px;background:#16161c99;border:1px solid #d9b26f88;display:grid;place-items:center;font-size:20px;backdrop-filter:blur(8px)}
.ghist b{position:absolute;right:-5px;bottom:-5px;width:16px;height:16px;border-radius:50%;background:var(--ok);color:#0a0a0d;font-size:10px;display:grid;place-items:center;border:2px solid #0a0a0d}
.glist{display:inline-block;margin-top:8px;padding:5px 10px;border-radius:10px;background:#d9b26f26;border:1px solid #d9b26f66;color:#f4f1ec;font-size:12px;font-weight:700}
/* ========== B16. Asystent AI: ikona i panel ========== */
.asst{position:absolute;right:14px;top:78px;z-index:34;width:54px;height:54px;border-radius:50%;padding:3px;background:conic-gradient(from 200deg,#d9b26f,#ff8a3d,#ff2e63,#6fd3ff,#d9b26f);box-shadow:0 8px 26px #000b,0 0 0 1px #0008;animation:asIdle 5s ease-in-out infinite}
.asst .asImg{display:block;width:100%;height:100%;border-radius:50%;background:#16161c center/cover;border:2px solid #0a0a0d}
.asst .asW{position:absolute;left:-8px;bottom:-2px;display:none;gap:2px;align-items:flex-end;height:14px;padding:2px 4px;border-radius:8px;background:#0a0a0dcc}
.asst .asW b{width:3px;height:4px;border-radius:2px;background:#3ddc97;animation:asBar .5s ease-in-out infinite alternate}.asst .asW b:nth-child(2){animation-delay:.15s}.asst .asW b:nth-child(3){animation-delay:.3s}
.asst.talk{animation:asTalk .22s ease-in-out infinite alternate}.asst.talk .asW{display:flex}.asst.talk::after{content:'';position:absolute;inset:-6px;border-radius:50%;border:2px solid #d9b26f88;animation:asRing 1s ease-out infinite}
@keyframes asIdle{50%{transform:translateY(-3px)}}@keyframes asTalk{from{transform:rotate(-3deg) scale(1)}to{transform:rotate(3deg) scale(1.05)}}@keyframes asBar{to{height:11px}}@keyframes asRing{from{opacity:1;transform:scale(.95)}to{opacity:0;transform:scale(1.25)}}
.asP{position:absolute;right:78px;top:78px;z-index:34;width:min(250px,calc(100% - 96px));padding:12px;border-radius:16px 4px 16px 16px;background:#16161cf2;border:1px solid #d9b26f55;box-shadow:0 14px 40px #000c;backdrop-filter:blur(12px);animation:asIn .3s ease-out}
@keyframes asIn{from{opacity:0;transform:translateX(10px) scale(.96)}}
.asH{display:flex;align-items:center;gap:6px;font-size:12px;color:var(--ch)}.asH b{flex:1}.asH button{width:28px;height:28px;border-radius:8px;font-size:13px;color:var(--m)}
.asP p{margin:6px 0 8px;font-size:14px;line-height:1.4}.asChips{display:flex;flex-wrap:wrap;gap:6px}.asChips button{padding:6px 10px;border-radius:99px;background:#2a2a33;border:1px solid #ffffff1a;font-size:12px;font-weight:600;min-height:30px}
.asF{display:flex;gap:6px;margin-top:10px}.asF input{flex:1;min-width:0;height:36px;padding:0 10px;border-radius:10px;background:#0a0a0d;border:1px solid #2a2a33;color:var(--p);font-size:13px}.asF button{width:36px;height:36px;border-radius:10px;background:#2a2a33}.asF #asGo{background:var(--ch);color:#0a0a0d;font-weight:800}.asF .rec{background:#ff2e63;animation:asTalk .3s infinite alternate}
.asHi{outline:3px solid #d9b26f!important;outline-offset:4px;border-radius:14px;animation:asPulse 1.2s ease-in-out infinite!important}@keyframes asPulse{50%{outline-color:#d9b26f44}}
.asPick{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.asPick button{display:flex;flex-direction:column;align-items:center;gap:4px;padding:10px 6px;border-radius:14px;background:var(--g);border:1px solid var(--d);text-align:center}.asPick button.on{border-color:var(--ch);box-shadow:0 0 0 3px #d9b26f33}.asPick span{width:64px;height:64px;border-radius:50%;background:center/cover}.asPick small{font-size:11px;color:var(--m);line-height:1.25}.asPick em{font-style:normal;font-size:10px;font-weight:800;color:var(--ch);text-transform:uppercase;letter-spacing:.05em}
/* ========== B17. Garaż: stan auta na żywo ========== */
.gwho{display:flex;align-items:center;gap:6px;margin-bottom:6px;font-size:12px;font-weight:700;color:var(--ch)}.gwho span{width:22px;height:22px;border-radius:50%;background-size:cover;background-position:center}
.glive{position:absolute;right:108px;top:10px;z-index:6;width:40px;height:40px;border-radius:12px;background:#16161c99;border:1px solid #6fd3ff88;display:grid;place-items:center;font-size:19px;backdrop-filter:blur(8px)}.glive b{position:absolute;right:-4px;top:-4px;width:12px;height:12px;border-radius:50%;background:var(--ok);border:2px solid #0a0a0d;animation:asPulse 1.4s infinite}
.lvg{display:grid;grid-template-columns:1fr 1fr;gap:8px}.lvt{padding:10px;border-radius:14px;background:var(--g);border:1px solid var(--d);display:flex;flex-direction:column;gap:2px;min-width:0}.lvt.w{grid-column:span 2}.lvt span{font-size:12px;color:var(--m)}.lvt b{font:700 17px Unbounded}.lvt small{font-size:11px;color:var(--m);line-height:1.3}
.lvb{display:block;height:5px;border-radius:3px;background:#2a2a33;margin-top:6px;overflow:hidden}.lvb u{display:block;height:100%;border-radius:3px;transition:width .6s}
.lvtp{display:grid;grid-template-columns:1fr 1fr;gap:4px 40px;margin-top:6px;padding:6px 20px;background:radial-gradient(closest-side,#2a2a33 40%,transparent 41%) center/34px 60px no-repeat}.lvtp b{font-size:15px;text-align:center}
.lvdot{width:9px;height:9px;border-radius:50%;background:var(--ok);box-shadow:0 0 0 0 #3ddc9788;animation:lvP 1.4s infinite}@keyframes lvP{70%{box-shadow:0 0 0 8px #3ddc9700}}
.lvspin{font-size:40px;width:84px;height:84px;margin:0 auto;border-radius:50%;display:grid;place-items:center;border:3px solid #2a2a33;border-top-color:var(--ch);animation:lvR 1s linear infinite}@keyframes lvR{to{transform:rotate(360deg)}}
/* ========== B18. Asystent AI: animacje postaci, oprowadzanie ========== */
.asv{width:100%;height:100%;display:block;border-radius:50%}.asv .hd{animation:avBob 4.5s ease-in-out infinite;transform-origin:50% 95%}
.asv .eye{transform-box:fill-box;transform-origin:center;animation:avBlink 5.5s infinite}.av g.eye:nth-of-type(2){animation-delay:.02s}
@keyframes avBlink{0%,93%,100%{transform:scaleY(1)}96%{transform:scaleY(.08)}}@keyframes avBob{50%{transform:translateY(-1.2px) rotate(-1.5deg)}}
.asv .mo{opacity:0;transform-box:fill-box;transform-origin:center top}.talk .asv .mo{animation:avTalk .15s ease-in-out infinite alternate}.talk .asv .mth{opacity:0}
@keyframes avTalk{from{opacity:1;transform:scaleY(.2)}to{opacity:1;transform:scaleY(1)}}
.talk .asv .hd{animation:avNod .45s ease-in-out infinite alternate}@keyframes avNod{from{transform:rotate(-2.5deg)}to{transform:rotate(2.5deg) translateY(-1px)}}
.asv .earL,.asv .earR{transform-box:fill-box;transform-origin:50% 0}.talk .asv .earL{animation:avEar .28s infinite alternate}.talk .asv .earR{animation:avEar .28s infinite alternate-reverse}@keyframes avEar{to{transform:rotate(9deg)}}
.asPick .asPa{display:block;width:64px;height:64px;border-radius:50%;overflow:hidden}
.asTourOn .asst,.asTourOn .asP{z-index:70}.asTourOn .asP{top:auto;bottom:92px;left:12px;right:12px;width:auto;border-radius:16px}.asCap{display:block;margin-top:6px;font-size:13px;color:var(--p);opacity:.85;line-height:1.4}
/* ========== B19. Team Place'y i wyścigi ========== */
.tpl{position:absolute;transform:translate(-50%,-50%);z-index:3;display:flex;flex-direction:column;align-items:center;gap:2px}.tpl b{font-size:10px;font-weight:800;padding:2px 7px;border-radius:8px;background:#0a0a0dd9;color:var(--p);white-space:nowrap;border:1px solid var(--cc)}
.tph{width:40px;height:44px;display:grid;place-items:center;clip-path:polygon(50% 0,100% 25%,100% 75%,50% 100%,0 75%,0 25%);background:var(--cc);font-size:18px;filter:drop-shadow(0 4px 10px #000a)}.tph>span{width:34px;height:38px;display:grid;place-items:center;clip-path:inherit;background:linear-gradient(145deg,#2a2a33,#0a0a0d)}.tph.big{width:56px;height:62px;font-size:26px}.tph.big>span{width:48px;height:54px}
.tpl.mine .tph{animation:tpG 2.4s ease-in-out infinite}@keyframes tpG{50%{filter:drop-shadow(0 0 12px #d9b26f)}}.tpl small{font-size:9px;font-weight:800;color:#0a0a0d;background:var(--ch);padding:1px 5px;border-radius:6px}
.tpd{display:flex;align-items:center;gap:10px;padding:8px 10px;border-radius:12px;background:var(--g);border:1px solid var(--d);margin-bottom:6px;flex-wrap:wrap}.tpd span{width:22px;height:22px;border-radius:50%;display:grid;place-items:center;background:#2a2a33;font-size:12px;font-weight:800}.tpd b{flex:1;font-size:13px}.tpd small{width:100%;padding-left:32px;font-size:11px;color:var(--m);margin-top:-4px}
.tpPush{position:absolute;left:10px;right:10px;top:10px;z-index:75;padding:12px 14px;border-radius:16px;background:#1a0d12f5;border:1px solid #ff2e63;box-shadow:0 14px 40px #000c,0 0 24px #ff2e6355;animation:asIn .35s ease-out}.tpPush b{display:block;font-size:14px}.tpPush>span{font-size:12px;color:var(--m)}
.race{position:relative;padding:8px 0;border-radius:14px;background:repeating-linear-gradient(90deg,#1b1c25 0 30px,#16161c 30px 60px);overflow:hidden}.ln{position:relative;height:44px;border-bottom:1px dashed #ffffff22}.ln small{position:absolute;left:44px;top:13px;font-size:11px;color:var(--m)}.rc{position:absolute;left:4px;top:6px;font-size:26px;transform:scaleX(-1);filter:drop-shadow(0 0 6px var(--cc,#d9b26f))}.race .fin{position:absolute;right:8px;top:0;bottom:0;width:6px;background:repeating-linear-gradient(#fff 0 6px,#000 6px 12px)}
.lights{display:flex;justify-content:center;gap:12px;margin:12px 0}.lights b{width:26px;height:26px;border-radius:50%;background:#2a2a33}.lights b.r{background:#ff2e63;box-shadow:0 0 14px #ff2e63}.lights b.g{background:#3ddc97;box-shadow:0 0 18px #3ddc97}
/* ========== B20. Przystań, hangar, nagrody ========== */
.gfl{position:absolute;left:50%;transform:translateX(-50%);bottom:136px;z-index:6;padding:6px 12px;border-radius:99px;background:#16161ccc;border:1px solid #ffffff22;font-size:12px;font-weight:700;backdrop-filter:blur(8px)}
#garage[data-f=sea]{background:radial-gradient(120% 60% at 50% 62%,#10283c 0,#08131d 60%,#040609 100%)}#garage[data-f=sea] .gfloor{background:linear-gradient(#0f2c44,#06121c)}#garage[data-f=sea] .gwall{background:repeating-linear-gradient(90deg,#6fd3ff08 0 1px,transparent 1px 20%),linear-gradient(#0d1a26,#0a141d)}
#garage[data-f=air]{background:radial-gradient(120% 60% at 50% 62%,#24232b 0,#111015 60%,#060608 100%)}#garage[data-f=air] .gwall{background:repeating-linear-gradient(90deg,#ffffff0a 0 2px,transparent 2px 12.5%),linear-gradient(#1c1b22,#121117)}#garage[data-f=air] .gfloor{background:repeating-linear-gradient(90deg,#d9b26f22 0 2px,transparent 2px 33%),linear-gradient(#1a1a20,#0c0c10)}
.flp{display:grid;grid-template-columns:repeat(3,1fr);gap:8px}.flp button{display:flex;flex-direction:column;align-items:center;gap:4px;padding:14px 6px;border-radius:16px;background:var(--g);border:1px solid var(--d)}.flp button.on{border-color:var(--ch);box-shadow:0 0 0 3px #d9b26f33}.flp span{font-size:32px}.flp small{font-size:11px;color:var(--m)}
.prz{display:grid;grid-template-columns:repeat(3,1fr);gap:6px;margin:0 0 10px}.prz div{display:flex;flex-direction:column;align-items:center;gap:2px;padding:10px 4px;border-radius:12px;background:linear-gradient(160deg,#2a2a33,#16161c);border:1px solid #d9b26f44;text-align:center}.prz span{font-size:26px}.prz b{font-size:12px}
/* ========== B21. Eventy: pinezki, mapa stref, zwiastun ========== */
.evp{position:absolute;transform:translate(-50%,-50%);z-index:3;display:flex;flex-direction:column;align-items:center;gap:2px}.evp span{width:40px;height:40px;border-radius:50%;display:grid;place-items:center;font-size:20px;background:radial-gradient(#ff8a3d55,#16161c 70%);border:1.5px solid #ff8a3d;box-shadow:0 0 16px #ff8a3d66;animation:tpG 3s infinite}.evp b{font-size:10px;font-weight:800;padding:2px 7px;border-radius:8px;background:#0a0a0dd9;border:1px solid #ff8a3d;white-space:nowrap}
.zmap{width:100%;border-radius:14px;display:block;touch-action:none;border:1px solid var(--d)}.zls{display:flex;flex-wrap:wrap;gap:6px;margin-top:6px}.zl{font-size:11px;padding:3px 8px;border-radius:99px;border:1px solid var(--c);background:#16161c}
.ztb{display:grid;grid-template-columns:repeat(7,1fr);gap:4px}.ztb button{display:flex;flex-direction:column;align-items:center;padding:6px 2px;border-radius:10px;background:var(--g);border:1px solid var(--d);font-size:18px}.ztb button.on{border-color:var(--c);box-shadow:0 0 0 2px var(--c)}.ztb small{font-size:9px;color:var(--m)}
.trl{position:relative;height:150px;border-radius:16px;overflow:hidden;background:#0a0a0d}.trbg{position:absolute;inset:-20%;background:radial-gradient(40% 50% at 30% 40%,var(--c),transparent 70%),radial-gradient(40% 50% at 75% 60%,#6fd3ff88,transparent 70%),radial-gradient(30% 40% at 50% 90%,#d9b26f88,transparent 70%);filter:blur(10px);animation:trM 9s ease-in-out infinite alternate}.trl.play .trbg{animation-duration:2.5s}@keyframes trM{to{transform:translate(8%,-6%) scale(1.15) rotate(6deg)}}
.trtx{position:absolute;left:14px;bottom:12px;right:60px}.trtx small{font-size:10px;letter-spacing:.2em;color:var(--ch)}.trtx b{display:block;font:700 18px Unbounded}.trtx span{font-size:12px;color:#f4f1eccc}.trp{position:absolute;right:14px;bottom:14px;width:44px;height:44px;border-radius:50%;background:#f4f1ec;color:#0a0a0d;font-size:16px}.lockc{text-align:center;color:var(--m);font-size:13px;border-style:dashed}
/* ========== B22. Widoczność i strefa prywatności domu ========== */
.hzone{position:absolute;transform:translate(-50%,-50%);aspect-ratio:1;border-radius:50%;border:1.5px dashed #6fd3ff99;background:radial-gradient(#6fd3ff1f,#6fd3ff08 70%);z-index:1;pointer-events:none;display:grid;place-items:center}.hzone b{font-size:10px;font-weight:800;color:#6fd3ff;background:#0a0a0dcc;padding:2px 6px;border-radius:8px}
.pin.me.ghost{opacity:.45;filter:grayscale(1)}.pin.me.inz::before{content:'';position:absolute;left:50%;top:50%;width:120px;height:120px;transform:translate(-50%,-60%);border-radius:50%;background:radial-gradient(#6fd3ff33,#6fd3ff00 70%);pointer-events:none}.pin.me.inz::after{content:'🏠 inni widzą tylko obszar';position:absolute;top:100%;margin-top:4px;font-size:10px;font-weight:800;white-space:nowrap;background:#0a0a0dcc;padding:2px 6px;border-radius:8px}.fuzz{position:absolute;transform:translate(-50%,-50%);width:86px;height:86px;border-radius:50%;background:radial-gradient(#f4f1ec26,#f4f1ec08 65%,transparent 70%);border:1px dashed #f4f1ec44;z-index:2;display:grid;place-items:center}.fuzz b{font-size:9px;font-weight:800;background:#0a0a0dcc;padding:2px 6px;border-radius:8px;white-space:nowrap}.pin.me.ghost::after{content:'👻 ghost';position:absolute;top:100%;margin-top:4px;font-size:10px;font-weight:800;white-space:nowrap;background:#0a0a0dcc;padding:2px 6px;border-radius:8px}.live.offl{background:#9a97a31f;border-color:#9a97a399;color:#9a97a3;box-shadow:none;font-size:12px}
.sw{position:relative;width:44px;height:26px;flex:none}.sw input{position:absolute;opacity:0;width:100%;height:100%;margin:0;cursor:pointer;z-index:1}.sw i{position:absolute;inset:0;border-radius:99px;background:#2a2a33;transition:.2s}.sw i::after{content:'';position:absolute;left:3px;top:3px;width:20px;height:20px;border-radius:50%;background:#f4f1ec;transition:.2s}.sw input:checked+i{background:var(--ok)}.sw input:checked+i::after{left:21px}
/* ========== B23. Garaż: oferty, historia, widok wszystkich aut ========== */
.gpub{position:absolute;left:14px;bottom:84px;z-index:4;padding:7px 11px;border-radius:12px;background:#16161c99;border:1px solid #ffffff1a;font-size:12px;font-weight:700;backdrop-filter:blur(8px);min-height:34px}
.goff{position:absolute;right:14px;bottom:84px;z-index:4;padding:7px 11px;border-radius:12px;background:#d9b26f;color:#0a0a0d;font-size:12px;font-weight:800;min-height:34px}
.vh{display:grid;grid-template-columns:auto 1fr;gap:8px 12px;align-items:center;font-size:14px}.vh i{font-style:normal;color:var(--ok);font-weight:800}
.odo{display:flex;align-items:flex-end;gap:6px;height:70px;margin:10px 0 4px}.odo span{flex:1;background:linear-gradient(#6FD3FF,#6FD3FF44);border-radius:4px 4px 0 0;position:relative}.odo span small{position:absolute;bottom:-18px;left:50%;transform:translateX(-50%);font-size:9px;color:var(--m)}
.gnav{position:absolute;top:52%;z-index:4;width:40px;height:56px;border-radius:14px;background:#16161c99;border:1px solid #ffffff1a;font-size:26px;color:var(--p);backdrop-filter:blur(8px)}
.gnav.l{left:8px}.gnav.r{right:8px}
.gall{position:absolute;left:0;right:0;top:34%;height:46%;display:flex;align-items:center;justify-content:center;gap:0;padding:0;z-index:2;animation:gallin .7s cubic-bezier(.2,.8,.2,1)}
@keyframes gallin{from{transform:scale(1.6);opacity:0}}
.gall button{flex:0 0 38%;margin:0 -3%;transition:transform .4s;display:flex;flex-direction:column;align-items:center;gap:6px;padding:0;min-height:0;position:relative}
.gall .gi{width:100%;aspect-ratio:16/9;background-size:cover;background-position:center;border-radius:10px;-webkit-mask-image:radial-gradient(62% 60% at 50% 55%,#000 60%,transparent 100%);mask-image:radial-gradient(62% 60% at 50% 55%,#000 60%,transparent 100%)}
.gall .gi.ph{display:grid;place-items:center;font-size:40px}
.gall small{font-size:10px;font-weight:700;color:var(--p);text-align:center;line-height:1.2}
.gall button:before{content:'';position:absolute;bottom:22px;left:5%;right:5%;height:10px;border-radius:50%;background:radial-gradient(#9cc8ff55,transparent 70%)}
.gall button.on small{color:var(--ch)}.gall button:nth-child(2){transform:translateY(-14%) scale(.92);z-index:0}.gall button:nth-child(odd){z-index:1}.gall button:hover{transform:scale(1.05)}
.gview{position:absolute;right:12px;top:150px;z-index:6;padding:8px 12px;border-radius:12px;background:#16161c99;border:1px solid #ffffff1a;font-size:12px;font-weight:700;backdrop-filter:blur(8px);min-height:36px}
nav.tabs .gtab{width:64px;height:34px;border-radius:12px;background-size:cover;background-position:center;box-shadow:0 4px 14px #000c,0 0 0 2px #6FD3FF66;display:block}
@media(prefers-reduced-motion:reduce){.gdoor,#garage .gcar,.gst i u{transition:none!important}}

/* ========== B24. Flux Clips ========== */
.fhead{position:absolute;top:0;left:0;right:0;z-index:3;display:flex;justify-content:space-between;align-items:center;padding:12px;background:linear-gradient(#000a,transparent)}
.ftabs{display:flex;gap:4px;background:#16161c99;backdrop-filter:blur(10px);border-radius:99px;padding:4px}
.ftabs button{padding:7px 12px;border-radius:99px;font-weight:700;font-size:14px;color:#f4f1ecb0;min-height:36px}.ftabs button.on{background:var(--p);color:var(--a)}
.fscroll{position:absolute;inset:0;overflow-y:auto;scroll-snap-type:y mandatory;scrollbar-width:none}
.clip{position:relative;height:100%;scroll-snap-align:start;overflow:hidden}
.clip.intro{display:flex;align-items:flex-end;background:radial-gradient(80% 50% at 80% 10%,#ff2e6355,transparent),radial-gradient(70% 50% at 0 90%,#d9b26f44,transparent),#0a0a0d}
.ci2{display:flex;flex-direction:column;gap:12px;padding:24px 22px 40px}.ci2 h2{font-size:34px;line-height:1.05}.ci2 p{margin:0;color:#f4f1ecd0}
.cbg{position:absolute;inset:-4%;background-size:cover;background-position:center;animation:kb3 9s ease-in-out infinite alternate}
@keyframes kb3{from{transform:scale(1)}to{transform:scale(1.14) translate(-3%,2%)}}
.cshade{position:absolute;inset:0;background:linear-gradient(transparent 50%,#000d)}
.cprog{position:absolute;left:12px;right:12px;bottom:10px;height:3px;border-radius:9px;background:#ffffff33;overflow:hidden}.cprog i{display:block;height:100%;width:100%;background:var(--p);transform-origin:left;animation:prog 9s linear infinite}
@keyframes prog{from{transform:scaleX(0)}to{transform:scaleX(1)}}
.cside{position:absolute;right:10px;bottom:90px;display:flex;flex-direction:column;gap:14px;align-items:center;z-index:2}
.cside button{display:flex;flex-direction:column;align-items:center;gap:2px;min-width:52px}.cside span{font-size:28px;filter:drop-shadow(0 2px 6px #000)}.cside small{font-size:12px;font-weight:700;text-shadow:0 1px 4px #000}
.cside button.liked span{animation:pop .35s}@keyframes pop{50%{transform:scale(1.4)}}
.cav{width:50px!important;height:50px;border-radius:50%;border:2px solid #fff;position:relative}.cav b{position:absolute;bottom:-9px;left:50%;transform:translateX(-50%);width:20px;height:20px;border-radius:50%;background:var(--ru);color:#fff;font-size:14px;display:grid;place-items:center}
.cinfo{position:absolute;left:14px;right:80px;bottom:26px;z-index:2;text-shadow:0 1px 6px #000}.cinfo p{margin:4px 0 8px;font-size:15px}
.cai{display:inline-block;font-size:12px;background:#16161ccc;padding:5px 10px;border-radius:99px;text-shadow:none}
.mth{width:56px;height:72px;border-radius:10px;background-size:cover;background-position:center;flex:none}
nav.tabs .home.press{transform:scale(.88);transition:transform .5s}
@media(prefers-reduced-motion:reduce){.cbg,.cprog i{animation:none}}
.portal{position:absolute;z-index:37;width:66px;height:66px;margin:-33px 0 0 -33px;border-radius:50%;pointer-events:none;background:radial-gradient(circle at 35% 30%,#3a5a7a,#0e1a2a 70%);box-shadow:0 0 0 4px #ff2e63,0 0 40px #ff2e63,0 0 80px #6fd3ff;animation:portal .9s cubic-bezier(.7,0,.3,1) forwards;overflow:hidden}
.portal .pg{position:absolute;inset:-50%;background:repeating-linear-gradient(0deg,#6fd3ff55 0 1px,transparent 1px 8px),repeating-linear-gradient(90deg,#ff2e6344 0 1px,transparent 1px 8px);animation:spin 1.2s linear infinite}
@keyframes portal{0%{transform:scale(1)}35%{transform:scale(1.4);filter:hue-rotate(0)}100%{transform:scale(28);filter:hue-rotate(90deg) brightness(1.4)}}
#feed.fin{animation:fin .7s ease-out}@keyframes fin{from{opacity:0;transform:scale(1.15);filter:blur(8px)}to{opacity:1;transform:none;filter:none}}
.cdur{position:absolute;top:64px;left:12px;z-index:2;background:#0008;padding:4px 9px;border-radius:99px;font-size:12px;font-weight:700}
.cmute{position:absolute;top:60px;right:12px;z-index:2;width:36px;height:36px;border-radius:50%;background:#0008;font-size:16px}
.anon{filter:blur(5px) saturate(.6)}
nav.tabs .me3.anon{filter:blur(3px)}
/* ========== B25. Ekran startowy: ruch skrzydła, jachtu i auta ========== */
#splash .stop{pointer-events:none}#splash .stop *{pointer-events:none}
#splash>.scene2{cursor:pointer}
.b1{animation:wingfly 16s ease-in-out infinite!important;transform-origin:80% 40%}
@keyframes wingfly{0%,100%{transform:scale(1.05) translateY(0) rotate(0)}50%{transform:scale(1.07) translateY(-3px) rotate(-.35deg)}}
.b2{animation:yacht 11s ease-in-out infinite!important;transform-origin:50% 70%}
@keyframes yacht{0%,100%{transform:scale(1.05) translateY(0) rotate(0)}25%{transform:scale(1.055) translateY(1.5px) rotate(.25deg)}75%{transform:scale(1.055) translateY(-1.5px) rotate(-.25deg)}}
.b3{animation:carrun 14s ease-in-out infinite!important}
@keyframes carrun{0%,100%{transform:scale(1.02) translateX(0)}50%{transform:scale(1.05) translateX(-4px)}}
.clouds{position:absolute;left:0;right:0;top:0;height:calc((100cqh - 215px)*.45);pointer-events:none;background:radial-gradient(40% 30% at 20% 40%,#ffffff55,transparent 70%),radial-gradient(30% 20% at 70% 70%,#ffffff40,transparent 70%),radial-gradient(35% 25% at 120% 30%,#ffffff45,transparent 70%);background-size:200% 100%;animation:cloudsrun 60s linear infinite;opacity:.7;filter:blur(6px);mix-blend-mode:screen}
@keyframes cloudsrun{from{background-position:0 0}to{background-position:-200% 0}}
.waves{position:absolute;left:0;right:0;top:calc((100cqh - 215px)*.52);height:calc((100cqh - 215px)*.2);pointer-events:none;background:repeating-linear-gradient(170deg,transparent 0 14px,#ffffff16 14px 16px,transparent 16px 30px);background-size:200% 100%;animation:wav 18s linear infinite;mix-blend-mode:overlay;-webkit-mask-image:linear-gradient(transparent,#000 30%,#000 70%,transparent);mask-image:linear-gradient(transparent,#000 30%,#000 70%,transparent)}
@keyframes wav{from{background-position:0 0}to{background-position:-200% 0}}
.speed{position:absolute;left:0;right:0;top:calc(100cqh - 215px - 60cqw);bottom:0;pointer-events:none;background:repeating-linear-gradient(90deg,transparent 0 60px,#ffffff30 60px 61px,transparent 61px 140px),repeating-linear-gradient(90deg,transparent 0 90px,#ffd08a28 90px 92px,transparent 92px 220px);background-size:600px 100%,900px 100%;animation:speedrun 5s linear infinite;opacity:.35;-webkit-mask-image:linear-gradient(transparent 20%,#000 55%);mask-image:linear-gradient(transparent 20%,#000 55%);mix-blend-mode:screen}
@keyframes speedrun{from{background-position:0 0,0 0}to{background-position:600px 0,900px 0}}
.cta{background:linear-gradient(100deg,#D9B26F,#f3d9a4,#e9a56a,#f3d9a4,#D9B26F) !important;background-size:300% 100%!important;animation:ctaflow 10s linear infinite,ctaglow 6s ease-in-out infinite;position:relative;overflow:hidden;color:#0a0a0d!important}
.cta::after{content:'';position:absolute;top:-50%;bottom:-50%;width:40px;left:-60px;background:linear-gradient(90deg,transparent,#ffffff4d,transparent);transform:rotate(20deg);animation:ctashine 7s ease-in-out infinite}
@keyframes ctaflow{to{background-position:300% 0}}
@keyframes ctaglow{0%,100%{box-shadow:0 0 14px #d9b26f44}50%{box-shadow:0 0 26px #e9a56a66}}
@keyframes ctashine{0%{left:-60px}40%,100%{left:110%}}
.age{background:#0a0a0d55!important}
#login{background:#0a0a0d44!important}
@media(prefers-reduced-motion:reduce){.b1,.b2,.b3,.clouds,.waves,.speed,.cta,.cta::after{animation:none!important}}
/* ========== B26. Klasy kursów, przejazd, oceny, story, preferencje ========== */
#city,#cityLive{position:absolute;inset:0;width:100%;height:100%;display:block}#cityLive{pointer-events:none}
.pin .em{color:var(--p)}
.cls{display:flex;align-items:center;gap:12px;width:100%;text-align:left;padding:12px 14px;border-radius:16px;background:var(--g);border:2px solid var(--d);margin-bottom:8px;min-height:64px}
.cls.on{border-color:var(--c);background:color-mix(in srgb,var(--c) 10%,var(--g))}
.cls .ci{width:44px;height:44px;border-radius:12px;display:grid;place-items:center;flex:none;font:700 11px Unbounded}
.cls small{display:block;color:var(--s);font-size:13px}
.cls .cp{margin-left:auto;text-align:right;font:700 16px Unbounded;flex:none}
.cls .cp small{font:500 12px Inter}
.tog{display:flex;align-items:center;gap:12px;padding:12px 14px;border-radius:14px;background:var(--g);border:1px solid var(--d);margin-bottom:8px;cursor:pointer;min-height:52px}
.tog input{width:22px;height:22px;flex:none;accent-color:var(--ch)}
.lines div{display:flex;justify-content:space-between;font-size:14px;color:var(--s);padding:3px 0}
.lines div.t{color:var(--p);font-weight:700;border-top:1px solid var(--d);margin-top:6px;padding-top:8px}
.lock{display:inline-flex;gap:6px;align-items:center;font-size:12px;font-weight:700;color:var(--ok);background:#3ddc9718;padding:4px 10px;border-radius:99px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:8px}
.grid2 button{background:var(--g);border:1px solid var(--d);border-radius:14px;padding:12px;font-weight:600;font-size:14px;min-height:52px;text-align:left}
.pinbox{display:flex;gap:6px}.pinbox b{font:700 26px Unbounded;background:var(--d);border-radius:10px;width:44px;height:52px;display:grid;place-items:center;color:var(--ch)}
.qr{display:flex;gap:6px;overflow-x:auto;padding:8px 14px 0;scrollbar-width:none}
.qr button{flex:none;padding:8px 12px;border-radius:99px;background:var(--g);border:1px solid var(--d);font-size:13px;min-height:36px}
.prop{align-self:flex-end;max-width:84%;background:var(--g);border:1px solid var(--ru);border-radius:18px;padding:12px 14px}
.prop b{display:block;font-family:Unbounded;font-size:14px}
.rules{display:flex;gap:6px;flex-wrap:wrap;margin:8px 0}
.rules span{font-size:12px;padding:4px 8px;border-radius:8px;background:var(--d);color:var(--s)}
.rules span.no{text-decoration:line-through;opacity:.6}
.ev{display:flex;gap:10px;overflow-x:auto;scroll-snap-type:x mandatory;padding-bottom:6px;scrollbar-width:none}
.ev .card{flex:none;width:78%;scroll-snap-align:start;margin:0}
.stars{display:flex;gap:6px}.stars button{font-size:30px;color:var(--d);min-width:44px;min-height:44px}.stars button.on{color:var(--ch)}
.story{aspect-ratio:9/14;border-radius:22px;padding:22px;display:flex;flex-direction:column;justify-content:space-between;background:radial-gradient(90% 60% at 80% 0,#ff2e6366,transparent),radial-gradient(80% 50% at 0 100%,#d9b26f55,transparent),#0a0a0d;border:1px solid var(--d)}
.story .big{font:700 30px/1.05 Unbounded}
.tl{display:grid;gap:0;margin:8px 0}
.tl div{display:flex;gap:10px;align-items:flex-start;font-size:14px;color:var(--s);padding-bottom:10px;position:relative}
.tl div i{width:12px;height:12px;border-radius:50%;background:var(--d);margin-top:4px;flex:none}
.tl div.done{color:var(--p)}.tl div.done i{background:var(--ok)}
.prefs .seg{grid-template-columns:repeat(3,1fr)}
.prefs .seg button{text-align:center;padding:10px 6px;font-size:14px}
.prefs .seg button.on{border-color:var(--lo);background:#6fd3ff1a}
.thumb{width:100%;max-height:140px;object-fit:cover;border-radius:12px;margin-top:8px;display:none}
.file{display:block;padding:12px;border-radius:12px;border:1px dashed var(--d);color:var(--s);font-size:14px;text-align:center;cursor:pointer;margin-top:8px}
.file input{display:none}
