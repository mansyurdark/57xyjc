## naskah.md
```
# Naskah — Ribuan Patung Tanah Liat Penjaga Makam Kaisar
| # | yang terlihat | kalimat VO | perkiraan detik |
| 1 | Kamera rendah di dalam lubang galian, barisan prajurit muncul dari kabut debu | Di bawah tanah Xi'an, ribuan prajurit tanah liat berdiri diam, menjaga kaisar selama lebih dari dua ribu tahun. | 7 |
| 2 | Kamera naik, seluruh lubang galian terlihat dan ribuan prajurit berbaris rapi | Inilah Tentara Terakota yang besar, pasukan penjaga makam Qin Shi Huang, kaisar pertama yang menyatukan seluruh Tiongkok kuno. | 8 |
| 3 | Kamera mendekat ke prajurit, penampang lapisan tanah tampak di dinding galian | Sang kaisar memerintahkan pasukan tanah liat yang megah ini dibangun, agar ia tetap berkuasa dan terlindungi setelah kematiannya. | 7 |
| 4 | Prajurit utama tampak dekat, wajah, zirah, dan tombak tanah liatnya terlihat jelas | Para perajin membentuk tubuh, kepala, dan tangan secara terpisah, lalu merakitnya satu demi satu dengan teliti dan hati-hati. | 8 |
| 5 | Wajah prajurit dari dekat, warna cat merah dan hijau tampak samar di zirahnya | Tidak ada dua wajah yang sama, dan dulu tubuh mereka dicat cerah, seperti prajurit sungguhan yang siap berperang. | 7 |
| 6 | Kereta perang dengan kuda dan kusir, di tengah barisan prajurit yang membentang | Jumlah mereka lebih dari delapan ribu prajurit, ditambah seratus tiga puluh kereta perang dan ratusan kuda tanah liat. | 8 |
| 7 | Sumur batu di ladang, dua petani berdiri di tepi lubang galian yang baru ditemukan | Pasukan terkubur dan terlupakan, sampai petani yang menggali sumur menemukannya pada tahun seribu sembilan ratus tujuh puluh empat. | 7 |
| 8 | Kamera naik tinggi, cahaya senja keemasan menyelimuti seluruh lubang galian dan bukit | Hingga hari ini mereka tetap berjaga di dalam tanah, menjadi saksi bisu kejayaan besar dan misteri Tiongkok kuno. | 8 |
```
## scene.html
```html
<!--@TITLE Terakota — Ribuan Patung Tanah Liat Penjaga Makam Kaisar-->
<!--@RASIO 9:16-->
<!--@HEAD-->
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600&family=Figtree:wght@800&display=swap">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
#stage{background:#14100c}
#gl{position:absolute;left:0;top:0;display:block}
.selubung{position:absolute;left:-140px;width:1360px;height:560px;pointer-events:none;z-index:5;opacity:0;
  background:radial-gradient(ellipse 50% 44% at 50% 50%,rgba(10,8,6,.62),rgba(10,8,6,0) 100%)}
.judul{position:absolute;left:0;width:100%;text-align:center;z-index:6;opacity:0;padding:0 70px;
  font:600 190px/1 'Cormorant Garamond',serif;color:#FFF4E2;letter-spacing:.08em;
  text-shadow:0 4px 4px rgba(6,9,15,.85),0 0 34px rgba(6,9,15,.7),0 0 90px rgba(255,180,110,.28)}
.judul small{display:block;margin-top:22px;font:600 44px/1.3 'Cormorant Garamond',serif;letter-spacing:.3em;color:#FFD9A6}
#gelap{position:absolute;inset:0;background:#04070c;opacity:0;pointer-events:none;z-index:9}
</style>
<!--@BODY-->
<div class="selubung" id="vJudul"></div>
<div class="selubung" id="vSub"></div>
<div class="judul" id="tJudul">TERAKOTA<small>RIBUAN PRAJURIT PENJAGA MAKAM KAISAR</small></div>
<div id="gelap"></div>
<!--@SCRIPT-->
/* =====================================================================================
   SEJARAH 3D SINEMATIK — "Tentara Terakota, Penjaga Makam Kaisar" (9:16, 60 dtk, tanpa audio)
   Dunia: senja di dataran Xi'an, lubang galian besar berisi ribuan prajurit tanah liat
   berbaris, kereta perang berkuda, tungku perajin, dan sumur tempat penemuan 1974.
   PETA BAGIAN: [0] NASKAH & WAKTU  [1] PALET & FONT  [2] RENDERER + PASCA  [3] KABUT & LANGIT
   [4] TANAH & LUBANG GALIAN  [5] OBJEK UTAMA (pasukan, prajurit utama, kereta, tungku, sumur)
   [6] ELEMEN BERULANG  [7] ATMOSFER  [8] PENAMPANG TANAH  [9] KAMERA  [10] TEKS  [11] SCENE
   Aturan: semua gerak dari t, acak pakai rng(benih).
   Fakta di layar: ditemukan 1974 oleh petani penggali sumur; lebih dari 8.000 prajurit;
   130 kereta perang; makam Qin Shi Huang, kaisar pertama Tiongkok (UNESCO 1987).
   ===================================================================================== */

/* ============ [0] NASKAH & WAKTU ============ */
/* KATA kosong dengan sengaja: timing kata diisi dari VO asli (mf.py kata) setelah suara
   direkam. Jangan mengarang timing kata. Semua momen di bawah memakai detik perkiraan naskah. */
const KATA = [];
const MOMEN = { judulMasuk: .45, judulKeluar: 6.5, tutup: 7.5, kaisar: 8, wajah: 30, jumlah: 37.5, kereta: 38.5, temu: 45, DUR: 60 };

/* ============ [1] PALET & FONT ============ */
const C = h => new THREE.Color(h).convertSRGBToLinear(), V3 = (x, y, z) => new THREE.Vector3(x, y, z), DEG = Math.PI / 180;
const PAL = {
  zenit: '#8DB4D6', tengah: '#C9A98A', cakrawala: '#F2A66B', matahari: '#FFC88A',
  kabut: '#C9B49A', kabutMatahari: '#FFD2A0',
  tanah: '#A9855E', tanahGelap: '#7A5A40', batu: '#D9C3A0', bayangan: '#5E4330',
  terakota: '#9A6B45', zirah: '#7A4A30', catMerah: '#A34A2E', catHijau: '#4E6B34', kayu: '#6B4A2A',
  sinarX: '#9FE8FF', teks: '#FFF4E2', aksen: '#F0B35A', label: '#FFD9A6' };
const FONT = { judul: 'Cormorant Garamond', sub: 'Figtree' };
const ARAH_MATAHARI = V3(-.6, .28, .7).normalize();
const R = rng(1974);
const tekstur = (c, ulang) => { const t = new THREE.CanvasTexture(c); t.encoding = THREE.sRGBEncoding; t.anisotropy = REN.capabilities.getMaxAnisotropy();
  if (ulang) { t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(...ulang); } return t; };

/* ============ [2] RENDERER + PASCA-PROSES ============
   Adegan dirender ke target HalfFloat (HDR linear) → bright-pass → blur bertingkat (bloom) → god-ray radial
   → komposit akhir: ACES + gamma + split-tone + tilt-shift + vinyet. Target 8-bit = kotak gelap/banding. */
const REN = new THREE.WebGLRenderer({antialias: false, preserveDrawingBuffer: true, powerPreference: 'high-performance'});
REN.setPixelRatio(1); REN.setSize(W, H); REN.domElement.id = 'gl'; $('#stage').prepend(REN.domElement);
REN.shadowMap.enabled = true; REN.shadowMap.type = THREE.PCFSoftShadowMap;
const HF = THREE.HalfFloatType, LF = THREE.LinearFilter;
const RT = new THREE.WebGLMultisampleRenderTarget(W, H, {type: HF, minFilter: LF, magFilter: LF}); RT.samples = 4;
const rtBaru = (w, h) => new THREE.WebGLRenderTarget(w | 0, h | 0, {type: HF, minFilter: LF, magFilter: LF, depthBuffer: false});
const R2 = rtBaru(W / 2, H / 2), B4a = rtBaru(W / 4, H / 4), B4b = rtBaru(W / 4, H / 4), B8a = rtBaru(W / 8, H / 8), B8b = rtBaru(W / 8, H / 8);
const RSIN = rtBaru(W / 4, H / 4), RRAY = rtBaru(W / 4, H / 4), RTS = rtBaru(W / 4, H / 4), RTSb = rtBaru(W / 4, H / 4);
const QS = new THREE.Scene(), QC = new THREE.OrthographicCamera(-1, 1, 1, -1, 0, 1), QM = new THREE.Mesh(new THREE.PlaneGeometry(2, 2)); QM.frustumCulled = false; QS.add(QM);
const VSQ = 'varying vec2 vUv;void main(){vUv=uv;gl_Position=vec4(position.xy,0.,1.);}';
const sq = (fs, u) => new THREE.ShaderMaterial({uniforms: u, vertexShader: VSQ, fragmentShader: fs, depthTest: false, depthWrite: false});
const lewat = (mat, tujuan) => { QM.material = mat; REN.setRenderTarget(tujuan); REN.render(QS, QC); };
const pSalin = sq('uniform sampler2D t;varying vec2 vUv;void main(){gl_FragColor=texture2D(t,vUv);}', {t: {value: null}});
const pTerang = sq('uniform sampler2D t;uniform float th;varying vec2 vUv;void main(){vec3 c=max(texture2D(t,vUv).rgb,0.);float l=max(c.r,max(c.g,c.b));gl_FragColor=vec4(c*max(l-th,0.)/max(l,1e-4),1.);}', {t: {value: null}, th: {value: 1}});
const pBlur = sq(`uniform sampler2D t;uniform vec2 d;varying vec2 vUv;void main(){vec3 c=texture2D(t,vUv).rgb*.227;
  c+=(texture2D(t,vUv+d*1.385).rgb+texture2D(t,vUv-d*1.385).rgb)*.316;c+=(texture2D(t,vUv+d*3.231).rgb+texture2D(t,vUv-d*3.231).rgb)*.0703;gl_FragColor=vec4(c,1.);}`, {t: {value: null}, d: {value: new THREE.Vector2()}});
const pSinar = sq(`uniform sampler2D t;uniform vec2 sp;varying vec2 vUv;void main(){vec2 d=(vUv-sp)*.9/48.;vec2 p=vUv;vec3 a=vec3(0.);float w=1.;
  for(int i=0;i<48;i++){p-=d;a+=texture2D(t,clamp(p,0.,1.)).rgb*w;w*=.958;}gl_FragColor=vec4(a/48.,1.);}`, {t: {value: null}, sp: {value: new THREE.Vector2()}});
const AKHIR = sq(`uniform sampler2D tS,tB1,tB2,tR,tT;uniform float ex,bl,ry,tilt,fok,sat,vig,hangat,gelap;varying vec2 vUv;
  vec3 aces(vec3 x){return clamp((x*(2.51*x+.03))/(x*(2.43*x+.59)+.14),0.,1.);}
  void main(){vec2 o=(vUv-.5)*vec2(.0013,.0008);
   vec3 c=vec3(texture2D(tS,vUv+o).r,texture2D(tS,vUv).g,texture2D(tS,vUv-o).b);
   c=mix(c,texture2D(tT,vUv).rgb,tilt*smoothstep(.14,.44,abs(vUv.y-fok)));
   c+=texture2D(tB1,vUv).rgb*bl*.6+texture2D(tB2,vUv).rgb*bl+texture2D(tR,vUv).rgb*ry;
   c=aces(max(c,0.)*ex);c=pow(c,vec3(1./2.2));
   float l=dot(c,vec3(.299,.587,.114));c=mix(vec3(l),c,sat);
   c*=mix(vec3(1.),vec3(1.05,1.,.92),hangat*l);c=mix(c,c*vec3(.9,1.01,1.07),(1.-l)*.4);
   vec2 d=vUv-.5;c*=mix(1.-vig,1.,smoothstep(.95,.28,length(d*vec2(1.,1.12))));
   gl_FragColor=vec4(clamp(c*(1.-gelap),0.,1.),1.);}`,
  {tS: {value: null}, tB1: {value: null}, tB2: {value: null}, tR: {value: null}, tT: {value: null}, ex: {value: 1}, bl: {value: .55}, ry: {value: 0},
   tilt: {value: .5}, fok: {value: .5}, sat: {value: 1.04}, vig: {value: .45}, hangat: {value: .5}, gelap: {value: 0}});
function blur2(a, b, s) { const w = a.width, h = a.height; pBlur.uniforms.t.value = a.texture; pBlur.uniforms.d.value.set(s / w, 0); lewat(pBlur, b); pBlur.uniforms.t.value = b.texture; pBlur.uniforms.d.value.set(0, s / h); lewat(pBlur, a); }

/* ============ [3] KABUT & LANGIT ============
   Kabut tinggi: makin rendah makin pekat, warnanya menghangat ke arah matahari. Dipasang dengan menambal
   chunk fog bawaan three.js, jadi SEMUA MeshStandardMaterial ikut. */
const UK = {uSun: {value: ARAH_MATAHARI}, uKw: {value: C(PAL.kabut)}, uKs: {value: C(PAL.kabutMatahari).multiplyScalar(.9)}, uKd: {value: .0013}, uKh: {value: 34}};
const GLSL_KABUT = `uniform vec3 uSun,uKw,uKs;uniform float uKd,uKh;
vec3 kabut(vec3 col,vec3 rel){float D=length(rel);vec3 dr=rel/max(D,1e-3);float hb=1./uKh;float kk=dr.y*hb*D;
 float hf=abs(kk)>1e-3?(1.-exp(-kk))/kk:1.;float a=uKd*exp(-max(cameraPosition.y,0.)*hb)*D*hf;
 float sg=pow(max(dot(dr,uSun),0.),6.);return mix(col,mix(uKw,uKs,sg),clamp(1.-exp(-a),0.,1.));}`;
THREE.ShaderChunk.fog_pars_vertex = '#ifdef USE_FOG\nvarying vec3 vRel;\n#endif';
THREE.ShaderChunk.fog_vertex = '#ifdef USE_FOG\nvRel=vec3(dot(viewMatrix[0].xyz,mvPosition.xyz),dot(viewMatrix[1].xyz,mvPosition.xyz),dot(viewMatrix[2].xyz,mvPosition.xyz));\n#endif';
THREE.ShaderChunk.fog_pars_fragment = '#ifdef USE_FOG\nvarying vec3 vRel;\n' + GLSL_KABUT + '\n#endif';
THREE.ShaderChunk.fog_fragment = '#ifdef USE_FOG\ngl_FragColor.rgb=kabut(gl_FragColor.rgb,vRel);\n#endif';
function kabutkan(m) { if (m.userData.kb || m.isShaderMaterial) return; m.userData.kb = 1; const lama = m.onBeforeCompile;
  m.onBeforeCompile = (sh, r) => { Object.assign(sh.uniforms, UK); if (lama) lama(sh, r); }; }

const S = new THREE.Scene(); S.fog = new THREE.FogExp2(0, 0);
const cam = new THREE.PerspectiveCamera(50, W / H, .5, 6000); S.add(cam);
const UL = {uZen: {value: C(PAL.zenit)}, uMid: {value: C(PAL.tengah)}, uHor: {value: C(PAL.cakrawala)}, uSunC: {value: C(PAL.matahari).multiplyScalar(2.2)}, uT: {value: 0}};
const GLSL_LANGIT = `uniform vec3 uZen,uMid,uHor,uSunC;
vec3 langit(vec3 d){float h=max(d.y,0.);float s=max(dot(d,uSun),0.);
 vec3 c=mix(uHor*mix(.75,1.2,pow(s,2.)),uMid,smoothstep(0.,.2,h));c=mix(c,uZen,smoothstep(.14,.7,h));
 return c+uSunC*(pow(s,4.)*.3+pow(s,36.)*.8);}`;
const GLSL_NOISE = `float h12(vec2 p){return fract(sin(dot(p,vec2(127.1,311.7)))*43758.5453);}
float n2(vec2 p){vec2 i=floor(p),f=fract(p);f=f*f*(3.-2.*f);return mix(mix(h12(i),h12(i+vec2(1,0)),f.x),mix(h12(i+vec2(0,1)),h12(i+vec2(1,1)),f.x),f.y);}
float fbm(vec2 p){float s=0.,a=.5;for(int i=0;i<5;i++){s+=a*n2(p);p=p*2.03+vec2(1.7,9.2);a*=.5;}return s;}`;
const langitM = new THREE.ShaderMaterial({side: THREE.BackSide, depthWrite: false, fog: false, uniforms: Object.assign({uSun: UK.uSun}, UL),
  vertexShader: 'varying vec3 vD;void main(){vD=position;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.);gl_Position.z=gl_Position.w*.99999;}',
  fragmentShader: `uniform vec3 uSun;uniform float uT;varying vec3 vD;${GLSL_LANGIT}${GLSL_NOISE}
  void main(){vec3 d=normalize(vD);vec3 c=langit(d);float s=max(dot(d,uSun),0.);
   c+=uSunC*smoothstep(.99935,.9996,s)*14.;
   if(d.y>0.){vec2 p=d.xz/(d.y+.09)*1.1+vec2(uT*.012,0.);
    float n=fbm(p*vec2(.7,2.4))*.7+fbm(p*vec2(2.2,6.)+3.)*.3;float m=smoothstep(.5,.78,n)*smoothstep(.0,.1,d.y)*(1.-smoothstep(.45,.85,d.y));
    vec3 cc=mix(uMid*.75,uHor*1.05+uSunC*.5*pow(s,3.),.35+.65*pow(s,1.5));c=mix(c,cc,m*.8);}
   else c=uHor*.55;
   gl_FragColor=vec4(c,1.);}`});
const kubah = new THREE.Mesh(new THREE.SphereGeometry(5000, 48, 24), langitM); kubah.frustumCulled = false; kubah.renderOrder = -10; S.add(kubah);

const matahari = new THREE.DirectionalLight(C(PAL.matahari), 4.2); matahari.castShadow = true;
matahari.shadow.mapSize.set(4096, 4096); matahari.shadow.bias = -.0003; matahari.shadow.normalBias = .04;
Object.assign(matahari.shadow.camera, {left: -120, right: 120, top: 120, bottom: -120, near: 1, far: 500});
matahari.shadow.camera.updateProjectionMatrix();
const isi = new THREE.DirectionalLight(C('#7F9CC8'), .8); isi.position.set(.7, .35, -.3);
S.add(matahari, matahari.target, isi, new THREE.HemisphereLight(C('#8FA6CC'), C('#2A2018'), .38));

/* ============ [4] TANAH & LUBANG GALIAN ============
   Topik darat: tanah dari 4 bidang di sekeliling lubang (bukan satu bidang utuh, supaya lubang
   benar-benar terbuka). Lubang galian: lantai di y=-5, dinding tanah, dan dinding sekat
   memanjang yang membagi koridor tempat prajurit berbaris. Satuan = meter. */
function buatTanah(dasar, bercak) { const c = kanvas(1024, 1024), x = c.getContext('2d'); x.fillStyle = dasar; x.fillRect(0, 0, 1024, 1024);
  for (let k = 0; k < 2600; k++) { const v = R(); x.fillStyle = `rgba(${120 + v * 80 | 0},${85 + v * 50 | 0},${45 + v * 30 | 0},${.05 + R() * .1})`;
    x.fillRect(R() * 1024, R() * 1024, 4 + R() * 40, 3 + R() * 20); }
  for (let k = 0; k < 300; k++) { x.fillStyle = `rgba(40,25,12,${.05 + R() * .08})`; x.fillRect(R() * 1024, R() * 1024, 2 + R() * 60, 1 + R() * 2); }
  return c; }
const texTanah = tekstur(buatTanah(PAL.tanah), [60, 60]);
const texLantai = tekstur(buatTanah(PAL.tanahGelap), [24, 8]);
const mTanah = new THREE.MeshStandardMaterial({map: texTanah, bumpMap: texTanah, bumpScale: .05, roughness: .95});
const mLantai = new THREE.MeshStandardMaterial({map: texLantai, bumpMap: texLantai, bumpScale: .05, roughness: .95});
const mDindingTanah = new THREE.MeshStandardMaterial({color: C('#8A6B4A'), roughness: 1});
const mSekat = new THREE.MeshStandardMaterial({color: C('#9A7A55'), roughness: 1});
function bidangTanah(w, d, x, z) { const m = new THREE.Mesh(new THREE.PlaneGeometry(w, d), mTanah);
  m.rotation.x = -Math.PI / 2; m.position.set(x, 0, z); m.receiveShadow = true; S.add(m); return m; }
bidangTanah(4000, 1970, 0, 1015); bidangTanah(4000, 1970, 0, -1015);
bidangTanah(1900, 60, 1050, 0); bidangTanah(1900, 60, -1050, 0);
const lantai = new THREE.Mesh(new THREE.PlaneGeometry(200, 60), mLantai);
lantai.rotation.x = -Math.PI / 2; lantai.position.set(0, -5, 0); lantai.receiveShadow = true; S.add(lantai);
function dindingPit(w, h, d, x, y, z) { const m = new THREE.Mesh(new THREE.BoxGeometry(w, h, d), mDindingTanah);
  m.position.set(x, y, z); m.castShadow = m.receiveShadow = true; S.add(m); return m; }
dindingPit(202, 5, 1.5, 0, -2.5, 30); dindingPit(202, 5, 1.5, 0, -2.5, -30);
dindingPit(1.5, 5, 62, 100, -2.5, 0); dindingPit(1.5, 5, 62, -100, -2.5, 0);
for (let i = 0; i < 10; i++) dindingPit(196, 1.4, 1.6, 0, -4.3, -27 + i * 6);
const mTutup = new THREE.MeshStandardMaterial({map: texTanah, roughness: 1, transparent: true});
const TUTUP = new THREE.Mesh(new THREE.BoxGeometry(200, .5, 60), mTutup);
TUTUP.position.set(0, .15, 0); TUTUP.receiveShadow = true; S.add(TUTUP);

/* ============ [5] OBJEK UTAMA — PASUKAN TERAKOTA ============
   Satu prajurit digabung dari bagian berwarna (jubah, zirah, kepala, sanggul, lengan, tombak)
   lalu diulang dengan InstancedMesh: 16 baris × 97 kolom = 1.552 prajurit di koridor galian.
   Prajurit utama dibuat terpisah dengan cat merah-hijau yang masih samar. */
function gabung(daftar) { let n = 0; const bag = daftar.map(([g, m4, w]) => { g = (g.index ? g.toNonIndexed() : g.clone()).applyMatrix4(m4); if (!g.attributes.normal) g.computeVertexNormals(); n += g.attributes.position.count; return [g, C(w)]; });
  const P = new Float32Array(n * 3), N = new Float32Array(n * 3), K = new Float32Array(n * 3); let o = 0;
  bag.forEach(([g, c]) => { const k = g.attributes.position.count; P.set(g.attributes.position.array, o * 3); N.set(g.attributes.normal.array, o * 3); for (let i = 0; i < k; i++) K.set([c.r, c.g, c.b], (o + i) * 3); o += k; });
  const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.BufferAttribute(P, 3)); g.setAttribute('normal', new THREE.BufferAttribute(N, 3)); g.setAttribute('color', new THREE.BufferAttribute(K, 3)); return g; }
const M4 = () => new THREE.Matrix4();
const tr = (x, y, z) => M4().makeTranslation(x, y, z);
const putarZ = (a, x, y, z) => M4().makeTranslation(x, y, z).multiply(M4().makeRotationZ(a));
const prajuritG = gabung([
  [new THREE.CylinderGeometry(.3, .46, 1.05, 8), tr(0, .55, 0), '#9A6B45'],
  [new THREE.BoxGeometry(.58, .55, .32), tr(0, 1.28, 0), '#7A4A30'],
  [new THREE.BoxGeometry(.6, .08, .34), tr(0, 1.0, 0), '#5E3A28'],
  [new THREE.SphereGeometry(.155, 10, 8), tr(0, 1.66, 0), '#B98A5E'],
  [new THREE.CylinderGeometry(.05, .07, .12, 6), tr(0, 1.84, 0), '#3A2A1E'],
  [new THREE.CylinderGeometry(.05, .06, .55, 6), putarZ(.3, -.36, 1.25, 0), '#B98A5E'],
  [new THREE.CylinderGeometry(.05, .06, .55, 6), putarZ(-.3, .36, 1.25, 0), '#B98A5E'],
  [new THREE.CylinderGeometry(.025, .025, 2.1, 6), putarZ(-.12, .48, 1.35, .05), '#6B4A2A'],
  [new THREE.ConeGeometry(.05, .18, 6), tr(.52, 2.42, .05), '#8C7A5A']]);
const N_PRAJURIT = 1552;
const pasukan = new THREE.InstancedMesh(prajuritG, new THREE.MeshStandardMaterial({vertexColors: true, roughness: .9}), N_PRAJURIT);
pasukan.castShadow = pasukan.receiveShadow = true; S.add(pasukan);
{ const o = new THREE.Object3D(); let idx = 0;
  for (let zi = 0; zi < 16; zi++) for (let xi = 0; xi < 97; xi++) {
    o.position.set(-96 + xi * 2 + (zi % 2) * .5, -5, -24 + zi * 3.2);
    o.rotation.set(0, (R() - .5) * .1, 0); o.scale.setScalar(.97 + R() * .06); o.updateMatrix(); pasukan.setMatrixAt(idx++, o.matrix); } }
const bayang = o => { o.traverse(m => { if (m.isMesh) m.castShadow = m.receiveShadow = true; }); return o; };
const tambah = (geo, mat, x, y, z, par) => { const m = new THREE.Mesh(geo, mat); m.position.set(x, y, z); m.castShadow = m.receiveShadow = true; par.add(m); return m; };
/* prajurit utama: cat asli masih samar — jubah merah, zirah hijau, perisai bundar */
const HERO = new THREE.Group(); HERO.position.set(10, -5, 8); HERO.rotation.y = -.6; S.add(HERO);
{ const mJubah = new THREE.MeshStandardMaterial({color: C(PAL.catMerah), roughness: .85});
  const mZirah = new THREE.MeshStandardMaterial({color: C(PAL.catHijau), roughness: .8});
  const mKulit = new THREE.MeshStandardMaterial({color: C('#B98A5E'), roughness: .9});
  const mKayu = new THREE.MeshStandardMaterial({color: C(PAL.kayu), roughness: .8});
  tambah(new THREE.CylinderGeometry(.34, .5, 1.05, 10), mJubah, 0, .55, 0, HERO);
  tambah(new THREE.BoxGeometry(.62, .55, .34), mZirah, 0, 1.3, 0, HERO);
  tambah(new THREE.BoxGeometry(.2, .12, .36), mZirah, -.38, 1.56, 0, HERO);
  tambah(new THREE.BoxGeometry(.2, .12, .36), mZirah, .38, 1.56, 0, HERO);
  tambah(new THREE.BoxGeometry(.64, .09, .36), mKayu, 0, 1.02, 0, HERO);
  tambah(new THREE.SphereGeometry(.16, 12, 10), mKulit, 0, 1.68, 0, HERO);
  tambah(new THREE.CylinderGeometry(.05, .07, .12, 6), new THREE.MeshStandardMaterial({color: C('#3A2A1E')}), 0, 1.86, 0, HERO);
  const lK = tambah(new THREE.CylinderGeometry(.05, .06, .55, 6), mKulit, -.36, 1.25, 0, HERO); lK.rotation.z = .3;
  const lN = tambah(new THREE.CylinderGeometry(.05, .06, .55, 6), mKulit, .36, 1.25, 0, HERO); lN.rotation.z = -.3;
  const tombak = tambah(new THREE.CylinderGeometry(.03, .03, 2.2, 6), mKayu, .5, 1.4, .05, HERO); tombak.rotation.z = -.1;
  tambah(new THREE.ConeGeometry(.05, .18, 6), new THREE.MeshStandardMaterial({color: C('#8C7A5A'), roughness: .4}), .54, 2.5, .05, HERO);
  const perisai = tambah(new THREE.CylinderGeometry(.42, .42, .06, 16), mZirah, -.5, 1.25, .12, HERO); perisai.rotation.x = Math.PI / 2; }
/* kereta perang: kereta kayu, dua roda, dua kuda, dan kusir */
const KERETA = new THREE.Group(); KERETA.position.set(-45, -5, 0); KERETA.rotation.y = .4; S.add(KERETA);
{ const mKayu = new THREE.MeshStandardMaterial({color: C(PAL.kayu), roughness: .8});
  const mKuda = new THREE.MeshStandardMaterial({color: C('#8A6B4A'), roughness: .9});
  const mKulit = new THREE.MeshStandardMaterial({color: C('#B98A5E'), roughness: .9});
  tambah(new THREE.BoxGeometry(2.4, 1.1, 1.5), mKayu, 0, 1.0, 0, KERETA);
  tambah(new THREE.BoxGeometry(2.4, .45, 1.5), mKayu, 0, 1.75, -.6, KERETA);
  const as = tambah(new THREE.CylinderGeometry(.12, .12, 2.6, 8), mKayu, 0, .75, 0, KERETA); as.rotation.x = Math.PI / 2;
  for (const sz of [-1, 1]) { const roda = tambah(new THREE.CylinderGeometry(.75, .75, .14, 18), mKayu, 0, .75, sz * 1.35, KERETA); roda.rotation.x = Math.PI / 2; }
  const tiang = tambah(new THREE.BoxGeometry(2.6, .12, .12), mKayu, 2.2, 1.0, 0, KERETA); tiang.rotation.z = -.15;
  const kuda = z => { const g = new THREE.Group(); g.position.set(3.6, 0, z); KERETA.add(g);
    tambah(new THREE.BoxGeometry(1.7, .75, .55), mKuda, 0, 1.15, 0, g);
    const leher = tambah(new THREE.CylinderGeometry(.2, .26, .8, 8), mKuda, .75, 1.6, 0, g); leher.rotation.z = -.6;
    tambah(new THREE.BoxGeometry(.55, .3, .28), mKuda, 1.1, 1.95, 0, g);
    for (const [kx, kz] of [[-.6, -.18], [.6, -.18], [-.6, .18], [.6, .18]]) tambah(new THREE.CylinderGeometry(.07, .07, 1.0, 6), mKuda, kx, .5, kz, g);
    const ekor = tambah(new THREE.BoxGeometry(.08, .7, .08), mKuda, -.9, 1.0, 0, g); ekor.rotation.z = .3; return g; };
  kuda(-.7); kuda(.7);
  tambah(new THREE.CylinderGeometry(.28, .4, .9, 8), new THREE.MeshStandardMaterial({color: C(PAL.terakota)}), 0, 2.0, 0, KERETA);
  tambah(new THREE.SphereGeometry(.16, 10, 8), mKulit, 0, 2.6, 0, KERETA); }
/* tungku dan meja kerja perajin di tepi galian */
const BENGKEL = new THREE.Group(); BENGKEL.position.set(60, 0, 32); S.add(BENGKEL);
{ const mTungku = new THREE.MeshStandardMaterial({color: C('#7A5A40'), roughness: 1});
  const mTanahLi = new THREE.MeshStandardMaterial({color: C(PAL.tanah), roughness: .95});
  const mKayu = new THREE.MeshStandardMaterial({color: C(PAL.kayu), roughness: .8});
  tambah(new THREE.SphereGeometry(2.2, 14, 8, 0, Math.PI * 2, 0, Math.PI / 2), mTungku, 0, 0, 0, BENGKEL);
  for (const [px, pz, s] of [[-4, -3, 1.2], [-2.5, -4, .9], [-4.5, -1, .7]]) { const t = tambah(new THREE.SphereGeometry(s, 10, 8), mTanahLi, px, s * .5, pz, BENGKEL); t.scale.y = .6; }
  tambah(new THREE.BoxGeometry(4, .25, 2), mKayu, 5, .9, 2, BENGKEL);
  for (const [lx, lz] of [[3.2, 1.2], [6.8, 1.2], [3.2, 2.8], [6.8, 2.8]]) tambah(new THREE.BoxGeometry(.25, .9, .25), mKayu, lx, .45, lz, BENGKEL);
  tambah(new THREE.CylinderGeometry(.3, .42, .9, 8), mTanahLi, 5, 1.5, 2, BENGKEL);
  tambah(new THREE.SphereGeometry(.16, 10, 8), mTanahLi, 4.2, 1.2, 2, BENGKEL); }
/* sumur penemuan 1974: cincin batu, air gelap, dua petani bersiluet */
const SUMUR = new THREE.Group(); SUMUR.position.set(-70, 0, 35); S.add(SUMUR);
{ const mBatu = new THREE.MeshStandardMaterial({color: C('#8A8578'), roughness: 1});
  const mAir = new THREE.MeshStandardMaterial({color: C('#16242A'), roughness: .3});
  const mPetani = new THREE.MeshStandardMaterial({color: C('#3A2E26'), roughness: 1});
  const cincin = tambah(new THREE.TorusGeometry(1.15, .28, 10, 18), mBatu, 0, .55, 0, SUMUR); cincin.rotation.x = Math.PI / 2;
  const air = tambah(new THREE.CircleGeometry(1.05, 20), mAir, 0, .35, 0, SUMUR); air.rotation.x = -Math.PI / 2;
  const petani = (x, z, miring) => { const g = new THREE.Group(); g.position.set(x, 0, z); g.rotation.z = miring; SUMUR.add(g);
    tambah(new THREE.CylinderGeometry(.24, .3, 1.1, 8), mPetani, 0, .55, 0, g);
    tambah(new THREE.SphereGeometry(.17, 10, 8), mPetani, 0, 1.3, 0, g); return g; };
  petani(2.2, -1.5, .25); petani(-2.5, 2, 0); }

/* ============ [6] ELEMEN BERULANG ============ */
const cemaraG = gabung([
  [new THREE.CylinderGeometry(.18, .24, 1.2, 8), tr(0, .6, 0), '#5E4330'],
  [new THREE.ConeGeometry(1.1, 4.5, 8), tr(0, 3.2, 0), '#4E6B34'],
  [new THREE.ConeGeometry(.8, 3, 8), tr(0, 5.2, 0), '#557A3E']]);
const pohon = new THREE.InstancedMesh(cemaraG, new THREE.MeshStandardMaterial({vertexColors: true, roughness: 1}), 90);
pohon.castShadow = true; S.add(pohon);
{ const o = new THREE.Object3D(); let n = 0;
  while (n < 90) { const a = R() * Math.PI * 2, r = 150 + R() * 320, x = Math.cos(a) * r, z = Math.sin(a) * r;
    if (Math.abs(x) < 130 && Math.abs(z) < 60) continue;
    o.position.set(x, 0, z); o.rotation.y = R() * 6; o.scale.setScalar(1.6 + R() * 1.6); o.updateMatrix(); pohon.setMatrixAt(n++, o.matrix); } }
{ const mBukit = new THREE.MeshStandardMaterial({color: C('#5E6B52'), roughness: 1, flatShading: true});
  [[-1500, -2300, 520, 150], [-700, -2600, 380, 110], [-2300, -1500, 600, 190], [-200, -2900, 300, 80]].forEach(([x, z, r, h]) => {
    const g = new THREE.ConeGeometry(r, h, 18, 4), p = g.attributes.position;
    for (let i = 0; i < p.count; i++) p.setY(i, p.getY(i) + Math.sin(p.getX(i) * .02) * h * .12 * (p.getY(i) < h / 2 ? 1 : 0));
    g.computeVertexNormals(); const m = new THREE.Mesh(g, mBukit); m.position.set(x, h / 2 - 8, z); m.scale.z = .5; S.add(m); }); }
const burungG = new THREE.BufferGeometry().setAttribute('position', new THREE.Float32BufferAttribute([0, 0, 0, -1.4, .5, -.25, -.1, 0, .35, 0, 0, 0, 1.4, .5, -.25, .1, 0, .35], 3)); burungG.computeVertexNormals();
const burung = new THREE.InstancedMesh(burungG, new THREE.MeshBasicMaterial({color: C('#1c1a1e'), side: THREE.DoubleSide}), 12); S.add(burung);
const ND = 500, debuG = new THREE.BufferGeometry(), debuP = new Float32Array(ND * 3), debuS = Array.from({length: ND}, () => [R(), R(), R()]);
debuG.setAttribute('position', new THREE.BufferAttribute(debuP, 3));
const titikLembut = (() => { const c = kanvas(64, 64), x = c.getContext('2d'), g = x.createRadialGradient(32, 32, 0, 32, 32, 32); g.addColorStop(0, 'rgba(255,255,255,1)'); g.addColorStop(1, 'rgba(255,255,255,0)'); x.fillStyle = g; x.fillRect(0, 0, 64, 64); return new THREE.CanvasTexture(c); })();
const debu = new THREE.Points(debuG, new THREE.PointsMaterial({color: C('#E8D9B8'), size: .35, map: titikLembut, transparent: true, opacity: .35, depthWrite: false})); debu.frustumCulled = false; S.add(debu);

/* ============ [7] ATMOSFER — KABUT BERGULUNG ============ */
const asapTex = (() => { const n = 256, c = kanvas(n, n), x = c.getContext('2d'), d = x.createImageData(n, n), r = rng(77);
  const g = Array.from({length: 4}, (_, o) => { const s = 4 << o; return {s, v: Array.from({length: (s + 1) * (s + 1)}, r)}; });
  for (let j = 0; j < n; j++) for (let i = 0; i < n; i++) { let v = 0, a = .5; g.forEach(({s, v: L}) => { const fx = i / n * s, fy = j / n * s, ix = fx | 0, iy = fy | 0, tx = fx - ix, ty = fy - iy;
      const at = (a2, b2) => L[(b2 % (s + 1)) * (s + 1) + a2 % (s + 1)]; v += a * lerp(lerp(at(ix, iy), at(ix + 1, iy), tx), lerp(at(ix, iy + 1), at(ix + 1, iy + 1), tx), ty); a *= .5; });
    const rr = Math.hypot(i / n - .5, j / n - .5) * 2, k = (j * n + i) * 4; d.data[k] = d.data[k + 1] = d.data[k + 2] = 255; d.data[k + 3] = 255 * clamp((v - .28) * 2.6) * clamp(1 - rr * rr); }
  x.putImageData(d, 0, 0); return new THREE.CanvasTexture(c); })();
const NKB = 60, kbG = new THREE.InstancedBufferGeometry(), kbQ = new THREE.PlaneGeometry(1, 1);
kbG.index = kbQ.index; kbG.setAttribute('position', kbQ.attributes.position); kbG.setAttribute('uv', kbQ.attributes.uv);
const kbA = new Float32Array(NKB * 4), kbB = new Float32Array(NKB * 4);
for (let i = 0; i < NKB; i++) { let x, z, y, s; const lapis = i < 15 ? 0 : i < 40 ? 1 : 2;
  if (lapis === 0) { x = -120 + R() * 240; z = -80 + R() * 160; s = 22 + R() * 26; }
  else if (lapis === 1) { const d = 120 + R() * 300, w = (R() - .5) * d; x = -.57 * d + .82 * w; z = -.82 * d - .57 * w; s = 40 + R() * 60; }
  else { const d = 420 + R() * 700, w = (R() - .5) * d; x = -.57 * d + .82 * w; z = -.82 * d - .57 * w; s = 120 + R() * 160; }
  y = s * (lapis === 0 ? .12 + R() * .1 : .04 + R() * .06); kbA.set([x, y, z, s], i * 4);
  kbB.set([R() * 6.28, (R() - .5) * .25, 1.2 + R() * 2.5, (lapis === 0 ? .32 : lapis === 1 ? .42 : .6) * (.6 + R() * .5)], i * 4); }
kbG.setAttribute('aP', new THREE.InstancedBufferAttribute(kbA, 4)); kbG.setAttribute('aB', new THREE.InstancedBufferAttribute(kbB, 4)); kbG.instanceCount = NKB;
const kabutM = new THREE.ShaderMaterial({transparent: true, depthWrite: false, uniforms: Object.assign({tA: {value: asapTex}}, UK, UL),
  vertexShader: `attribute vec4 aP,aB;uniform float uT;varying vec2 vUv;varying vec3 vRel;varying float vA,vY;
   void main(){vec3 c=aP.xyz+vec3(uT*aB.z,0.,uT*aB.z*.3);float r=aB.x+uT*aB.y;vec2 q=mat2(cos(r),-sin(r),sin(r),cos(r))*(uv-.5)+.5;vUv=q;
    vec4 mv=viewMatrix*vec4(c,1.);vec2 o=position.xy*aP.w*vec2(2.1,.55);mv.xy+=o;
    vRel=vec3(dot(viewMatrix[0].xyz,mv.xyz),dot(viewMatrix[1].xyz,mv.xyz),dot(viewMatrix[2].xyz,mv.xyz));vY=c.y+o.y;vA=aB.w;gl_Position=projectionMatrix*mv;}`,
  fragmentShader: `uniform sampler2D tA;varying vec2 vUv;varying vec3 vRel;varying float vA,vY;${GLSL_KABUT}
   void main(){float a=texture2D(tA,vUv).a*vA*smoothstep(0.,7.,vY)*smoothstep(5.,16.,length(vRel));vec3 d=normalize(vRel);
    vec3 col=mix(uKw*1.05,uKs*1.35,pow(max(dot(d,uSun),0.),3.));gl_FragColor=vec4(kabut(col,vRel*.6),a);}`});
const kabutMesh = new THREE.Mesh(kbG, kabutM); kabutMesh.frustumCulled = false; kabutMesh.renderOrder = 5; S.add(kabutMesh);

/* ============ [8] PENAMPANG TANAH ============
   Dinding potongan lapisan tanah di ujung timur galian: muncul saat adegan sejarah,
   lalu memudar. Menunjukkan pasukan itu terkubur berlapis-lapis di bawah tanah. */
const texStrata = (() => { const c = kanvas(256, 256), x = c.getContext('2d');
  const lapis = ['#6B4A30', '#8A6B4A', '#A9855E', '#5E4330', '#C9A98A'];
  lapis.forEach((w, i) => { x.fillStyle = w; x.fillRect(0, i * 51.2, 256, 51.2);
    for (let k = 0; k < 120; k++) { x.fillStyle = `rgba(30,18,8,${R() * .15})`; x.fillRect(R() * 256, i * 51.2 + R() * 51, 2 + R() * 20, 1 + R() * 2); } });
  return tekstur(c); })();
const mStrata = new THREE.MeshStandardMaterial({map: texStrata, roughness: 1, transparent: true, opacity: 0});
const STRATA = new THREE.Mesh(new THREE.BoxGeometry(.8, 5, 24), mStrata);
STRATA.position.set(100.6, -2.5, 0); STRATA.visible = false; S.add(STRATA);

/* ============ [9] KAMERA ============
   Titik kunci [detik, posisi, sasaran]. Hook rendah di dalam galian di antara prajurit →
   crane naik memperlihatkan lubang UTUH → mendekat ke prajurit utama → kereta → sumur
   penemuan → crane penutup di cahaya senja. Selalu bergerak. */
const KUNCI = [[0, [18, -3.5, 26], [0, -4, 0]], [7.5, [60, 18, 55], [0, -4, 0]], [15, [40, 6, 38], [-20, -3, 0]],
  [22.5, [16, -1, 14], [10, -3.5, 8]], [30, [24, 2, 18], [10, -3, 8]], [37.5, [70, 10, 40], [-40, -4, 0]],
  [45, [-30, 8, 45], [-70, 1, 35]], [52.5, [90, 35, 80], [0, -4, 0]], [60, [95, 38, 85], [0, -4, 0]]];
function catmull(a, b, c, d, k) { return b.map((_, i) => .5 * (2 * b[i] + (c[i] - a[i]) * k + (2 * a[i] - 5 * b[i] + 4 * c[i] - d[i]) * k * k + (3 * b[i] - a[i] - 3 * c[i] + d[i]) * k * k * k)); }
function jalur(t, idx) { const n = KUNCI.length; let i = 0; while (i < n - 2 && t > KUNCI[i + 1][0]) i++;
  const k = E.s(clamp((t - KUNCI[i][0]) / (KUNCI[i + 1][0] - KUNCI[i][0]))), g = j => KUNCI[clamp(j, 0, n - 1)][idx];
  return catmull(g(i - 1), g(i), g(i + 1), g(i + 2), k); }
function kamera(t) { const p = jalur(t, 1), s = jalur(t, 2);
  cam.position.set(p[0] + nz(t * .5, 1) * .25, p[1] + nz(t * .6, 2) * .18, p[2] + nz(t * .5, 3) * .25);
  cam.lookAt(s[0], s[1], s[2]); cam.updateMatrixWorld(); }

/* ============ [10] TEKS ============ */
const proyeksi = (x, y, z) => { const v = V3(x, y, z).project(cam); return [(v.x * .5 + .5) * W, (-v.y * .5 + .5) * H, v.z < 1]; };
const proyeksiDunia = (x, y, z) => { const v = V3(x, y, z).project(cam); return [(v.x * .5 + .5) * W, (-v.y * .5 + .5) * H]; };
const L_KAISAR = label({dx: -150, dy: -190, teks: 'makam Qin Shi Huang', warna: PAL.label, font: `'${FONT.judul}'`, ukuran: 58, tebal: 600});
const L_JUMLAH = label({dx: -150, dy: -190, teks: 'lebih dari 8.000 prajurit', warna: PAL.label, font: `'${FONT.judul}'`, ukuran: 58, tebal: 600});
const L_KERETA = label({dx: 160, dy: -230, teks: '130 kereta perang', warna: PAL.aksen, font: `'${FONT.judul}'`, ukuran: 58, tebal: 600});
const L_TAHUN = label({dx: 160, dy: -200, teks: '1974', warna: PAL.label, font: `'${FONT.judul}'`, ukuran: 64, tebal: 600});
let subY = H * .7;

/* ============ [11] SCENE ============ */
const _o = new THREE.Object3D();
function gambar(t) {
  UL.uT.value = t;
  HERO.rotation.y = -.6 + .05 * Math.sin(t * .5);
  KERETA.position.y = -5 + .03 * Math.sin(t * 2);
  for (let i = 0; i < 12; i++) { const a = t * (.22 + hash(i) * .12) + i * .45, r = 22 + hash(i + 9) * 26;
    _o.position.set(4 + Math.cos(a) * r, 44 + hash(i + 3) * 18 + Math.sin(t + i) * 1.5, Math.sin(a) * r * .7 - 6); _o.rotation.set(0, -a, Math.sin(t * 2 + i) * .2);
    _o.scale.set(1.3, Math.sin(t * 9 + i * 1.7) * 1.2, 1.3); _o.updateMatrix(); burung.setMatrixAt(i, _o.matrix); } burung.instanceMatrix.needsUpdate = true;
  for (let i = 0; i < ND; i++) { const [a, b, c] = debuS[i], f = (t * .04 + a) % 1;
    debuP[i * 3] = -95 + f * 190; debuP[i * 3 + 1] = -5 + b * 6 + Math.sin(t + i) * .3; debuP[i * 3 + 2] = -28 + c * 56; }
  debuG.attributes.position.needsUpdate = true;
  const kxT = 1 - sstep(MOMEN.tutup, MOMEN.tutup + 1.5, t);
  TUTUP.visible = kxT > .01; mTutup.opacity = kxT;
  const kxS = sstep(15, 16, t) * (1 - sstep(22, 22.8, t));
  STRATA.visible = kxS > .01; mStrata.opacity = kxS;
  kamera(t);
  matahari.target.position.set(0, -2, 0); matahari.position.copy(ARAH_MATAHARI).multiplyScalar(200).add(matahari.target.position);
  REN.setRenderTarget(RT); REN.render(S, cam);
  pSalin.uniforms.t.value = RT.texture; lewat(pSalin, R2);
  pTerang.uniforms.t.value = R2.texture; pTerang.uniforms.th.value = 1.0; lewat(pTerang, B4a); blur2(B4a, B4b, 1.2); blur2(B4a, B4b, 2.4);
  pSalin.uniforms.t.value = B4a.texture; lewat(pSalin, B8a); blur2(B8a, B8b, 1.6); blur2(B8a, B8b, 3.2);
  const [sx, sy] = proyeksiDunia(...ARAH_MATAHARI.clone().multiplyScalar(4000).add(cam.position).toArray()), arahK = V3(); cam.getWorldDirection(arahK);
  const ry = .55 * sstep(.15, .6, arahK.dot(ARAH_MATAHARI));
  if (ry > 0) { pTerang.uniforms.t.value = R2.texture; pTerang.uniforms.th.value = .55; lewat(pTerang, RSIN); pSinar.uniforms.t.value = RSIN.texture; pSinar.uniforms.sp.value.set(sx / W, 1 - sy / H); lewat(pSinar, RRAY); }
  pSalin.uniforms.t.value = R2.texture; lewat(pSalin, RTS); blur2(RTS, RTSb, 1.5); blur2(RTS, RTSb, 2.5);
  const [, fy] = proyeksi(10, -3, 8), U = AKHIR.uniforms;
  Object.assign(U.tS, {value: RT.texture}); U.tB1.value = B4a.texture; U.tB2.value = B8a.texture; U.tR.value = RRAY.texture; U.tT.value = RTS.texture;
  U.ry.value = ry; U.fok.value = 1 - fy / H; U.tilt.value = .5; U.ex.value = 1.12; U.bl.value = .55;
  U.gelap.value = 1 - sstep(0, .45, t) * (1 - sstep(MOMEN.DUR - .35, MOMEN.DUR, t));
  lewat(AKHIR, null);
  const tj = $('#tJudul'); tj.style.top = (AMAN.atas + 70) + 'px'; tj.style.letterSpacing = lerp(.16, .07, E.out(seg(t, MOMEN.judulMasuk, MOMEN.judulMasuk + 2.4))) + 'em';
  const aJ = seg(t, MOMEN.judulMasuk, MOMEN.judulMasuk + .5) * (1 - seg(t, MOMEN.judulKeluar, MOMEN.judulKeluar + .5));
  Object.assign($('#vJudul').style, {top: (AMAN.atas - 60) + 'px', opacity: aJ});
  const [ax, ay] = proyeksi(0, -3, 0);
  L_KAISAR.atur(t, MOMEN.kaisar, 14.5, ax, ay);
  const [jx, jy] = proyeksi(20, -3, -10);
  L_JUMLAH.atur(t, MOMEN.jumlah, 44.5, jx, jy);
  const [cx, cy] = proyeksi(-45, -3.5, 0);
  L_KERETA.atur(t, MOMEN.kereta, 44, cx, cy);
  const [wx, wy] = proyeksi(-70, 1, 35);
  L_TAHUN.atur(t, MOMEN.temu + .5, 51.5, wx, wy);
  const wy2 = Math.max(...[[0, -5, 20], [-45, -5, 0], [10, -5, 8]].map(p => proyeksi(...p)[1])); subY = clamp(wy2 + 150, H * .6, AMAN.bawah - 70);
  Object.assign($('#vSub').style, {top: (subY - 280) + 'px', opacity: t > .5 && t < 59.4 ? 1 : 0});
}

S.traverse(o => { if (o.material) [].concat(o.material).forEach(kabutkan); });

const SCENE = {
  dur: MOMEN.DUR,
  kata: KATA,
  sub: {gaya: 'polos', maks: 4, font: `800 60px '${FONT.sub}'`, warna: PAL.teks, aksen: PAL.aksen, kunci: ['8000', 'terakota', '1974', 'qin'],
        y: () => ({x: W / 2, y: subY})},
  audio: {vo: [], sfx: [], music: null},
  muat: () => Promise.all([document.fonts.load(`600 100px '${FONT.judul}'`), document.fonts.load(`800 60px '${FONT.sub}'`)]),
  build(tl) { grainOn(.06); wIn(tl, $('#tJudul'), MOMEN.judulMasuk, {st: .1, b: 16, d: .9}); wOut(tl, $('#tJudul'), MOMEN.judulKeluar); },
  frame(t) { gambar(t); }
};
```