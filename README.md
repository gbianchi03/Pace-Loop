<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>PaceLoop: know your race before you run it</title>
<meta name="claude:search" content="PaceLoop is a prototype race-day hub for Canadian marathons. Pick Toronto, Ottawa, Vancouver, Calgary or Montreal and see typical race-day weather, what to wear, a km-by-km course walkthrough, on-course fueling, race-morning logistics, and an optional customizable training plan built around the race date.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{--bg:#f1f4f9;--fg:#101b2d;--mut:#586579;--card:#fff;--line:#d9e0ea;--acc:#2358e8;--accfg:#fff;--soft:#e4ecff;--warn:#8a4b00;--warnbg:#fff1d6;--c1:#2fa4a0;--c2:#e0932f;--c3:#2358e8;--c4:#c43b8f;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0d1320;--fg:#e8edf7;--mut:#9aa8bf;--card:#161f31;--line:#26324a;--acc:#7da3ff;--accfg:#08122b;--soft:#1b2a4d;--warn:#ffcf70;--warnbg:#3a2d10;--c3:#7da3ff;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0d1320;--fg:#e8edf7;--mut:#9aa8bf;--card:#161f31;--line:#26324a;--acc:#7da3ff;--accfg:#08122b;--soft:#1b2a4d;--warn:#ffcf70;--warnbg:#3a2d10;--c3:#7da3ff;color-scheme:dark}
*{box-sizing:inherit}html{box-sizing:border-box;scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--fg);font:16px/1.55 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif}
.wrap{max-width:900px;margin:0 auto;padding:0 16px 16px}
.nav{display:flex;justify-content:space-between;align-items:center;max-width:900px;margin:0 auto;padding:14px 16px}
.nav a{color:inherit;text-decoration:none;font-weight:700}.nav small{font-weight:500;color:var(--mut);margin-left:6px}
h1{font-size:clamp(30px,7vw,48px);line-height:1.06;letter-spacing:-.03em;font-weight:800;margin:.4em 0 .3em;max-width:15em}
h2{font-size:20px;margin:0 0 6px;letter-spacing:-.01em}h3{font-size:16px;margin:14px 0 4px}
p{margin:6px 0}
.sub,.hint{color:var(--mut);font-size:14px}.lead{font-size:18px;color:var(--mut);max-width:34em}
.lanes{height:14px;margin:18px 0 8px;background:repeating-linear-gradient(90deg,var(--acc) 0 28px,transparent 28px 44px);-webkit-mask:linear-gradient(#000 0 3px,transparent 3px 5px,#000 5px 8px,transparent 8px 11px,#000 11px);mask:linear-gradient(#000 0 3px,transparent 3px 5px,#000 5px 8px,transparent 8px 11px,#000 11px)}
.card{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:18px;margin:14px 0}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:12px}
.rc{display:block;text-decoration:none;color:inherit;background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;cursor:pointer}
.rc:hover,.rc:focus-visible{border-color:var(--acc)}.rc b{font-size:17px;display:block}
label{display:block;font-weight:600;margin:14px 0 6px;font-size:15px}
input,select,textarea{font:inherit;color:inherit;background:var(--bg);border:1px solid var(--line);border-radius:10px;padding:10px 12px;width:100%}
input[type=checkbox]{width:20px;height:20px;margin:0}input[type=range]{padding:0;height:34px}
.ck1{display:flex;align-items:center;gap:10px;font-weight:600;margin-top:14px}
:focus-visible{outline:3px solid var(--acc);outline-offset:2px}
.row{display:flex;gap:10px;flex-wrap:wrap}.row>*{flex:1;min-width:130px}
.chips{display:flex;gap:8px;flex-wrap:wrap}
.chip,.btn{font:inherit;border:1px solid var(--line);background:var(--bg);color:var(--fg);border-radius:999px;padding:9px 15px;cursor:pointer;min-height:42px}
.chip:disabled{opacity:.35;cursor:default}.chip.on{background:var(--acc);color:var(--accfg);border-color:var(--acc);font-weight:600}
.btn.p{background:var(--acc);color:var(--accfg);border-color:var(--acc);font-weight:700;width:100%;border-radius:12px;font-size:17px;padding:14px;margin-top:14px}
.err,.note{border-radius:10px;padding:10px 12px;margin:10px 0;font-size:14px}.err{background:var(--warnbg);color:var(--warn)}.note{background:var(--soft)}
.tabs{display:flex;gap:6px;margin:14px 0;overflow-x:auto;padding-bottom:4px}.tabs .chip{flex:0 0 auto;border-radius:10px}
.kv{display:grid;grid-template-columns:repeat(auto-fit,minmax(130px,1fr));gap:8px;margin:12px 0}
.kv div{background:var(--soft);border-radius:10px;padding:8px 12px;font-size:13px;color:var(--mut)}.kv b{display:block;font-size:17px;color:var(--fg)}
.tag{display:inline-block;font-size:12px;border-radius:6px;padding:0 7px;margin-left:6px;font-weight:600;white-space:nowrap}
.tag.O{background:color-mix(in srgb,var(--c1) 30%,transparent)}.tag.R{background:color-mix(in srgb,var(--c2) 36%,transparent)}.tag.E{background:var(--line)}
.strip{position:relative;height:38px;background:var(--line);border-radius:8px;overflow:hidden;margin:10px 0 4px}
.strip i{position:absolute;top:0;bottom:0;cursor:pointer;border-right:1px solid var(--card)}
.strip i.sel{outline:3px solid var(--fg);outline-offset:-3px;z-index:2}
.t-f{background:var(--c1)}.t-r{background:var(--c2)}.t-u{background:var(--c4)}.t-d{background:var(--c3)}.t-p{background:var(--fg)}
.leg{display:flex;gap:12px;flex-wrap:wrap;font-size:13px;color:var(--mut)}.leg b{display:inline-block;width:12px;height:12px;border-radius:3px;margin-right:4px;vertical-align:-1px}
.tl{list-style:none;padding:0;margin:8px 0 0}.tl li{display:flex;gap:12px;padding:7px 0;border-bottom:1px solid var(--line)}.tl b{min-width:64px}
.bars{display:grid;gap:8px;margin:10px 0}.bars div{display:grid;grid-template-columns:70px 1fr 52px;gap:8px;align-items:center;font-size:14px}.bars span{height:14px;border-radius:7px;background:var(--acc)}
.day{display:grid;grid-template-columns:62px 1fr auto;gap:10px;align-items:center;border:1px solid var(--line);border-left:5px solid var(--line);border-radius:12px;padding:10px 12px;margin:8px 0;background:var(--card)}
.day.easy{border-left-color:var(--c1)}.day.quality{border-left-color:var(--c2)}.day.long{border-left-color:var(--c3)}.day.race{border-left-color:var(--c4)}.day.done{opacity:.55}
.day b{display:block}.day small{color:var(--mut)}.ck{display:flex;gap:6px}.ck .chip{padding:6px 11px;min-height:38px;font-size:14px}
.scroll{overflow-x:auto}table{border-collapse:collapse;width:100%;font-size:14px}th,td{text-align:left;padding:7px 8px;border-bottom:1px solid var(--line);white-space:nowrap}
.g{display:inline-block;min-width:34px;text-align:center;border-radius:6px;padding:2px 4px;font-size:13px}
.g.easy{background:color-mix(in srgb,var(--c1) 28%,transparent)}.g.quality{background:color-mix(in srgb,var(--c2) 34%,transparent)}.g.long{background:color-mix(in srgb,var(--c3) 28%,transparent)}.g.race{background:color-mix(in srgb,var(--c4) 34%,transparent)}
a.l{color:var(--acc)}footer{color:var(--mut);font-size:13px;padding:10px 16px 40px;text-align:center;max-width:900px;margin:0 auto}
@media(max-width:520px){.day{grid-template-columns:52px 1fr}.day .ck{grid-column:1/-1}}
@media(prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important}}
</style>
</head>
<body>
<nav class="nav"><a href="#" data-go="home">PaceLoop<small>prototype</small></a><a href="#" data-go="plan" class="sub">Training plan</a></nav>
<main id="app" class="wrap"></main>
<footer>Prototype. Race details come from official race pages and the sources linked on each race. Always confirm against the official race guide, because courses and times change. General guidance, not medical or coaching advice.</footer>
<script>
const $=s=>document.querySelector(s),$$=s=>[...document.querySelectorAll(s)];
const DN=['Mon','Tue','Wed','Thu','Fri','Sat','Sun'];
const esc=t=>String(t).replace(/[&<>"]/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;'}[c]));
const pf=s=>{s=Math.round(s);return Math.floor(s/60)+':'+String(s%60).padStart(2,'0')};
const tf=s=>{s=Math.round(s);return Math.floor(s/3600)+':'+String(Math.floor(s%3600/60)).padStart(2,'0')+':'+String(s%60).padStart(2,'0')};
const pt=t=>{const p=String(t||'').trim().split(':').map(Number);if(!String(t||'').trim()||p.some(isNaN))return 0;return p.length==3?p[0]*3600+p[1]*60+p[2]:p.length==2?p[0]*60+p[1]:0};
const mon=d=>{const x=new Date(d);x.setHours(0,0,0,0);x.setDate(x.getDate()-(x.getDay()+6)%7);return x};
const addD=(d,n)=>{const x=new Date(d);x.setDate(x.getDate()+n);return x};
const fd=d=>d.toLocaleDateString('en-CA',{month:'short',day:'numeric'});
const iso=d=>d.getFullYear()+'-'+String(d.getMonth()+1).padStart(2,'0')+'-'+String(d.getDate()).padStart(2,'0');
const link=(l,u)=>`<a class="l" href="${u}" target="_blank" rel="noopener">${l}</a>`;
const tg=s=>s?`<span class="tag ${s}">${s=='O'?'Official':s=='R'?'Reported':'Estimate'}</span>`:'';

/* ---------- Race data. O = official race source, R = reported by third-party sources, E = estimate ---------- */
const R={
toronto:{n:'TCS Toronto Waterfront Marathon',c:'Toronto, ON',d:'2027-10-17',dl:'Sunday, October 17, 2027',st:'8:00 am',sh:8,sm:0,stp:'Yonge St, north of Gerrard',fin:'Bay St, north of Queen (by Nathan Phillips Square)',lim:'6 hours',cap:'9,500 runners',gt:'138 m',gn:'official estimate',prof:'Flat, point to point',pitch:'Canada’s largest marathon: flat, fast and a Boston qualifier.',
 wx:{m:'mid-October',hi:15,lo:8,rd:'about 11 days',sp:[7.4,11.7,16.3,3,7.6,12.7],spl:'Oct 11 to 25, 2005 to 2024',s:[6,12],sn:'RunDida: typically 6 to 12 °C at the 8:00 am start',nt:['Gate times in 2026: corral gates closed at 9:25 am and the last runner crossed the line at 9:31 am, so later corrals can wait in the cool air. Wear a throwaway layer to the start.']},
 st_:[
 {k:0,e:0,t:'Start line',s:'O',x:'Yonge St, north of Gerrard, facing north. The marathon and half marathon start together at 8:00 am (2026 times). Your corral colour is on your bib. The start line closed at 9:31 am.'},
 {t:'Downtown and out to the lake',s:'O',g:'r',x:'Km marks are not published for these features. The official course notes list streetcar tracks at Bathurst & Queen and Bathurst & King, an incline on Lake Shore Blvd just before Jameson Ave, and a steeper incline and decline over the Spadina fly-over. Lift your feet over the tracks.'},
 {k:12,e:12,t:'12 km: Lake Shore near Ellis Ave',s:'O',x:'A water station with water, Organika electrolytes and Hornet Energy gels (2026). A hairpin turn at Lake Shore Blvd & Ellis Ave is here too. Take it wide and smooth, then get back into rhythm.'},
 {t:'Back through downtown and the east side',s:'O',g:'r',x:'Km marks are not published. Official notes: a gradual incline northbound on Bay St leading to an eastbound turn, a hairpin on Bayview Ave near River St, and a steeper incline and decline on Eastern Ave over the Don Valley Parkway (out and back).'},
 {k:31,e:31,t:'31 km: Lake Shore near Coxwell Ave',s:'O',x:'Another water station with water, Organika electrolytes and Hornet Energy gels (2026), in the Beaches area.'},
 {k:35,e:40,t:'35 to 40 km: the long return west',s:'R',g:'f',x:'In 2025 results, this stretch along Lake Shore Blvd and Eastern Ave was the slowest for 62% of finishers (Marathon Handbook). It is flat, so the cost is fatigue. Save something for it.'},
 {k:40,e:42.2,t:'Final 2 km: Bay St to the finish',s:'R',g:'u',x:'A gentle climb up Bay St to the finish line, just north of Queen St. Marathon Handbook describes the course as close to level apart from a short rise up Woodbine Ave to Queen St E and this Bay St climb.'}],
 fu:[['Spacing','Hydration and aid stations about every 3 km.','O'],['Electrolytes','Organika Extra Strength Electrolytes, Lemon Lime.','O'],['Gels','Hornet Energy gels in Original, Blueberry Raspberry and Apple Cinnamon (all non-caffeinated). Confirmed at the 12 km and 31 km stations.','O'],['Water','Bring a bottle if you like: volunteers refill it at the first table of each water station.','O'],['Waste','Hold waste until the marked drop zones at water stations (Clean Streets Campaign).','O']],
 gk:[12,31],gkn:'Hornet gel',
 lg:[['Start','Yonge St, north of Gerrard St, facing north. 8:00 am in 2026.','O'],['Corrals','By expected finish time; colour on your bib. Entry gates closed at 9:25 am in 2026.','O'],['Finish','Bay St just north of Queen St. Race Central at Nathan Phillips Square has bag check, food, medical.','O'],['Bag check','Marathon bag check at Nathan Phillips Square, 6:00 am to 3:00 pm in 2026. Bring your own bag, no larger than 45 × 32 × 17 cm (no clear bag provided). Use the tear-off from your bib.','O'],['Getting there','Subway service started at 8:00 am on Sunday in 2026, so plan on the Yonge St or Bloor St buses, a bike (free valet at Queen & York), or parking east of Yonge. The last westbound Bloor bus crossed Christie St at 7:00 am.','O'],['Kit pickup','Expo at the Better Living Centre. 2026: Friday 10 am to 8 pm, Saturday 10 am to 6 pm.','O'],['Cut-off','6 hours (8:32 per km). The course closed at 3:30 pm in 2026.','O'],['Pace team','Planned marathon pacers: 3:00, 3:05, 3:10, 3:15, 3:20, 3:25, 3:30, 3:40, 3:45, 3:50, 4:00 and slower.','O']],
 tips:['Practise with Hornet gels and Organika electrolytes in training. They are the on-course products.','Plan your way to the start early: transit and bus detours begin before dawn.','Pack a throwaway layer and check a bag you don’t mind waiting for.'],
 src:[['Official event info','https://www.torontowaterfrontmarathon.com/event-info/'],['Official race weekend page','https://www.torontowaterfrontmarathon.com/race-weekend/'],['Official course features list','https://www.torontowaterfrontmarathon.com/?p=9171'],['Official elevation map (2025)','https://www.torontowaterfrontmarathon.com/wp-content/uploads/2025/09/TWM2025_Marathon_Half-Marathon_Map_wElevations_Aug-25-2025.pdf'],['Marathon Index','https://marathon-index.com/races/toronto-waterfront-marathon/course/'],['RunDida weather (NASA MERRA-2)','https://rundida.com/marathon/toronto-waterfront/'],['Marathon Handbook splits analysis','https://marathonhandbook.com/toronto-waterfront-marathon-pace-calculator/']]},

ottawa:{n:'Tamarack Ottawa Marathon',c:'Ottawa, ON and Gatineau, QC',d:'2027-05-30',dl:'Sunday, May 30, 2027',st:'7:00 am',sh:7,sm:0,stp:'Ottawa City Hall, Laurier Ave W',fin:'Queen Elizabeth Driveway near Laurier Ave',lim:'7 hours',cap:'6,000 runners',gt:'about 180 to 201 m',gn:'reported; varies by source',prof:'Flat to rolling, loop',pitch:'Two provinces, Parliament Hill and the Rideau Canal on a fast, flat course.',
 wx:{m:'late May',hi:20,lo:7.5,rd:'about 13 days',sp:[11.4,16,21.2,5.7,11.6,17.5],spl:'race week, 2005 to 2024',s:[10,16],sn:'RunDida: typically 10 to 16 °C at the 7:00 am start, climbing toward 18 to 22 °C by midday',nt:['Run Ottawa says the average late-May temperature is 16 °C but cooler and warmer days happen, and it uses a colour flag system (Event Alert System) on course. Yellow-style warning: if it is warm, consider slowing down.','CTV Ottawa reported one recent edition at 13 °C by the 7 am start with a forecast high of 29 °C, against a typical high near 22 °C. The race has been nicknamed “HOTtawa”.']},
 st_:[
 {k:0,e:0,t:'Start line',s:'O',x:'Ottawa City Hall, 110 Laurier Ave W. The marathon starts at 7:00 am; the half marathon starts later.'},
 {t:'Parliament Hill and Lebreton Flats',s:'O',g:'f',x:'The 2026 official guide lists Wellington Street past the National War Memorial, Parliament Hill and the Peace Tower, then Lebreton Flats with the National Holocaust Monument and the Canadian War Museum. Km marks are not published in the guide.'},
 {t:'Across the river into Gatineau',s:'O',g:'f',x:'Chaudière Crossing and Zibi lead into Quebec, with Boulevard Saint-Joseph, the Tour Eiffel Bridge on Montcalm St and the Canadian Museum of History. The Alexandra Bridge brings you back to Ontario: a natural mental checkpoint.'},
 {t:'Kìwekì Point, Major’s Hill Park and Sussex Drive',s:'O',g:'f',x:'Views of Parliament Hill, then the ByWard Market area and Sussex Drive, which runners pass again later in the race, toward Rideau Falls Park and the Sir George-Étienne Cartier Parkway lookout.'},
 {t:'Rideau Hall and the quieter stretch',s:'R',g:'f',x:'The route runs through the grounds of Rideau Hall. One guide reports that support thins out in Rockcliffe between about 30 and 38 km, so have a mental plan ready.'},
 {k:27,e:27,t:'27 km: Pretoria Bridge cut-off',s:'R',x:'Marathon Index reports a cut-off at the 27 km marker near the Pretoria Bridge at 11:30 am (4.5 hours after the 7:00 am start).'},
 {t:'Ottawa River Parkway, Dow’s Lake and the Arboretum',s:'O',g:'f',x:'The 2026 marathon course also includes Kichi Zībī Mīkan (the Ottawa River Parkway), Dow’s Lake and the Dominion Arboretum. The order and km marks of these sections vary by year, so check the official interactive map.'},
 {t:'Rideau Canal and the finish',s:'O',g:'f',x:'The finish is on Queen Elizabeth Driveway near Laurier Ave, beside the Rideau Canal. One guide reports that half marathon runners join the field in the last few kilometres, so expect traffic.'}],
 fu:[['Spacing','Hydration stations about every 3 km, plus three sponge stations, two feeding stations and three water-misting stations.','O'],['Fruit bars','Xact fruit bars reported at about 8.5, 22 and 32.5 km (check the 2027 map).','R'],['Heat flags','A colour flag system along the course signals weather risk. Follow the flags and race staff.','O']],
 gk:[8.5,22,32.5],gkn:'fruit bars',
 lg:[['Start and finish','Both at or near Ottawa City Hall. Finish line on Queen Elizabeth Driveway near Laurier Ave.','O'],['Time limit','7 hours expected; reported cut-off at 27 km at 11:30 am.','R'],['Entry','Capped at about 6,000 and reported to sell out early. Register early.','R'],['Transit','Reported: LRT stations near the start include uOttawa, Rideau and Parliament, and the O-Train opens early on race morning. Confirm with the race guide.','R'],['Heat safety','Flag system: normal, elevated (if warm, consider slowing down), potentially dangerous (slow down, consider stopping), extreme (event cancelled or suspended).','O']],
 tips:['Expect the day to warm quickly after a cool 7:00 am start. Start easier and drink early.','Learn the bridge crossings as your landmarks: Chaudière, Alexandra and the canal.','Check the official 2027 interactive map for exact km marks and aid stations.'],
 src:[['Official 2026 course highlights','https://www.runottawa.ca/marathon-and-half-marathon-course-highlights/'],['Official medical and safety page','https://www.runottawa.ca/torw/runners/medical-services-safety/'],['Official participant guide (2026)','https://www.runottawa.ca/wp-content/uploads/2026/05/2026-Participant-Guide_En.pdf'],['Marathon Index','https://marathon-index.com/races/ottawa-marathon/course/'],['RunDida weather (NASA MERRA-2)','https://rundida.com/marathon/ottawa/'],['Fat Marathoner guide','https://fatmarathoner.com/tamarack-ottawa-race-weekend/'],['CTV Ottawa heat report','https://ottawa.ctvnews.ca/a-hot-and-sunny-sunday-in-ottawa-1.6416433']]},

vancouver:{n:'BMO Vancouver Marathon',c:'Vancouver, BC',d:'2027-05-02',dl:'Sunday, May 2, 2027',st:'8:30 am',sh:8,sm:30,stp:'Queen Elizabeth Park, Midlothian Ave',fin:'W Pender St, between Bute and Thurlow',lim:'6 hours (30 km by 4 hours)',cap:'Capacity limited, sells out',gt:'about 250 to 290 m',gn:'reported; net downhill',prof:'Rolling, point to point',pitch:'UBC, the Pacific Spirit Park descent and the Stanley Park seawall.',
 wx:{m:'early May',hi:17,lo:9,rd:'about 13 days',sp:null,s:[9,12],sn:'RunnersConnect lists an average start temperature around 10 °C (50 °F)',nt:['Reviewers note that on a sunny or warm day the course is hard because much of it is exposed.','The Stanley Park seawall is sea-level flat but exposed to wind off the water.']},
 st_:[
 {k:0,e:0,t:'Start',s:'O',x:'Queen Elizabeth Park on Midlothian Ave. Marathon corrals start from 8:30 to 8:54 am by colour. Arrive at least 45 minutes early. There is no gear check at the start line.'},
 {k:3,e:8,t:'Cambie descent to Kerrisdale and Dunbar',s:'R',g:'d',x:'A long net descent through the residential grid, roughly miles 2 to 5. It feels free, but it banks the first quad damage of the day, so keep it controlled.'},
 {k:8,e:11,t:'Camosun climb to UBC',s:'R',g:'u',x:'The defining early climb: a sustained climb of roughly 1.2 km through Point Grey toward UBC (about miles 5 to 7). It stings, but you recover after it. Don’t attack it. Timing mat at 10 km.'},
 {k:11,e:13,t:'UBC campus',s:'R',g:'r',x:'Rolling roads with Strait of Georgia views. The official UBC block party runs 9:15 to 10:35 am.'},
 {k:13,e:22,t:'Pacific Spirit Park descent to Spanish Banks',s:'R',g:'d',x:'A long forested descent to sea level, reaching the waterfront around the half way point (timing mat at 21.1 km). Controlled downhills now protect your last 10 km.'},
 {k:22,e:29,t:'Jericho, Kitsilano Point and English Bay',s:'R',g:'f',x:'Flat shoreline at sea level with mountain views. This is the recovery stretch, but quad damage often shows here. Official block parties: Kitsilano (Cornwall & Arbutus) 9:30 am to 1:30 pm and English Bay (Beach Ave & Gilford) 8:30 am to 1:30 pm.'},
 {k:29,e:31,t:'Burrard Bridge',s:'R',g:'u',x:'The last real climb, on tired legs, around 29 km. A gentle downhill follows so you can reset. Timing mat at 30 km.'},
 {k:31,e:40,t:'Stanley Park seawall',s:'R',g:'f',x:'Flat but exposed, with long curves that feel mentally long. You pass under the Lions Gate Bridge around 35 km. Timing mat at 40 km.'},
 {k:40,e:42.2,t:'Coal Harbour to the finish',s:'O',g:'f',x:'You leave the seawall at Denman Street, run Georgia into the downtown core and finish on W Pender St between Bute and Thurlow, with the finish-line Street Festival and Victory Plaza.'}],
 fu:[['On-course products','Xact Bars, Xact Nutrition and water, served in that order at aid stations. Water includes Alkiss Water.','O'],['Flavours (likely)','Xact Energy: Apricot, Strawberry, Green Apple. Xact Electrolytes: Cherry Berry. Test them in advance.','O'],['Spacing','Reported at about every 1.5 to 2 miles (roughly 2.4 to 3.2 km), around 21 water stations.','R'],['Waste drop zones','Throw gels and cups only in marked Waste Drop Zones at aid stations. Littering results in disqualification.','O'],['Toilets','Portables at numerous stations along the course, plus at the start and finish.','O']],
 gk:[],gkn:'Xact nutrition',
 lg:[['Start','Queen Elizabeth Park. Marathon 8:30 am; corral waves 8:30 (black), 8:36, 8:42, 8:48 and 8:54 am.','O'],['Getting there','Canada Line. Marathon runners are suggested to use Oakridge-41st station (King Edward if the elevator is out). Transit tickets are provided at the Expo.','O'],['Kit pickup','Expo at Vancouver Convention Centre East: Friday 10 am to 7 pm, Saturday 9 am to 5 pm (2027 dates: April 30 and May 1). No race-day pickup. Bring photo ID.','O'],['Gear check','Only at the Expo, the day before, in the clear bag provided. There is NO gear check at the start line. Pick it up after the finish at the Street Festival.','O'],['Timing mats','Start, 10, 21.1, 30 and 40 km, finish.','O'],['Cut-off','6 hours total, with 30 km reached within 4 hours.','O'],['Entry','Capacity is limited, with no waitlist. Bibs cannot be transferred.','O'],['Pace team','Marathon pacers: 3:10, 3:20, 3:30, 3:45, 3:50, 4:00, 4:05, 4:10, 4:15, 4:30 and slower, including run/walk groups.','O']],
 tips:['Bring everything for after the race to the Expo: there is no bag check at the start.','Run the first descent and the Pacific Spirit descent easy. The finish rewards patience.','Dress for a cool, possibly damp start with a throwaway layer, because clothing left near the start is donated.'],
 src:[['Official race info','https://bmovanmarathon.ca/info'],['Marathon Index','https://marathon-index.com/races/vancouver-marathon/course/'],['RunDida course guide','https://rundida.com/marathon/vancouver/'],['RunnersConnect course breakdown','https://runnersconnect.net/race-guides/bmo-vancouver-marathon-pace-calculator/'],['Team RunRun race report','https://teamrunrun.com/?p=889']]},

calgary:{n:'Beneva Calgary Marathon',c:'Calgary, AB',d:'2027-05-30',dl:'Sunday, May 30, 2027',st:'6:45 am',sh:6,sm:45,stp:'To be announced for 2027 (2026: near Stampede Park, 11 Ave SE)',fin:'Enmax Park, beside Stampede Park',lim:'6 hours 30 minutes',cap:'Large field, shared start with the half',gt:'about 115 to 120 m',gn:'reported; official FAQ is about 115 m',prof:'Rolling, certified course',pitch:'Early start, river pathways and a certified Boston-qualifying course.',
 wx:{m:'late May',hi:16,lo:3,rd:'about 11 days',sp:[5.1,10,15.7,-1.3,2.8,7],spl:'race week, 2005 to 2024',s:[6,13],sn:'RunDida: typically 6 to 13 °C at the 6:45 am start, warming through the morning',nt:['Calgary is about 1,045 m above sea level, so the sun is strong and the air is dry.','The race starts at 6:45 am, the coolest part of the day. Late-May weather can change fast, so keep a layer for the corral.']},
 st_:[
 {k:0,e:0,t:'Start line',s:'O',x:'6:45 am. The 2026 start was near Stampede Park on 11 Ave SE, and the 2027 start line is still to be announced. The start line closes at 7:05 am. The marathon and half share the start.'},
 {k:0,e:11,t:'First 11 km: East Village, Centre Street Bridge, Bridgeland, Inglewood',s:'O',g:'r',x:'In 2026 runners went clockwise through these neighbourhoods. The first kilometres are crowded, so seed yourself in the right corral. Routes change from year to year.'},
 {t:'Memorial Drive west and the split',s:'O',g:'f',x:'Runners head west along Memorial Dr. At Memorial Dr & 16 St NW (2026) the half marathon turns around and the marathon continues straight. Follow the signs and marshals for your distance.'},
 {t:'Bowness out and back (marathon only)',s:'O',g:'f',x:'The Bowness out and back was significantly changed in 2026 to find the distance. Expect a turnaround, then the return toward downtown.'},
 {t:'Finish in Enmax Park',s:'O',g:'f',x:'The finish is in Enmax Park, beside Stampede Park, and the organizers say it stays there in 2027.'}],
 fu:[['Electrolytes','XACT Lightly Lemon electrolyte at every aid station on course.','O'],['Fruit bars','XACT fruit bars at three aid stations on the marathon course (locations on the interactive map).','O'],['Order','Water first, then electrolyte, with fruit bars last at nutrition stations.','O'],['Crowding','Over 700 runners per minute pass the aid stations, so take your drink and keep moving.','O']],
 gk:[],gkn:'XACT fruit bars',
 lg:[['Start','6:45 am for the marathon and half. Start line closes 7:05 am.','O'],['Finish','Enmax Park, beside Stampede Park.','O'],['Time limit','6 hours 30 minutes. Runners outside the limit may be moved to the sidewalk and lose full aid support.','O'],['Certification','Athletics Canada certified course (AB-2026-005 for 2026).','O'],['Course changes','The route changes year to year. Use the official interactive map for 2027 details.','O']],
 tips:['Check the 2027 start line announcement before booking your hotel.','Bring a layer for the 6:45 am start and plan for sun by midday.','Take your drink at the aid station and keep moving: it is a busy field.'],
 src:[['Official 2026 race course blog','https://calgarymarathon.com/an-inside-look-at-the-2026-race-course/'],['Marathon Index','https://marathon-index.com/races/calgary-marathon/course/'],['RunDida weather (NASA MERRA-2)','https://rundida.com/marathon/calgary/'],['Elevation notes','https://rundreamachieve.com/calgary-marathon-elevation/'],['Athletics Canada certificate','https://www.acroad.ca/certificates/2026/AB-2026-005-BDC.pdf']]},

montreal:{n:'Marathon Beneva de Montréal',c:'Montréal, QC',d:'2027-09-19',dl:'Sunday, September 19, 2027',st:'7:45 am',sh:7,sm:45,stp:'Parc Jean-Drapeau (Île Sainte-Hélène)',fin:'Parc Maisonneuve',lim:'6 hours',cap:'6,600 runners',gt:'+172 m / −140 m',gn:'official',prof:'Rolling city course, point to point',pitch:'Islands, Old Montréal, Boulevard Saint-Laurent and a finish facing the Olympic Stadium.',
 wx:{m:'mid-September',hi:21,lo:11,rd:'about 11 days',sp:null,s:[10,15],sn:'Estimate from the average low (about 11 °C) for 7:45 am in mid-September',nt:['The 2027 edition moved to September (2026 was October 11). Check the date again before you book.','The full marathon was cancelled in 2017 because of hot, humid weather (CBC). Heat is a real possibility in September.']},
 st_:[
 {k:0,e:0,t:'Start',s:'O',x:'Parc Jean-Drapeau on Île Sainte-Hélène, 7:45 am. Enter your corral about 15 minutes before the start (corrals open 30 minutes early). Reported: Metro Jean-Drapeau is about 250 m from the start line.'},
 {k:0,e:5,t:'The islands',s:'R',g:'f',x:'Île Sainte-Hélène to Île Notre-Dame, with a short run on the Gilles-Villeneuve circuit, then across the Pont de la Concorde past Habitat 67. Water at km 3.'},
 {k:5,e:10,t:'Old Montréal',s:'R',g:'f',x:'Historic streets near the port, including Notre-Dame Basilica. Water and nutrition at km 7.'},
 {k:10,e:20,t:'Parks and the côte de Berri',s:'R',g:'r',x:'Square Émilie-Gamelin, Parc La Fontaine, Parc Lahaie and Parc Jarry. Before Parc La Fontaine you climb the côte de Berri, known for tiring legs. After about 16 km you reach Boulevard Saint-Laurent. Gels at km 14.'},
 {k:20,e:32,t:'Rivière des Prairies and back on Saint-Laurent',s:'R',g:'f',x:'You follow the river for just under 2 km, then return along Boulevard Saint-Laurent with street-art murals. Nutrition at km 24 and gels at km 26 on Boulevard Gouin.'},
 {k:32,e:38,t:'Plateau and Boulevard Saint-Joseph',s:'R',g:'r',x:'More than 5 km through the Plateau on Beaubien, Saint-Denis and Saint-Hubert, then Boulevard Saint-Joseph, with Parc du Pélican and Parc Lafond. Stations at 32, 34 (gels) and 37 km.'},
 {k:38,e:42.2,t:'Parc Maisonneuve finish',s:'R',g:'f',x:'18e Avenue, Boulevard Rosemont beside the Botanical Garden and a short stretch of Boulevard Viau, then into Parc Maisonneuve facing the Olympic Stadium. Stations at 39 and 41 km.'}],
 fu:[['On-course','Refuelling stations along the course and at the finish with water and electrolytes. Washrooms near some stations.','O'],['Aid stations (2025 route)','13 stations: km 3 water; 7 water and nutrition; 14 water and gels; 18 water and nutrition; 20 water; 24 water and nutrition; 26 water and gels; 32 water and nutrition; 34 water and gels; 37 water and nutrition; 39 and 41 water and nutrition; one after the finish.','R'],['Note','The route can change between editions. Confirm against the official runner’s guide.','O']],
 aid:[[3,'water'],[7,'water + nutrition'],[14,'water + gels'],[18,'water + nutrition'],[20,'water'],[24,'water + nutrition'],[26,'water + gels'],[32,'water + nutrition'],[34,'water + gels'],[37,'water + nutrition'],[39,'water + nutrition'],[41,'water + nutrition']],gk:[],gkn:'gels and nutrition',
 lg:[['Start and finish','Start Parc Jean-Drapeau 7:45 am. Finish Parc Maisonneuve.','O'],['Bib pickup','Only at the Marathon Expo in the days before the race. Bring valid ID and your QR code. No race-day pickup.','O'],['Bag check','On-site bag deposit; pick up with the coupon after you finish. Secure locker included.','O'],['Time limit','6 hours. Capacity 6,600.','O'],['Pace bunnies and tracking','Pace bunnies on course; timing mats give split times and the COURONS app tracks runners.','O'],['Certification','Certified by Athletics Canada and World Athletics. Boston qualifier.','O']],
 tips:['Check the date: the race moved from October (2026) to September (2027).','Learn the côte de Berri around km 10 to 16 and save legs for Saint-Joseph.','Plan fueling around the station list so you know where gels are offered.'],
 src:[['Official marathon page','https://courons.com/en/courses/marathon/42km/'],['Campus course breakdown (2025 route)','https://www.campus.coach/blog/marathon-beneva-montreal-infos-pratiques-decryptage-parcours'],['Marathon Index','https://marathon-index.com/races/montreal-marathon/course/'],['CBC on the 2017 heat cancellation','https://www.cbc.ca/news/canada/montreal/marathon-cancelled-hot-weather-montreal-1.4299352']]}
};
const RID=Object.keys(R);

/* ---------- Kit and fueling helpers ---------- */
function kit(t,wet){
 const a=t<=0?['Tights, long sleeves, gloves, a hat','A throwaway layer or garbage bag for the corral']:t<8?['Tights or shorts, a long sleeve, light gloves','A throwaway layer to toss after a few km']:t<14?['Shorts, a singlet or short sleeve','Arm sleeves or light gloves you can remove']:t<20?['Shorts and a singlet','A cap, optional']:['A light singlet, shorts and a cap','Sunscreen']
 ,w=[wet?'Cap with a brim, avoid cotton, and consider a light rain shell':'',t>=15?'Warm start: begin conservatively, drink at every station and use sponges or water to cool down':'',t>=20?'Heat risk: slow down early, consider easing your goal, and follow any heat flags or race staff instructions':''].filter(Boolean);
 return a.concat(w)}
function interp(p,x){if(x<=p[0][0])return p[0][1];for(let i=1;i<p.length;i++)if(x<=p[i][0]){const[a,b]=p[i-1],[c,d]=p[i];return b+(d-b)*(x-a)/(c-a)}return p[p.length-1][1]}

/* ---------- Training plan engine ---------- */
function peakTarget(M,Tmin,exp){
 const v=interp(M?[[180,115],[210,95],[240,80],[270,68],[300,60],[360,50]]:[[80,85],[90,75],[105,62],[120,52],[140,45]],Tmin);
 return Math.round(v*({first:.8,some:1,many:1.08}[exp]||1))}
function layout(A,ld,lifts,n,nq){
 const dist=(a,b)=>{const x=Math.abs(a-b);return Math.min(x,7-x)},oth=A.filter(d=>d!=ld),qd=[];
 for(let i=0;i<nq;i++){const c=oth.filter(d=>!qd.includes(d)).sort((a,b)=>(lifts.includes(a)-lifts.includes(b))||(Math.min(dist(b,ld),...qd.map(q=>dist(b,q)))-Math.min(dist(a,ld),...qd.map(q=>dist(a,q)))));if(c.length)qd.push(c[0])}
 const sc=d=>(lifts.includes(d)?10:0)+(dist(d,ld)==1?5:0)+(qd.some(q=>dist(d,q)==1)?3:0);
 return{qd,ez:oth.filter(d=>!qd.includes(d)).sort((a,b)=>sc(a)-sc(b)).slice(0,Math.max(0,n-1-qd.length))}}
function build(s){
 const M=s.dist=='marathon',D=M?42.195:21.0975,td=new Date();td.setHours(0,0,0,0);
 const race=new Date(s.date+'T00:00');
 if(!(race>td))return{err:'Pick a race date in the future.'};
 const rm=mon(race),W=Math.round((rm-mon(td))/6048e5)+1;
 if(W<4)return{err:'That race is under 4 weeks away. This prototype needs at least 4 weeks to build a plan.'};
 const p=s.goal/D;
 if(p<150||p>600)return{err:'That goal time looks off for this distance. Please double-check it.'};
 const A=[0,1,2,3,4,5,6].filter(d=>!s.block.includes(d));
 if(s.block.includes(s.long))return{err:'Your long run day is marked as a day you can’t run. Change one of them.'};
 if(A.length<s.days)return{err:'You can run on '+A.length+' days but asked for '+s.days+' runs a week. Lower the runs per week or free up a day.'};
 const WW=Math.min(W,24),start0=addD(rm,-7*(WW-1)),TP=M?3:2,B=WW-TP,tpf=M?[.8,.6,.4]:[.75,.5],g=s.ramp/100;
 const target=peakTarget(M,s.goal/60,s.exp),cap=Math.min(M?130:90,Math.max(target,s.km));
 const trend=[s.km];for(let i=1;i<B;i++)trend.push(Math.min(cap,trend[i-1]*(1+g)));
 const bpk=Math.max(...trend.slice(0,B)),rwd=(race.getDay()+6)%7,nq=Math.min(s.q||(bpk>=60&&s.days>=5?2:1),s.days-2),flat=['calf','achilles'].includes(s.tight),weeks=[];
 for(let i=0;i<WW;i++){
  const tpr=i>=B,cb=!tpr&&i%4==3&&i>0,vol=tpr?bpk*tpf[i-B]:cb?trend[i]*.8:trend[i];
  const lifts=s.alt?(i%2?s.liftB:s.liftA):s.liftA,phase=tpr?'Taper':i<B*.4?'Base':'Build';
  const days=[0,1,2,3,4,5,6].map(d=>({t:'rest',km:0,x:'Rest',lift:lifts.includes(d)}));
  const L=layout(A,s.long,lifts,s.days,nq);
  if(i==WW-1){
   const rn=[s.long,...L.qd,...L.ez].filter(d=>d<rwd);
   rn.forEach(d=>{const sh=d==rwd-1;days[d]={...days[d],t:'easy',km:sh?3:Math.min(8,Math.max(4,Math.round(vol/(rn.length||1)))),x:sh?'Shakeout run + 4 strides':'Easy run'}});
   days[rwd]={...days[rwd],t:'race',km:Math.round(D*10)/10,x:'Race day'};
   for(let d=rwd+1;d<7;d++)days[d].x='Recover';
  }else{
   const lk=Math.round(Math.min(M?(s.exp=='first'?32:34):22,vol*(M?.33:.3))),mlk=nq==2?Math.round(Math.min(24,vol*.2)):0,qk=Math.round(Math.max(6,vol*(nq==2?.14:.2)));
   const ek=Math.max(4,Math.round((vol-lk-qk-mlk)/Math.max(L.ez.length,1))),mp=!tpr&&!cb&&i%2==1,z=M?Math.min(Math.round(lk*.4),16):Math.round(lk*.3),st=flat?'flat':'hill',t1=Math.min(30,15+2*i),t2=Math.min(40,20+i);
   days[s.long]={...days[s.long],t:'long',km:lk,x:mp?`Long run, last ${z} km at goal pace (${pf(p)}/km)`:'Long run, easy and steady'};
   const q1=tpr?'Sharpener: 3×1 km at goal pace, 2 min jog between':cb?`Easy run + 6×20 s ${st} strides`:i<B*.4?(i%2?`Tempo: ${t1} min at threshold (${pf(p*.95)}/km)`:`Easy run + 6×20 s ${st} strides`):(i%2||flat?`Threshold: ${t2} min continuous at ${pf(p*.95)}/km`:`Intervals: 6×1 km at ${pf(p*.88)}/km, 2 min jog`);
   if(L.qd[0]!==undefined)days[L.qd[0]]={...days[L.qd[0]],t:'quality',km:qk,x:q1};
   if(L.qd[1]!==undefined)days[L.qd[1]]={...days[L.qd[1]],t:'quality',km:mlk,x:tpr||cb?'Easy medium-long run':i<B*.4?'Steady medium-long run, last 15 min moderate':`Medium-long run, ${Math.round(mlk*.4)} km at goal pace (${pf(p)}/km)`};
   L.ez.forEach(d=>{days[d]={...days[d],t:'easy',km:ek,x:'Easy run'+(lifts.includes(d)?' (lift day, keep it easy)':'')}});
  }
  weeks.push({i,start:addD(start0,7*i),phase,cb,days,vol:Math.round(days.reduce((a,d)=>a+d.km,0))});
 }
 const dm={'5K':5,'10K':10,'Half':21.0975,'Marathon':42.195},rt=pt(s.rt);let warn='';
 if(s.rd&&rt){const pr=rt*Math.pow(D/dm[s.rd],1.06);if(s.goal<pr*.93)warn=`Your goal is about ${Math.round((1-s.goal/pr)*100)}% faster than your recent result suggests (around ${tf(pr)}). It’s possible with a strong block, but consider a safer target near ${tf(pr*.97)}.`}
 const peak=Math.round(Math.max(...weeks.filter(w=>w.phase!='Taper').map(w=>w.vol))),short=peak<target*.9?`In the ${WW} weeks you have, a safe ramp from ${s.km} km gets you to about ${peak} km a week. The guideline for a ${tf(s.goal)} ${M?'marathon':'half marathon'} is about ${target} km. Starting earlier, a more assertive ramp or a more modest goal would close the gap.`:'';
 const tnote=s.tight=='none'?'':flat?'Because of your '+s.tight+', the plan uses flat strides and no fast interval sessions.':'You flagged a tight '+s.tight+'. Keep easy days truly easy and back off if it gets worse.';
 return{M,D,p,WW,weeks,race,warn,short,tnote,peak,target,cw:Math.min(WW-1,Math.max(0,Math.round((mon(td)-start0)/6048e5)))};
}
function adj(P,LOG,FLAG){
 const td=new Date();td.setHours(0,0,0,0);
 const out=P.weeks.map(w=>({...w,days:w.days.map(d=>({...d})),notes:[]}));
 out.forEach((w,i)=>{
  const fl=FLAG[i],miss=w.days.filter((d,j)=>LOG[i+'-'+j]=='missed'&&d.t!='rest').length,nx=out[i+1],fut=j=>addD(w.start,j)>=td&&LOG[i+'-'+j]!='done';
  if(fl=='sick'){
   w.days.forEach((d,j)=>{if(fut(j)&&d.t!='rest'&&d.t!='race'){d.t='easy';d.km=Math.min(d.km,4);d.x='Rest, or a very easy 20 to 30 min only if you feel fine'}});
   w.notes.push('Sick: rest or very easy only this week. Next week is eased back by 20%, with no hard workouts.');
   if(nx){nx.notes.push('Eased back after illness: 20% less volume and no hard workouts.');nx.days.forEach(d=>{if(d.t=='quality'){d.t='easy';d.x='Easy run + 4 strides (workout skipped after illness)'}d.km=Math.round(d.km*.8)})}
  }
  if(fl=='travel'){
   w.days.forEach((d,j)=>{if(!fut(j))return;if(d.t=='quality'||d.t=='long'){d.km=Math.round(d.km*.75);d.t='easy';d.x='Travel week: easy run, hard session skipped'}else if(d.t=='easy')d.km=Math.round(d.km*.8)});
   w.notes.push('Travelling: remaining runs are easy and shorter. No make-up runs needed.');
  }
  const ml=w.days.findIndex((d,j)=>d.t=='long'&&LOG[i+'-'+j]=='missed');
  if(ml>-1)w.notes.push('Missed long run: skipped, not doubled up. Your next long run stays as planned.');else if(miss==1)w.notes.push('Missed run: skipped. No make-up needed.');
  if(miss>=2&&nx){nx.days.forEach(d=>d.km=Math.round(d.km*.9));nx.notes.push('Held back 10% after 2 or more skipped runs last week.')}
  w.vol=Math.round(w.days.reduce((a,d)=>a+d.km,0));
 });
 return{...P,weeks:out};
}

if(typeof document!=='undefined'){
/* ---------- App state, views ---------- */
const sv={get(){try{return JSON.parse(localStorage.getItem('pl2'))}catch(e){return null}},set(o){try{localStorage.setItem('pl2',JSON.stringify(o))}catch(e){}}};
let V={v:'home',r:'toronto',tab:'over'},ST=null,LOG={},FLAG={},CW=0,PTAB='week',P=null,A=null,KT={},FP={h:'3',m:'30',c:'auto'};
const save=()=>sv.set({S:ST,LOG,FLAG,CW});
const val=id=>$$('#'+id+' .on').map(b=>b.dataset.v);
function chips(id,vals,lab,multi,sel){const el=$('#'+id);if(!el)return;
 el.innerHTML=vals.map((v,i)=>`<button type="button" class="chip${sel.includes(v)?' on':''}" data-v="${v}">${lab[i]}</button>`).join('');
 el.onclick=e=>{const b=e.target.closest('button');if(!b)return;if(multi)b.classList.toggle('on');else{$$('#'+id+' .chip').forEach(x=>x.classList.remove('on'));b.classList.add('on')}}}

function home(){
 return `<div style="padding:8px 0 4px"><h1>Know your race before you run it</h1>
 <p class="lead">Pick a Canadian marathon and get everything first-timers search for, in one place: typical race-day weather, what to wear, a km-by-km walkthrough of the course, where the fuel is, and how race morning works.</p><div class="lanes" aria-hidden="true"></div></div>
 <h2 style="margin-top:20px">Choose your race</h2><div class="grid">${RID.map(k=>{const r=R[k];return `<a href="#" class="rc" data-go="race:${k}"><b>${r.n}</b><span class="sub">${r.c}</span><p style="margin:8px 0 2px">${r.dl}</p><span class="sub">${r.st} start, ${r.gt} climb</span><p class="sub" style="margin-top:8px">${r.pitch}</p></a>`}).join('')}</div>
 <div class="card"><h2>What you get on every race page</h2>
 <ul style="margin:6px 0;padding-left:20px"><li><b>Weather history and what to wear.</b> Typical conditions for the race date, plus a slider that turns the temperature into a kit list.</li><li><b>Course walkthrough.</b> Tap through the course section by section: terrain, climbs, crowds and where the fuel is.</li><li><b>Fuel and aid stations.</b> What is on course, which stations give gels, and a fuel plan built from your goal time.</li><li><b>Race-day logistics.</b> Start, corrals, bag check, transit, cut-offs and a race-morning timeline counted back from the gun.</li><li><b>Optional training plan.</b> Built around the race date, with your lifting days, days off and realistic weekly distance.</li></ul></div>
 <div class="card"><h2>How it works</h2><div class="row"><div><b>1. Pick your race</b><p class="sub">Five big Canadian marathons to start.</p></div><div><b>2. Explore the race</b><p class="sub">Weather, kit, course, fuel and logistics, one tab each.</p></div><div><b>3. Add your goal</b><p class="sub">Get a fuel plan, a pacing plan and, if you want, a training plan.</p></div></div></div>
 <div class="card"><h2>Where the information comes from</h2><p>Every fact is tagged <span class="tag O">Official</span> when it comes from the race organizer, <span class="tag R">Reported</span> when it comes from a third-party source, and <span class="tag E">Estimate</span> when it is derived. Anything we couldn’t confirm says so and points to the official guide. Each race page lists its sources.</p></div>
 <div class="card"><h2>Training plan (optional)</h2><p>Set your goal, weeks and weekly schedule, including alternating-week lifting and days you can’t run. The plan sets its peak week from your goal time, not just your current mileage.</p><button class="chip on" data-go="plan">Build a training plan</button></div>`}

function raceView(k){
 const r=R[k],tabs=[['over','Overview'],['wx','Weather and kit'],['course','Course'],['fuel','Fuel and aid'],['day','Race day'],['plan','Training plan']];
 return `<a href="#" class="sub" data-go="home">← All races</a><h1 style="font-size:clamp(26px,6vw,38px)">${r.n}</h1><p class="lead" style="font-size:16px">${r.c}, ${r.dl}</p>
 <div class="kv"><div>Start<b>${r.st}</b></div><div>Climb<b>${r.gt}</b></div><div>Time limit<b>${r.lim}</b></div><div>Profile<b>${r.prof}</b></div></div>
 <div class="tabs">${tabs.map(([t,l])=>`<button class="chip${V.tab==t?' on':''}" data-tab="${t}">${l}</button>`).join('')}</div><div id="pane">${pane(k)}</div>`}
function pane(k){const t=V.tab;return t=='over'?overV(k):t=='wx'?wxV(k):t=='course'?courseV(k):t=='fuel'?fuelV(k):t=='day'?dayV(k):'<div id="planbox">'+planBox(k)+'</div>'}

function overV(k){const r=R[k];
 return `<div class="card"><h2>At a glance</h2><ul class="tl"><li><b>Date</b><span>${r.dl} (2027 date from organizer listings; confirm on the official site)</span></li><li><b>Start</b><span>${r.stp}, ${r.st}</span></li><li><b>Finish</b><span>${r.fin}</span></li><li><b>Climb</b><span>${r.gt} <span class="tag ${r.gn.startsWith('official')?'O':'R'}">${r.gn}</span></span></li><li><b>Field</b><span>${r.cap}</span></li></ul></div>
 <div class="card"><h2>First-timer checklist</h2><ul style="margin:6px 0;padding-left:20px">${r.tips.map(t=>`<li>${t}</li>`).join('')}</ul></div>
 <div class="card"><h2>Sources</h2><ul style="margin:6px 0;padding-left:20px">${r.src.map(([l,u])=>`<li>${link(l,u)}</li>`).join('')}</ul><p class="hint">Courses and times change. Treat the official race guide as the final word.</p></div>`}

function wxV(k){const r=R[k],w=r.wx,s=w.s,mid=Math.round((s[0]+s[1])/2);
 if(KT[k]===undefined)KT[k]=mid;
 const sp=w.sp?`<h3>Daily average temperature, ${w.spl} ${tg('E')}</h3><div class="bars">${[['Cooler',w.sp[0],w.sp[3]],['Typical',w.sp[1],w.sp[4]],['Warmer',w.sp[2],w.sp[5]]].map(([l,t,d])=>`<div><span style="background:none">${l}</span><span style="width:${Math.max(6,Math.min(100,(t+5)*3.2))}%"></span><b>${t}°</b></div>`).join('')}</div><p class="hint">Cooler, typical and warmer days from 20 years of NASA MERRA-2 data (RunDida). Dew points: ${w.sp[3]}, ${w.sp[4]} and ${w.sp[5]} °C. Reanalysis data is a guide, not a race-day record.</p>`:'';
 return `<div class="card"><h2>Typical weather, ${w.m}</h2><div class="kv"><div>Average high<b>${w.hi} °C</b></div><div>Average low<b>${w.lo} °C</b></div><div>Rain days<b>${w.rd}</b></div></div><p class="hint">Monthly averages from Marathon Index. Typical climate, not a forecast or race-day record. ${tg('R')}</p>${sp}
 <p>${w.sn}. ${tg('R')}</p>${w.nt.map(n=>`<div class="note">${n}</div>`).join('')}</div>
 <div class="card"><h2>What should I wear?</h2><p class="sub">Set the temperature at the start. Use your own forecast closer to race day.</p>
 <div class="chips" style="margin:8px 0">${[['Cooler',s[0]],['Typical',mid],['Warmer',s[1]]].map(([l,t])=>`<button class="chip" data-kt="${t}">${l} (${t} °C)</button>`).join('')}</div>
 <label for="kt">Start temperature: <b id="ktv">${KT[k]} °C</b></label><input id="kt" type="range" min="-5" max="30" value="${KT[k]}"><label class="ck1"><input type="checkbox" id="kw"> Rain in the forecast</label><div id="kitOut">${kitOut(KT[k],false)}</div></div>`}
function kitOut(t,wet){return `<ul class="tl">${kit(t,wet).map(x=>`<li><span>${x}</span></li>`).join('')}</ul>`}

function courseV(k){const r=R[k],S=r.st_,i=Math.min(V.si||0,S.length-1);V.si=i;
 const strip=S.map((s,j)=>s.k===undefined?'':`<i class="t-${s.e==s.k?'p':s.g||'f'}${j==i?' sel':''}" data-stop="${j}" title="${esc(s.t)}" style="left:${s.k/42.195*100}%;width:${s.e==s.k?1.2:(s.e-s.k)/42.195*100}%"></i>`).join('');
 return `<div class="card"><h2>Course walkthrough</h2><p class="sub">Tap a section on the bar, or use the arrows. Sections without km marks are listed in order but not placed on the bar.</p>
 <div class="strip" aria-label="Course from 0 to 42.2 km">${strip}</div><div class="leg"><span>0 km</span><span style="margin-left:auto">42.2 km</span></div>
 <div class="leg" style="margin-top:6px"><span><b class="t-f"></b>Flat</span><span><b class="t-r"></b>Rolling</span><span><b class="t-u"></b>Climb</span><span><b class="t-d"></b>Descent</span><span><b class="t-p"></b>Marker</span></div><p class="hint">Terrain colours are a guide from the notes below, not a measured elevation profile. Course climb: ${r.gt}.</p>
 <div id="stopOut">${stopOut(k,i)}</div></div>
 <div class="card"><h2>All sections</h2>${S.map((s,j)=>`<p><a href="#" class="l" data-stop="${j}"><b>${s.k===undefined||/^\d/.test(s.t)?'':(s.e==s.k?s.k+' km: ':s.k+' to '+s.e+' km: ')}${esc(s.t)}</b></a> ${tg(s.s)}</p>`).join('')}<p class="hint">${link('Open the official course guide','' +r.src[0][1])}. Courses can change, so check the interactive map the race publishes.</p></div>`}
function stopOut(k,i){const S=R[k].st_,s=S[i],km=s.k===undefined?'No published km marks':s.e==s.k?`At ${s.k} km`:`${s.k} to ${s.e} km`;
 return `<div class="row" style="align-items:center;flex-wrap:nowrap;margin-top:10px"><button class="chip" style="flex:0 0 52px;min-width:0" data-stopn="-1" aria-label="Previous section" ${i<1?'disabled':''}>←</button><div style="text-align:center"><b>${esc(s.t)}</b>${tg(s.s)}<br><span class="sub">${km}, section ${i+1} of ${S.length}</span></div><button class="chip" style="flex:0 0 52px;min-width:0" data-stopn="1" aria-label="Next section" ${i>=S.length-1?'disabled':''}>→</button></div><p style="margin-top:10px">${s.x}</p>`}

function fuelV(k){const r=R[k];
 return `<div class="card"><h2>What’s on course</h2><ul class="tl">${r.fu.map(([a,b,s])=>`<li><b style="min-width:110px">${a}</b><span>${b} ${tg(s)}</span></li>`).join('')}</ul><p class="hint">Test any on-course product in training before race day.</p></div>
 <div class="card"><h2>Your fuel plan</h2><p class="sub">Enter your goal. We’ll turn it into when and how much to take, and match it to the course where we know the stations.</p>
 <div class="row"><div><label for="fh">Goal hours</label><input id="fh" type="number" min="2" max="7" value="${FP.h}"></div><div><label for="fm">Minutes</label><input id="fm" type="number" min="0" max="59" value="${FP.m}"></div><div><label for="fc">Carbs per hour</label><select id="fc">${['auto','45','60','75','90'].map(v=>`<option value="${v}"${FP.c==v?' selected':''}>${v=='auto'?'Pick for me (60 g)':v+' g'}</option>`).join('')}</select></div></div>
 <div id="fuelOut">${fuelOut(k)}</div></div>`}
function fuelOut(k){const r=R[k],T=(+FP.h*3600)+(+FP.m*60),c=FP.c=='auto'?60:+FP.c,per=Math.round(c/2);
 if(!T||T<7200)return '<p class="hint">Enter a goal of at least 2 hours.</p>';
 const sp=T/42.195,rows=[];for(let m=30;m*60<T-600;m+=30){const km=m*60/sp;let how='Carry your own gel or chew';
  if(r.aid){const n=r.aid.filter(a=>/gels|nutrition/.test(a[1])).sort((a,b)=>Math.abs(a[0]-km)-Math.abs(b[0]-km))[0];if(n&&Math.abs(n[0]-km)<=2.5)how=`Station at km ${n[0]} (${n[1]}). ${tg('R')}`}
  else if(r.gk&&r.gk.length){const n=r.gk.slice().sort((a,b)=>Math.abs(a-km)-Math.abs(b-km))[0];if(Math.abs(n-km)<=2.5)how=`${r.gkn} at about km ${n}. ${tg(r.gk===r.gk&&r.n.includes('Ottawa')?'R':'O')}`}
  rows.push(`<tr><td>${Math.floor(m/60)}:${String(m%60).padStart(2,'0')}</td><td>km ${km.toFixed(1)}</td><td>${per} g (about ${Math.round(per/25*10)/10} gels)</td><td style="white-space:normal">${how}</td></tr>`)}
 return `<div class="scroll"><table><tr><th>Time</th><th>You’re at (even pace)</th><th>Carbs</th><th>Where from</th></tr><tr><td>−0:15</td><td>Start</td><td>${per} g</td><td>Carry your own</td></tr>${rows.join('')}</table></div><p class="hint">Even pace is ${pf(sp)} per km. Intake every 30 minutes at half your hourly amount (gels counted as 25 g each). Add 150 to 250 ml of fluid at stations, more in the heat. Rehearse this on 2 or 3 long runs.</p>`}

function dayV(k){const r=R[k],now=r.sh*60+r.sm,clk=o=>{const m=((now+o)%1440+1440)%1440;return Math.floor(m/60)+':'+String(m%60).padStart(2,'0')};
 const ms=[[-180,'Wake up and drink 400 to 500 ml of water'],[-150,'Eat a breakfast you have tested in training'],[-90,'Leave for the start with your gear checked'],[-45,'Bathroom, bag drop if offered, a short easy jog and a few strides'],[-15,'Gel and sips, then move into your corral'],[0,'Start. Hold the first 5 km a touch easier than goal pace']];
 return `<div class="card"><h2>Race morning, counted back from ${r.st}</h2><ul class="tl">${ms.map(([o,x])=>`<li><b>${clk(o)}</b><span>${x}</span></li>`).join('')}</ul><p class="hint">A generic timeline. Adjust for your travel time to the start and the race’s own corral and bag-check times below. ${tg('E')}</p></div>
 <div class="card"><h2>Logistics</h2><ul class="tl">${r.lg.map(([a,b,s])=>`<li><b style="min-width:110px">${a}</b><span>${b} ${tg(s)}</span></li>`).join('')}</ul></div>`}

/* ---------- Plan UI ---------- */
function planBox(rid){
 if(ST&&PTAB!='edit'){P=build(ST);if(P.err){ST=null;return planForm(rid)}A=adj(P,LOG,FLAG);return planRes()}
 return planForm(rid)}
function planForm(rid){const s=ST||{},sel=s.race||rid||'toronto';
 return `<div class="card"><h2>Training plan</h2><p class="sub">Tailor it as much as you like. Only the race, goal and current weekly distance are required.</p>
 <label for="pr">Race</label><select id="pr">${RID.map(k=>`<option value="${k}"${k==sel?' selected':''}>${R[k].n}, ${R[k].dl}</option>`).join('')}<option value="custom"${sel=='custom'?' selected':''}>Another race (enter the date)</option></select>
 <div class="row"><div><label>Distance</label><div class="chips" id="pdist"></div></div></div>
 <div class="row"><div><label for="pdt">Race date</label><input id="pdt" type="date" value="${s.date||R[sel==='custom'?'toronto':sel].d}"></div><div><label>Goal finish time</label><div class="row"><input id="pgh" type="number" min="0" max="9" placeholder="hours" value="${s.gh||''}" aria-label="Goal hours"><input id="pgm" type="number" min="0" max="59" placeholder="minutes" value="${s.gm||''}" aria-label="Goal minutes"></div></div></div>
 <label>Marathon experience</label><div class="chips" id="pexp"></div>
 <label for="pkm">Roughly how many km do you run per week now?</label><input id="pkm" type="number" min="10" max="200" value="${s.km||30}">
 <label>Runs per week</label><div class="chips" id="pdays"></div>
 <label>Long run day</label><div class="chips" id="plong"></div>
 <label>Days you can’t run <span class="hint">(work, family, anything)</span></label><div class="chips" id="pblock"></div>
 <label>Lifting days, week A</label><div class="chips" id="pla"></div>
 <label class="ck1"><input type="checkbox" id="palt"${s.alt?' checked':''}> I lift on different days every other week (A/B weeks)</label>
 <label>Lifting days, week B <span class="hint">(only used when the box above is ticked)</span></label><div class="chips" id="plb"></div>
 <div class="row"><div><label for="pq">Hard sessions per week</label><select id="pq"><option value="0">Pick for me</option><option value="1">1</option><option value="2">2</option></select></div><div><label for="pramp">How fast to build</label><select id="pramp"><option value="6">Careful (6% a week)</option><option value="8">Standard (8% a week)</option><option value="10">Assertive (10% a week)</option></select></div></div>
 <div class="row"><div><label for="prd">Recent race</label><select id="prd"><option value="">No recent result</option><option>5K</option><option>10K</option><option>Half</option><option>Marathon</option></select></div><div><label for="prt">Finish time</label><input id="prt" placeholder="mm:ss or h:mm:ss" value="${esc(s.rt||'')}"></div></div>
 <label for="ptg">Anything tight or sore?</label><select id="ptg"><option value="none">Nothing</option><option value="calf">Calf</option><option value="achilles">Achilles</option><option value="knee">Knee</option><option value="hip">Hip</option><option value="shin">Shin</option></select>
 <label for="pnote">Anything else the plan should know?</label><textarea id="pnote" rows="3" placeholder="For example: I travel for work every third week, or I play soccer on Thursdays.">${esc(s.note||'')}</textarea><p class="hint">Prototype note: your notes are saved and shown with your plan, but the rules above don’t read them yet. Use the options for anything the plan should act on.</p>
 <div id="perr"></div><button class="btn p" id="pgo" type="button">Build my plan</button></div>`}
function planInit(){const s=ST||{},D7=[0,1,2,3,4,5,6].map(String);
 if(!$('#pdist'))return;
 chips('pdist',['marathon','half'],['Marathon','Half marathon'],0,[s.dist||'marathon']);
 chips('pexp',['first','some','many'],['First marathon','1 to 3 before','4 or more'],0,[s.exp||'some']);
 chips('pdays',['3','4','5','6'],['3','4','5','6'],0,[String(s.days||5)]);
 chips('plong',D7,DN,0,[String(s.long??6)]);
 chips('pblock',D7,DN,1,(s.block||[]).map(String));chips('pla',D7,DN,1,(s.liftA||[]).map(String));chips('plb',D7,DN,1,(s.liftB||[]).map(String));
 $('#pq').value=String(s.q||0);$('#pramp').value=String(s.ramp||8);$('#prd').value=s.rd||'';$('#ptg').value=s.tight||'none'}
function planRead(){const g=k=>$('#'+k).value;
 return{race:g('pr'),dist:val('pdist')[0],date:g('pdt'),gh:g('pgh'),gm:g('pgm'),goal:(+g('pgh')||0)*3600+(+g('pgm')||0)*60,exp:val('pexp')[0],km:+g('pkm')||0,days:+val('pdays')[0],long:+val('plong')[0],block:val('pblock').map(Number),liftA:val('pla').map(Number),alt:$('#palt').checked,liftB:val('plb').map(Number),q:+g('pq'),ramp:+g('pramp'),rd:g('prd'),rt:g('prt'),tight:g('ptg'),note:g('pnote')}}
function planGo(){const s=planRead();let e='';
 if(!s.date)e='Pick your race date.';else if(!s.goal)e='Enter a goal finish time in hours and minutes.';else if(s.km<10)e='Enter your current weekly distance (at least 10 km).';
 else if(s.liftA.includes(s.long)||(s.alt&&s.liftB.includes(s.long)))e='Your long run day can’t also be a lifting day. Change one of them.';
 const T=!e&&build(s);if(T&&T.err)e=T.err;
 $('#perr').innerHTML=e?`<div class="err">${e}</div>`:'';if(e)return;
 ST=s;LOG={};FLAG={};PTAB='week';CW=T.cw;save();$('#planbox').innerHTML=planBox(s.race);}
function planRes(){const s=ST,p=P.p;
 return `<div class="card"><h2>${P.WW} weeks to ${R[s.race]?R[s.race].n:'race day'}</h2><div class="sub">Race day is ${P.race.toLocaleDateString('en-CA',{weekday:'long',month:'long',day:'numeric',year:'numeric'})}</div>
 <div class="kv"><div>Goal<b>${tf(s.goal)}</b></div><div>Goal pace<b>${pf(p)}/km</b></div><div>Easy<b>${pf(p*1.2)} to ${pf(p*1.3)}</b></div><div>Threshold<b>${pf(p*.95)}/km</b></div><div>Peak week<b>${P.peak} km</b></div><div>Guideline peak<b>${P.target} km</b></div></div>
 ${P.short?`<div class="note">${P.short}</div>`:''}${P.warn?`<div class="note">${P.warn}</div>`:''}${P.tnote?`<div class="note">${P.tnote}</div>`:''}${s.note?`<div class="note"><b>Your notes:</b> ${esc(s.note)}</div>`:''}
 <p class="hint">Peak weekly distance is set from your goal time and experience (a general coaching guideline, not a guarantee), then limited by a safe weekly build. ${tg('E')}</p></div>
 <div class="tabs">${[['week','This week'],['plan','Full plan'],['edit','Edit my answers']].map(([k,l])=>`<button class="chip${PTAB==k?' on':''}" data-ptab="${k}">${l}</button>`).join('')}</div><div id="ppane">${PTAB=='plan'?planV():weekV()}</div>`}
function paceTxt(d){const p=P.p;return d.t=='easy'?`Easy pace ${pf(p*1.2)} to ${pf(p*1.3)}/km`:d.t=='long'?`Long run pace ${pf(p*1.12)} to ${pf(p*1.22)}/km`:d.t=='quality'?'Includes warm-up and cool-down':d.t=='race'?`Goal pace ${pf(p)}/km`:''}
function weekV(){const w=A.weeks[CW];
 return `<div class="row" style="align-items:center;margin-bottom:6px;flex-wrap:nowrap"><button class="chip" style="flex:0 0 52px;min-width:0" data-nav="-1" aria-label="Previous week" ${CW<1?'disabled':''}>←</button><div style="text-align:center"><b>Week ${CW+1} of ${P.WW}</b><br><span class="sub">${fd(w.start)} to ${fd(addD(w.start,6))}, ${w.phase}${w.cb?' (cutback)':''}, ${w.vol} km</span></div><button class="chip" style="flex:0 0 52px;min-width:0" data-nav="1" aria-label="Next week" ${CW>=P.WW-1?'disabled':''}>→</button></div>`
 +w.notes.map(n=>`<div class="note">${n}</div>`).join('')
 +w.days.map((d,j)=>{const key=CW+'-'+j,st=LOG[key],run=d.t!='rest'&&d.t!='race';
  return `<div class="day ${d.t}${st=='done'?' done':''}"><div><b>${DN[j]}</b><small>${fd(addD(w.start,j))}</small></div><div><b>${d.x}${d.km?', '+d.km+' km':''}</b><small>${d.lift?'Lift day. ':''}${paceTxt(d)}</small></div>${run?`<div class="ck"><button class="chip${st=='done'?' on':''}" data-log="${key}" data-v="done">Done</button><button class="chip${st=='missed'?' on':''}" data-log="${key}" data-v="missed">Skipped</button></div>`:''}</div>`}).join('')
 +`<div class="card"><b>Did life happen this week?</b><div class="chips" style="margin-top:8px">${[['sick','I’m sick'],['travel','I’m travelling'],['','Back to normal']].map(([v,l])=>`<button class="chip${(FLAG[CW]||'')==v?' on':''}" data-flag="${v}">${l}</button>`).join('')}</div><div class="hint" style="margin-top:8px">The rest of your plan rebalances automatically. Skipped runs are never doubled up.</div></div>`}
function planV(){
 return `<div class="scroll"><table><tr><th>Wk</th><th>Starts</th><th>Phase</th><th>km</th>${DN.map(d=>`<th>${d}</th>`).join('')}</tr>${A.weeks.map((w,i)=>`<tr data-wk="${i}" style="cursor:pointer${i==CW?';background:var(--soft)':''}"><td>${i+1}</td><td>${fd(w.start)}</td><td>${w.phase}${w.cb?' (cutback)':''}</td><td>${w.vol}</td>${w.days.map(d=>`<td><span class="g ${d.t}">${d.t=='rest'?'–':d.km}</span></td>`).join('')}</tr>`).join('')}</table></div><div class="hint" style="margin-top:8px">Teal is easy, amber is a workout, blue is the long run, pink is race day. Tap a week to open it.</div>`}

function render(){
 const el=$('#app');
 if(V.v=='home')el.innerHTML=home();
 else if(V.v=='race')el.innerHTML=raceView(V.r);
 else el.innerHTML=`<a href="#" class="sub" data-go="home">← All races</a><h1 style="font-size:clamp(26px,6vw,38px)">Training plan</h1><div id="planbox">${planBox('toronto')}</div>`;
 planInit();
}
function go(v,r,tab){V={v,r:r||V.r,tab:tab||'over',si:0};render();scrollTo(0,0)}

document.addEventListener('click',e=>{
 const b=e.target.closest('[data-go],[data-tab],[data-stop],[data-stopn],[data-kt],[data-ptab],[data-nav],[data-log],[data-flag],[data-wk],#pgo');if(!b)return;
 if(b.tagName=='A')e.preventDefault();const d=b.dataset;
 if(b.id=='pgo'){planGo();return}
 if(d.go){const[a,c]=d.go.split(':');go(a,c);return}
 if(d.tab){V.tab=d.tab;V.si=0;$$('[data-tab]').forEach(x=>x.classList.toggle('on',x.dataset.tab==V.tab));$('#pane').innerHTML=pane(V.r);planInit();return}
 if(d.stop!==undefined){V.si=+d.stop;$('#pane').innerHTML=pane(V.r);return}
 if(d.stopn!==undefined){V.si+=+d.stopn;$('#pane').innerHTML=pane(V.r);return}
 if(d.kt!==undefined){KT[V.r]=+d.kt;$('#pane').innerHTML=pane(V.r);return}
 if(d.ptab){PTAB=d.ptab;$('#planbox').innerHTML=planBox(V.r);planInit();return}
 if(d.nav!==undefined){CW+=+d.nav}
 else if(d.log){if(LOG[d.log]==d.v)delete LOG[d.log];else LOG[d.log]=d.v}
 else if(d.flag!==undefined){if(d.flag)FLAG[CW]=d.flag;else delete FLAG[CW]}
 else if(d.wk!==undefined){CW=+d.wk;PTAB='week'}
 save();A=adj(P,LOG,FLAG);$('#planbox').innerHTML=planBox(V.r);
});
document.addEventListener('input',e=>{const t=e.target;
 if(t.id=='kt'){KT[V.r]=+t.value;$('#ktv').textContent=t.value+' °C';$('#kitOut').innerHTML=kitOut(+t.value,$('#kw').checked)}
 else if(t.id=='kw')$('#kitOut').innerHTML=kitOut(+$('#kt').value,t.checked);
 else if(t.id=='fh'||t.id=='fm'||t.id=='fc'){FP={h:$('#fh').value,m:$('#fm').value,c:$('#fc').value};$('#fuelOut').innerHTML=fuelOut(V.r)}
 else if(t.id=='pr'&&R[t.value]){$('#pdt').value=R[t.value].d}
});
const sd=sv.get();if(sd&&sd.S){const T=build(sd.S);if(!T.err){ST=sd.S;LOG=sd.LOG||{};FLAG=sd.FLAG||{};CW=sd.CW||0}}
render();
}
</script>
</body>
</html>
