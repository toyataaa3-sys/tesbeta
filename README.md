<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090d18">
<title>AQSO GAMING — Gaming Store</title>
<style>
:root{--bg:#090d18;--panel:#111827;--panel2:#172238;--text:#f4f7ff;--muted:#9aa8c2;--cyan:#42e8dc;--purple:#8b5cf6}
*{box-sizing:border-box}body{margin:0;background:radial-gradient(circle at 80% 0%,#20204a 0,transparent 34%),var(--bg);color:var(--text);font-family:Inter,system-ui,Arial,sans-serif}
header{position:sticky;top:0;z-index:5;background:#090d18eF;backdrop-filter:blur(14px);border-bottom:1px solid #263149}
.nav{max-width:1120px;margin:auto;padding:16px 22px;display:flex;align-items:center;justify-content:space-between;gap:16px}
.logo{font-size:21px;font-weight:900;letter-spacing:1px}.logo span{color:var(--cyan)}
nav a{color:var(--muted);text-decoration:none;margin-left:20px;font-size:14px}
.wrap{max-width:1120px;margin:auto;padding:0 22px}
.hero{padding:76px 0 58px;display:grid;grid-template-columns:1.2fr .8fr;gap:32px;align-items:center}
.tag{display:inline-block;padding:8px 12px;border:1px solid #31545d;border-radius:30px;color:var(--cyan);font-size:12px;font-weight:700;letter-spacing:1px}
h1{font-size:clamp(40px,6vw,68px);line-height:1.02;margin:20px 0 16px;letter-spacing:-2px}
h1 em{font-style:normal;color:var(--cyan)}.hero p{color:var(--muted);font-size:16px;line-height:1.7;max-width:540px}
.actions{display:flex;gap:12px;flex-wrap:wrap;margin-top:25px}
.btn{border:0;border-radius:12px;padding:13px 18px;font-weight:800;cursor:pointer;text-decoration:none;display:inline-block}
.primary{background:var(--cyan);color:#061218}.secondary{background:#1a2740;color:white;border:1px solid #34415b}
.hero-card{min-height:300px;border-radius:26px;background:linear-gradient(145deg,#1d3150,#17132e 65%,#0c1727);border:1px solid #394663;display:grid;place-items:center;position:relative;overflow:hidden}
.hero-card:before,.hero-card:after{content:"";position:absolute;border:1px solid #42e8dc55;border-radius:50%;width:260px;height:260px}
.hero-card:after{width:190px;height:190px}
.controller{font-size:105px;z-index:1;filter:drop-shadow(0 15px 22px #0009)}
.section{padding:30px 0 70px}.section-head{display:flex;justify-content:space-between;align-items:end;gap:20px;margin-bottom:22px}
h2{font-size:30px;margin:0 0 8px}.sub{color:var(--muted);margin:0}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:18px}
.product{background:linear-gradient(160deg,var(--panel2),var(--panel));border:1px solid #293650;border-radius:18px;padding:17px}
.product-art{height:150px;border-radius:13px;background:linear-gradient(135deg,#243b55,#14182b);display:grid;place-items:center;font-size:62px;margin-bottom:15px}
.product h3{margin:0 0 7px;font-size:18px}.product p{margin:0;color:var(--muted);font-size:13px;min-height:36px;line-height:1.5}
.price-row{display:flex;align-items:center;justify-content:space-between;margin-top:16px;gap:10px}
.price{font-size:17px;font-weight:900;color:var(--cyan)}.add{background:#263956;color:white;border:1px solid #435575;border-radius:10px;padding:10px 12px;font-weight:700;cursor:pointer}
.cart{background:#111827;border:1px solid #293650;border-radius:18px;padding:20px;margin-top:24px}
.cart-line{display:flex;justify-content:space-between;color:var(--muted);padding:7px 0}
.cart-total{border-top:1px solid #293650;padding-top:12px;margin-top:8px;font-weight:900;display:flex;justify-content:space-between}
footer{border-top:1px solid #263149;padding:25px 0;color:var(--muted);font-size:13px}
.notice{font-size:12px;color:#9aa8c2;margin-top:12px;line-height:1.5}
@media(max-width:760px){.hero{grid-template-columns:1fr;padding-top:48px}.hero-card{min-height:220px}.grid{grid-template-columns:1fr 1fr}nav a{margin-left:10px}.section-head{align-items:start;flex-direction:column}}
@media(max-width:480px){.grid{grid-template-columns:1fr}.nav{padding:14px}.logo{font-size:18px}nav a{font-size:12px;margin-left:8px}}
</style>
</head>
<body>
<header><div class="nav"><div class="logo">AQSO<span>GAMING</span></div><nav><a href="#produk">Produk</a><a href="#keranjang">Keranjang <b id="count">0</b></a></nav></div></header>
<main class="wrap">
<section class="hero">
<div><span class="tag">YOUR GAMING STORE</span><h1>LEVEL UP<br>YOUR <em>GAME.</em></h1><p>Selamat datang di AQSO GAMING. Temukan perlengkapan gaming pilihan untuk menemani setiap permainanmu.</p><div class="actions"><a class="btn primary" href="#produk">Belanja Sekarang</a><a class="btn secondary" href="#keranjang">Lihat Keranjang</a></div></div>
<div class="hero-card"><div class="controller">🎮</div></div>
</section>
<section class="section" id="produk">
<div class="section-head"><div><h2>Produk Pilihan</h2><p class="sub">Contoh katalog — ubah nama dan harga sesuai produk tokomu.</p></div></div>
<div class="grid" id="products"></div>
<div class="cart" id="keranjang"><h2>Keranjang Belanja</h2><div id="cart-items"><p class="sub">Keranjang masih kosong.</p></div><div class="cart-total"><span>Total</span><span id="total">Rp0</span></div><div class="actions"><button class="btn primary" onclick="checkout()">Pesan via WhatsApp</button><button class="btn secondary" onclick="clearCart()">Kosongkan</button></div><p class="notice">Sebelum dipublikasikan, ganti nomor WhatsApp toko pada kode website dan sesuaikan katalog produk.</p></div>
</section>
</main>
<footer><div class="wrap">© 2026 AQSO GAMING. Built for gamers.</div></footer>
<script>
const products=[
 {name:"Gaming Headset",desc:"Audio jernih untuk bermain dan komunikasi.",price:185000,icon:"🎧"},
 {name:"Mechanical Keyboard",desc:"Keyboard gaming dengan sensasi ketikan mantap.",price:325000,icon:"⌨️"},
 {name:"Gaming Mouse",desc:"Mouse nyaman untuk sesi bermain lebih presisi.",price:145000,icon:"🖱️"},
 {name:"RGB Mouse Pad",desc:"Alas mouse lebar dengan tampilan RGB.",price:95000,icon:"🌈"},
 {name:"Game Controller",desc:"Controller untuk pengalaman bermain lebih seru.",price:275000,icon:"🎮"},
 {name:"Gaming Stand",desc:"Stand praktis untuk perlengkapan gaming.",price:120000,icon:"🕹️"}
];
let cart=[];
const rupiah=n=>"Rp"+n.toLocaleString("id-ID");
document.getElementById("products").innerHTML=products.map((p,i)=>`<article class="product"><div class="product-art">${p.icon}</div><h3>${p.name}</h3><p>${p.desc}</p><div class="price-row"><span class="price">${rupiah(p.price)}</span><button class="add" onclick="add(${i})">+ Keranjang</button></div></article>`).join("");
function add(i){cart.push(products[i]);renderCart()}
function clearCart(){cart=[];renderCart()}
function renderCart(){
 document.getElementById("count").textContent=cart.length;
 const grouped={};cart.forEach(p=>grouped[p.name]=(grouped[p.name]||0)+1);
 document.getElementById("cart-items").innerHTML=cart.length?Object.entries(grouped).map(([n,q])=>`<div class="cart-line"><span>${n} × ${q}</span><span>${rupiah(products.find(p=>p.name===n).price*q)}</span></div>`).join(""):'<p class="sub">Keranjang masih kosong.</p>';
 document.getElementById("total").textContent=rupiah(cart.reduce((s,p)=>s+p.price,0));
}
function checkout(){
 if(!cart.length){alert("Keranjang masih kosong.");return}
 const number="6281234567890"; // GANTI dengan nomor WhatsApp toko
 const lines=cart.map(p=>`- ${p.name}: ${rupiah(p.price)}`);
 const msg="Halo AQSO GAMING, saya ingin memesan:%0A"+encodeURIComponent(lines.join("\n"))+"%0A total: "+rupiah(cart.reduce((s,p)=>s+p.price,0));
 window.open("https://wa.me/"+number+"?text="+msg,"_blank");
}
</script>
</body></html>
