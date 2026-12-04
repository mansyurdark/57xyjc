## referensi-foto
- Foto asli 1: https://commons.wikimedia.org/wiki/File:Rows_of_terracota_warriors_are_arranged_in_rows_of_pits_(35648437816).jpg
- Foto asli 2: https://commons.wikimedia.org/wiki/File:Terracota_Army-_China_(April_2011a).jpg
- Foto asli 3: https://www.alamy.com/stock-photo-general-view-panorama-of-the-terracotta-army-of-emperor-qin-shi-huang-106566206.html
- Foto asli 4: https://www.julieharber.com/blog/day-84-116-china/day-84-116-china-part-ii/day-102/
- Ciri visual dari foto-foto itu: ribuan patung tanah liat seukuran manusia asli berbaris rapi dalam koridor-koridor pit yang dipisahkan dinding tanah padat; warna tanah liat abu-cokelat kusam dan matte; tinggi berbeda menurut pangkat (jenderal paling tinggi); tiap wajah berbeda dengan sanggul khas, zirah lempeng, dan jubah; ada kuda dan kereta perang, sebagian patung pecah dan sedang direstorasi; sisa cat asli merah, hijau, dan ungu nyaris pudar; pit berada di bawah atap hanggar besar dengan cahaya hangat berdebu.

## naskah.md
```
# Naskah — Tentara Terakota 210 SM
| # | yang terlihat | kalimat VO | perkiraan detik |
| 1 | Kamera rendah menyusuri lorong pit berkabut; barisan prajurit tanah liat muncul dari gelap, judul besar 210 SM. | Di bawah tanah Xi'an, ribuan prajurit tanah liat berdiri diam, menjaga seorang kaisar yang sudah tiada. | 0.6–6.5 |
| 2 | Crane naik: seluruh Pit Satu terlihat — koridor demi koridor prajurit berbaris rapi menghadap timur. | Inilah Tentara Terakota, pasukan Kaisar Qin Shi Huang, kaisar pertama yang menyatukan Tiongkok. | 7.1–13.4 |
| 3 | Kamera menyapu barisan: prajurit, kuda, dan kereta perang; label angka muncul satu per satu. | Lebih dari delapan ribu prajurit, seratus tiga puluh kereta perang, dan lima ratus dua puluh kuda — semuanya seukuran manusia asli. | 14.0–21.4 |
| 4 | Time-lapse: tanah menutup pit, berabad berlalu, lalu petani menggali sumur dan tanah terbuka kembali. | Mereka terkubur lebih dari dua ribu tahun, sampai petani menggali sumur tahun seribu sembilan ratus tujuh puluh empat dan menemukan mereka. | 22.0–30.1 |
| 5 | Dolly masuk ke wajah-wajah prajurit satu per satu — tiap wajah berbeda, label menunjuk detail zirah. | Tidak ada dua wajah yang sama di antara ribuan prajurit ini — tiap prajurit punya ekspresi, gaya rambut, dan baju zirah sendiri. | 30.7–38.5 |
| 6 | Sinar-x: warna asli prajurit menyala sesaat — merah, hijau, ungu — lalu memudar jadi tanah liat. | Dulu mereka berwarna-warni — merah, hijau, dan ungu — tapi catnya pudar dalam hitungan menit begitu terkena udara. | 39.1–45.0 |
| 7 | Orbit ke Pit Tiga: lingkaran kecil prajurit mengelilingi kereta perang komando. | Di Pit Tiga, markas komando pasukan, enam puluh delapan prajurit mengelilingi satu kereta perang. | 45.6–50.8 |
| 8 | Crane mundur ke senja: bukit makam kaisar di kejauhan, kabut menutup pit, layar menggelap. | Dua ribu dua ratus tahun kemudian, mereka masih berjaga di tempat yang sama — diam, tapi tak pernah pergi. | 51.4–58.1 |
```

## scene.html
```html
<!--@TITLE Tentara Terakota 210 SM — Sejarah 3D Sinematik-->
<!--@RASIO 9:16-->
<!--@HEAD-->
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@600&family=Figtree:wght@700;800&display=swap">
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<style>
#stage{background:#0b121b}
#gl{position:absolute;left:0;top:0;display:block}
.selubung{position:absolute;left:-140px;width:1360px;height:560px;pointer-events:none;z-index:5;opacity:0;
  background:radial-gradient(ellipse 50% 44% at 50% 50%,rgba(7,11,18,.62),rgba(7,11,18,0) 100%)}
.judul{position:absolute;left:0;width:100%;text-align:center;z-index:6;opacity:0;padding:0 150px 0 70px;
  font:600 240px/1 'Cormorant Garamond',serif;color:#FFF4E2;letter-spacing:.08em;
  text-shadow:0 4px 4px rgba(6,9,15,.85),0 0 34px rgba(6,9,15,.7),0 0 90px rgba(255,180,110,.28)}
.judul small{display:block;margin-top:22px;font:600 50px/1 'Cormorant Garamond',serif;letter-spacing:.34em;color:#FFD9A6}
#gelap{position:absolute;inset:0;background:#04070c;opacity:0;pointer-events:none;z-index:9}
</style>
<!--@BODY-->
<div class="selubung" id="vJudul"></div>
<div class="selubung" id="vSub"></div>
<div class="judul" id="tJudul">210 SM<small>TENTARA TERAKOTA</small></div>
<div id="gelap"></div>
<!--@SCRIPT-->
/* =====================================================================================
   SEJARAH 3D SINEMATIK — "Tentara Terakota, 210 SM" (60 dtk, 9:16, tanpa audio; vo diisi nanti)
   Dunia: fajar di Pit Satu, Xi'an — koridor tanah liat berisi barisan prajurit terakota,
   lalu satu prajurit jadi "sinar-x" dan warna aslinya menyala sesaat.
   PETA BAGIAN (cari judul [n]):
   [0] NASKAH & WAKTU  KATA (subtitle per kata) + MOMEN (detik penting).
   [1] PALET & FONT     semua warna di satu tempat.
   [2] RENDERER + PASCA HalfFloat RT, bloom 2 tingkat, god-ray, tilt-shift, ACES, vinyet.
   [3] KABUT & LANGIT   kabut tinggi berarah matahari (tambal chunk), langit shader awan.
   [4] TANAH            tanah loess, lantai pit, dinding sekat tanah, bukit makam di kejauhan.
   [5] OBJEK UTAMA      pit + prajurit terakota prosedural (InstancedMesh), kuda, kereta, balok kayu.
   [6] ELEMEN BERULANG  pepohonan cemara, burung, debu melayang, pecahan.
   [7] ATMOSFER         gumpalan kabut bergulung (billboard instanced).
   [8] SINAR-X          kulit prajurit memudar + cangkang fresnel + warna asli menyala.
   [9] KAMERA           jalur kunci catmull-rom, semuanya fungsi dari t.
   [10] TEKS            label titik+garis menempel titik 3D, subtitle mengikuti objek, judul.
   [11] SCENE           gambar(t) merangkai semuanya.
   Aturan: semua gerak dari t, acak pakai rng(benih). Fakta di layar: 8.000+ prajurit, 130 kereta,
   520 kuda (perkiraan 2007); ditemukan 1974 oleh petani menggali sumur; Pit 3 = markas komando.
   ===================================================================================== */

/* ============ [0] NASKAH & WAKTU ============ */
const KATA = [
  {w:'Di',t0:0.6,t1:0.8},
  {w:'bawah',t0:0.8,t1:1.14},
  {w:'tanah',t0:1.14,t1:1.49},
  {w:'Xi\'an,',t0:1.49,t1:1.88},
  {w:'ribuan',t0:1.88,t1:2.27},
  {w:'prajurit',t0:2.27,t1:2.76},
  {w:'tanah',t0:2.76,t1:3.11},
  {w:'liat',t0:3.11,t1:3.4},
  {w:'berdiri',t0:3.4,t1:3.85},
  {w:'diam,',t0:3.85,t1:4.19},
  {w:'menjaga',t0:4.19,t1:4.63},
  {w:'seorang',t0:4.63,t1:5.07},
  {w:'kaisar',t0:5.07,t1:5.47},
  {w:'yang',t0:5.47,t1:5.76},
  {w:'sudah',t0:5.76,t1:6.11},
  {w:'tiada.',t0:6.11,t1:6.5},
  {w:'Inilah',t0:7.1,t1:7.56},
  {w:'Tentara',t0:7.56,t1:8.08},
  {w:'Terakota,',t0:8.08,t1:8.72},
  {w:'pasukan',t0:8.72,t1:9.24},
  {w:'Kaisar',t0:9.24,t1:9.7},
  {w:'Qin',t0:9.7,t1:9.99},
  {w:'Shi',t0:9.99,t1:10.28},
  {w:'Huang,',t0:10.28,t1:10.74},
  {w:'kaisar',t0:10.74,t1:11.2},
  {w:'pertama',t0:11.2,t1:11.72},
  {w:'yang',t0:11.72,t1:12.07},
  {w:'menyatukan',t0:12.07,t1:12.76},
  {w:'Tiongkok.',t0:12.76,t1:13.4},
  {w:'Lebih',t0:14.0,t1:14.34},
  {w:'dari',t0:14.34,t1:14.63},
  {w:'delapan',t0:14.63,t1:15.06},
  {w:'ribu',t0:15.06,t1:15.35},
  {w:'prajurit,',t0:15.35,t1:15.89},
  {w:'seratus',t0:15.89,t1:16.32},
  {w:'tiga',t0:16.32,t1:16.61},
  {w:'puluh',t0:16.61,t1:16.95},
  {w:'kereta',t0:16.95,t1:17.34},
  {w:'perang,',t0:17.34,t1:17.77},
  {w:'dan',t0:17.77,t1:18.01},
  {w:'lima',t0:18.01,t1:18.3},
  {w:'ratus',t0:18.3,t1:18.64},
  {w:'dua',t0:18.64,t1:18.88},
  {w:'puluh',t0:18.88,t1:19.22},
  {w:'kuda',t0:19.22,t1:19.51},
  {w:'—',t0:19.51,t1:19.66},
  {w:'semuanya',t0:19.66,t1:20.14},
  {w:'seukuran',t0:20.14,t1:20.63},
  {w:'manusia',t0:20.63,t1:21.06},
  {w:'asli.',t0:21.06,t1:21.4},
  {w:'Mereka',t0:22.0,t1:22.4},
  {w:'terkubur',t0:22.4,t1:22.91},
  {w:'lebih',t0:22.91,t1:23.26},
  {w:'dari',t0:23.26,t1:23.56},
  {w:'dua',t0:23.56,t1:23.81},
  {w:'ribu',t0:23.81,t1:24.11},
  {w:'tahun,',t0:24.11,t1:24.52},
  {w:'sampai',t0:24.52,t1:24.92},
  {w:'petani',t0:24.92,t1:25.32},
  {w:'menggali',t0:25.32,t1:25.82},
  {w:'sumur',t0:25.82,t1:26.18},
  {w:'tahun',t0:26.18,t1:26.53},
  {w:'seribu',t0:26.53,t1:26.93},
  {w:'sembilan',t0:26.93,t1:27.43},
  {w:'ratus',t0:27.43,t1:27.79},
  {w:'tujuh',t0:27.79,t1:28.14},
  {w:'puluh',t0:28.14,t1:28.49},
  {w:'empat',t0:28.49,t1:28.84},
  {w:'dan',t0:28.84,t1:29.09},
  {w:'menemukan',t0:29.09,t1:29.65},
  {w:'mereka.',t0:29.65,t1:30.1},
  {w:'Tidak',t0:30.7,t1:31.06},
  {w:'ada',t0:31.06,t1:31.32},
  {w:'dua',t0:31.32,t1:31.58},
  {w:'wajah',t0:31.58,t1:31.94},
  {w:'yang',t0:31.94,t1:32.25},
  {w:'sama',t0:32.25,t1:32.56},
  {w:'di',t0:32.56,t1:32.77},
  {w:'antara',t0:32.77,t1:33.18},
  {w:'ribuan',t0:33.18,t1:33.59},
  {w:'prajurit',t0:33.59,t1:34.11},
  {w:'ini',t0:34.11,t1:34.37},
  {w:'—',t0:34.37,t1:34.52},
  {w:'tiap',t0:34.52,t1:34.83},
  {w:'prajurit',t0:34.83,t1:35.35},
  {w:'punya',t0:35.35,t1:35.71},
  {w:'ekspresi,',t0:35.71,t1:36.28},
  {w:'gaya',t0:36.28,t1:36.59},
  {w:'rambut,',t0:36.59,t1:37.05},
  {w:'dan',t0:37.05,t1:37.31},
  {w:'baju',t0:37.31,t1:37.62},
  {w:'zirah',t0:37.62,t1:37.98},
  {w:'sendiri.',t0:37.98,t1:38.5},
  {w:'Dulu',t0:39.1,t1:39.37},
  {w:'mereka',t0:39.37,t1:39.72},
  {w:'berwarna-warni',t0:39.72,t1:40.43},
  {w:'—',t0:40.43,t1:40.56},
  {w:'merah,',t0:40.56,t1:40.92},
  {w:'hijau,',t0:40.92,t1:41.27},
  {w:'dan',t0:41.27,t1:41.5},
  {w:'ungu',t0:41.5,t1:41.76},
  {w:'—',t0:41.76,t1:41.89},
  {w:'tapi',t0:41.89,t1:42.16},
  {w:'catnya',t0:42.16,t1:42.52},
  {w:'pudar',t0:42.52,t1:42.83},
  {w:'dalam',t0:42.83,t1:43.14},
  {w:'hitungan',t0:43.14,t1:43.58},
  {w:'menit',t0:43.58,t1:43.89},
  {w:'begitu',t0:43.89,t1:44.25},
  {w:'terkena',t0:44.25,t1:44.65},
  {w:'udara.',t0:44.65,t1:45.0},
  {w:'Di',t0:45.6,t1:45.79},
  {w:'Pit',t0:45.79,t1:46.02},
  {w:'Tiga,',t0:46.02,t1:46.34},
  {w:'markas',t0:46.34,t1:46.71},
  {w:'komando',t0:46.71,t1:47.13},
  {w:'pasukan,',t0:47.13,t1:47.6},
  {w:'enam',t0:47.6,t1:47.88},
  {w:'puluh',t0:47.88,t1:48.2},
  {w:'delapan',t0:48.2,t1:48.62},
  {w:'prajurit',t0:48.62,t1:49.08},
  {w:'mengelilingi',t0:49.08,t1:49.73},
  {w:'satu',t0:49.73,t1:50.01},
  {w:'kereta',t0:50.01,t1:50.38},
  {w:'perang.',t0:50.38,t1:50.8},
  {w:'Dua',t0:51.4,t1:51.67},
  {w:'ribu',t0:51.67,t1:51.98},
  {w:'dua',t0:51.98,t1:52.25},
  {w:'ratus',t0:52.25,t1:52.62},
  {w:'tahun',t0:52.62,t1:53.0},
  {w:'kemudian,',t0:53.0,t1:53.58},
  {w:'mereka',t0:53.58,t1:54.01},
  {w:'masih',t0:54.01,t1:54.38},
  {w:'berjaga',t0:54.38,t1:54.86},
  {w:'di',t0:54.86,t1:55.07},
  {w:'tempat',t0:55.07,t1:55.49},
  {w:'yang',t0:55.49,t1:55.81},
  {w:'sama',t0:55.81,t1:56.13},
  {w:'—',t0:56.13,t1:56.29},
  {w:'diam,',t0:56.29,t1:56.66},
  {w:'tapi',t0:56.66,t1:56.98},
  {w:'tak',t0:56.98,t1:57.25},
  {w:'pernah',t0:57.25,t1:57.67},
  {w:'pergi.',t0:57.67,t1:58.1}
];
const kt = w => KATA.find(k => k.w.toLowerCase().startsWith(w)).t0;
const MOMEN = { judulMasuk: .45, judulKeluar: kt('inilah') + .9, jumlah: kt('delapan'), kereta: kt('seratus'),
  tutup: kt('terkubur'), tutupHilang: 27.5, wajah: kt('tidak'), cat: kt('berwarna'), pit3: kt('pit'), akhir: kt('kemudian'), DUR: 60 };

/* ============ [1] PALET & FONT ============ */
const C = h => new THREE.Color(h).convertSRGBToLinear(), V3 = (x, y, z) => new THREE.Vector3(x, y, z), DEG = Math.PI / 180;
const PAL = {
  zenit: '#3E5F86', tengah: '#8DB4D6', cakrawala: '#F2A66B', matahari: '#FFB35C',
  kabut: '#C9B08A', kabutMatahari: '#FFD2A0',
  tanah: '#8A6F4D', tanahGelap: '#5E4330', dinding: '#7A5C40', rumput: '#4E6B34',
  terakota: '#A9603C', terakotaGelap: '#7C4526', kayu: '#4A3220', catMerah: '#A3291C', catHijau: '#3E6B4F', catUngu: '#6B4A7A',
  sinarX: '#9FE8FF', teks: '#FFF4E2', aksen: '#F0B35A', label: '#FFD9A6' };
const FONT = { judul: 'Cormorant Garamond', sub: 'Figtree' };
const ARAH_MATAHARI = V3(.8, .16, .45).normalize();   // fajar dari timur: prajurit menghadap matahari terbit, sisi barat gelap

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
   tilt: {value: .55}, fok: {value: .5}, sat: {value: 1.04}, vig: {value: .45}, hangat: {value: .5}, gelap: {value: 0}});
function blur2(a, b, s) { const w = a.width, h = a.height; pBlur.uniforms.t.value = a.texture; pBlur.uniforms.d.value.set(s / w, 0); lewat(pBlur, b); pBlur.uniforms.t.value = b.texture; pBlur.uniforms.d.value.set(0, s / h); lewat(pBlur, a); }

/* ============ [3] KABUT & LANGIT ============
   Kabut tinggi: makin rendah makin pekat, warnanya menghangat ke arah matahari. Dipasang dengan menambal
   chunk fog bawaan three.js, jadi SEMUA MeshStandardMaterial ikut (lihat kabutkan() di akhir [11]). */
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
Object.assign(matahari.shadow.camera, {left: -62, right: 62, top: 62, bottom: -62, near: 1, far: 420});
const isi = new THREE.DirectionalLight(C('#7F9CC8'), .8); isi.position.set(-.7, .35, .3);
S.add(matahari, matahari.target, isi, new THREE.HemisphereLight(C('#8FA6CC'), C('#2A2018'), .38));

/* ============ [4] TANAH ============
   Topik darat: tanah loess di sekeliling pit, lantai pit dari tanah padat, dinding sekat tanah
   berlapis strata, dan bukit makam kaisar di kejauhan barat (siluet dimakan kabut). */
const R = rng(210);
const tekstur = (c, ulang) => { const t = new THREE.CanvasTexture(c); t.encoding = THREE.sRGBEncoding; t.anisotropy = REN.capabilities.getMaxAnisotropy();
  if (ulang) { t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(...ulang); } return t; };
const texTanah = (() => { const c = kanvas(1024, 1024), x = c.getContext('2d'); x.fillStyle = PAL.tanah; x.fillRect(0, 0, 1024, 1024);
  for (let k = 0; k < 9000; k++) { const v = R(); x.fillStyle = v < .5 ? `rgba(60,40,20,${R() * .14})` : `rgba(220,190,140,${R() * .1})`;
    x.beginPath(); x.ellipse(R() * 1024, R() * 1024, 4 + R() * 40, 3 + R() * 22, R() * 3, 0, 7); x.fill(); }
  for (let k = 0; k < 2600; k++) { x.fillStyle = `rgba(30,20,10,${R() * .2})`; x.fillRect(R() * 1024, R() * 1024, 1 + R() * 4, 1 + R() * 4); }
  for (let k = 0; k < 500; k++) { x.fillStyle = `rgba(78,107,52,${.05 + R() * .12})`; x.beginPath(); x.arc(R() * 1024, R() * 1024, 2 + R() * 14, 0, 7); x.fill(); }
  return tekstur(c, [48, 48]); })();
const tanah = new THREE.Mesh(new THREE.PlaneGeometry(4000, 4000), new THREE.MeshStandardMaterial({map: texTanah, bumpMap: texTanah, bumpScale: .05, roughness: .95}));
tanah.rotation.x = -Math.PI / 2; tanah.position.y = -.15; tanah.receiveShadow = true; S.add(tanah);
const texLantai = (() => { const c = kanvas(1024, 512), x = c.getContext('2d'); x.fillStyle = '#6B4E33'; x.fillRect(0, 0, 1024, 512);
  for (let k = 0; k < 6000; k++) { x.fillStyle = `rgba(${40 + R() * 60 | 0},${28 + R() * 40 | 0},${16 + R() * 20 | 0},${R() * .25})`;
    x.fillRect(R() * 1024, R() * 512, 1 + R() * 5, 1 + R() * 3); }
  for (let k = 0; k < 300; k++) { x.fillStyle = `rgba(20,12,6,${R() * .3})`; x.beginPath(); x.ellipse(R() * 1024, R() * 512, 3 + R() * 12, 2 + R() * 6, R() * 3, 0, 7); x.fill(); }
  return tekstur(c, [6, 4]); })();
const lantai = new THREE.Mesh(new THREE.PlaneGeometry(58, 38), new THREE.MeshStandardMaterial({map: texLantai, bumpMap: texLantai, bumpScale: .03, roughness: 1}));
lantai.rotation.x = -Math.PI / 2; lantai.position.y = 0; lantai.receiveShadow = true; S.add(lantai);
const texDinding = (() => { const c = kanvas(512, 256), x = c.getContext('2d'); x.fillStyle = PAL.dinding; x.fillRect(0, 0, 512, 256);
  for (let j = 0; j < 256; j += 18) { x.fillStyle = `rgba(40,26,14,${.12 + (j % 36 ? .1 : .22)})`; x.fillRect(0, j, 512, 3); }
  for (let k = 0; k < 2200; k++) { x.fillStyle = `rgba(${50 + R() * 50 | 0},${35 + R() * 30 | 0},20,${R() * .2})`; x.fillRect(R() * 512, R() * 256, 2 + R() * 8, 1 + R() * 2); }
  return tekstur(c, [10, 1]); })();
const mDinding = new THREE.MeshStandardMaterial({map: texDinding, bumpMap: texDinding, bumpScale: .06, roughness: 1});
const mKayu = new THREE.MeshStandardMaterial({color: C(PAL.kayu), roughness: .85});
/* dinding sekat: 12 dinding tanah sepanjang pit (x), koridor di antaranya selebar 3 m */
const PIT = {x0: -28, x1: 28, z0: -18, z1: 18};
for (let k = 0; k <= 12; k++) { const z = PIT.z0 + k * 3, d = new THREE.Mesh(new THREE.BoxGeometry(56, 2.1, .8), mDinding);
  d.position.set(0, 1.05, z); d.castShadow = d.receiveShadow = true; S.add(d); }
/* dinding tepi pit (ujung timur & barat) */
for (const x of [PIT.x0 - .4, PIT.x1 + .4]) { const d = new THREE.Mesh(new THREE.BoxGeometry(.8, 2.1, 37.6), mDinding);
  d.position.set(x, 1.05, 0); d.castShadow = d.receiveShadow = true; S.add(d); }
/* balok kayu atap pit: melintang di atas koridor, sebagian miring/patah */
{ const balok = new THREE.InstancedMesh(new THREE.BoxGeometry(.45, .4, 37), mKayu, 15), o = new THREE.Object3D();
  for (let i = 0; i < 15; i++) { o.position.set(PIT.x0 + 2 + i * 3.8, 2.35 + (R() - .5) * .15, 0);
    o.rotation.set(0, 0, (R() - .5) * .12); o.updateMatrix(); balok.setMatrixAt(i, o.matrix); }
  balok.castShadow = balok.receiveShadow = true; S.add(balok); }
/* bukit makam kaisar di kejauhan barat */
{ const mB = new THREE.MeshStandardMaterial({color: C('#6E5A44'), roughness: 1, flatShading: true});
  const bukit = new THREE.Mesh(new THREE.ConeGeometry(130, 55, 24, 3), mB);
  bukit.position.set(-300, 24, -140); bukit.scale.z = .7; S.add(bukit);
  const bukit2 = new THREE.Mesh(new THREE.ConeGeometry(90, 34, 18, 3), mB);
  bukit2.position.set(-260, 14, 120); bukit2.scale.z = .8; S.add(bukit2); }
/* penutup tanah (time-lapse adegan 4): lempeng tanah di atas pit, muncul lalu memudar */
const TUTUP = new THREE.Mesh(new THREE.PlaneGeometry(60, 40),
  new THREE.MeshStandardMaterial({map: texTanah, transparent: true, opacity: 0, depthWrite: false, roughness: 1}));
TUTUP.rotation.x = -Math.PI / 2; TUTUP.position.y = 2.6; TUTUP.renderOrder = 3; S.add(TUTUP);

/* ============ [5] OBJEK UTAMA — PIT + PRAJURIT TERAKOTA ============
   Satuan = meter. Prajurit menghadap timur (+x), tinggi ±1,85 m, dibangun dari primitif yang
   digabung jadi satu geometri ber-warna-per-titik → InstancedMesh (ratusan, variasi skala & sisa cat).
   UNTUK TOPIK LAIN: ganti isi bagian ini; pertahankan castShadow/receiveShadow + tekstur prosedural. */
function gabung(daftar) { let n = 0; const bag = daftar.map(([g, m4, w]) => { g = (g.index ? g.toNonIndexed() : g.clone()).applyMatrix4(m4); if (!g.attributes.normal) g.computeVertexNormals(); n += g.attributes.position.count; return [g, C(w)]; });
  const P = new Float32Array(n * 3), N = new Float32Array(n * 3), K = new Float32Array(n * 3); let o = 0;
  bag.forEach(([g, c]) => { const k = g.attributes.position.count; P.set(g.attributes.position.array, o * 3); N.set(g.attributes.normal.array, o * 3); for (let i = 0; i < k; i++) K.set([c.r, c.g, c.b], (o + i) * 3); o += k; });
  const g = new THREE.BufferGeometry(); g.setAttribute('position', new THREE.BufferAttribute(P, 3)); g.setAttribute('normal', new THREE.BufferAttribute(N, 3)); g.setAttribute('color', new THREE.BufferAttribute(K, 3)); return g; }
const M4 = new THREE.Matrix4();
const T = (x, y, z) => new THREE.Matrix4().makeTranslation(x, y, z);
const Rx = a => new THREE.Matrix4().makeRotationX(a), Ry = a => new THREE.Matrix4().makeRotationY(a), Rz = a => new THREE.Matrix4().makeRotationZ(a);
const TR = (x, y, z, m) => T(x, y, z).multiply(m || new THREE.Matrix4());

/* --- geometri prajurit berdiri (menghadap +x): alas, kaki, jubah, torso, zirah, lengan, tombak, kepala --- */
const prajuritG = gabung([
  [new THREE.BoxGeometry(.62, .12, .62), T(0, .06, 0), '#6B4E33'],
  [new THREE.CylinderGeometry(.085, .1, .5, 8), T(0, .37, -.13), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.085, .1, .5, 8), T(0, .37, .13), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.2, .3, .62, 10), T(0, .82, 0), PAL.terakota],
  [new THREE.CylinderGeometry(.24, .22, .55, 10), T(0, 1.35, 0), PAL.terakota],
  [new THREE.BoxGeometry(.05, .42, .34), T(.22, 1.35, 0), PAL.terakotaGelap],
  [new THREE.BoxGeometry(.05, .42, .34), T(-.22, 1.35, 0), PAL.terakotaGelap],
  [new THREE.BoxGeometry(.34, .09, .5), T(0, 1.08, 0), '#3A2418'],
  [new THREE.CylinderGeometry(.055, .05, .5, 8), TR(0, 1.28, -.3, Rz(.12)), PAL.terakota],
  [new THREE.CylinderGeometry(.055, .05, .42, 8), TR(0, 1.32, .3, Rz(-.1)), PAL.terakota],
  [new THREE.CylinderGeometry(.05, .045, .42, 8), TR(.24, 1.18, .3, Rz(-Math.PI / 2)), PAL.terakota],
  [new THREE.CylinderGeometry(.02, .02, 2.3, 6), T(.46, 1.25, .3), PAL.kayu],
  [new THREE.ConeGeometry(.05, .22, 6), T(.46, 2.5, .3), '#2A2018'],
  [new THREE.SphereGeometry(.125, 12, 10), T(0, 1.74, 0), PAL.terakota],
  [new THREE.SphereGeometry(.07, 8, 6), T(-.03, 1.86, 0), '#241A12'],
  [new THREE.CylinderGeometry(.03, .03, .09, 6), T(-.03, 1.92, 0), '#241A12'],
  [new THREE.BoxGeometry(.1, .05, .16), T(.06, 1.82, 0), '#241A12'],
]);
/* --- pemanah berlutut (Pit 2): lebih rendah, satu lutut terangkat, busur di tangan --- */
const pemanahG = gabung([
  [new THREE.BoxGeometry(.6, .12, .6), T(0, .06, 0), '#6B4E33'],
  [new THREE.BoxGeometry(.5, .22, .42), T(-.05, .22, 0), PAL.terakotaGelap],
  [new THREE.BoxGeometry(.22, .3, .2), T(.18, .3, -.12), PAL.terakota],
  [new THREE.CylinderGeometry(.2, .26, .5, 10), T(0, .62, 0), PAL.terakota],
  [new THREE.CylinderGeometry(.23, .21, .5, 10), T(0, 1.05, 0), PAL.terakota],
  [new THREE.BoxGeometry(.05, .36, .32), T(.21, 1.05, 0), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.05, .045, .4, 8), TR(.26, .95, .28, Rz(-Math.PI / 2)), PAL.terakota],
  [new THREE.CylinderGeometry(.05, .045, .45, 8), TR(0, 1.0, -.3, Rz(.1)), PAL.terakota],
  [new THREE.TorusGeometry(.34, .025, 6, 16, Math.PI), TR(.48, 1.0, .28, Ry(Math.PI / 2)), PAL.kayu],
  [new THREE.SphereGeometry(.12, 12, 10), T(0, 1.42, 0), PAL.terakota],
  [new THREE.SphereGeometry(.065, 8, 6), T(-.03, 1.53, 0), '#241A12'],
]);
/* --- kuda perang: badan, leher, kepala, 4 kaki, ekor, pelana --- */
const kudaG = gabung([
  [new THREE.CylinderGeometry(.32, .34, 1.5, 10), TR(0, 1.18, 0, Rz(Math.PI / 2)), PAL.terakota],
  [new THREE.CylinderGeometry(.16, .22, .7, 8), TR(.72, 1.5, 0, Rz(-.6)), PAL.terakota],
  [new THREE.BoxGeometry(.42, .24, .2), T(1.02, 1.78, 0), PAL.terakota],
  [new THREE.ConeGeometry(.04, .12, 6), T(.95, 1.95, -.07), PAL.terakotaGelap],
  [new THREE.ConeGeometry(.04, .12, 6), T(.95, 1.95, .07), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.07, .06, .85, 8), T(.55, .42, -.18), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.07, .06, .85, 8), T(.55, .42, .18), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.07, .06, .85, 8), T(-.55, .42, -.18), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.07, .06, .85, 8), T(-.55, .42, .18), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.04, .02, .8, 6), TR(-.78, 1.0, 0, Rz(.5)), PAL.terakotaGelap],
  [new THREE.BoxGeometry(.5, .08, .5), T(-.05, 1.48, 0), '#3A2418'],
]);
/* --- kereta perang: lantai, 2 roda, tiang payung + atap, tongkat kemudi --- */
const keretaG = gabung([
  [new THREE.BoxGeometry(1.3, .12, 1.1), T(0, .72, 0), PAL.kayu],
  [new THREE.BoxGeometry(1.3, .3, .06), T(0, .9, -.55), PAL.kayu],
  [new THREE.BoxGeometry(1.3, .3, .06), T(0, .9, .55), PAL.kayu],
  [new THREE.BoxGeometry(.06, .3, 1.1), T(-.62, .9, 0), PAL.kayu],
  [new THREE.CylinderGeometry(.55, .55, .08, 16), TR(-.1, .55, -.62, Rx(Math.PI / 2)), PAL.kayu],
  [new THREE.CylinderGeometry(.55, .55, .08, 16), TR(-.1, .55, .62, Rx(Math.PI / 2)), PAL.kayu],
  [new THREE.CylinderGeometry(.12, .12, .06, 10), TR(-.1, .55, -.68, Rx(Math.PI / 2)), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.12, .12, .06, 10), TR(-.1, .55, .68, Rx(Math.PI / 2)), PAL.terakotaGelap],
  [new THREE.CylinderGeometry(.035, .035, 1.8, 6), TR(1.2, .85, 0, Rz(Math.PI / 2)), PAL.kayu],
  [new THREE.CylinderGeometry(.03, .03, 1.3, 6), T(-.5, 1.55, -.45), PAL.kayu],
  [new THREE.CylinderGeometry(.03, .03, 1.3, 6), T(-.5, 1.55, .45), PAL.kayu],
  [new THREE.CylinderGeometry(.03, .03, 1.3, 6), T(.5, 1.55, -.45), PAL.kayu],
  [new THREE.CylinderGeometry(.03, .03, 1.3, 6), T(.5, 1.55, .45), PAL.kayu],
  [new THREE.BoxGeometry(1.5, .05, 1.3), T(0, 2.22, 0), '#5E4330'],
]);
const mTerakota = new THREE.MeshStandardMaterial({vertexColors: true, roughness: .85});
const bayang = o => { o.traverse(m => { if (m.isMesh) m.castShadow = m.receiveShadow = true; }); return o; };

/* barisan Pit Satu: 12 koridor × 50 prajurit, menghadap timur; 1 titik dikosongkan untuk prajurit pahlawan */
const prajurit = new THREE.InstancedMesh(prajuritG, mTerakota, 620);
{ const o = new THREE.Object3D(), cW = new THREE.Color(), n = {v: 0};
  const taruh = (x, z, yaw, s) => { o.position.set(x, 0, z); o.rotation.set(0, yaw, 0); o.scale.setScalar(s); o.updateMatrix();
    prajurit.setMatrixAt(n.v, o.matrix);
    const r = R(); if (r < .68) cW.setRGB(.96, .92, .86); else if (r < .82) cW.setRGB(1, .62, .5); else if (r < .91) cW.setRGB(.55, .8, .6); else cW.setRGB(.75, .6, .9);
    prajurit.setColorAt(n.v, cW); n.v++; };
  for (let k = 0; k < 12; k++) { const z = -16.5 + k * 3;
    for (let j = 0; j < 50; j++) { const x = -26 + j * 1.06;
      if (Math.abs(x - 8) < .6 && Math.abs(z + 1.5) < .1) continue;   /* tempat prajurit pahlawan */
      taruh(x, z, 0, (j * 7 + k * 13) % 97 === 0 ? 1.09 : .97 + R() * .09); } }
  /* Pit Tiga (markas komando): 8 prajurit melingkar menghadap kereta di tengah */
  for (let i = 0; i < 8; i++) { const a = i / 8 * Math.PI * 2, x = -22 + Math.cos(a) * 3.2, z = -7.5 + Math.sin(a) * 3.2;
    taruh(x, z, Math.atan2(-(-7.5 - z), -22 - x), 1.02); }
  prajurit.count = n.v; prajurit.instanceMatrix.needsUpdate = true; if (prajurit.instanceColor) prajurit.instanceColor.needsUpdate = true; }
prajurit.castShadow = prajurit.receiveShadow = true; S.add(prajurit);
/* pemanah berlutut: 2 baris di sisi timur pit */
const pemanah = new THREE.InstancedMesh(pemanahG, mTerakota, 18);
{ const o = new THREE.Object3D(); let i = 0;
  for (const z of [4.5, 7.5]) for (let j = 0; j < 9; j++) { o.position.set(18 + j * 1.05, 0, z); o.rotation.set(0, 0, 0); o.scale.setScalar(.98 + R() * .06); o.updateMatrix(); pemanah.setMatrixAt(i, o.matrix); pemanah.setColorAt(i, new THREE.Color(.95, .9, .85)); i++; }
  pemanah.count = i; pemanah.instanceMatrix.needsUpdate = true; }
pemanah.castShadow = pemanah.receiveShadow = true; S.add(pemanah);
/* kuda + kereta: 3 kereta di koridor tengah, 1 kereta komando di Pit Tiga */
const kuda = new THREE.InstancedMesh(kudaG, mTerakota, 10);
const kereta = new THREE.InstancedMesh(keretaG, mTerakota, 4);
{ const o = new THREE.Object3D(), posK = [[-10, 10.5], [0, 10.5], [10, 10.5], [-22, -7.5]];
  posK.forEach(([x, z], i) => { o.position.set(x, 0, z); o.rotation.set(0, 0, 0); o.scale.setScalar(1); o.updateMatrix(); kereta.setMatrixAt(i, o.matrix); kereta.setColorAt(i, new THREE.Color(.96, .92, .86)); });
  kereta.count = 4; kereta.instanceMatrix.needsUpdate = true;
  let i = 0; posK.forEach(([x, z]) => { for (const dz of [-.55, .55]) { o.position.set(x + 2.3, 0, z + dz); o.rotation.set(0, 0, 0); o.scale.setScalar(.98 + R() * .05); o.updateMatrix(); kuda.setMatrixAt(i, o.matrix); kuda.setColorAt(i, new THREE.Color(.95, .9, .84)); i++; } });
  /* 2 kuda tambahan tanpa kereta di baris timur */
  for (const [x, z] of [[22, -10.5], [24, -10.5]]) { o.position.set(x, 0, z); o.rotation.set(0, 0, 0); o.scale.setScalar(1); o.updateMatrix(); kuda.setMatrixAt(i, o.matrix); kuda.setColorAt(i, new THREE.Color(.95, .9, .84)); i++; }
  kuda.count = i; kuda.instanceMatrix.needsUpdate = true; }
kuda.castShadow = kuda.receiveShadow = true; kereta.castShadow = kereta.receiveShadow = true; S.add(kuda, kereta);
/* prajurit pahlawan (close-up + sinar-x): mesh sendiri di (8, 0, -1.5), menghadap timur */
const mHero = new THREE.MeshStandardMaterial({vertexColors: true, roughness: .85, transparent: true});
const hero = new THREE.Mesh(prajuritG, mHero); hero.position.set(8, 0, -1.5); hero.castShadow = hero.receiveShadow = true; S.add(hero);

/* ============ [6] ELEMEN BERULANG ============ */
/* cemara di sekeliling pit: batang + 2 kerucut daun bertekstur, variasi ukuran */
const cemaraG = gabung([
  [new THREE.CylinderGeometry(.14, .2, 1.6, 7), T(0, .8, 0), '#3A2A1A'],
  [new THREE.ConeGeometry(1.5, 4.2, 9), T(0, 3.4, 0), '#2E4A26'],
  [new THREE.ConeGeometry(1.05, 3.2, 9), T(0, 5.6, 0), '#38582E'],
]);
const cemara = new THREE.InstancedMesh(cemaraG, new THREE.MeshStandardMaterial({vertexColors: true, roughness: 1}), 36);
{ const o = new THREE.Object3D(); let i = 0;
  for (let k = 0; k < 36; k++) { const a = k / 36 * Math.PI * 2 + hash(k) * .2, r = 46 + hash(k + 40) * 34;
    const x = Math.cos(a) * r, z = Math.sin(a) * r * .8;
    if (Math.abs(x) < 34 && Math.abs(z) < 24) continue;
    o.position.set(x, -.15, z); o.rotation.set(0, hash(k + 7) * 6, 0); o.scale.setScalar(.8 + hash(k + 3) * .9); o.updateMatrix(); cemara.setMatrixAt(i, o.matrix); i++; }
  cemara.count = i; cemara.instanceMatrix.needsUpdate = true; }
cemara.castShadow = cemara.receiveShadow = true; S.add(cemara);
/* pecahan terakota berserakan di sudut barat pit (area restorasi) */
const pecah = new THREE.InstancedMesh(new THREE.BoxGeometry(1, 1, 1), new THREE.MeshStandardMaterial({roughness: .85}), 42);
{ const o = new THREE.Object3D(); for (let i = 0; i < 42; i++) { const x = -26 + R() * 7, z = 13 + R() * 4;
    o.position.set(x, .06 + R() * .1, z); o.rotation.set(R() * 3, R() * 3, R() * 3); o.scale.set(.15 + R() * .35, .1 + R() * .2, .15 + R() * .3); o.updateMatrix(); pecah.setMatrixAt(i, o.matrix);
    pecah.setColorAt(i, new THREE.Color(.72 + R() * .2, .5 + R() * .15, .32 + R() * .1)); }
  pecah.instanceMatrix.needsUpdate = true; }
pecah.castShadow = pecah.receiveShadow = true; S.add(pecah);
/* burung: dua sayap segitiga, kepak = skala y bolak-balik */
const burungG = new THREE.BufferGeometry().setAttribute('position', new THREE.Float32BufferAttribute([0, 0, 0, -1.4, .5, -.25, -.1, 0, .35, 0, 0, 0, 1.4, .5, -.25, .1, 0, .35], 3)); burungG.computeVertexNormals();
const burung = new THREE.InstancedMesh(burungG, new THREE.MeshBasicMaterial({color: C('#1c1a1e'), side: THREE.DoubleSide}), 14); S.add(burung);
/* debu melayang di dalam pit: titik dengan posisi analitis dari t */
const ND = 700, debuG = new THREE.BufferGeometry(), debuP = new Float32Array(ND * 3), debuS = Array.from({length: ND}, () => [R(), R(), R()]);
debuG.setAttribute('position', new THREE.BufferAttribute(debuP, 3));
const titikLembut = (() => { const c = kanvas(64, 64), x = c.getContext('2d'), g = x.createRadialGradient(32, 32, 0, 32, 32, 32); g.addColorStop(0, 'rgba(255,255,255,1)'); g.addColorStop(1, 'rgba(255,255,255,0)'); x.fillStyle = g; x.fillRect(0, 0, 64, 64); return new THREE.CanvasTexture(c); })();
const debu = new THREE.Points(debuG, new THREE.PointsMaterial({color: C('#F4E6CC'), size: .14, map: titikLembut, transparent: true, opacity: .35, depthWrite: false})); debu.frustumCulled = false; S.add(debu);

/* ============ [7] ATMOSFER — KABUT BERGULUNG ============
   Billboard instanced bertekstur fbm yang berputar & bergeser pelan. Pudar ke bawah (tak terpotong keras
   oleh tanah) dan pudar dekat kamera. Lapis: depan (di atas pit), tengah, cakrawala. */
const asapTex = (() => { const n = 256, c = kanvas(n, n), x = c.getContext('2d'), d = x.createImageData(n, n), r = rng(77);
  const g = Array.from({length: 4}, (_, o) => { const s = 4 << o; return {s, v: Array.from({length: (s + 1) * (s + 1)}, r)}; });
  for (let j = 0; j < n; j++) for (let i = 0; i < n; i++) { let v = 0, a = .5; g.forEach(({s, v: L}) => { const fx = i / n * s, fy = j / n * s, ix = fx | 0, iy = fy | 0, tx = fx - ix, ty = fy - iy;
      const at = (a2, b2) => L[(b2 % (s + 1)) * (s + 1) + a2 % (s + 1)]; v += a * lerp(lerp(at(ix, iy), at(ix + 1, iy), tx), lerp(at(ix, iy + 1), at(ix + 1, iy + 1), tx), ty); a *= .5; });
    const rr = Math.hypot(i / n - .5, j / n - .5) * 2, k = (j * n + i) * 4; d.data[k] = d.data[k + 1] = d.data[k + 2] = 255; d.data[k + 3] = 255 * clamp((v - .28) * 2.6) * clamp(1 - rr * rr); }
  x.putImageData(d, 0, 0); return new THREE.CanvasTexture(c); })();
const NKB = 80, kbG = new THREE.InstancedBufferGeometry(), kbQ = new THREE.PlaneGeometry(1, 1);
kbG.index = kbQ.index; kbG.setAttribute('position', kbQ.attributes.position); kbG.setAttribute('uv', kbQ.attributes.uv);
const kbA = new Float32Array(NKB * 4), kbB = new Float32Array(NKB * 4);
for (let i = 0; i < NKB; i++) { let x, z, y, s; const lapis = i < 24 ? 0 : i < 56 ? 1 : 2;
  if (lapis === 0) { x = -30 + R() * 60; z = -20 + R() * 40; s = 14 + R() * 18; }
  else if (lapis === 1) { const d = 60 + R() * 220, w = (R() - .5) * d * .9; x = .8 * d + .6 * w; z = .45 * d - .8 * w; s = 36 + R() * 50; }
  else { const d = 320 + R() * 700, w = (R() - .5) * d; x = .8 * d + .6 * w; z = .45 * d - .8 * w; s = 110 + R() * 150; }
  y = s * (lapis === 0 ? .12 + R() * .1 : .04 + R() * .06); kbA.set([x, y, z, s], i * 4); kbB.set([R() * 6.28, (R() - .5) * .25, 1.2 + R() * 2.5, (lapis === 0 ? .3 : lapis === 1 ? .42 : .6) * (.6 + R() * .5)], i * 4); }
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

/* ============ [8] SINAR-X ============
   Kulit prajurit pahlawan memudar (opacity) + cangkang fresnel aditif + bagian dalam berongga bercahaya
   + sisa cat asli (merah, hijau, ungu) yang menyala sesaat lalu memudar. k = 0..1 dikendalikan di gambar(t). */
const XR = new THREE.Group(); hero.add(XR); XR.renderOrder = 20;
const cangkang = new THREE.Mesh(prajuritG, new THREE.ShaderMaterial({transparent: true, depthTest: false, depthWrite: false, blending: THREE.AdditiveBlending, side: THREE.DoubleSide,
  uniforms: {uC: {value: C(PAL.sinarX)}, uK: {value: 0}},
  vertexShader: 'varying vec3 vN,vV;void main(){vec4 mv=modelViewMatrix*vec4(position,1.);vN=normalize(normalMatrix*normal);vV=normalize(-mv.xyz);gl_Position=projectionMatrix*mv;}',
  fragmentShader: 'uniform vec3 uC;uniform float uK;varying vec3 vN,vV;void main(){float f=pow(1.-abs(dot(normalize(vN),normalize(vV))),2.2);gl_FragColor=vec4(uC*(f*.95+.025)*uK,1.);}'}));
cangkang.renderOrder = 20; XR.add(cangkang);
const dalamM = new THREE.MeshBasicMaterial({color: C(PAL.sinarX), transparent: true, opacity: 0, depthTest: false, depthWrite: false, blending: THREE.AdditiveBlending});
const dalam = new THREE.Mesh(prajuritG, dalamM); dalam.scale.setScalar(.88); dalam.renderOrder = 21; XR.add(dalam);
XR.visible = false;
/* sisa cat asli di dada prajurit pahlawan: 3 bidang warna yang menyala di adegan 6 */
const CAT = new THREE.Group();
[['#A3291C', -.12], ['#3E6B4F', 0], ['#6B4A7A', .12]].forEach(([w, dz]) => {
  const p = new THREE.Mesh(new THREE.PlaneGeometry(.16, .3), new THREE.MeshBasicMaterial({color: C(w), transparent: true, opacity: 0, depthWrite: false}));
  p.position.set(.26, 1.35, dz); p.rotation.y = Math.PI / 2; CAT.add(p); });
hero.add(CAT);

/* ============ [9] KAMERA ============
   Titik kunci [detik, posisi, sasaran]. Hook rendah di koridor (punggung prajurit, fajar di depan) →
   crane naik & berayun ke sisi timur sampai pit UTUH di bingkai tegak → turun ke wajah prajurit pahlawan
   → orbit ke Pit Tiga → crane mundur ke bukit makam. Selalu bergerak. */
const KUNCI = [[0, [-30, 1.1, 3.4], [-8, 1.6, -1.5]], [3, [-24, 1.6, 5.5], [0, 1.8, -1.5]],
  [6.5, [-34, 26, 34], [4, 0, -2]], [13, [-38, 30, 38], [2, 0, 0]],
  [16, [26, 8, 22], [8, 1.2, -2]], [21, [20, 4, 12], [0, 1, -2]],
  [26, [14, 9, 16], [2, 1.5, -1.5]], [30.7, [12.5, 1.9, 1.8], [8, 1.7, -1.5]],
  [38.5, [11.5, 2.1, 2.6], [8, 1.6, -1.5]], [45.6, [-12, 6, 12], [-22, 1.2, -7.5]],
  [51, [-16, 10, 14], [-22, 1, -7.5]], [55, [-34, 26, 40], [-40, 4, -20]], [60, [-52, 36, 54], [-120, 10, -60]]];
function catmull(a, b, c, d, k) { return b.map((_, i) => .5 * (2 * b[i] + (c[i] - a[i]) * k + (2 * a[i] - 5 * b[i] + 4 * c[i] - d[i]) * k * k + (3 * b[i] - a[i] - 3 * c[i] + d[i]) * k * k * k)); }
function jalur(t, idx) { const n = KUNCI.length; let i = 0; while (i < n - 2 && t > KUNCI[i + 1][0]) i++;
  const k = E.s(clamp((t - KUNCI[i][0]) / (KUNCI[i + 1][0] - KUNCI[i][0]))), g = j => KUNCI[clamp(j, 0, n - 1)][idx];
  return catmull(g(i - 1), g(i), g(i + 1), g(i + 2), k); }
function kamera(t) { const p = jalur(t, 1), s = jalur(t, 2);
  cam.position.set(p[0] + nz(t * .5, 1) * .25, p[1] + nz(t * .6, 2) * .18, p[2] + nz(t * .5, 3) * .25);
  cam.lookAt(s[0], s[1], s[2]); cam.updateMatrixWorld(); }

/* ============ [10] TEKS ============ */
const proyeksiDunia = (x, y, z) => { const v = V3(x, y, z).project(cam); return [(v.x * .5 + .5) * W, (-v.y * .5 + .5) * H]; };
const L_JUMLAH = label({dx: -150, dy: -190, teks: '8.000+ prajurit', warna: PAL.label, font: `'${FONT.judul}'`, ukuran: 64, tebal: 600});
const L_KERETA = label({dx: 160, dy: -200, teks: '130 kereta perang', warna: PAL.label, font: `'${FONT.judul}'`, ukuran: 58, tebal: 600});
const L_WAJAH = label({dx: 170, dy: -220, teks: 'tiap wajah berbeda', warna: PAL.sinarX, font: `'${FONT.judul}'`, ukuran: 58, tebal: 600});
const L_CAT = label({dx: -170, dy: -210, teks: 'cat asli: merah · hijau · ungu', warna: PAL.aksen, font: `'${FONT.judul}'`, ukuran: 54, tebal: 600});
const L_PIT3 = label({dx: 160, dy: -210, teks: 'Pit 3 · markas komando', warna: PAL.label, font: `'${FONT.judul}'`, ukuran: 58, tebal: 600});
let subY = H * .7;

/* ============ [11] SCENE ============ */
const _o = new THREE.Object3D();
function gambar(t) {
  // --- dunia bergerak
  UL.uT.value = t;
  UK.uKd.value = .0013 + .0027 * sstep(MOMEN.tutup, MOMEN.tutup + 2, t) * (1 - sstep(MOMEN.tutup + 4, MOMEN.tutup + 6, t));   /* kabut menebal saat pit terkubur */
  TUTUP.material.opacity = sstep(MOMEN.tutup, MOMEN.tutup + 1.5, t) * (1 - sstep(MOMEN.tutupHilang, MOMEN.tutupHilang + 2.5, t));
  for (let i = 0; i < ND; i++) { const [a, b, c] = debuS[i], f = (t * (.02 + a * .03) + b) % 1;
    debuP[i * 3] = -28 + f * 56; debuP[i * 3 + 1] = .2 + ((b * 2.4 + t * .05 * (1 + a)) % 2.4); debuP[i * 3 + 2] = -18 + c * 36 + Math.sin(t * .3 + i) * .4; }
  debuG.attributes.position.needsUpdate = true;
  for (let i = 0; i < 14; i++) { const a = t * (.22 + hash(i) * .12) + i * .45, r = 22 + hash(i + 9) * 26;
    _o.position.set(4 + Math.cos(a) * r, 44 + hash(i + 3) * 18 + Math.sin(t + i) * 1.5, Math.sin(a) * r * .7 - 6); _o.rotation.set(0, -a, Math.sin(t * 2 + i) * .2);
    _o.scale.set(1.3, Math.sin(t * 9 + i * 1.7) * 1.2, 1.3); _o.updateMatrix(); burung.setMatrixAt(i, _o.matrix); } burung.instanceMatrix.needsUpdate = true;

  // --- sinar-x + cat asli (adegan 6)
  const kx = sstep(MOMEN.cat - .3, MOMEN.cat + .6, t) * (1 - sstep(MOMEN.pit3 - .8, MOMEN.pit3, t));
  XR.visible = kx > .002; mHero.opacity = 1 - .72 * kx; mHero.depthWrite = kx < .5;
  cangkang.material.uniforms.uK.value = kx; dalamM.opacity = .22 * kx;
  const kcat = sstep(MOMEN.cat + .4, MOMEN.cat + 1.2, t) * (1 - sstep(MOMEN.cat + 4.6, MOMEN.cat + 5.4, t));
  CAT.children.forEach(p => { p.material.opacity = .85 * kcat; });

  // --- kamera, cahaya, render
  kamera(t);
  matahari.target.position.set(0, 2, 0); matahari.position.copy(ARAH_MATAHARI).multiplyScalar(200).add(matahari.target.position);
  REN.setRenderTarget(RT); REN.render(S, cam);
  pSalin.uniforms.t.value = RT.texture; lewat(pSalin, R2);
  pTerang.uniforms.t.value = R2.texture; pTerang.uniforms.th.value = 1.0; lewat(pTerang, B4a); blur2(B4a, B4b, 1.2); blur2(B4a, B4b, 2.4);
  pSalin.uniforms.t.value = B4a.texture; lewat(pSalin, B8a); blur2(B8a, B8b, 1.6); blur2(B8a, B8b, 3.2);
  const [sx, sy] = proyeksiDunia(...ARAH_MATAHARI.clone().multiplyScalar(4000).add(cam.position).toArray()), arahK = V3(); cam.getWorldDirection(arahK);
  const ry = .55 * sstep(.15, .6, arahK.dot(ARAH_MATAHARI));
  if (ry > 0) { pTerang.uniforms.t.value = R2.texture; pTerang.uniforms.th.value = .55; lewat(pTerang, RSIN); pSinar.uniforms.t.value = RSIN.texture; pSinar.uniforms.sp.value.set(sx / W, 1 - sy / H); lewat(pSinar, RRAY); }
  pSalin.uniforms.t.value = R2.texture; lewat(pSalin, RTS); blur2(RTS, RTSb, 1.5); blur2(RTS, RTSb, 2.5);
  const [, fy] = proyeksiDunia(8, 1.7, -1.5), U = AKHIR.uniforms;
  Object.assign(U.tS, {value: RT.texture}); U.tB1.value = B4a.texture; U.tB2.value = B8a.texture; U.tR.value = RRAY.texture; U.tT.value = RTS.texture;
  U.ry.value = ry; U.fok.value = 1 - fy / H; U.tilt.value = .5; U.ex.value = 1.12 - .14 * kx; U.bl.value = .55 + .25 * kx;
  U.gelap.value = 1 - sstep(0, .45, t) * (1 - sstep(MOMEN.DUR - .35, MOMEN.DUR, t));
  lewat(AKHIR, null);

  // --- teks: judul, selubung, label menempel objek 3D, posisi subtitle mengikuti lantai pit
  const tj = $('#tJudul'); tj.style.top = (AMAN.atas + 70) + 'px'; tj.style.letterSpacing = lerp(.16, .07, E.out(seg(t, MOMEN.judulMasuk, MOMEN.judulMasuk + 2.4))) + 'em';
  const aJ = seg(t, MOMEN.judulMasuk, MOMEN.judulMasuk + .5) * (1 - seg(t, MOMEN.judulKeluar, MOMEN.judulKeluar + .5));
  Object.assign($('#vJudul').style, {top: (AMAN.atas - 60) + 'px', opacity: aJ});
  const [jx, jy] = proyeksiDunia(0, 2.2, -4.5); L_JUMLAH.atur(t, MOMEN.jumlah + .2, MOMEN.kereta + 2, jx, jy);
  const [kx2, ky2] = proyeksiDunia(10, 1.6, 10.5); L_KERETA.atur(t, MOMEN.kereta + .3, MOMEN.wajah - .3, kx2, ky2);
  const [wx, wy] = proyeksiDunia(8, 1.9, -1.5); L_WAJAH.atur(t, MOMEN.wajah + .2, MOMEN.cat - .2, wx, wy);
  const [cx, cy] = proyeksiDunia(8, 1.2, -1.5); L_CAT.atur(t, MOMEN.cat + .3, MOMEN.pit3 - .2, cx, cy);
  const [px, py] = proyeksiDunia(-22, 2.4, -7.5); L_PIT3.atur(t, MOMEN.pit3 + .2, MOMEN.akhir - .4, px, py);
  const wy2 = Math.max(...[[8, 0, -1.5], [-10, 0, 10.5], [-22, 0, -7.5]].map(p => proyeksiDunia(...p)[1])); subY = clamp(wy2 + 150, H * .6, AMAN.bawah - 70);
  Object.assign($('#vSub').style, {top: (subY - 280) + 'px', opacity: t > .5 && t < 58.5 ? 1 : 0});
}

S.traverse(o => { if (o.material) [].concat(o.material).forEach(kabutkan); });

const SCENE = {
  dur: MOMEN.DUR,
  kata: KATA,
  sub: {gaya: 'polos', maks: 4, font: `800 60px '${FONT.sub}'`, warna: PAL.teks, aksen: PAL.aksen, kunci: ['delapan', 'seratus', 'tiga', 'puluh', 'xian', 'terakota', 'qin', 'wajah', 'berwarna'],
        y: () => ({x: W / 2, y: subY})},
  audio: {vo: [], sfx: [], music: null},
  muat: () => Promise.all([document.fonts.load(`600 100px '${FONT.judul}'`), document.fonts.load(`800 60px '${FONT.sub}'`)]),
  build(tl) { grainOn(.06); wIn(tl, $('#tJudul'), MOMEN.judulMasuk, {st: .1, b: 16, d: .9}); wOut(tl, $('#tJudul'), MOMEN.judulKeluar); },
  frame(t) { gambar(t); }
};
```