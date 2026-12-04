## referensi-foto
- Foto asli 1: https://static.vecteezy.com/system/resources/thumbnails/051/344/426/small/a-commercial-airplane-flying-overhead-against-a-clear-blue-sky-during-bright-daylight-photo.jpg
- Foto asli 2: https://images.pexels.com/photos/19101570/pexels-photo-19101570/free-photo-of-close-up-of-an-airplane-engine.jpeg?auto=compress&cs=tinysrgb&w=600
- Foto asli 3: https://pilotinstitute.com/wp-content/uploads/2022/01/Flaps-1536x1154.jpg
- Ciri visual dari foto-foto itu: badan pesawat putih mengkilap dengan garis biru di sisi, sayap panjang meruncing ke ujung dengan winglet menjulang ke atas, mesin jet silinder besar di bawah sayap dengan kipas turbin puluhan bilah logam abu-abu mengelilingi kerucut tengah, flap sayap berpanel-panel yang turun saat lepas landas dan mendarat

## naskah.md
```
# Naskah — Bagaimana pesawat penumpang bisa terbang?
| # | yang terlihat | kalimat VO | perkiraan detik |
| 1 | Bandara isometrik, pesawat penumpang putih di landasan, langit biru | Kok pesawat penumpang besar yang beratnya ratusan ton bisa melayang tinggi di udara, padahal besi tidak bisa mengapung? | 7 |
| 2 | Kamera menyelam ke mesin jet di bawah sayap | Rahasianya ada di dua hal: sayap besar yang mengangkat badan pesawat, dan mesin jet yang kuat mendorongnya ke depan. | 7 |
| 3 | Mesin jet utuh di studio, kipas besar di depan berputar | Mesin jet bekerja dengan mengisap udara dari depan, lalu menekannya dengan kipas dan kompresor berlapis sampai sangat padat. | 7 |
| 4 | Mesin dibelah, ruang bakar menyala oranye | Udara yang sudah padat itu dicampur bahan bakar, lalu dibakar di dalam ruang bakar yang panasnya luar biasa. | 7 |
| 5 | Gas panas menyembur ke belakang, turbin berputar | Gas panas hasil pembakaran menyembur ke belakang dengan sangat kencang, dan dorongannya yang kuat mendorong pesawat maju. | 6 |
| 6 | Penampang sayap, dua aliran udara atas dan bawah | Sementara itu sayap membelah udara yang datang menjadi dua aliran, satu lewat atas sayap, satu lewat bawah. | 7 |
| 7 | Aliran atas lebih cepat, panah angkat ke atas | Aliran di atas sayap bergerak jauh lebih cepat, tekanannya turun, dan tekanan dari bawah pun mengangkat sayap ke atas. | 7 |
| 8 | Kembali ke bandara, pesawat lepas landas | Jadi, mesin mendorong pesawat ke depan, sayap mengangkatnya ke atas, dan akhirnya pesawat seberat ratusan ton pun terbang. | 7 |
```

## scene.html
```html
<!--@TITLE Bagaimana pesawat penumpang bisa terbang? — Isometrik Dibongkar-->
<!--@RASIO 9:16-->
<!--@HEAD-->
<link href="https://fonts.googleapis.com/css2?family=Overpass:wght@600;800;900&family=Overpass+Mono:wght@500;700&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
/* warna diisi dari PALET di script (bagian 0). Font: ganti link Google Fonts di atas + --fj (judul) / --fm (label) */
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
#rpm{position:absolute;left:70px;top:350px;z-index:12;opacity:0;font:900 70px/1 var(--fj);color:var(--ta);
  text-shadow:0 3px 3px rgba(0,0,0,.7),0 0 18px rgba(0,0,0,.5)}
#rpm small{display:block;font:700 30px/1 var(--fm);color:rgba(255,255,255,.85);letter-spacing:.03em;margin-top:8px}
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
<div id="rpm"></div>
<canvas id="inset" width="220" height="220"></canvas><div id="titikInset"></div>
<div id="insetT">bandara</div>
<!--@SCRIPT-->
/* =====================================================================================================
   GAYA: ISOMETRIK DIBONGKAR · "Bagaimana pesawat penumpang bisa terbang?" · 9:16, 55 dtk, 8 adegan
   Pola: DUNIA bandara isometrik (kamera ortografik) -> kamera menyelam -> LINGKARAN ZOOM membuka
   STUDIO close-up mesin jet turbofan -> cowling dilepas -> BIDANG POTONG lurus membelah mesin
   (penampang berwarna) -> CARA KERJA: kipas mengisap udara, kompresor memadatkan, ruang bakar menyala,
   gas menyembur ke belakang -> kamera geser ke PENAMPANG SAYAP: dua aliran udara, angkat.

   PETA BAGIAN:
    0. PALET ......... 'terakota' (langit hangat, studio cokelat gelap, aliran cyan).
   0b. MODE .......... 'zoom' (dunia -> lingkaran zoom -> studio). LEPAS=true: cowling dilepas dulu.
    1. ALAT 3D ....... C() warna sRGB->linear, bhn() bahan (+bidang potong), pasang()/kotak() + tutup penampang.
    2. TEKSTUR ....... semua tekstur dilukis dengan canvas (tanpa gambar luar): lapisan tanah, ubin apron, aliran.
    3. BENDA UTAMA ... mesinJet(par, klip): sumbu = z, intake di +z, sumbu di y=EY. Cowling bisa dilepas,
                       kipas + kompresor + turbin berputar, ruang bakar bercahaya oranye.
    4. DUNIA ......... bandara: blok tanah berlapis, landasan + garis tengah, pesawat penumpang
                       (badan putih garis biru, sayap menyapu, 2 mesin jet, ekor), terminal, menara,
                       truk bahan bakar, gerobak bagasi, windsock, awan bergerak.
    5. STUDIO ......... renderer kedua, lampu kunci/tepi, lantai bayangan kontak, aliran udara biru
                       (butir) + gas buang oranye, penampang sayap + 2 strip aliran + panah angkat.
    6. KAMERA ........ KD_KUNCI (dunia ortografik) & KM_KUNCI (studio perspektif sempit).
    7. LABEL ......... tanda({t,s,p,o,a,b,am,big,studio}).
    8. JADWAL ........ angka detik ada di WAKTU (satu tempat).
    9. SCENE ......... frame(t): semua gerak = fungsi t. kata KOSONG (diisi kata.js dari VO sungguhan).
   ===================================================================================================== */

/* ---------- 0. PALET ---------- */
const GAYA_ISO={
  teal:    {langit:['#d9e6e4','#ece6d6','#e6dcc6'],studio:['#34505c','#1d2f37','#0f1a20'],alir:'#8fdcff',alir3d:'#29b6ff',aks:'#ffc35a',tb:'#9fe0ff',ta:'#ffe2a8'},
  grafit:  {langit:['#e4e4df','#eeede6','#d9d6cb'],studio:['#3b4045','#24282c','#111315'],alir:'#7cf0c8',alir3d:'#19e0a0',aks:'#ff9a4a',tb:'#a8f5da',ta:'#ffd6b5'},
  terakota:{langit:['#efe2cf','#f4ebdc','#e6cfae'],studio:['#4b3a31','#2b211c','#17110e'],alir:'#62e3ea',alir3d:'#14c8d6',aks:'#ffd166',tb:'#9ef3f7',ta:'#ffe9b0'}};
const PAL=GAYA_ISO.terakota;
{const s=document.documentElement.style;[['--l1',PAL.langit[0]],['--l2',PAL.langit[1]],['--l3',PAL.langit[2]],['--s1',PAL.studio[0]],['--s2',PAL.studio[1]],
  ['--s3',PAL.studio[2]],['--alir',PAL.alir],['--aks',PAL.aks],['--tb',PAL.tb],['--ta',PAL.ta]].forEach(([k,v])=>s.setProperty(k,v));}

/* ---------- 0b. MODE ---------- */
const MODE='zoom';
const LEPAS=true;

/* ---------- 8. JADWAL (detik) ---------- */
const WAKTU={selam:[7,8.3],iris:[7.6,8.5],lepas:[14.6,15.3],potong:[15.3,16.3],kipas:[16.3,18],bakar:[21,23],sembur:[28,30],sayap:[34,36],angkat:[41,43],tutup:[48,49.5]};

/* ---------- 1. ALAT 3D ---------- */
const C=h=>new THREE.Color(h).convertSRGBToLinear(),DEG=Math.PI/180;
const POT=new THREE.Plane(new THREE.Vector3(0,0,-1),99);   // bidang potong studio: simpan bagian z <= POT.constant
function bhn(hex,o={},klip){return new THREE.MeshStandardMaterial(Object.assign({color:C(hex),roughness:.6,metalness:0},o,klip?{clippingPlanes:[POT]}:{}));}
function tutupM(hex){return new THREE.MeshBasicMaterial({color:C(hex),side:THREE.BackSide,clippingPlanes:[POT],toneMapped:false});}
function pasang(geo,m,par,pos,tutup){const o=new THREE.Mesh(geo,m);o.castShadow=o.receiveShadow=true;if(pos)o.position.set(...pos);
  if(tutup&&m.clippingPlanes)o.add(new THREE.Mesh(geo,tutupM(tutup)));par.add(o);return o;}
function kotak(x0,x1,y0,y1,z0,z1,m,par,tutup){return pasang(new THREE.BoxGeometry(x1-x0,y1-y0,z1-z0),m,par,[(x0+x1)/2,(y0+y1)/2,(z0+z1)/2],tutup);}
function bubut(prof,m,par,tutup,n=64){return pasang(new THREE.LatheGeometry(prof.map(([r,y])=>new THREE.Vector2(r,y)),n),m,par,null,tutup);}
function bubutZ(prof,m,par,tutup,n=72){const g=new THREE.LatheGeometry(prof.map(([r,y])=>new THREE.Vector2(r,y)),n);g.rotateX(Math.PI/2);return pasang(g,m,par,null,tutup);}
function selang(titik,r,m,par,n=64,tertutup=false){return pasang(new THREE.TubeGeometry(new THREE.CatmullRomCurve3(titik.map(p=>new THREE.Vector3(...p)),tertutup),n,r,10,tertutup),m,par);}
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
const LAPIS=[[.15,'#efeae0',['#e3ddd2']],[.5,'#bdb5a6',['#aea697','#c9c2b4']],[1.6,'#9d9990',['#86827a','#b2aea5','#6f6b64','#c4c0b6']],[1.2,'#d9c18d',['#cdb37c','#e6d2a6','#bfa36c']],[1.55,'#7a5a3c',['#6a4d33','#8a6a4a','#5c4230']]];
const TBL_LAPIS=LAPIS.reduce((s,l)=>s+l[0],0);
const tLapis=teksturK(512,256,(x,w,h,r)=>{let y=0;LAPIS.forEach(([th,d,b],i)=>{const hh=th/TBL_LAPIS*h;x.fillStyle=d;x.fillRect(0,y,w,hh+1);bintik(x,w,h,w*hh/12,b,1,i==2?5:3,r,y,hh);
  x.fillStyle='rgba(0,0,0,.25)';x.fillRect(0,y+hh-1.5,w,2.5);y+=hh;});});
const tUbin=teksturK(256,256,(x,w,h,r)=>{x.fillStyle='#c9bca6';x.fillRect(0,0,w,h);bintik(x,w,h,2600,['#bfb29c','#d4c8b3','#b7aa93'],1,2.4,r);
  x.fillStyle='#8f8473';x.fillRect(0,0,w,5);x.fillRect(0,0,5,h);x.fillStyle='rgba(255,255,255,.35)';x.fillRect(5,5,w,2);});
const tAlir=teksturK(128,16,(x,w,h)=>{const g=x.createLinearGradient(0,0,w,0);g.addColorStop(0,'rgba(255,255,255,.3)');g.addColorStop(.5,'rgba(255,255,255,1)');g.addColorStop(.62,'rgba(255,255,255,.3)');
  g.addColorStop(1,'rgba(255,255,255,.3)');x.fillStyle=g;x.fillRect(0,0,w,h);});
const tBayang=teksturK(256,256,(x,w,h)=>{const g=x.createRadialGradient(128,128,10,128,128,128);g.addColorStop(0,'rgba(0,0,0,.55)');g.addColorStop(.6,'rgba(0,0,0,.18)');g.addColorStop(1,'rgba(0,0,0,0)');x.fillStyle=g;x.fillRect(0,0,w,h);});

/* ---------- 3. BENDA UTAMA: mesin jet turbofan (sumbu = z, intake +z, sumbu di y=EY) ---------- */
const EY=4.5;   // tinggi sumbu mesin di studio
// kipas kecil ber-bilah (kompresor / turbin): cakram + bilah, berputar mengelilingi z
function kipasKecil(r,nBilah,z,par,mBilah,mCakram){
  const k=new THREE.Group();k.position.z=z;par.add(k);
  const ck=pasang(new THREE.CylinderGeometry(r*.28,r*.28,.22,24),mCakram,k,[0,0,0]);ck.rotation.x=Math.PI/2;
  for(let i=0;i<nBilah;i++){const pv=new THREE.Group();pv.rotation.z=i/nBilah*Math.PI*2;k.add(pv);
    const bl=pasang(new THREE.BoxGeometry(r*.32,r*.62,.07),mBilah,pv,[0,r*.62,0]);bl.rotation.y=.5;}
  return k;}
function mesinJet(par,klip){
  const B=(h,o)=>bhn(h,o,klip),tp=c=>klip?c:null;
  const putih=B('#eef1f3',{roughness:.3,metalness:.1,envMapIntensity:.9}),
    putihLepas=B('#eef1f3',{roughness:.3,metalness:.1,envMapIntensity:.9,transparent:true}),
    biru=B('#2f6fb2',{roughness:.35,metalness:.2,envMapIntensity:.8}),
    baja=B('#aab2b8',{metalness:.85,roughness:.3}),
    bajaGelap=B('#4d5359',{roughness:.5,envMapIntensity:.6}),
    gelap=B('#2a2d31',{roughness:.45}),
    tembaga=B('#c46a32',{metalness:.7,roughness:.35}),
    krom=B('#e8ebee',{metalness:1,roughness:.16});
  const g=new THREE.Group();par.add(g);const H_={g};
  const poros=new THREE.Group();poros.position.set(0,EY,0);g.add(poros);H_.poros=poros;
  // --- cowling / nacelle (bisa dilepas: geser ke depan & memudar). Profil bubut: luar maju, dalam mundur, tertutup.
  H_.cowling=new THREE.Group();poros.add(H_.cowling);
  bubutZ([[3.2,6.5],[3.5,6.5],[3.55,5.5],[3.4,2],[3.35,-2],[3.1,-5.5],[2.8,-6.5],[2.6,-6.5],[2.75,-5.5],[3.0,-2],[3.1,2],[3.2,5.5],[3.2,6.5]],putihLepas,H_.cowling,null,72);
  pasang(new THREE.TorusGeometry(3.35,.18,12,64),krom,H_.cowling,[0,0,6.45]);   // bibir intake
  kotak(-.6,.6,3.4,5,-2.5,1.5,biru,H_.cowling);                                  // pylon (dudukan ke sayap)
  // --- kipas besar di depan: kerucut tengah + 18 bilah ---
  H_.fan=new THREE.Group();H_.fan.position.z=4.8;poros.add(H_.fan);
  const sp=pasang(new THREE.ConeGeometry(1.1,1.9,32),putih,H_.fan,[0,0,.7]);sp.rotation.x=Math.PI/2;
  for(let i=0;i<18;i++){const pv=new THREE.Group();pv.rotation.z=i/18*Math.PI*2;H_.fan.add(pv);
    const bl=pasang(new THREE.BoxGeometry(.95,2.6,.12),baja,pv,[0,1.9,0]);bl.rotation.y=.55;}
  pasang(new THREE.TorusGeometry(3.15,.09,10,72),bajaGelap,H_.fan,[0,0,-.15]);
  // --- inti: casing + kompresor (3 tingkat) + ruang bakar + turbin (2 tingkat) + nosel ---
  pasang(new THREE.CylinderGeometry(1.7,1.7,7,40),bajaGelap,poros,[0,0,-.5],tp('#f2c14e')).rotation.x=Math.PI/2;   // casing inti
  H_.kompresor=[kipasKecil(2.2,14,2.6,poros,baja,bajaGelap),kipasKecil(1.9,14,1.6,poros,baja,bajaGelap),kipasKecil(1.6,12,.6,poros,baja,bajaGelap)];
  pasang(new THREE.CylinderGeometry(1.95,1.95,1.5,40),tembaga,poros,[0,0,-1.5],tp('#d9773a')).rotation.x=Math.PI/2;  // ruang bakar
  H_.glow=new THREE.Mesh(new THREE.CylinderGeometry(1.8,1.8,1.3,32),
    new THREE.MeshBasicMaterial(Object.assign({color:C('#ff8c1a'),transparent:true,opacity:0,toneMapped:false},klip?{clippingPlanes:[POT]}:{})));
  H_.glow.rotation.x=Math.PI/2;H_.glow.position.set(0,0,-1.5);poros.add(H_.glow);
  H_.turbin=[kipasKecil(2.0,12,-2.9,poros,tembaga,bajaGelap),kipasKecil(1.9,12,-3.9,poros,tembaga,bajaGelap)];
  pasang(new THREE.CylinderGeometry(2.7,2.0,1.6,40),baja,poros,[0,0,-5.6],tp('#dbe3e8')).rotation.x=Math.PI/2;      // nosel (mengecil ke belakang)
  const knal=pasang(new THREE.ConeGeometry(2.0,1.5,32),gelap,poros,[0,0,-7.2]);knal.rotation.x=-Math.PI/2;              // kerucut buang
  // baut & detail kecil di cowling
  for(let i=0;i<10;i++){const a=i/10*Math.PI*2,b=pasang(new THREE.CylinderGeometry(.09,.09,.1,10),gelap,H_.cowling,[Math.cos(a)*3.52,Math.sin(a)*3.52,6.2]);b.rotation.z=a-Math.PI/2;}
  // gerak: sudut kipas (rad)
  H_.gerak=(t,sud)=>{H_.fan.rotation.z=sud;H_.kompresor.forEach(k=>k.rotation.z=sud*1.4);H_.turbin.forEach(k=>k.rotation.z=sud*1.4);};
  return H_;}

/* ---------- 4. DUNIA: bandara isometrik ---------- */
const RD=rendererBaru($('#dunia'),.86);
const SD=new THREE.Scene();SD.environment=petaPantul(RD,true);
const KD=new THREE.OrthographicCamera(-1,1,1,-1,-400,400);
SD.add(new THREE.HemisphereLight(C('#eef4f6'),C('#6a5640'),.42));
const matahari=new THREE.DirectionalLight(C('#ffeccf'),3.0);matahari.castShadow=true;matahari.shadow.mapSize.set(2048,2048);matahari.shadow.bias=-.0004;matahari.shadow.normalBias=.03;
SD.add(matahari,matahari.target);const ISI=new THREE.DirectionalLight(C('#cfe0ff'),.25);ISI.position.set(-20,12,30);SD.add(ISI);
const DM=(h,o)=>bhn(h,Object.assign({roughness:.9,envMapIntensity:.3},o));
{ // blok tanah berlapis: sisi +x & +z memperlihatkan lapisan
  const sx=salin(tLapis,3,1),sz=salin(tLapis,3,1),sisi=t=>DM('#ffffff',{map:t,roughness:1});
  const b=new THREE.Mesh(new THREE.BoxGeometry(30,TBL_LAPIS,30),[sisi(sx),DM('#3a2e22'),DM('#ffffff',{map:salin(tUbin,9,9),roughness:.4}),DM('#3a2e22'),sisi(sz),DM('#3a2e22')]);
  b.position.set(0,-TBL_LAPIS/2,0);b.receiveShadow=true;SD.add(b);}
// landasan + garis tengah
kotak(-14,14,-.02,.06,-7.2,-2.8,DM('#3a3d40',{roughness:.85}),SD);
for(let x=-13;x<=13;x+=2.5)kotak(x,x+1.2,.07,.09,-5.15,-4.85,DM('#f4f2ec',{roughness:.5}),SD);
// --- pesawat penumpang (badan sepanjang x, hidung +x, di atas landasan) ---
const AP=new THREE.Group();SD.add(AP);
{const putih=DM('#f2f4f6',{roughness:.3,metalness:.15,envMapIntensity:.8}),biru=DM('#2f6fb2',{roughness:.4}),
   gelap=DM('#22262b',{roughness:.4});
 const bd=pasang(new THREE.CylinderGeometry(1.6,1.6,14,32),putih,AP,[0,2.4,-5]);bd.rotation.z=Math.PI/2;
 const hd=pasang(new THREE.SphereGeometry(1.6,32,16),putih,AP,[7,2.4,-5]);hd.scale.set(1.6,1,1);
 const ek=pasang(new THREE.ConeGeometry(1.6,2.5,32),putih,AP,[-8,2.4,-5]);ek.rotation.z=Math.PI/2;
 kotak(-6.9,6.9,2.0,2.3,-3.42,-3.38,biru,AP);kotak(-6.9,6.9,2.0,2.3,-6.62,-6.58,biru,AP);   // garis biru sisi badan
 for(let s=-1;s<=1;s+=2)for(let x=-6;x<=6;x+=1.2)kotak(x,x+.55,2.75,3.1,-5+s*1.58,-5+s*1.62,gelap,AP);  // jendela penumpang
 kotak(5.6,6.9,2.9,3.3,-3.45,-3.4,gelap,AP);kotak(5.6,6.9,2.9,3.3,-6.6,-6.55,gelap,AP);   // kaca kokpit
 // sayap menyapu ke belakang (dua sisi)
 const sy1=kotak(-1.2,2.2,2.39,2.61,-5,-1.5,putih,AP);sy1.rotation.y=-.3;
 const sy2=kotak(-1.2,2.2,2.39,2.61,-8.5,-5,putih,AP);sy2.rotation.y=.3;
 kotak(-.4,.4,2.5,3.6,-1.75,-1.6,biru,AP);kotak(.6,1.4,2.5,3.6,-8.55,-8.4,biru,AP);   // winglet di ujung sayap
 // ekor: sirip tegak + stabilator
 const fin=kotak(-8.4,-6.2,3.6,7.2,-5.12,-4.88,biru,AP);fin.rotation.z=-.25;
 const st1=kotak(-8.2,-6.2,3.3,3.45,-5,-2.8,putih,AP);st1.rotation.y=-.25;
 const st2=kotak(-8.2,-6.2,3.3,3.45,-7.2,-5,putih,AP);st2.rotation.y=.25;
 // roda pendarat
 [[6,-5],[-1,-4],[-1,-6]].forEach(([x,z])=>{batang([x,1.0,z],[x,.15,z],.12,gelap,AP);
   const r=pasang(new THREE.CylinderGeometry(.3,.3,.22,16),gelap,AP,[x,.3,z]);r.rotation.x=Math.PI/2;});}
// dua mesin jet (model lengkap, skala kecil, idle berputar pelan)
const MC_W1=mesinJet(SD,false);MC_W1.g.scale.setScalar(.3);MC_W1.g.rotation.y=Math.PI/2;MC_W1.g.position.set(2.5,.15,-1);
const MC_W2=mesinJet(SD,false);MC_W2.g.scale.setScalar(.3);MC_W2.g.rotation.y=Math.PI/2;MC_W2.g.position.set(2.5,.15,-9);
const TITIK_PINTU=[4.45,1.5,-1];   // intake mesin depan (dunia) — titik lingkaran zoom
// terminal + menara + kendaraan darat
{const beton=DM('#e8e2d4',{roughness:.8}),kacaG=DM('#2c3844',{roughness:.2,metalness:.4}),kuning=DM('#f2c14e',{roughness:.5}),
   krom=DM('#e3e7ea',{metalness:.8,roughness:.3});
 kotak(-13.5,-4.5,0,4.5,-14.5,-11,beton,SD);kotak(-13.5,-4.5,4.5,4.8,-14.5,-11,DM('#7d988f'),SD);
 kotak(-13.4,-4.6,2.6,3.6,-10.95,-10.9,kacaG,SD);
 pasang(new THREE.CylinderGeometry(.9,.9,8.5,20),beton,SD,[11,4.25,-12.5]);
 kotak(9.6,12.4,8.5,10,-13.9,-11.1,kacaG,SD);batang([11,10,-12.5],[11,11.4,-12.5],.06,krom,SD);
 // truk bahan bakar
 kotak(5.5,7.5,.5,1.6,.2,1.8,DM('#f4f2ec'),SD);const tk=pasang(new THREE.CylinderGeometry(.8,.8,2.2,20),DM('#d8d5cc',{metalness:.4,roughness:.4}),SD,[8.6,1.3,1]);tk.rotation.z=Math.PI/2;
 // gerobak bagasi
 kotak(-10,-8.6,.4,1.2,2.4,3.6,kuning,SD);kotak(-8.4,-7,.4,1.2,2.4,3.6,DM('#3f6fa8'),SD);}
// windsock + awan
const SOCK=new THREE.Group();SOCK.position.set(12,0,4);SD.add(SOCK);
batang([0,0,0],[0,5.5,0],.09,DM('#e3e7ea',{metalness:.8,roughness:.3}),SOCK);
const SOCK_K=pasang(new THREE.ConeGeometry(.45,2.2,16),DM('#e8734a',{roughness:.6}),SOCK,[1.1,5.3,0]);SOCK_K.rotation.z=-Math.PI/2;
const AWAN=[];
for(let i=0;i<3;i++){const c=new THREE.Group();c.position.set(-18+i*14,13+i*1.5,-8-i*2);SD.add(c);AWAN.push(c);c.userData.x0=-18+i*14;
  [[0,0,0,2.2],[2.4,.2,0,1.7],[-2.4,.1,0,1.5]].forEach(([x,y,z,r])=>{const s=pasang(new THREE.SphereGeometry(r,16,12),DM('#ffffff',{roughness:1}),c,[x,y,z]);s.scale.y=.55;});}

/* ---------- 5. STUDIO close-up (renderer kedua, dibuka lewat lingkaran zoom) ---------- */
const MAK=$('#makro'),RM=rendererBaru(MAK,1.05);
const SM=new THREE.Scene();SM.environment=petaPantul(RM,false);
const KM=new THREE.PerspectiveCamera(22,W/H,.5,300);
SM.add(new THREE.HemisphereLight(C('#e4eef6'),C('#2a2622'),.55));
const kunci=new THREE.DirectionalLight(C('#fff1de'),2.1);kunci.position.set(6,12,9);kunci.castShadow=true;kunci.shadow.mapSize.set(2048,2048);kunci.shadow.bias=-.0005;kunci.shadow.normalBias=.02;
Object.assign(kunci.shadow.camera,{left:-7,right:7,top:10,bottom:-3,near:1,far:40});kunci.target.position.set(0,3,0);SM.add(kunci,kunci.target);
const tepi=new THREE.DirectionalLight(C('#9fd2ff'),1.4);tepi.position.set(-8,5,-8);SM.add(tepi);
const isiM=new THREE.DirectionalLight(C('#dfe8ff'),.6);isiM.position.set(-4,2,10);SM.add(isiM);
const cahayaApi=new THREE.PointLight(C('#ff8c1a'),0,10,2);cahayaApi.position.set(0,EY,-1.5);SM.add(cahayaApi);
const MC_M=mesinJet(SM,true);
const BENDA=MC_M;
{const lt=new THREE.Mesh(new THREE.PlaneGeometry(40,40),new THREE.ShadowMaterial({opacity:.38}));lt.rotation.x=-Math.PI/2;lt.receiveShadow=true;SM.add(lt);
 const bb=new THREE.Mesh(new THREE.PlaneGeometry(10,10),new THREE.MeshBasicMaterial({map:tBayang,transparent:true,depthWrite:false}));bb.rotation.x=-Math.PI/2;bb.position.y=.01;SM.add(bb);}
// bingkai bidang potong (garis bercahaya yang menyapu saat membelah)
const BPOT=new THREE.Group();BENDA.g.add(BPOT);
{const s=new THREE.Shape();s.moveTo(-3.6,EY-3.6);s.lineTo(3.6,EY-3.6);s.lineTo(3.6,EY+3.6);s.lineTo(-3.6,EY+3.6);s.lineTo(-3.6,EY-3.6);
 BPOT.add(new THREE.Mesh(new THREE.ShapeGeometry(s),new THREE.MeshBasicMaterial({color:C(PAL.alir),transparent:true,opacity:.1,depthWrite:false,side:THREE.DoubleSide,toneMapped:false})));
 BPOT.add(new THREE.LineLoop(new THREE.BufferGeometry().setFromPoints(s.getPoints().map(p=>new THREE.Vector3(p.x,p.y,0))),new THREE.LineBasicMaterial({color:C(PAL.alir),transparent:true,toneMapped:false})));}
// ALIRAN: butir udara biru (tanpa clipping: udara tetap mengalir melewati bidang potong)
const glowP=o=>new THREE.MeshBasicMaterial(Object.assign({color:C(PAL.alir3d),transparent:true,depthWrite:false,toneMapped:false},o));
const NB=240,BUTIR=new THREE.InstancedMesh(new THREE.CylinderGeometry(.065,.065,.44,8),glowP({}),NB);BUTIR.frustumCulled=false;BENDA.poros.add(BUTIR);
const butir=Array.from({length:NB},(_,i)=>{const bypass=hash(i+160)<.6;return{a:hash(i+1)*Math.PI*2,r:bypass?2.45:1.0,ph:hash(i+80),v:.7+hash(i+120)*.6,on:hash(i+200)};});
const _m=new THREE.Matrix4(),_q=new THREE.Quaternion(),_p=new THREE.Vector3(),_d=new THREE.Vector3(),_s=new THREE.Vector3(),ATAS=new THREE.Vector3(0,1,0);
function gambarButir(t,jumlah,mesh,daftar,arah){daftar.forEach((b,i)=>{const u=(t*.5*b.v+b.ph)%1;
  const z0=arah>0?7.5:-6.5,z1=arah>0?-7.5:-10.5,z=lerp(z0,z1,u),z2=lerp(z0,z1,Math.min(.999,u+.012));
  const r=b.r+(arah<0?u*1.4:0);
  _p.set(Math.cos(b.a)*r,Math.sin(b.a)*r,z);_d.set(Math.cos(b.a)*r,Math.sin(b.a)*r,z2).sub(_p);
  if(_d.lengthSq()<1e-9)_d.set(0,0,1);_q.setFromUnitVectors(ATAS,_d.normalize());_s.setScalar(b.on<jumlah?1:1e-4);_m.compose(_p,_q,_s);mesh.setMatrixAt(i,_m);});mesh.instanceMatrix.needsUpdate=true;}
// gas buang oranye (menyembur ke belakang setelah fase sembur)
const NE=120,EXH=new THREE.InstancedMesh(new THREE.CylinderGeometry(.09,.09,.6,8),glowP({color:C('#ff8c1a')}),NE);EXH.frustumCulled=false;BENDA.poros.add(EXH);
const exh=Array.from({length:NE},(_,i)=>({a:hash(i+5)*Math.PI*2,r:1.8,ph:hash(i+90),v:.8+hash(i+130)*.5,on:hash(i+210)}));
// strip aliran di atas / bawah penampang sayap
function stripAlir(titik,r,par,cepat){const g=new THREE.TubeGeometry(new THREE.CatmullRomCurve3(titik.map(p=>new THREE.Vector3(...p))),60,r,8);const tx=tAlir.clone();tx.needsUpdate=true;
  const pj=titik.reduce((s,p,i)=>i?s+Math.hypot(p[0]-titik[i-1][0],p[1]-titik[i-1][1],p[2]-titik[i-1][2]):0,0);tx.repeat.set(pj/.9,1);
  const o=new THREE.Mesh(g,glowP({map:tx}));o.renderOrder=3;par.add(o);return{atur(isi,t){g.setDrawRange(0,Math.floor(isi*60)*8*6);o.visible=isi>0;tx.offset.x=-t*cepat;}};}
const SAYAP=new THREE.Group();SAYAP.position.set(9,4.5,0);SAYAP.visible=false;SM.add(SAYAP);
{const f=new THREE.Shape();f.moveTo(-4,0);f.quadraticCurveTo(-3.5,.9,-1,.85);f.quadraticCurveTo(2,.7,4,.05);f.lineTo(4,-.05);f.quadraticCurveTo(1,-.35,-2,-.3);f.quadraticCurveTo(-3.8,-.2,-4,0);
 const geo=new THREE.ExtrudeGeometry(f,{depth:2.4,bevelEnabled:true,bevelThickness:.06,bevelSize:.06,bevelSegments:2});geo.translate(0,0,-1.2);
 pasang(geo,bhn('#f2f4f6',{roughness:.3,metalness:.25,envMapIntensity:.9}),SAYAP);
 kotak(-4,-3.6,-.25,.25,-1.3,1.3,bhn('#2f6fb2',{roughness:.35}),SAYAP);}   // ujung depan sayap (leading edge) biru
const STR_ATAS=stripAlir([[-6.5,1.6,0],[-3,2.0,0],[0,1.7,0],[3,1.2,0],[6.5,.7,0]],.12,SAYAP,2.4);
const STR_BAWAH=stripAlir([[-6.5,-.9,0],[-3,-.85,0],[0,-.8,0],[3,-.75,0],[6.5,-.7,0]],.12,SAYAP,1.2);
const PANAH=new THREE.Group();PANAH.position.set(1,0,1.6);SAYAP.add(PANAH);
batang([0,0,0],[0,3.2,0],.14,bhn('#ffd166',{roughness:.4}),PANAH);
{const cn=pasang(new THREE.ConeGeometry(.5,1.1,20),bhn('#ffd166',{roughness:.4}),PANAH,[0,3.7,0]);}

/* ---------- 6. KAMERA ---------- */
const AZ_D=47*DEG,EL_D=30*DEG,ARAH=new THREE.Vector3(Math.sin(AZ_D)*Math.cos(EL_D),Math.sin(EL_D),Math.cos(AZ_D)*Math.cos(EL_D));
const KD_KUNCI=[[0,[-1,3,-2],56],[7,[-.5,3.5,-2.5],42],[8.3,[1,2.5,-1.5],15],[48,[1,2.5,-1.5],15],[49.5,[-1,3,-2],30],[55,[-1,3,-2],56]];
const KM_KUNCI=[[8.5,[0,4.3,0],44,47,30],[14.5,[0,4.0,.2],44,39,24],[21,[0,3.85,0],45,31,18],[34,[0,3.8,0],42,27,15],[35.5,[9,4.5,0],40,32,20],[48,[9,4.5,0],40,28,18],[55,[0,4.3,0],44,40,25]];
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
  const p=typeof L.p==='function'?L.p(t):L.p,st=L.studio&&MODE==='zoom',[x,y]=keLayar(p,st?KM:KD);
  L.dot.style.left=x+'px';L.dot.style.top=y+'px';L.dot.style.opacity=k;L.dot.style.transform=`scale(${.4+.6*sstep(L.a,L.a+.25,t)})`;
  const ew=L.el.offsetWidth,eh=L.el.offsetHeight,kn=L.o[0]<0;let tx=x+L.o[0],ty=y+L.o[1];
  let kiri=clamp(kn?tx-ew:tx,AMAN.kiri-10,AMAN.kanan-ew);tx=kn?kiri+ew:kiri;const atas=clamp(ty-eh,520,1330-eh);ty=atas+eh;
  L.el.style.left=kiri+'px';L.el.style.top=atas+'px';L.el.style.opacity=sstep(L.a+.12,L.a+.45,t)*(1-sstep(L.b,L.b+.3,t));
  L.el.lastChild.style.transform=`scaleX(${sstep(L.a+.1,L.a+.5,t)})`;const g=sstep(L.a,L.a+.35,t);L.ln.setAttribute('points',`${x},${y} ${lerp(x,tx,g)},${lerp(y,ty,g)}`);L.ln.style.opacity=k;});}
const ZP=.15;   // posisi akhir bidang potong (z)
tanda({t:'Pesawat penumpang',s:'ratusan ton',p:[0,4.6,-5],o:[120,-200],a:.7,b:7});
tanda({t:'Mesin jet',s:'di bawah sayap',p:[4.45,1.5,-1],o:[80,150],a:1.2,b:7});
tanda({t:'Sayap',s:'mengangkat pesawat',p:[0,2.8,-1.6],o:[-40,-220],a:2.2,b:7});
tanda({studio:1,t:'Kipas',s:'mengisap udara',p:[2.6,EY+1.8,4.8],o:[60,-250],a:15,b:20});
tanda({studio:1,t:'Kompresor',s:'memadatkan udara',p:[-2.2,EY-1.2,1.6],o:[-40,250],a:17,b:21});
tanda({studio:1,t:'Ruang bakar',s:'udara + bahan bakar',p:[1.9,EY+1.2,-1.5],o:[60,-250],a:21.5,b:27,am:1});
tanda({studio:1,t:'Turbin',s:'memutar kipas',p:[-1.9,EY-1.4,-3.4],o:[-30,170],a:23,b:28});
tanda({studio:1,big:1,t:'Daya dorong',s:'gas menyembur ke belakang',p:[0,EY+2.6,-6.5],o:[-60,-250],a:28.5,b:34});
tanda({studio:1,t:'Aliran atas',s:'lebih cepat',p:[7,6.7,0],o:[60,-250],a:35,b:40});
tanda({studio:1,t:'Aliran bawah',s:'lebih lambat',p:[11,3.6,0],o:[60,200],a:36,b:41});
tanda({studio:1,big:1,t:'Sayap terangkat',s:'tekanan bawah lebih besar',p:[9,7.2,0],o:[-60,-250],a:42,b:47.5});

/* ---------- lingkaran zoom, jejak lokasi + angka zoom, peta kecil ---------- */
const IRIS=svgEl('circle',{cx:540,cy:960,r:0,fill:'none',stroke:'#fff','stroke-width':6,style:`filter:drop-shadow(0 0 10px ${PAL.alir})`},$('#iris'));
const JEJAK=[[0,'BANDARA'],[7.6,'BANDARA › <b>MESIN JET</b>'],[15.3,'MESIN JET › <b>DIBELAH</b>'],[21,'MESIN JET › <b>MEMBAKAR</b>'],[28,'MESIN JET › <b>MENDORONG</b>'],[34,'SAYAP › <b>MENGANGKAT</b>'],[48,'BANDARA']];
const ZOOM=[[0,1],[7,1.3],[8.3,4],[14.5,6],[21,7],[34,8],[48,9],[55,1]];
const ictx=$('#inset').getContext('2d');
function nilaiTabel(T,t){let i=0;while(i<T.length-2&&t>T[i+1][0])i++;return lerp(T[i][1],T[i+1][1],clamp((t-T[i][0])/(T[i+1][0]-T[i][0])));}
function langkahIris(t){const[a,b]=WAKTU.iris,penuh=t>=b;let r=0,cx=540,cy=960;
  let j=JEJAK[0][1];JEJAK.forEach(([s,x])=>{if(t>=s)j=x;});$('#jejak').innerHTML=j+`<span class="z">×${Math.round(nilaiTabel(ZOOM,t))}<small>ZOOM</small></span>`;
  if(t>=a&&t<b){[cx,cy]=keLayar(TITIK_PINTU,KD);r=sstep(a,b,t)**2*1500;}
  if(t>=WAKTU.tutup[0]){const k=1-sstep(...WAKTU.tutup,t);MAK.style.display=k>.01?'block':'none';
    MAK.style.clipPath=k>.01?`circle(${(k*1500).toFixed(1)}px at 540px 960px)`:'none';
    IRIS.style.opacity=k>.01?1:0;IRIS.setAttribute('cx',540);IRIS.setAttribute('cy',960);IRIS.setAttribute('r',k*1500);
    ['#inset','#insetT','#titikInset'].forEach(s=>$(s).style.opacity=0);return k>.01;}
  MAK.style.display=penuh||r>.5?'block':'none';MAK.style.clipPath=penuh?'none':`circle(${r.toFixed(1)}px at ${cx.toFixed(1)}px ${cy.toFixed(1)}px)`;
  IRIS.style.opacity=!penuh&&r>.5?1:0;IRIS.setAttribute('cx',cx);IRIS.setAttribute('cy',cy);IRIS.setAttribute('r',r);
  const ins=penuh?sstep(b,b+.5,t):0;['#inset','#insetT','#titikInset'].forEach(s=>$(s).style.opacity=ins);
  if(ins>0){const[ix,iy]=keLayar(TITIK_PINTU,KD);ictx.save();ictx.clearRect(0,0,220,220);ictx.beginPath();ictx.arc(110,110,110,0,7);ictx.clip();ictx.drawImage(RD.domElement,ix-330,iy-330,660,660,0,0,220,220);ictx.restore();}
  return MAK.style.display==='block';}
const kecKipas=t=>lerp(.5,7.5,E.io(seg(t,...WAKTU.kipas)));
function animBenda(B,t,sud){
  const lp=LEPAS?E.io(seg(t,...WAKTU.lepas)):0;B.cowling.position.z=lp*6;
  B.cowling.children[0].material.opacity=1-sstep(.35,1,lp);B.cowling.visible=lp<.99;
  const kpot=E.io(seg(t,...WAKTU.potong));POT.constant=lerp(7.6,ZP,kpot);
  BPOT.position.z=lerp(7.6,ZP,kpot)+.01;BPOT.visible=t>WAKTU.potong[0]&&t<WAKTU.potong[1]+.5;BPOT.children.forEach((c,i)=>c.material.opacity=(i?1:.12)*Math.sin(Math.PI*clamp(seg(t,WAKTU.potong[0],WAKTU.potong[1]+.5))));
  B.gerak(t,sud);
  const ja=sstep(...WAKTU.kipas,t);gambarButir(t,ja,BUTIR,butir,1);BUTIR.visible=ja>0;
  const gb=E.io(seg(t,...WAKTU.bakar));B.glow.material.opacity=.85*gb;cahayaApi.intensity=2.5*gb;
  const ex=sstep(...WAKTU.sembur,t);gambarButir(t,ex,EXH,exh,-1);EXH.visible=ex>0;
  SAYAP.visible=t>=WAKTU.sayap[0];
  if(SAYAP.visible){STR_ATAS.atur(1,t);STR_BAWAH.atur(1,t);PANAH.scale.y=Math.max(.01,E.io(seg(t,...WAKTU.angkat)));}}
function sudutKipas(t){let a=0;for(let s=0;s<t;s+=1/60){const d=Math.min(1/60,t-s);a+=kecKipas(s+d/2)*d;}return a;}

/* ---------- 9. SCENE ---------- */
const SCENE={dur:55,
  kata:[],
  sub:{font:"900 66px 'Overpass'",warna:'#ffffff',aksen:PAL.tb,y:.755,maks:4,kunci:['terbang','mendorong','terangkat','cepat']},
  audio:{vo:[],sfx:[],music:null},
  frame(t){
    const sud=sudutKipas(t);
    // DUNIA: awan bergerak, windsock bergoyang, kipas mesin dunia idle
    kameraDunia(t);
    AWAN.forEach(c=>{c.position.x=((c.userData.x0+t*.4+22)%44)-22;});
    SOCK.rotation.y=Math.sin(t*1.2)*.4;
    MC_W1.fan.rotation.z=t*1.5;MC_W2.fan.rotation.z=t*1.5;
    RD.render(SD,KD);
    // STUDIO (mode zoom, hanya bila lingkaran zoom terbuka)
    if(langkahIris(t)){kameraStudio(t);animBenda(MC_M,t,sud);RM.render(SM,KM);}
    gambarTanda(t);
  }};
```