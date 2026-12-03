## referensi-foto
- Foto asli 1: https://commons.wikimedia.org/wiki/File:Terracota_Army-_China_(April_2011a).jpg
- Foto asli 2: https://en.wikipedia.org/wiki/File:Terracotta_Army,_View_of_Pit_1.jpg
- Foto asli 3: https://commons.wikimedia.org/wiki/File:Qin_Terracotta_Army,_Pit_1_13.jpg
- Foto asli 4: https://commons.wikimedia.org/wiki/File:Terracotta_Army_-_Pit_1_in_2026.jpg
- Foto asli 5: https://commons.wikimedia.org/wiki/File:Terracotta_Warriors_of_Qin_Shihuang,_Pit_1_(26741031535).jpg
- Ciri visual dari foto-foto itu: barisan prajurit tanah liat seukuran manusia, sekitar seratus tujuh puluh lima sampai seratus sembilan puluh sentimeter, berdiri rapat dalam lorong-lorong panjang di bawah atap aula museum; warna dasar cokelat kemerahan tanah liat dengan sisa cat; setiap wajah berbeda, alis, kumis, dan sanggul khas; zirah lempeng bersusun; ada pemanah berlutut, kuda, dan kereta perang; sebagian patung masih berupa pecahan di area restorasi; dinding antar-lorong dari tanah padat berwarna cokelat.

## naskah.md
```
# Naskah — Pasukan Tanah Liat: Penjaga Makam Kaisar Pertama
| # | yang terlihat | kalimat VO | perkiraan detik |
| 1 | Kamera rendah di lorong pit; barisan prajurit muncul dari kabut; judul besar "PASUKAN TANAH LIAT". | Dua ribu dua ratus tahun lalu, seorang kaisar agung membangun pasukan yang tak pernah mati, penjaga makamnya selamanya. | 7 |
| 2 | Kamera naik; seluruh Lubang Satu terlihat: sebelas lorong, ribuan prajurit berbaris rapi. | Delapan ribu prajurit tanah liat berdiri berbaris menjaga makam Qin Shi Huang, kaisar pertama Tiongkok yang bersatu dan abadi. | 7 |
| 3 | Sumur petani di Xi'an; pecahan tanah liat pertama diangkat dari tanah. | Tahun seribu sembilan ratus tujuh puluh empat, para petani di Xi'an menggali sumur dan menemukan pecahan tanah liat pertama. | 8 |
| 4 | Dolly menyusuri lorong; dinding tanah padat, barisan prajurit tanpa ujung. | Lubang satu membentang dua ratus tiga puluh meter, berisi lebih dari enam ribu prajurit dalam sebelas lorong panjang. | 8 |
| 5 | Close-up wajah prajurit satu per satu; alis, kumis, dan sanggul berbeda-beda. | Setiap wajah berbeda, setinggi manusia sungguhan, dan dulu dicat warna-warni seperti pasukan sungguhan yang masih hidup. | 7 |
| 6 | Pemanah berlutut, kuda, dan kereta perang beroda empat berjejer rapi. | Ada pemanah berlutut, penunggang kuda, kereta perang beroda empat, dan jenderal gagah yang berdiri paling tinggi. | 7 |
| 7 | Atap kayu runtuh dan terbakar; debu menelan pasukan; layar meredup gelap. | Suatu hari atap kayu di atas mereka runtuh dan terbakar, lalu pasukan itu terkubur dalam gelap selama dua ribu tahun. | 8 |
| 8 | Cahaya museum menyinari barisan prajurit; kamera mundur, pasukan berdiri megah. | Hari ini mereka berdiri lagi di bawah cahaya museum di Xi'an, penjaga sunyi yang tak pernah meninggalkan tugasnya. | 8 |
```

## scene.html
```html
<!--@HEAD-->
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600;700&family=Figtree:wght@800&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
  html,body{margin:0;padding:0;background:#14100c;overflow:hidden;height:100%}
  #panggung{position:fixed;inset:0}
  #panggung canvas{display:block}
  .vinyet{position:fixed;inset:0;pointer-events:none;background:radial-gradient(ellipse at 50% 42%,transparent 52%,rgba(10,6,3,.55) 100%)}
  #judul{position:fixed;left:0;right:0;top:14%;text-align:center;pointer-events:none;opacity:0}
  #judul .besar{font-family:'Cormorant Garamond',serif;font-weight:700;font-size:8.4vw;letter-spacing:.07em;color:#F5E7CE;text-shadow:0 2px 30px rgba(0,0,0,.85),0 0 4px rgba(0,0,0,.6)}
  #judul .kecil{font-family:'Figtree',sans-serif;font-weight:800;font-size:2.9vw;letter-spacing:.3em;color:#F0B35A;margin-top:12px;text-shadow:0 2px 18px rgba(0,0,0,.9)}
  #akhir{position:fixed;left:0;right:0;top:38%;text-align:center;pointer-events:none;opacity:0}
  #akhir .besar2{font-family:'Cormorant Garamond',serif;font-weight:700;font-size:6vw;color:#F5E7CE;text-shadow:0 2px 26px rgba(0,0,0,.85)}
  #akhir .kecil2{font-family:'Figtree',sans-serif;font-weight:800;font-size:2.4vw;letter-spacing:.22em;color:#F0B35A;margin-top:12px;text-shadow:0 2px 14px rgba(0,0,0,.9)}
  .lbl{position:fixed;pointer-events:none;font-family:'Cormorant Garamond',serif;font-weight:600;font-size:2.8vw;color:#FFE9C4;white-space:nowrap;text-shadow:0 1px 12px rgba(0,0,0,.9);transform:translate(-50%,-50%)}
  .lbl .titik{display:inline-block;width:1.2vw;height:1.2vw;border-radius:50%;background:#F0B35A;box-shadow:0 0 12px #F0B35A;margin-right:10px;vertical-align:middle}
  #sub{position:fixed;left:6%;right:6%;bottom:9%;text-align:center;pointer-events:none;opacity:0;color:#FFF;font-family:'Figtree',sans-serif;font-weight:800;font-size:3.4vw;line-height:1.35;text-shadow:0 2px 14px rgba(0,0,0,.9),0 0 4px rgba(0,0,0,.8)}
  #gelap{position:fixed;inset:0;background:#000;opacity:1;pointer-events:none}
</style>
<!--@BODY-->
<div id="panggung"></div>
<div class="vinyet"></div>
<div id="judul"><div class="besar">PASUKAN TANAH LIAT</div><div class="kecil">PENJAGA MAKAM KAISAR PERTAMA &middot; 221 SM</div></div>
<div id="akhir"><div class="besar2">Delapan ribu penjaga. Satu kaisar.</div><div class="kecil2">MUSEUM MAUSOLEUM KAISAR QIN SHI HUANG &middot; XI&rsquo;AN</div></div>
<div id="sub"></div>
<div id="gelap"></div>
<!--@SCRIPT-->
<script>
/* [0] NASKAH & WAKTU — dur 60 dtk, 8 adegan. Kata per kata TIDAK diisi di sini (diisi mf.py kata setelah VO asli ada). */
const DUR = 60;
const ADEGAN = [
  {a:0,  b:7,  vo:"Dua ribu dua ratus tahun lalu, seorang kaisar agung membangun pasukan yang tak pernah mati, penjaga makamnya selamanya."},
  {a:7,  b:14, vo:"Delapan ribu prajurit tanah liat berdiri berbaris menjaga makam Qin Shi Huang, kaisar pertama Tiongkok yang bersatu dan abadi."},
  {a:14, b:22, vo:"Tahun seribu sembilan ratus tujuh puluh empat, para petani di Xi'an menggali sumur dan menemukan pecahan tanah liat pertama."},
  {a:22, b:30, vo:"Lubang satu membentang dua ratus tiga puluh meter, berisi lebih dari enam ribu prajurit dalam sebelas lorong panjang."},
  {a:30, b:37, vo:"Setiap wajah berbeda, setinggi manusia sungguhan, dan dulu dicat warna-warni seperti pasukan sungguhan yang masih hidup."},
  {a:37, b:44, vo:"Ada pemanah berlutut, penunggang kuda, kereta perang beroda empat, dan jenderal gagah yang berdiri paling tinggi."},
  {a:44, b:52, vo:"Suatu hari atap kayu di atas mereka runtuh dan terbakar, lalu pasukan itu terkubur dalam gelap selama dua ribu tahun."},
  {a:52, b:60, vo:"Hari ini mereka berdiri lagi di bawah cahaya museum di Xi'an, penjaga sunyi yang tak pernah meninggalkan tugasnya."}
];

/* [1] PALET & FONT — set B (batu siang ke senja): batu #D9C3A0, bayangan #5E4330, langit #8DB4D6 ke senja #F2A66B, aksen #F0B35A. Judul Cormorant Garamond 600, subtitle Figtree 800. */
const PAL = {batu:0xD9C3A0, bayangan:0x5E4330, aksen:0xF0B35A, tanah:0x8A6A48, liat:0xA5673F, kabut:0x9A7B58};

/* pembantu (nama lokal, tidak menabrak mesin) */
function L3(a,b,k){return a+(b-a)*k;}
function CL(v,a,b){return Math.max(a,Math.min(b,v));}
function SS(a,b,x){const k=CL((x-a)/(b-a),0,1);return k*k*(3-2*k);}
function RNG(seed){let s=seed>>>0;return function(){s=(1664525*s+1013904223)>>>0;return s/4294967296;};}
const acak=RNG(20261204);

/* [2] RENDERER */
const W=1080,H=1920;
const wadah=document.getElementById('panggung');
const renderer=new THREE.WebGLRenderer({antialias:true});
renderer.setSize(W,H);
renderer.setPixelRatio(1);
renderer.shadowMap.enabled=true;
renderer.shadowMap.type=THREE.PCFSoftShadowMap;
renderer.outputEncoding=THREE.sRGBEncoding;
renderer.toneMapping=THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure=1.12;
wadah.appendChild(renderer.domElement);
const scene=new THREE.Scene();
scene.background=new THREE.Color(0x241A12);
scene.fog=new THREE.FogExp2(0x8A6F52,0.0038);
const kamera=new THREE.PerspectiveCamera(50,W/H,0.1,900);

/* [3] CAHAYA — matahari rendah satu arah + isi dingin + hemisphere */
const matahari=new THREE.DirectionalLight(0xFFD9A0,3.8);
matahari.position.set(60,70,30);
matahari.castShadow=true;
matahari.shadow.mapSize.set(2048,2048);
matahari.shadow.camera.left=-120;matahari.shadow.camera.right=120;
matahari.shadow.camera.top=80;matahari.shadow.camera.bottom=-80;
matahari.shadow.camera.far=260;
scene.add(matahari);
const isi=new THREE.DirectionalLight(0x9FB8D8,0.7);
isi.position.set(-50,30,-40);
scene.add(isi);
scene.add(new THREE.HemisphereLight(0x8FA8C8,0x5E4330,0.4));

/* tekstur kanvas prosedural */
function texKanvas(w,h,gambar,rx,ry){
  const c=document.createElement('canvas');c.width=w;c.height=h;
  const g=c.getContext('2d');gambar(g,w,h);
  const t=new THREE.CanvasTexture(c);
  t.wrapS=t.wrapT=THREE.RepeatWrapping;t.repeat.set(rx||1,ry||1);
  return t;
}
function bercak(g,w,h,dasar,noda){
  g.fillStyle=dasar;g.fillRect(0,0,w,h);
  for(let i=0;i<2600;i++){
    g.fillStyle=noda[Math.floor(acak()*noda.length)];
    g.globalAlpha=0.05+acak()*0.16;
    const s=2+acak()*22;
    g.fillRect(acak()*w,acak()*h,s,s*(0.4+acak()*0.8));
  }
  g.globalAlpha=1;
}
const texTanah=texKanvas(512,512,function(g,w,h){
  bercak(g,w,h,'#8A6A48',['#6E5238','#A08055','#5E4330','#96754F']);
},48,48);
const texLiat=texKanvas(256,256,function(g,w,h){
  bercak(g,w,h,'#A5673F',['#8A4E2E','#B57E52','#7A4A30','#C08A5E']);
},1,1);
const texDinding=texKanvas(512,256,function(g,w,h){
  bercak(g,w,h,'#7A5C40',['#5E4330','#8A6A48','#6E5238']);
  g.strokeStyle='rgba(60,40,24,.5)';g.lineWidth=3;
  for(let y=0;y<h;y+=26){g.beginPath();g.moveTo(0,y);g.lineTo(w,y);g.stroke();}
},6,1);

/* [4] TANAH — lantai pit 230 x 62 m */
const tanah=new THREE.Mesh(new THREE.PlaneGeometry(900,900),
  new THREE.MeshStandardMaterial({map:texTanah,bumpMap:texTanah,bumpScale:0.06,roughness:0.95}));
tanah.rotation.x=-Math.PI/2;tanah.receiveShadow=true;scene.add(tanah);

/* dinding tanah padat antar-lorong: 12 dinding, 11 lorong */
const matDinding=new THREE.MeshStandardMaterial({map:texDinding,bumpMap:texDinding,bumpScale:0.04,roughness:0.95});
const dindingGeo=new THREE.BoxGeometry(200,3.2,1.0);
for(let k=0;k<12;k++){
  const d=new THREE.Mesh(dindingGeo,matDinding);
  d.position.set(0,1.6,-29.7+k*5.4);d.castShadow=true;d.receiveShadow=true;scene.add(d);
}

/* [5] PRAJURIT — 1 patung = 9 bagian, InstancedMesh per bagian */
const BAGIAN=[
  {geo:new THREE.CylinderGeometry(0.26,0.40,0.85,8), off:[0,0.55,0], mat:'liat'},
  {geo:new THREE.BoxGeometry(0.52,0.55,0.32), off:[0,1.18,0], mat:'liat'},
  {geo:new THREE.BoxGeometry(0.56,0.42,0.36), off:[0,1.12,0], mat:'gelap'},
  {geo:new THREE.BoxGeometry(0.11,0.60,0.11), off:[-0.33,1.15,0], mat:'liat'},
  {geo:new THREE.BoxGeometry(0.11,0.60,0.11), off:[0.33,1.15,0], mat:'liat'},
  {geo:(function(){const g=new THREE.SphereGeometry(0.145,12,10);g.scale(1,1.2,1);return g;})(), off:[0,1.62,0], mat:'kulit'},
  {geo:new THREE.CylinderGeometry(0.05,0.06,0.12,6), off:[0,1.80,0], mat:'gelap'},
  {geo:new THREE.BoxGeometry(0.13,0.35,0.13), off:[-0.12,0.18,0], mat:'gelap'},
  {geo:new THREE.BoxGeometry(0.13,0.35,0.13), off:[0.12,0.18,0], mat:'gelap'}
];
const matLiat=new THREE.MeshStandardMaterial({map:texLiat,bumpMap:texLiat,bumpScale:0.03,roughness:0.9});
const matGelap=new THREE.MeshStandardMaterial({map:texLiat,color:0x8A5A3C,roughness:0.92});
const matKulit=new THREE.MeshStandardMaterial({map:texLiat,color:0xC08A5E,roughness:0.85});

const rPrajurit=RNG(7101974);
const POS=[];
for(let k=0;k<11;k++){
  const zc=-27+k*5.4;
  for(let f=-1;f<=1;f+=2){
    for(let x=-96;x<=96;x+=2.4){
      if(rPrajurit()<0.06) continue; /* celah acak: ada yang hilang/rusak */
      POS.push({x:x+(rPrajurit()-0.5)*0.3, z:zc+f*1.1, ry:(rPrajurit()-0.5)*0.16, s:0.96+rPrajurit()*0.10, v:rPrajurit(), lutut:false});
    }
  }
}
/* pemanah berlutut di baris depan */
for(let k=0;k<11;k++){
  const zc=-27+k*5.4;
  [-1,1].forEach(function(f){
    POS.push({x:-98+(rPrajurit()-0.5)*1.5, z:zc+f*1.1, ry:(rPrajurit()-0.5)*0.2, s:0.96+rPrajurit()*0.08, v:rPrajurit(), lutut:true});
  });
}
const inst=[];
BAGIAN.forEach(function(b){
  const m=b.mat==='gelap'?matGelap:(b.mat==='kulit'?matKulit:matLiat);
  const im=new THREE.InstancedMesh(b.geo,m,POS.length);
  im.castShadow=true;im.receiveShadow=true;
  scene.add(im);inst.push(im);
});
const _m=new THREE.Matrix4(),_o=new THREE.Matrix4(),_p=new THREE.Vector3(),_q=new THREE.Quaternion(),_s=new THREE.Vector3(),_e=new THREE.Euler();
const _c=new THREE.Color();
POS.forEach(function(p,i){
  if(p.lutut){_e.set(0.14,p.ry,0);_s.set(p.s,p.s*0.72,p.s);}
  else{_e.set(0,p.ry,0);_s.set(p.s,p.s,p.s);}
  _q.setFromEuler(_e);
  _p.set(p.x,0,p.z);
  _m.compose(_p,_q,_s);
  BAGIAN.forEach(function(b,bi){
    _e.set(0,0,0);
    if(b.off[0]===-0.33)_e.set(0,0,0.12);
    if(b.off[0]===0.33)_e.set(0,0,-0.12);
    _o.compose(new THREE.Vector3(b.off[0],b.off[1],b.off[2]),new THREE.Quaternion().setFromEuler(_e),new THREE.Vector3(1,1,1));
    const mm=new THREE.Matrix4().multiplyMatrices(_m,_o);
    inst[bi].setMatrixAt(i,mm);
    const vari=0.9+p.v*0.2;
    _c.setRGB(vari,vari*0.96,vari*0.92);
    inst[bi].setColorAt(i,_c);
  });
});
inst.forEach(function(im){im.instanceMatrix.needsUpdate=true;if(im.instanceColor)im.instanceColor.needsUpdate=true;});

/* [6] KUDA & KERETA — sisi timur pit */
const matKuda=new THREE.MeshStandardMaterial({map:texLiat,color:0x9A6A45,roughness:0.9});
function kuda(x,z,ry){
  const g=new THREE.Group();
  const badan=new THREE.Mesh(new THREE.BoxGeometry(1.5,0.62,0.5),matKuda);
  badan.position.y=1.15;badan.castShadow=true;g.add(badan);
  const leher=new THREE.Mesh(new THREE.BoxGeometry(0.26,0.75,0.26),matKuda);
  leher.position.set(0.8,1.6,0);leher.rotation.z=-0.5;leher.castShadow=true;g.add(leher);
  const kepala=new THREE.Mesh(new THREE.BoxGeometry(0.5,0.22,0.22),matKuda);
  kepala.position.set(1.15,1.95,0);kepala.castShadow=true;g.add(kepala);
  [[0.55,0.18],[0.55,-0.18],[-0.55,0.18],[-0.55,-0.18]].forEach(function(p){
    const kaki=new THREE.Mesh(new THREE.BoxGeometry(0.12,0.95,0.12),matKuda);
    kaki.position.set(p[0],0.48,p[1]);kaki.castShadow=true;g.add(kaki);
  });
  const ekor=new THREE.Mesh(new THREE.BoxGeometry(0.1,0.7,0.1),matGelap);
  ekor.position.set(-0.8,0.9,0);ekor.rotation.z=0.25;g.add(ekor);
  g.position.set(x,0,z);g.rotation.y=ry;scene.add(g);
}
const rKuda=RNG(221);
for(let i=0;i<10;i++){kuda(58+(i%5)*3.2,-12+Math.floor(i/5)*8+(rKuda()-0.5),Math.PI/2+(rKuda()-0.5)*0.3);}
function kereta(x,z){
  const g=new THREE.Group();
  const bak=new THREE.Mesh(new THREE.BoxGeometry(1.7,0.14,1.15),matGelap);
  bak.position.y=0.85;bak.castShadow=true;g.add(bak);
  [-0.62,0.62].forEach(function(dz){
    const roda=new THREE.Mesh(new THREE.CylinderGeometry(0.55,0.55,0.09,18),matKuda);
    roda.rotation.x=Math.PI/2;roda.position.set(0,0.55,dz);roda.castShadow=true;g.add(roda);
  });
  const tiang=new THREE.Mesh(new THREE.CylinderGeometry(0.05,0.05,1.8,6),matGelap);
  tiang.rotation.z=Math.PI/2-0.25;tiang.position.set(1.2,0.8,0);g.add(tiang);
  g.position.set(x,0,z);g.rotation.y=Math.PI/2;scene.add(g);
}
kereta(66,-4);kereta(66,4);kereta(70,0);

/* pecahan + sumur penemuan 1974 */
const rPecah=RNG(1974);
const matPecah=new THREE.MeshStandardMaterial({map:texLiat,color:0xB08055,roughness:0.95});
for(let i=0;i<130;i++){
  const s=0.15+rPecah()*0.5;
  const p=new THREE.Mesh(new THREE.BoxGeometry(s,s*0.6,s*0.8),matPecah);
  p.position.set(-38+rPecah()*22,0.1,-14+rPecah()*10);
  p.rotation.set(rPecah()*0.6,rPecah()*6.28,rPecah()*0.6);
  p.castShadow=true;p.receiveShadow=true;scene.add(p);
}
const sumur=new THREE.Mesh(new THREE.CylinderGeometry(1.6,1.6,1.2,18,1,true),
  new THREE.MeshStandardMaterial({color:0x6E5238,roughness:1,side:THREE.DoubleSide}));
sumur.position.set(-30,0.6,-9);scene.add(sumur);

/* aula museum: atap, jendela cahaya, dinding, pintu ujung */
const matAtap=new THREE.MeshStandardMaterial({color:0x3A2E22,roughness:0.9});
const atap=new THREE.Mesh(new THREE.BoxGeometry(250,0.6,80),matAtap);
atap.position.set(0,15,0);scene.add(atap);
const matLangit=new THREE.MeshBasicMaterial({color:0xFFE2B0});
for(let i=0;i<5;i++){
  const j=new THREE.Mesh(new THREE.PlaneGeometry(30,10),matLangit);
  j.rotation.x=Math.PI/2;j.position.set(-80+i*40,14.6,0);scene.add(j);
}
const matAula=new THREE.MeshStandardMaterial({color:0x4A3826,roughness:1});
[-40,40].forEach(function(z){
  const w=new THREE.Mesh(new THREE.BoxGeometry(250,16,1.5),matAula);
  w.position.set(0,8,z);scene.add(w);
});
const dindingBarat=new THREE.Mesh(new THREE.BoxGeometry(2,16,80),matAula);
dindingBarat.position.set(-118,8,0);scene.add(dindingBarat);
const dindingTimur=new THREE.Mesh(new THREE.BoxGeometry(2,16,80),matAula);
dindingTimur.position.set(118,8,0);scene.add(dindingTimur);
const pintu=new THREE.Mesh(new THREE.PlaneGeometry(10,14),new THREE.MeshBasicMaterial({color:0xFFC27A}));
pintu.rotation.y=Math.PI/2;pintu.position.set(-116.8,7,0);scene.add(pintu);

/* balok atap kayu — 3 di tengah runtuh di adegan 7 */
const balok=[];
const matBalok=new THREE.MeshStandardMaterial({color:0x4A3220,roughness:0.9});
for(let i=0;i<8;i++){
  const b=new THREE.Mesh(new THREE.BoxGeometry(0.7,0.7,64),matBalok);
  b.position.set(-84+i*24,9,0);b.castShadow=true;scene.add(b);balok.push(b);
}

/* [7] ATMOSFER — berkas cahaya, gumpalan kabut, debu */
const texSinar=texKanvas(128,256,function(g,w,h){
  const gr=g.createLinearGradient(0,0,0,h);
  gr.addColorStop(0,'rgba(255,220,160,0.55)');gr.addColorStop(1,'rgba(255,220,160,0)');
  g.fillStyle=gr;g.fillRect(0,0,w,h);
},1,1);
const sinarMat=new THREE.MeshBasicMaterial({map:texSinar,transparent:true,opacity:0.35,blending:THREE.AdditiveBlending,depthWrite:false,side:THREE.DoubleSide});
for(let i=0;i<5;i++){
  const s=new THREE.Mesh(new THREE.PlaneGeometry(9,22),sinarMat);
  s.position.set(-80+i*40,6,0);s.rotation.z=0.35;s.rotation.y=0.3;
  scene.add(s);
}
const texKabut=texKanvas(256,128,function(g,w,h){
  const gr=g.createRadialGradient(w/2,h/2,10,w/2,h/2,w/2);
  gr.addColorStop(0,'rgba(220,200,170,0.5)');gr.addColorStop(1,'rgba(220,200,170,0)');
  g.fillStyle=gr;g.fillRect(0,0,w,h);
},1,1);
const kabuts=[];
for(let i=0;i<10;i++){
  const m=new THREE.Mesh(new THREE.PlaneGeometry(70,20),
    new THREE.MeshBasicMaterial({map:texKabut,transparent:true,opacity:0.14,depthWrite:false,side:THREE.DoubleSide}));
  m.position.set(-100+i*22,4+(i%3)*2,-20+(i%2)*28);
  scene.add(m);kabuts.push(m);
}
const rDebu=RNG(99);
const N_DEBU=900;
const debuPos=new Float32Array(N_DEBU*3);
const debuDasar=[];
for(let i=0;i<N_DEBU;i++){
  const x=-110+rDebu()*220, y=0.3+rDebu()*11, z=-30+rDebu()*60;
  debuPos[i*3]=x;debuPos[i*3+1]=y;debuPos[i*3+2]=z;
  debuDasar.push({x:x,y:y,z:z,f:0.2+rDebu()*0.8});
}
const debuGeo=new THREE.BufferGeometry();
debuGeo.setAttribute('position',new THREE.BufferAttribute(debuPos,3));
const debu=new THREE.Points(debuGeo,new THREE.PointsMaterial({color:0xE8C890,size:0.32,transparent:true,opacity:0.5,depthWrite:false}));
scene.add(debu);

/* [9] KAMERA — titik kunci [detik, posisi, sasaran] */
const KUNCI=[
 [0,   6,1.7,7,   -30,2.0,0],
 [3,   -8,2.2,5,  -45,2.0,-2],
 [7,   -34,3.2,12,-80,2.0,0],
 [10,  30,24,58, -30,2,0],
 [14,  92,32,66, -40,1,-4],
 [18,  -18,3.0,4,-32,1.2,-9],
 [22,  48,2.2,9,  -20,1.8,0],
 [26,  -30,2.6,7, -90,1.8,-2],
 [30,  -24,2.4,6, -52,1.7,0],
 [34,  6,2.2,5,   -18,1.6,1],
 [37,  74,3.4,12, 60,1.4,-2],
 [41,  48,4.5,16, 66,1.2,2],
 [44,  30,7,26,   -20,4,0],
 [48,  4,3.5,18,  -40,2.5,0],
 [52,  55,9,42,   -20,3,0],
 [56,  88,20,54,  -30,2,0],
 [60,  92,22,56,  -35,2,0]
];
function jalur(t){
  let i=0;
  while(i<KUNCI.length-2 && t>KUNCI[i+1][0]) i++;
  const A=KUNCI[i],B=KUNCI[i+1];
  const k=SS(A[0],B[0],t);
  return {p:[L3(A[1],B[1],k),L3(A[2],B[2],k),L3(A[3],B[3],k)],
          t:[L3(A[4],B[4],k),L3(A[5],B[5],k),L3(A[6],B[6],k)]};
}

/* [10] TEKS — label menempel titik 3D + subtitle per adegan */
const LABELS=[
 {a:8, b:14, x:-20,y:5,z:0, teks:"8.000 prajurit"},
 {a:15,b:21, x:-30,y:2.0,z:-9, teks:"1974 · ditemukan petani"},
 {a:23,b:29, x:0, y:4.5,z:0, teks:"230 meter · 11 lorong"},
 {a:31,b:36, x:-45,y:2.6,z:0, teks:"tak ada wajah yang sama"},
 {a:38,b:43, x:64,y:3.0,z:0, teks:"pemanah · kuda · kereta"}
];
const labelEls=LABELS.map(function(L){
  const d=document.createElement('div');
  d.className='lbl';
  d.innerHTML='<span class="titik"></span>'+L.teks;
  d.style.opacity='0';
  document.body.appendChild(d);
  return d;
});
const _v=new THREE.Vector3();
function proyek(x,y,z){
  _v.set(x,y,z).project(kamera);
  return [(_v.x*0.5+0.5)*W, (-_v.y*0.5+0.5)*H, _v.z];
}
const elJudul=document.getElementById('judul');
const elAkhir=document.getElementById('akhir');
const elSub=document.getElementById('sub');
const elGelap=document.getElementById('gelap');

/* [11] SCENE */
function gambar(t){
  t=CL(t,0,DUR);
  const j=jalur(t);
  kamera.position.set(
    j.p[0]+0.14*Math.sin(t*1.3)+0.07*Math.sin(t*2.9),
    j.p[1]+0.10*Math.sin(t*1.7+2.0),
    j.p[2]+0.12*Math.sin(t*1.1+4.0));
  kamera.lookAt(j.t[0],j.t[1],j.t[2]);
  const runtuh=SS(44,46.5,t)*(1-SS(50,53,t));
  matahari.intensity=3.8-2.4*runtuh+0.5*SS(52,56,t);
  matahari.color.setHSL(0.09,0.75,0.62+0.08*SS(52,56,t));
  sinarMat.opacity=0.35-0.2*runtuh+0.15*SS(52,56,t);
  balok.forEach(function(b,i){
    if(i<3||i>5){return;}
    const f=SS(44+i*0.5,48+i*0.5,t);
    b.rotation.x=f*0.85;
    b.position.y=9-f*6.0;
    b.position.z=f*3;
  });
  const pos=debuGeo.attributes.position.array;
  for(let i=0;i<N_DEBU;i++){
    const d=debuDasar[i];
    pos[i*3]=d.x+Math.sin(t*0.25+d.f*6.0)*1.2;
    pos[i*3+1]=d.y+Math.sin(t*0.2+d.f*9.0)*0.5;
    pos[i*3+2]=d.z+Math.cos(t*0.18+d.f*5.0)*1.0;
  }
  debuGeo.attributes.position.needsUpdate=true;
  debu.material.opacity=0.5+0.4*runtuh;
  kabuts.forEach(function(m,i){
    m.material.opacity=0.10+0.06*Math.sin(t*0.15+i*1.3);
  });
  const jOp=SS(0.6,1.4,t)*(1-SS(5.6,6.8,t));
  elJudul.style.opacity=jOp.toFixed(3);
  elJudul.style.letterSpacing=(0.16-0.09*SS(0.6,2.6,t)).toFixed(3)+'em';
  elAkhir.style.opacity=SS(56,57.5,t).toFixed(3);
  let ade=ADEGAN[0];
  for(let i=0;i<ADEGAN.length;i++){if(t>=ADEGAN[i].a&&t<ADEGAN[i].b)ade=ADEGAN[i];}
  if(t>=ADEGAN[7].b)ade=ADEGAN[7];
  if(elSub.textContent!==ade.vo)elSub.textContent=ade.vo;
  elSub.style.opacity=(SS(ade.a,ade.a+0.5,t)*(1-SS(ade.b-0.5,ade.b,t))).toFixed(3);
  LABELS.forEach(function(L,i){
    const el=labelEls[i];
    const op=SS(L.a,L.a+0.6,t)*(1-SS(L.b-0.6,L.b,t));
    if(op<=0.01){el.style.opacity='0';return;}
    const pr=proyek(L.x,L.y,L.z);
    if(pr[2]>1){el.style.opacity='0';return;}
    el.style.opacity=op.toFixed(3);
    el.style.left=(pr[0]/W*100).toFixed(2)+'%';
    el.style.top=(pr[1]/H*100).toFixed(2)+'%';
  });
  const gelap=(1-SS(0,0.8,t))+SS(49.5,51.5,t)*(1-SS(51.5,53.5,t))+SS(58.6,60,t)*0.92;
  elGelap.style.opacity=CL(gelap,0,1).toFixed(3);
  renderer.render(scene,kamera);
}
const SCENE={
  dur:DUR,
  frame:function(t){gambar(t);},
  audio:{vo:[],sfx:[],music:null},
  kata:[],
  sub:{y:function(){return {x:W/2,y:H*0.86};}}
};
</script>
```