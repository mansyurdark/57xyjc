## referensi-foto
- Foto asli 1: https://azimporter.com/media/catalog/product/cache/1/image/1800x/040ec09b1e35df139433887a97daa66f/0/4/04_46.jpg
- Foto asli 2: https://cbu01.alicdn.com/img/ibank/O1CN01ivGtmC1TELaa1D6Uv_!!3082002350-0-cib.jpg
- Foto asli 3: https://images.cdon.com/images/f_auto/t_600x600/cdon-prod/d806d12fee90461e/a791fa5c5511/foam-glider-airplane-toy-yard-beach-portable-hand-launched-aeroplane-for-children-red
- Ciri visual dari foto-foto itu: badan silinder ramping dari busa EPS/EPP berpori dengan permukaan berbintik halus; sayap lebar dan rata, menyapu sedikit ke belakang dengan ujung membulat; ekor dengan stabilisator horizontal dan sirip tegak; hidung dilengkapi bantalan hitam; warna yang umum biru, putih, dan merah, tanpa mesin atau baling-baling.

## naskah.md
```
# Naskah — Kenapa pesawat busa terbang?
| # | yang terlihat | kalimat VO | perkiraan detik |
| 1 | Taman dari atas: pesawat busa biru-putih tergeletak di atas meja piknik kayu, rumput hijau di sekelilingnya. | Kenapa pesawat busa bisa terbang jauh, padahal dia tidak punya mesin, baling-baling, atau baterai sama sekali? | 7 |
| 2 | Kamera menyelam ke meja, lingkaran zoom membuka studio gelap; pesawat busa utuh melayang, label sayap, ekor, dan badan busa muncul. | Jawabannya ada di dua hal: sayapnya yang lebar dan melengkung, dan badannya yang terbuat dari busa yang sangat ringan. | 7 |
| 3 | Sayap kanan terangkat dan memudar; bidang potong menyapu dan membelah sayap kiri. | Kita belah sayapnya dan lihat penampangnya: bagian atasnya melengkung, sementara bagian bawahnya hampir rata. | 6 |
| 4 | Penampang airfoil kuning terlihat; butir udara bercahaya mulai mengalir di atas dan di bawah sayap. | Bentuk melengkung itu yang membuat udara di atas sayap mengalir lebih cepat daripada udara di bawah sayap. | 7 |
| 5 | Aliran atas bergerak lebih cepat, label "udara cepat, tekanan kecil" dan "udara lambat, tekanan besar". | Udara yang mengalir cepat tekanannya menjadi kecil, udara yang mengalir lambat tekanannya besar, dan selisih itu mengangkat sayap ke atas. | 8 |
| 6 | Panah cahaya besar menunjuk ke atas dari sayap, panah kecil menunjuk ke bawah; label besar "GAYA ANGKAT". | Itulah gaya angkat: sayap membelokkan udara ke bawah, dan udara membalas dengan mendorong pesawat ke atas. | 7 |
| 7 | Pesawat utuh lagi, melayang pelan; label ekor stabil dan badan busa ringan. | Karena badannya busa yang ringan sekali, gaya angkat yang kecil pun sudah cukup untuk menahan pesawat melayang di udara. | 8 |
| 8 | Lingkaran menutup kembali ke taman; pesawat meluncur di atas rumput dan mendarat dengan lembut. | Sementara itu ekornya menjaga pesawat tetap lurus dan stabil, sampai kecepatannya habis dan dia mendarat dengan lembut di rumput. | 8 |
```
Total naskah ±140 kata (±54 detik VO pada 2,6 kata/detik; durasi video 60 detik).

## scene.html
```html
<!--@TITLE Kenapa pesawat busa terbang? — gaya Isometrik Dibongkar-->
<!--@RASIO 9:16-->
<!--@HEAD-->
<link href="https://fonts.googleapis.com/css2?family=Overpass:wght@600;800;900&family=Overpass+Mono:wght@500;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
:root{--fj:'Overpass',sans-serif;--fm:'Overpass Mono',monospace}
#langit{position:absolute;inset:0;background:linear-gradient(180deg,var(--l1) 0%,var(--l2) 60%,var(--l3) 100%)}
#dunia{position:absolute;inset:0}
#dunia canvas,#makro canvas{position:absolute;left:0;top:0;display:block}
#makro{position:absolute;inset:0;z-index:3;display:none}
#studio{position:absolute;inset:0;background:radial-gradient(ellipse 95% 70% at 50% 44%,var(--s1) 0%,var(--s2) 55%,var(--s3) 100%)}
#studio:after{content:'';position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,.035) 2px,transparent 2px),linear-gradient(90deg,rgba(255,255,255,.035) 2px,transparent 2px);background-size:72px 72px;background-position:36px 36px}
#iris{position:absolute;inset:0;z-index:4;pointer-events:none;overflow:visible}
#vig{position:absolute;inset:0;z-index:5;pointer-events:none;background:radial-gradient(ellipse 85% 70% at 50% 46%,rgba(0,0,0,0) 58%,rgba(20,16,10,.32) 100%)}
#garis{position:absolute;inset:0;z-index:9;pointer-events:none;overflow:visible}
#tanda{position:absolute;inset:0;z-index:10;pointer-events:none}
.lt{position:absolute;white-space:nowrap;font:700 44px/1 var(--fm);letter-spacing:.03em;color:#fff;text-transform:uppercase;padding:0 2px 14px;
  text-shadow:0 2px 2px rgba(0,0,0,.75),0 0 10px rgba(0,0,0,.55),0 0 26px rgba(0,0,0,.35)}
.lt small{display:block;font:600 32px/1 var(--fj);letter-spacing:0;text-transform:none;margin-top:10px;color:#eef8ff}
.lt i{position:absolute;left:0;right:0;bottom:0;height:4px;background:#fff;box-shadow:0 1px 3px rgba(0,0,0,.7);transform-origin:0 50%}
.lt.r i{transform-origin:100% 50%}
.lt.big{font:900 64px/1 var(--fj);letter-spacing:.02em;padding-bottom:14px;color:var(--tb)}
.lt.big small{font:700 34px/1 var(--fj);margin-top:10px}
.lt.big i{height:5px;background:var(--alir)}
.lt.am.big{color:var(--ta)}.lt.am.big i{background:var(--aks)}
.dot{position:absolute;width:18px;height:18px;margin:-9px 0 0 -9px;border-radius:50%;background:var(--alir);
  box-shadow:0 0 0 5px color-mix(in srgb,var(--alir) 30%,transparent),0 0 18px var(--alir),0 1px 3px rgba(0,0,0,.6)}
.dot.am{background:var(--aks);box-shadow:0 0 0 5px color-mix(in srgb,var(--aks) 30%,transparent),0 0 18px var(--aks),0 1px 3px rgba(0,0,0,.6)}
#jejak{position:absolute;left:70px;top:190px;z-index:12;font:700 30px/1.3 var(--fm);letter-spacing:.03em;color:#fff;text-transform:uppercase;
  text-shadow:0 2px 3px rgba(0,0,0,.8),0 0 14px rgba(0,0,0,.6),0 0 30px rgba(0,0,0,.35)}
#jejak b{color:var(--ta);font-weight:700}
#jejak .z{display:block;margin-top:8px;font:900 76px/1 var(--fj);color:#fff}
#jejak .z small{font:700 30px/1 var(--fm);color:rgba(255,255,255,.75);margin-left:12px;letter-spacing:.04em}
#inset{position:absolute;right:160px;top:196px;width:220px;height:220px;border-radius:50%;z-index:12;opacity:0;
  box-shadow:0 0 0 4px rgba(255,255,255,.95),0 8px 30px rgba(0,0,0,.55)}
#insetT{position:absolute;right:150px;top:424px;width:240px;text-align:center;z-index:12;opacity:0;font:700 30px/1.1 var(--fm);letter-spacing:.02em;color:#fff;
  text-transform:uppercase;text-shadow:0 2px 2px rgba(0,0,0,.7),0 0 10px rgba(0,0,0,.5)}
#titikInset{position:absolute;right:259px;top:295px;width:22px;height:22px;border-radius:50%;z-index:13;opacity:0;background:var(--aks);
  box-shadow:0 0 0 6px color-mix(in srgb,var(--aks) 35%,transparent),0 0 18px var(--aks)}
</style>
<!--@BODY-->
<div id="langit"></div>
<div id="dunia"></div>
<div id="makro"><div id="studio"></div></div>
<svg id="iris" viewBox="0 0 1080 1920"></svg>
<div id="vig"></div>
<svg id="garis" viewBox="0 0 1080 1920"></svg>
<div id="tanda"></div>
<div id="jejak"></div>
<canvas id="inset" width="220" height="220"></canvas><div id="titikInset"></div>
<div id="insetT">taman</div>
<!--@SCRIPT-->
/* =====================================================================================================
   GAYA: ISOMETRIK DIBONGKAR · "Kenapa pesawat busa terbang?" · 9:16 · 60 dtk · 8 adegan
   Pola: DUNIA taman isometrik (kamera ortografik) -> kamera menyelam -> LINGKARAN ZOOM membuka
   STUDIO close-up -> sayap kanan dilepas -> BIDANG POTONG membelah sayap kiri (penampang airfoil)
   -> CARA KERJA: butir udara bercahaya mengalir di atas/bawah sayap -> GAYA ANGKAT -> kembali ke dunia,
   pesawat meluncur dan mendarat lembut di rumput.

   PETA BAGIAN:
    0. PALET ......... 'teal' (bawaan). Warna aliran = PAL.alir (label/UI) & PAL.alir3d (butir 3D).
   0b. MODE .......... 'zoom' (dunia -> lingkaran zoom -> studio). LEPAS=true: sayap kanan dilepas dulu.
    1. ALAT 3D ....... C() warna sRGB->linear, bhn() bahan (+bidang potong), pasang()/kotak() + tutup penampang.
    2. TEKSTUR ....... semua tekstur dilukis dengan canvas (tanpa gambar luar): busa, rumput, lapisan tanah, kayu.
    3. BENDA UTAMA ... pesawatBusa(par, klip): dibuat DUA kali (dunia tanpa potong, studio dengan potong).
                        1 satuan = 10 cm; hidung = +z; sayap membentang sumbu x; GY = tinggi sumbu badan.
    4. DUNIA ......... blok tanah berlapis + meja piknik + pohon + semak + jalan setapak + awan.
    5. STUDIO ......... renderer kedua, lampu kunci/tepi, lantai bayangan kontak, aliran udara + panah gaya angkat.
    6. KAMERA ........ KD_KUNCI (dunia ortografik) & KM_KUNCI (studio perspektif sempit).
    7. LABEL ......... tanda({t,s,p,o,a,b,am,big,studio}) : titik + garis + teks 2 baris, tanpa kotak.
    8. JADWAL ........ angka detik ada di WAKTU (satu tempat).
    9. SCENE ......... frame(t): semua gerak = fungsi t. kata KOSONG — diisi kata.js dari VO asli nanti.
   ===================================================================================================== */

/* ---------- 0. PALET ---------- */
const GAYA_ISO={
  teal:    {langit:['#d9e6e4','#ece6d6','#e6dcc6'],studio:['#34505c','#1d2f37','#0f1a20'],alir:'#8fdcff',alir3d:'#29b6ff',aks:'#ffc35a',tb:'#9fe0ff',ta:'#ffe2a8'},
  grafit:  {langit:['#e4e4df','#eeede6','#d9d6cb'],studio:['#3b4045','#24282c','#111315'],alir:'#7cf0c8',alir3d:'#19e0a0',aks:'#ff9a4a',tb:'#a8f5da',ta:'#ffd6b5'},
  terakota:{langit:['#efe2cf','#f4ebdc','#e6cfae'],studio:['#4b3a31','#2b211c','#17110e'],alir:'#62e3ea',alir3d:'#14c8d6',aks:'#ffd166',tb:'#9ef3f7',ta:'#ffe9b0'}};
const PAL=GAYA_ISO.teal;
{const s=document.documentElement.style;[['--l1',PAL.langit[0]],['--l2',PAL.langit[1]],['--l3',PAL.langit[2]],['--s1',PAL.studio[0]],['--s2',PAL.studio[1]],
  ['--s3',PAL.studio[2]],['--alir',PAL.alir],['--aks',PAL.aks],['--tb',PAL.tb],['--ta',PAL.ta]].forEach(([k,v])=>s.setProperty(k,v));}

/* ---------- 0b. MODE ---------- */
const MODE='zoom';
const LEPAS=true;

/* ---------- 8. JADWAL (detik) ---------- */
const WAKTU={selam:[6,8],iris:[7,7.9],lepas:[15,16],potong:[16,17.5],aliran:[24,26],angkat:[33,35],tutup:[52,54]};

/* ---------- 1. ALAT 3D ---------- */
const C=h=>new THREE.Color(h).convertSRGBToLinear(),DEG=Math.PI/180;
const POT=new THREE.Plane(new THREE.Vector3(1,0,0),99);   // bidang potong studio: simpan bagian x >= POT.constant (membelah sayap kiri)
function bhn(hex,o={},klip){return new THREE.MeshStandardMaterial(Object.assign({color:C(hex),roughness:.6,metalness:0},o,klip?{clippingPlanes:[POT]}:{}));}
function tutupM(hex){return new THREE.MeshBasicMaterial({color:C(hex),side:THREE.BackSide,clippingPlanes:[POT],toneMapped:false});}
function pasang(geo,m,par,pos,tutup){const o=new THREE.Mesh(geo,m);o.castShadow=o.receiveShadow=true;if(pos)o.position.set(...pos);
  if(tutup&&m.clippingPlanes)o.add(new THREE.Mesh(geo,tutupM(tutup)));par.add(o);return o;}
function kotak(x0,x1,y0,y1,z0,z1,m,par,tutup){return pasang(new THREE.BoxGeometry(x1-x0,y1-y0,z1-z0),m,par,[(x0+x1)/2,(y0+y1)/2,(z0+z1)/2],tutup);}
function bubut(prof,m,par,tutup,n=64){return pasang(new THREE.LatheGeometry(prof.map(([r,y])=>new THREE.Vector2(r,y)),n),m,par,null,tutup);}
function bubutZ(prof,m,par,tutup,n=72){const g=new THREE.LatheGeometry(prof.map(([r,y])=>new THREE.Vector2(r,y)),n);g.rotateX(Math.PI/2);return pasang(g,m,par,null,tutup);}
function batang(a,b,r,m,par,tutup){const A=new THREE.Vector3(...a),B=new THREE.Vector3(...b),d=B.clone().sub(A);
  const o=pasang(new THREE.CylinderGeometry(r,r,d.length(),18),m,par,null,tutup);o.position.copy(A).add(B).multiplyScalar(.5);o.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),d.normalize());return o;}
function petaPantul(ren,terang){const c=kanvas(1024,512),x=c.getContext('2d'),g=x.createLinearGradient(0,0,0,512);
  g.addColorStop(0,terang?'#f4f1ea':'#aab4be');g.addColorStop(.47,terang?'#c9c5bb':'#5b636b');g.addColorStop(.55,terang?'#8d8778':'#2c3035');g.addColorStop(1,terang?'#5b5446':'#0c0d0f');
  x.fillStyle=g;x.fillRect(0,0,1024,512);x.filter='blur(7px)';x.fillStyle='#fff';[[110,70,190,90],[600,110,240,60],[420,24,130,40],[880,160,110,70]].forEach(r=>x.fillRect(...r));
  x.fillStyle='#ffe2b8';x.fillRect(300,170,90,50);const t=new THREE.CanvasTexture(c);t.mapping=THREE.EquirectangularReflectionMapping;t.encoding=THREE.sRGBEncoding;
  return new THREE.PMREMGenerator(ren).fromEquirectangular(t).texture;}
function rendererBaru(wadah,exp){const r=new THREE.WebGLRenderer({antialias:true,preserveDrawingBuffer:true,alpha:true});r.setPixelRatio(1);r.setSize(W,H);
  r.outputEncoding=THREE.sRGBEncoding;r.toneMapping=THREE.ACESFilmicToneMapping;r.toneMappingExposure=exp;r.shadowMap.enabled=true;r.shadowMap.type=THREE.PCFSoftShadowMap;
  r.localClippingEnabled=true;r.setClearColor(0,0);wadah.appendChild(r.domElement);return r;}

/* ---------- 2. TEKSTUR (canvas) ---------- */
function teksturK(w,h,lukis,ul){const c=kanvas(w,h),x=c.getContext('2d');lukis(x,w,h,rng(w*7+h));const t=new THREE.CanvasTexture(c);t.encoding=THREE.sRGBEncoding;
  t.wrapS=t.wrapT=THREE.RepeatWrapping;t.anisotropy=8;if(ul)t.repeat.set(...ul);return t;}
function bintik(x,w,h,n,warna,a,b,r,y0=0,hh=h){for(let i=0;i<n;i++){x.fillStyle=warna[(r()*warna.length)|0];const s=a+r()*(b-a);x.fillRect(r()*w,y0+r()*hh,s,s*(.6+r()*.8));}}
const salin=(t,a,b)=>{const c=t.clone();c.needsUpdate=true;c.repeat.set(a,b);return c;};
const LAPIS_TAMAN=[[.2,'#7fae5a',['#6d9c4a','#8fbf6b','#5d8a42']],[.5,'#bdb5a6',['#aea697','#c9c2b4']],[1.6,'#9d9990',['#86827a','#b2aea5','#6f6b64','#c4c0b6']],[1.2,'#d9c18d',['#cdb37c','#e6d2a6','#bfa36c']],[1.55,'#7a5a3c',['#6a4d33','#8a6a4a','#5c4230']]];
const TBL_LAPIS=LAPIS_TAMAN.reduce((s,l)=>s+l[0],0);
const tLapis=teksturK(512,256,(x,w,h,r)=>{let y=0;LAPIS_TAMAN.forEach(([th,d,b],i)=>{const hh=th/TBL_LAPIS*h;x.fillStyle=d;x.fillRect(0,y,w,hh+1);bintik(x,w,h,w*hh/12,b,1,i==2?5:3,r,y,hh);
  x.fillStyle='rgba(0,0,0,.25)';x.fillRect(0,y+hh-1.5,w,2.5);y+=hh;});});
const tRumput=teksturK(256,256,(x,w,h,r)=>{x.fillStyle='#7fae5a';x.fillRect(0,0,w,h);bintik(x,w,h,2600,['#6d9c4a','#8fbf6b','#5d8a42','#a4cf7d'],1,2.4,r);
  for(let i=0;i<160;i++){x.strokeStyle=`rgba(60,110,50,${.25+r()*.3})`;x.lineWidth=1.4;const px=r()*w,py=r()*h;x.beginPath();x.moveTo(px,py);x.lineTo(px+(r()-.5)*4,py-4-r()*5);x.stroke();}},[8,8]);
const tBusa=teksturK(128,128,(x,w,h,r)=>{x.fillStyle='#f4f2ec';x.fillRect(0,0,w,h);bintik(x,w,h,2200,['#ddd8cc','#e8e4da','#cfc9ba','#ffffff'],1,2.2,r);
  for(let i=0;i<260;i++){x.fillStyle=`rgba(120,115,100,${.12+r()*.2})`;x.beginPath();x.arc(r()*w,r()*h,.6+r()*1.1,0,7);x.fill();}},[4,2]);
const tKayu=teksturK(256,128,(x,w,h,r)=>{x.fillStyle='#a7744a';x.fillRect(0,0,w,h);for(let j=0;j<4;j++){x.fillStyle=j%2?'#9d6c42':'#b08256';x.fillRect(0,j*32,w,30);
  x.fillStyle='rgba(60,35,15,.5)';x.fillRect(0,j*32+30,w,2);for(let i=0;i<26;i++){x.strokeStyle=`rgba(90,55,25,${.15+r()*.2})`;x.lineWidth=1;const y=j*32+4+r()*24;
  x.beginPath();x.moveTo(0,y);x.bezierCurveTo(w*.3,y+(r()-.5)*3,w*.7,y+(r()-.5)*3,w,y);x.stroke();}}},[2,1]);
const tBayang=teksturK(256,256,(x,w,h)=>{const g=x.createRadialGradient(128,128,10,128,128,128);g.addColorStop(0,'rgba(0,0,0,.55)');g.addColorStop(.6,'rgba(0,0,0,.18)');g.addColorStop(1,'rgba(0,0,0,0)');x.fillStyle=g;x.fillRect(0,0,w,h);});

/* ---------- 3. BENDA UTAMA: pesawat busa / foam glider (1 satuan = 10 cm; hidung = +z) ---------- */
const GY=2.4;                 // tinggi sumbu badan dalam koordinat lokal benda
const CHORD=1.5,TEBAL=.16;    // tali busur & tebal sayap
const RENTANG=2.55;           // setengah bentang sayap
function atasAirfoil(u){return TEBAL*(Math.sin(Math.PI*Math.pow(u,.8))*.85+.18*Math.sin(Math.PI*u));}
function profilSayap(c,te){const s=new THREE.Shape();s.moveTo(0,0);
  for(let i=1;i<=12;i++){const u=i/12;s.lineTo(u*c,te*(Math.sin(Math.PI*Math.pow(u,.8))*.85+.18*Math.sin(Math.PI*u)));}
  for(let i=11;i>=0;i--){const u=i/12;s.lineTo(u*c,-te*.3*Math.sin(Math.PI*u));}
  s.closePath();return s;}
function sayapKiriGeo(c,te,rentang,z0){const g=new THREE.ExtrudeGeometry(profilSayap(c,te),{depth:rentang,bevelEnabled:false,curveSegments:4});
  g.rotateY(-Math.PI/2);g.translate(0,0,z0);return g;}
function sayapKananGeo(c,te,rentang,z0){const g=new THREE.ExtrudeGeometry(profilSayap(c,te),{depth:rentang,bevelEnabled:false,curveSegments:4});
  g.rotateY(Math.PI/2);g.translate(0,0,z0+c);return g;}
function pesawatBusa(par,klip){
  const B=(h,o)=>bhn(h,o,klip),tp=c=>klip?c:null;
  const busaPutih=B('#f2f0ea',{map:tBusa,roughness:.95}),busaBiru=B('#6fb1d8',{map:tBusa,roughness:.95}),
    busaBiruLepas=B('#6fb1d8',{map:tBusa,roughness:.95,transparent:true}),
    gelap=B('#2a2d31',{roughness:.45}),merah=B('#e2574c',{roughness:.5});
  const g=new THREE.Group();par.add(g);const H_={g};
  const badan=new THREE.Group();badan.position.y=GY;g.add(badan);H_.badan=badan;
  // --- badan: busa putih, hidung runcing, ekor meruncing (profil bubut, sumbu = z) ---
  bubutZ([[0,-2.35],[.08,-2.3],[.16,-2.1],[.26,-1.6],[.32,-.8],[.32,1.2],[.28,1.9],[.16,2.25],[0,2.35]],busaPutih,badan,tp('#f2c14e'));
  bubutZ([[0,2.05],[.18,2.05],[.16,2.25],[0,2.35]],gelap,badan,tp('#55595e'));   // bantalan hidung hitam
  const cincin=pasang(new THREE.TorusGeometry(.325,.035,10,48),merah,badan,[0,0,1.0]);   // gelang merah di badan
  // --- sayap utama (airfoil), dihedral naik ke ujung ---
  H_.sayapKiri=new THREE.Group();H_.sayapKiri.position.set(0,.18,0);H_.sayapKiri.rotation.z=-.09;badan.add(H_.sayapKiri);
  pasang(sayapKiriGeo(CHORD,TEBAL,RENTANG,-.2),busaBiru,H_.sayapKiri,null,tp('#f2c14e'));
  H_.sayapKanan=new THREE.Group();H_.sayapKanan.position.set(0,.18,0);H_.sayapKanan.rotation.z=.09;badan.add(H_.sayapKanan);
  pasang(sayapKananGeo(CHORD,TEBAL,RENTANG,-.2),busaBiruLepas,H_.sayapKanan,null,tp('#f2c14e'));
  // --- ekor: stabilisator horizontal + sirip tegak ---
  const ekorKiri=new THREE.Group();ekorKiri.position.set(0,.05,0);badan.add(ekorKiri);
  pasang(sayapKiriGeo(.8,.1,1.0,-2.35),busaBiru,ekorKiri,null,tp('#f2c14e'));
  const ekorKanan=new THREE.Group();ekorKanan.position.set(0,.05,0);badan.add(ekorKanan);
  pasang(sayapKananGeo(.8,.1,1.0,-2.35),busaBiru,ekorKanan,null,tp('#f2c14e'));
  const sirip=new THREE.Shape();sirip.moveTo(-2.4,-.1);sirip.lineTo(-1.5,-.1);sirip.lineTo(-1.7,.85);sirip.lineTo(-2.2,.85);sirip.closePath();
  const gs=new THREE.ExtrudeGeometry(sirip,{depth:.08,bevelEnabled:false});gs.rotateY(-Math.PI/2);gs.translate(.04,0,0);
  pasang(gs,busaBiru,badan,null,tp('#f2c14e'));
  H_.gerak=()=>{};
  return H_;}

/* ---------- 4. DUNIA: taman isometrik terpotong ---------- */
const RD=rendererBaru($('#dunia'),.86);
const SD=new THREE.Scene();SD.environment=petaPantul(RD,true);
const KD=new THREE.OrthographicCamera(-1,1,1,-1,-400,400);
SD.add(new THREE.HemisphereLight(C('#eef4f6'),C('#6a5640'),.42));
const matahari=new THREE.DirectionalLight(C('#ffeccf'),3.0);matahari.castShadow=true;matahari.shadow.mapSize.set(2048,2048);matahari.shadow.bias=-.0004;matahari.shadow.normalBias=.03;
SD.add(matahari,matahari.target);const ISI=new THREE.DirectionalLight(C('#cfe0ff'),.25);ISI.position.set(-20,12,30);SD.add(ISI);
const DM=(h,o)=>bhn(h,Object.assign({roughness:.9,envMapIntensity:.3},o));
{ // blok tanah berlapis: sisi +x & +z memperlihatkan rumput/tanah atas/pasir/tanah bawah
  const sx=salin(tLapis,3,1),sz=salin(tLapis,3,1),sisi=t=>DM('#ffffff',{map:t,roughness:1});
  const b=new THREE.Mesh(new THREE.BoxGeometry(24,TBL_LAPIS,24),[sisi(sx),DM('#3a2e22'),DM('#ffffff',{map:salin(tRumput,8,8),roughness:.9}),DM('#3a2e22'),sisi(sz),DM('#3a2e22')]);
  b.position.set(0,-TBL_LAPIS/2,0);b.receiveShadow=true;SD.add(b);}
const OFS_D=[-4.5,1.07,-6.9],keDunia=p=>[p[0]+OFS_D[0],p[1]+OFS_D[1],p[2]+OFS_D[2]];
const MC_D=pesawatBusa(SD,false);MC_D.g.position.set(...OFS_D);   // pesawat di dunia: di atas meja piknik
pasang(new THREE.PlaneGeometry(9,9),new THREE.MeshBasicMaterial({map:tBayang,transparent:true,depthWrite:false}),SD,[-4.5,.02,-6.9]).rotation.x=-Math.PI/2;
{ // meja piknik kayu + bangku, pohon, semak, jalan setapak, rumpun rumput, awan
  const kayu=DM('#ffffff',{map:tKayu,roughness:.8}),kayuGelap=DM('#8a5f38',{roughness:.85});
  kotak(-7,-2,2.9,3.15,-8,-5.8,kayu,SD);                                   // papan meja
  [[-6.6,-7.6],[-6.6,-6.2],[-2.4,-7.6],[-2.4,-6.2]].forEach(([x,z])=>kotak(x-.15,x+.15,0,2.9,z-.15,z+.15,kayuGelap,SD));
  kotak(-7,-2,1.35,1.6,-5.2,-4.7,kayu,SD);kotak(-7,-2,1.35,1.6,-9.1,-8.6,kayu,SD);   // bangku
  [[-6.6,-4.95],[-2.4,-4.95],[-6.6,-8.85],[-2.4,-8.85]].forEach(([x,z])=>kotak(x-.12,x+.12,0,1.35,z-.12,z+.12,kayuGelap,SD));
  const daun=(c)=>DM(c,{roughness:.95,flatShading:true}),batangM=DM('#7a5230',{roughness:.9});
  MC_D.awan=[];
  [[6.5,-9.5],[9,3.5],[-9.5,3.5]].forEach(([x,z],i)=>{   // pohon
    batang([x,0,z],[x,3.2,z],.34,batangM,SD);
    [[0,4.6,0,2.3],[1.3,3.9,.6,1.7],[-1.2,4.0,-.5,1.6]].forEach(([dx,y,dz,r])=>{
      const s=pasang(new THREE.SphereGeometry(r,14,10),daun(i%2?'#5d8a42':'#6d9c4a'),SD,[x+dx,y,z+dz]);s.scale.y=.85;});});
  [[-8.5,-8.5],[7.5,-3],[8.5,8],[-2,8.5]].forEach(([x,z],i)=>{   // semak
    const s=pasang(new THREE.SphereGeometry(.85,12,9),daun(i%2?'#5d8a42':'#7fae5a'),SD,[x,.45,z]);s.scale.y=.7;});
  kotak(1.5,4.5,0,.12,-12,12,DM('#e6dcc6',{roughness:1}),SD);   // jalan setapak
  for(let i=0;i<14;i++){const x=-11+hash(i*3)*22,z=-11+hash(i*3+1)*22;   // rumpun rumput
    if(Math.hypot(x+4.5,z+6.9)<4.5||Math.abs(x-3)<2.4)continue;
    pasang(new THREE.ConeGeometry(.14,.55,6),DM('#5d8a42',{roughness:1}),SD,[x,.27,z]);}
  const awanM=new THREE.MeshBasicMaterial({color:C('#ffffff'),transparent:true,opacity:.92});
  [[-8,24,-8],[4,26,2],[9,23,-10]].forEach(([x,y,z],i)=>{const aw=new THREE.Group();aw.position.set(x,y,z);SD.add(aw);MC_D.awan.push(aw);
    [[0,0,0,2.6],[2.4,.3,.4,1.9],[-2.3,.2,-.3,1.8],[.9,.7,-.5,1.5]].forEach(([dx,dy,dz,r])=>{
      const s=new THREE.Mesh(new THREE.SphereGeometry(r,12,9),awanM);s.position.set(dx,dy,dz);s.scale.y=.55;aw.add(s);});});}

/* ---------- 5. STUDIO close-up (renderer kedua, dibuka lewat lingkaran zoom) ---------- */
const MAK=$('#makro'),RM=rendererBaru(MAK,1.05);
const SM=new THREE.Scene();SM.environment=petaPantul(RM,false);
const KM=new THREE.PerspectiveCamera(22,W/H,.5,300);
SM.add(new THREE.HemisphereLight(C('#e4eef6'),C('#2a2622'),.55));
const kunci=new THREE.DirectionalLight(C('#fff1de'),2.1);kunci.position.set(6,12,9);kunci.castShadow=true;kunci.shadow.mapSize.set(2048,2048);kunci.shadow.bias=-.0005;kunci.shadow.normalBias=.02;
Object.assign(kunci.shadow.camera,{left:-7,right:7,top:10,bottom:-3,near:1,far:40});kunci.target.position.set(0,3,0);SM.add(kunci,kunci.target);
const tepi=new THREE.DirectionalLight(C('#9fd2ff'),1.4);tepi.position.set(-8,5,-8);SM.add(tepi);
const isiM=new THREE.DirectionalLight(C('#dfe8ff'),.6);isiM.position.set(-4,2,10);SM.add(isiM);
const cahayaAir=new THREE.PointLight(C(PAL.alir),0,9,2);cahayaAir.position.set(0,GY,.5);SM.add(cahayaAir);
const MC_M=pesawatBusa(SM,true);
const BENDA=MC_M;
{const lt=new THREE.Mesh(new THREE.PlaneGeometry(40,40),new THREE.ShadowMaterial({opacity:.38}));lt.rotation.x=-Math.PI/2;lt.receiveShadow=true;SM.add(lt);
 const bb=new THREE.Mesh(new THREE.PlaneGeometry(10,10),new THREE.MeshBasicMaterial({map:tBayang,transparent:true,depthWrite:false}));bb.rotation.x=-Math.PI/2;bb.position.y=.01;SM.add(bb);}
// bingkai bidang potong (garis bercahaya di bidang y-z, mengikuti posisi potong)
const BPOT=new THREE.Group();BENDA.g.add(BPOT);
{const s=new THREE.Shape();s.moveTo(-1.45,GY-.05);s.lineTo(.35,GY-.05);s.lineTo(.35,GY+.55);s.lineTo(-1.45,GY+.55);s.lineTo(-1.45,GY-.05);
 const geo=new THREE.ShapeGeometry(s);geo.rotateY(Math.PI/2);
 BPOT.add(new THREE.Mesh(geo,new THREE.MeshBasicMaterial({color:C(PAL.alir),transparent:true,opacity:.1,depthWrite:false,side:THREE.DoubleSide,toneMapped:false})));
 BPOT.add(new THREE.LineLoop(new THREE.BufferGeometry().setFromPoints(s.getPoints().map(p=>new THREE.Vector3(0,p.y,-p.x))),new THREE.LineBasicMaterial({color:C(PAL.alir),transparent:true,toneMapped:false})));}
// ALIRAN: butir udara bercahaya mengalir di atas (cepat) & di bawah (lambat) sayap, mengikuti profil airfoil
const glowM=o=>new THREE.MeshBasicMaterial(Object.assign({color:C(PAL.alir3d),transparent:true,depthWrite:false,toneMapped:false},o));
const NA=150,ALIR=new THREE.InstancedMesh(new THREE.BoxGeometry(.09,.09,.55),glowM({}),NA);ALIR.frustumCulled=false;BENDA.g.add(ALIR);
const alirPart=Array.from({length:NA},(_,i)=>({x:-2.3+hash(i+1)*4.6,z0:-3.4+hash(i+40)*6.8,atas:hash(i+80)<.55,v:hash(i+120)*.3}));
const _m=new THREE.Matrix4(),_q=new THREE.Quaternion(),_p=new THREE.Vector3(),_s=new THREE.Vector3();
function yAtasAlir(x,z){const u=clamp((z+.2)/CHORD,0,1);return GY+.18+Math.abs(x)*.09+atasAirfoil(u)+.24;}
function gambarAliran(t,jumlah){alirPart.forEach((b,i)=>{const v=b.atas?2.3:1.45,z=((b.z0-t*v+3.4)%6.8+6.8)%6.8-3.4;
  const y=b.atas?yAtasAlir(b.x,z):GY+.18+Math.abs(b.x)*.09-.26;
  _p.set(b.x,y,z);_q.identity();_s.setScalar(jumlah>0?1:1e-4);_m.compose(_p,_q,_s);ALIR.setMatrixAt(i,_m);});ALIR.instanceMatrix.needsUpdate=true;}
// PANAH GAYA ANGKAT: panah besar ke atas dari sayap + dua panah kecil ke bawah (udara dibelokkan)
const PANAH=new THREE.Group();PANAH.position.set(-1.2,GY+.9,.55);BENDA.g.add(PANAH);
{const sh=new THREE.Mesh(new THREE.CylinderGeometry(.09,.09,1.5,12),glowM({}));sh.position.y=.75;PANAH.add(sh);
 const kp=new THREE.Mesh(new THREE.ConeGeometry(.3,.6,16),glowM({}));kp.position.y=1.8;PANAH.add(kp);}
const PANAH_BAWAH=new THREE.Group();PANAH_BAWAH.position.set(0,GY-.1,.55);BENDA.g.add(PANAH_BAWAH);
[-1.2,.8].forEach(x=>{const sh=new THREE.Mesh(new THREE.CylinderGeometry(.06,.06,.5,10),glowM({opacity:.7}));sh.position.set(x,-.25,0);PANAH_BAWAH.add(sh);
 const kp=new THREE.Mesh(new THREE.ConeGeometry(.2,.4,12),glowM({opacity:.7}));kp.position.set(x,-.65,0);kp.rotation.x=Math.PI;PANAH_BAWAH.add(kp);});

/* ---------- 6. KAMERA ---------- */
const AZ_D=47*DEG,EL_D=30*DEG,ARAH=new THREE.Vector3(Math.sin(AZ_D)*Math.cos(EL_D),Math.sin(EL_D),Math.cos(AZ_D)*Math.cos(EL_D));
const KD_KUNCI=[[0,[-.5,3,-.5],56],[6,[-2.5,4,-4],42],[8,[-4.5,3.5,-4],15],[52,[-4.5,3.5,-4],15],[54,[-1,5,-2],34],[60,[-1,5,-2],36]];
const KM_KUNCI=[[7,[0,2.4,0],44,47,30],[14,[0,2.4,0],44,39,24],[20,[0,2.3,0],42,31,18],[52,[0,2.3,0],42,27,15],[60,[0,2.3,0],42,27,15]];
const halus=k=>k*k*k*(k*(k*6-15)+10),_v=new THREE.Vector3();
function cariKunci(K,t){let i=0;while(i<K.length-2&&t>K[i+1][0])i++;return[K[i],K[i+1],halus(clamp((t-K[i][0])/(K[i+1][0]-K[i][0])))];}
function kameraDunia(t){const[A,B,e]=cariKunci(KD_KUNCI,t),tg=A[1].map((v,j)=>lerp(v,B[1][j],e)),h=Math.exp(lerp(Math.log(A[2]),Math.log(B[2]),e));
  tg[0]+=nz(t*.35,1)*.05;tg[2]+=nz(t*.3,2)*.05;const w=h*W/H;Object.assign(KD,{left:-w/2,right:w/2,top:h/2,bottom:-h/2});KD.updateProjectionMatrix();
  _v.set(...tg);KD.position.copy(_v).addScaledVector(ARAH,150);KD.lookAt(_v);matahari.position.copy(_v).add(new THREE.Vector3(24,40,16));matahari.target.position.copy(_v);
  const sh=clamp(h*.45,7,22);Object.assign(matahari.shadow.camera,{left:-sh,right:sh,top:sh,bottom:-sh,near:1,far:160});matahari.shadow.camera.updateProjectionMatrix();}
function kameraStudio(t){const[A,B,e]=cariKunci(KM_KUNCI,t),tg=A[1].map((v,j)=>lerp(v,B[1][j],e)),d=lerp(A[2],B[2],e),az=lerp(A[3],B[3],e)*DEG,el=lerp(A[4],B[4],e)*DEG;
  KM.position.set(tg[0]+Math.sin(az)*Math.cos(el)*d,tg[1]+Math.sin(el)*d,tg[2]+Math.cos(az)*Math.cos(el)*d);KM.lookAt(...tg);}
function keLayar(p,kam){_v.set(p[0],p[1],p[2]).project(kam);return[(_v.x+1)/2*W,(1-_v.y)/2*H];}

/* ---------- 7. LABEL ---------- */
const DAFTAR=[];
function tanda(o){o.el=mk('div','lt'+(o.o[0]<0?' r':'')+(o.big?' big':'')+(o.am?' am':''),$('#tanda'),o.t+(o.s?`<small>${o.s}</small>`:'')+'<i></i>');
  o.dot=mk('div','dot'+(o.am?' am':''),$('#tanda'));o.ln=svgEl('polyline',{fill:'none',stroke:'#fff','stroke-width':3,'stroke-linecap':'round',style:'filter:drop-shadow(0 1px 2px rgba(0,0,0,.7))'},$('#garis'));
  DAFTAR.push(o);return o;}
function gambarTanda(t){DAFTAR.forEach(L=>{const k=sstep(L.a,L.a+.4,t)*(1-sstep(L.b,L.b+.3,t)),on=k>.001&&(!L.studio||t>=WAKTU.iris[1]);
  L.el.style.display=L.dot.style.display=on?'block':'none';L.ln.style.display=on?'':'none';if(!on)return;
  const p=typeof L.p==='function'?L.p(t):L.p,st=L.studio&&MODE==='zoom',[x,y]=keLayar(st?p:keDunia(p),st?KM:KD);
  L.dot.style.left=x+'px';L.dot.style.top=y+'px';L.dot.style.opacity=k;L.dot.style.transform=`scale(${.4+.6*sstep(L.a,L.a+.25,t)})`;
  const ew=L.el.offsetWidth,eh=L.el.offsetHeight,kn=L.o[0]<0;let tx=x+L.o[0],ty=y+L.o[1];
  let kiri=clamp(kn?tx-ew:tx,AMAN.kiri-10,AMAN.kanan-ew);tx=kn?kiri+ew:kiri;const atas=clamp(ty-eh,520,1330-eh);ty=atas+eh;
  L.el.style.left=kiri+'px';L.el.style.top=atas+'px';L.el.style.opacity=sstep(L.a+.12,L.a+.45,t)*(1-sstep(L.b,L.b+.3,t));
  L.el.lastChild.style.transform=`scaleX(${sstep(L.a+.1,L.a+.5,t)})`;const g=sstep(L.a,L.a+.35,t);L.ln.setAttribute('points',`${x},${y} ${lerp(x,tx,g)},${lerp(y,ty,g)}`);L.ln.style.opacity=k;});}
tanda({t:'Pesawat busa',s:'tanpa mesin',p:[1.3,3.1,1.6],o:[120,-200],a:.6,b:6.2});
tanda({t:'Rumput',s:'mendarat dengan lembut',p:[3.5,-.6,3.5],o:[60,190],a:1.4,b:6.2});
tanda({studio:1,t:'Sayap',s:'lebar & melengkung',p:[-2.0,GY+.55,.55],o:[-40,-180],a:9,b:14.5});
tanda({studio:1,t:'Ekor',s:'penjaga arah',p:[0,GY+.95,-2.0],o:[80,-160],a:10,b:14.5});
tanda({studio:1,t:'Badan busa',s:'ringan sekali',p:[.35,GY+.1,1.2],o:[100,150],a:11,b:14.5});
tanda({studio:1,t:'Penampang sayap',s:'atas melengkung',p:[-1.2,GY+.4,.55],o:[-60,-230],a:18,b:26.5});
tanda({studio:1,t:'Udara cepat',s:'tekanan kecil',p:[-1.2,GY+.8,.9],o:[-60,-250],a:27,b:34.5});
tanda({studio:1,t:'Udara lambat',s:'tekanan besar',p:[-1.2,GY-.3,.9],o:[-60,230],a:28.5,b:34.5});
tanda({studio:1,big:1,t:'Gaya angkat',s:'udara ke bawah, pesawat ke atas',p:[-1.2,GY+1.6,.55],o:[-80,-280],a:35.5,b:41.5,am:1});
tanda({studio:1,t:'Ekor stabil',s:'tetap lurus',p:[0,GY+.95,-2.0],o:[80,-160],a:43,b:49.5});
tanda({studio:1,t:'Busa ringan',s:'gaya kecil pun cukup',p:[.35,GY+.1,1.2],o:[100,150],a:44.5,b:49.5});

/* ---------- lingkaran zoom, jejak lokasi + angka zoom, peta kecil ---------- */
const IRIS=svgEl('circle',{cx:540,cy:960,r:0,fill:'none',stroke:'#fff','stroke-width':6,style:`filter:drop-shadow(0 0 10px ${PAL.alir})`},$('#iris'));
const JEJAK=[[0,'TAMAN'],[7,'TAMAN › <b>PESAWAT BUSA</b>'],[16,'PESAWAT BUSA › <b>DIBELAH</b>'],[24,'PESAWAT BUSA › <b>ALIRAN UDARA</b>'],[33,'PESAWAT BUSA › <b>GAYA ANGKAT</b>'],[52,'TAMAN › <b>MELUNCUR</b>']];
const ZOOM=[[0,1],[6,1.3],[8,4],[14,6],[20,7],[52,7],[60,9]];
const TITIK_PINTU=keDunia([0,GY,.5]),TITIK_TERBANG=[-1.5,5,-6.9],ictx=$('#inset').getContext('2d');
function nilaiTabel(T,t){let i=0;while(i<T.length-2&&t>T[i+1][0])i++;return lerp(T[i][1],T[i+1][1],clamp((t-T[i][0])/(T[i+1][0]-T[i][0])));}
function langkahIris(t){const[a,b]=WAKTU.iris,[c,d]=WAKTU.tutup,penuh=t>=b&&t<c;let r=0,cx=540,cy=960;
  let j=JEJAK[0][1];JEJAK.forEach(([s,x])=>{if(t>=s)j=x;});$('#jejak').innerHTML=j+`<span class="z">×${Math.round(nilaiTabel(ZOOM,t))}<small>ZOOM</small></span>`;
  if(t>=a&&t<b){[cx,cy]=keLayar(TITIK_PINTU,KD);r=sstep(a,b,t)**2*1500;}
  if(t>=c&&t<d){[cx,cy]=keLayar(TITIK_TERBANG,KD);r=(1-sstep(c,d,t))**2*1500;}
  const tampil=t>=a&&t<d;
  MAK.style.display=tampil?'block':'none';MAK.style.clipPath=penuh?'none':`circle(${r.toFixed(1)}px at ${cx.toFixed(1)}px ${cy.toFixed(1)}px)`;
  IRIS.style.opacity=tampil&&!penuh&&r>.5?1:0;IRIS.setAttribute('cx',cx);IRIS.setAttribute('cy',cy);IRIS.setAttribute('r',r);
  const ins=penuh?sstep(b,b+.5,t):0;['#inset','#insetT','#titikInset'].forEach(s=>$(s).style.opacity=ins);
  if(ins>0){const[ix,iy]=keLayar(TITIK_PINTU,KD);ictx.save();ictx.clearRect(0,0,220,220);ictx.beginPath();ictx.arc(110,110,110,0,7);ictx.clip();ictx.drawImage(RD.domElement,ix-330,iy-330,660,660,0,0,220,220);ictx.restore();}
  return MAK.style.display==='block';}
// semua gerak benda yang dibongkar (studio)
function animBenda(B,t){
  const lp=LEPAS?E.io(seg(t,...WAKTU.lepas)):0;
  B.sayapKanan.position.y=.18+lp*2.2;B.sayapKanan.position.x=lp*1.4;
  B.sayapKanan.children[0].material.opacity=1-.65*sstep(.3,1,lp);
  B.sayapKanan.visible=lp<.99;
  const kpot=E.io(seg(t,...WAKTU.potong));
  POT.constant=lerp(-2.6,-1.2,kpot);
  BPOT.position.x=lerp(-2.6,-1.2,kpot)+.01;BPOT.visible=t>WAKTU.potong[0]&&t<WAKTU.potong[1]+.6;
  BPOT.children.forEach((cc,i)=>cc.material.opacity=(i?1:.12)*Math.sin(Math.PI*clamp(seg(t,WAKTU.potong[0],WAKTU.potong[1]+.6))));
  const ja=sstep(...WAKTU.aliran,t);gambarAliran(t,ja);ALIR.visible=ja>0;cahayaAir.intensity=2.2*ja;
  const ka=E.io(seg(t,...WAKTU.angkat));PANAH.scale.set(1,Math.max(ka,.001),1);PANAH.visible=ka>.01;
  PANAH_BAWAH.scale.set(1,Math.max(ka,.001),1);PANAH_BAWAH.visible=ka>.01;}

/* ---------- 9. SCENE ---------- */
const SCENE={dur:60,
  kata:[],   // WAKTU KATA KOSONG — diisi kata.js dari VO asli nanti (jangan mengarang timing kata)
  sub:{font:"900 66px 'Overpass'",warna:'#ffffff',aksen:PAL.tb,y:.755,maks:4,kunci:['terbang','melengkung','terangkat','stabil']},
  audio:{vo:[],sfx:[],music:null},
  frame(t){
    kameraDunia(t);
    // DUNIA: awan melayang; pesawat lepas landas dari meja & meluncur saat penutup
    MC_D.awan.forEach((c,i)=>{c.position.x=-8+i*7+((t*.25+i*9)%24);});
    const gl=E.io(seg(t,...WAKTU.tutup));
    MC_D.g.position.set(OFS_D[0]+gl*5.5,OFS_D[1]+gl*6.5+Math.sin(t*2)*.12*seg(t,53,60),OFS_D[2]+gl*1.5);
    MC_D.g.rotation.x=-.1*gl;MC_D.g.rotation.z=.05*Math.sin(t*1.3)*gl;
    RD.render(SD,KD);
    // STUDIO (hanya bila lingkaran zoom terbuka)
    if(langkahIris(t)){kameraStudio(t);animBenda(MC_M,t);RM.render(SM,KM);}
    gambarTanda(t);
  }};
```