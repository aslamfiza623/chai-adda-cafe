# chai-adda-cafe
chai cafee
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chai Adda Cafe - Multan</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
body{background:#FFF8E7;color:#3E2723}
header{background:#3E2723;color:#FFF8E7;padding:15px 20px;display:flex;justify-content:space-between;align-items:center;position:sticky;top:0;z-index:100}
.logo{font-size:24px;font-weight:900} .logo span{color:#FF8A00}
nav a{color:#FFF8E7;text-decoration:none;margin:0 10px;font-size:14px}
.hero{background:linear-gradient(rgba(0,0,0,0.5),rgba(0,0,0,0.5)),url('https://images.unsplash.com/photo-1571934811356-5cc061b6821f?w=1200');background-size:cover;background-position:center;color:white;text-align:center;padding:90px 20px}
.hero h1{font-size:48px;line-height:1.1} .hero h1 span{color:#FFB300}
.hero p{margin:15px 0 25px;font-size:18px}
.btn{background:#FF8A00;color:white;padding:13px 30px;border-radius:30px;text-decoration:none;font-weight:700;border:none;cursor:pointer}
.section{padding:50px 20px;max-width:1100px;margin:auto}
h2{font-size:32px;text-align:center;margin-bottom:10px} .sub{text-align:center;color:#8D6E63;margin-bottom:30px}
.menu-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:20px}
.card{background:white;border-radius:15px;overflow:hidden;box-shadow:0 4px 15px rgba(0,0,0,0.1);text-align:center;padding-bottom:15px}
.card img{width:100%;height:170px;object-fit:cover}
.card h3{margin:12px 0 5px} .price{color:#E65100;font-weight:800;font-size:18px}
.addBtn{background:#3E2723;color:white;border:none;padding:9px 18px;border-radius:20px;margin-top:10px;cursor:pointer}
.offers{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:20px}
.offer{background:#FFCC80;padding:25px;border-radius:15px;text-align:center;border:2px dashed #E65100}
.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:10px}
.gallery img{width:100%;height:150px;object-fit:cover;border-radius:10px}
.music{background:#1B0F0A;color:#FFCC80;text-align:center;padding:60px 20px;border-radius:20px}
.booking{background:white;padding:25px;border-radius:15px;box-shadow:0 4px 15px rgba(0,0,0,0.1)}
.booking input,.booking select{width:100%;padding:12px;margin:8px 0;border:1px solid #ddd;border-radius:8px}
#cartBar{position:fixed;bottom:20px;right:20px;background:#3E2723;color:white;padding:14px 22px;border-radius:30px;box-shadow:0 5px 20px rgba(0,0,0,0.3);cursor:pointer;font-weight:700;z-index:200}
.reviews{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:15px}
.review{background:white;padding:20px;border-radius:12px}
footer{background:#3E2723;color:white;text-align:center;padding:30px 20px;margin-top:40px}
</style>
</head>
<body>

<header><div class="logo">☕ CHAI <span>ADDA</span></div><nav><a href="#menu">Menu</a><a href="#offers">Offers</a><a href="#book">Reserve</a></nav></header>

<div class="hero">
<h1>Chai Adda<br><span>Jahan Har Pyali<br>Ek Kahani Hai</span></h1>
<p>Multan ki sab se cozy chai - Dosti, Music aur Kulhad Chai</p>
<a href="#menu" class="btn">Order Now - Menu Dekho</a>
</div>

<div class="section" id="menu">
<h2>☕ Adda Menu</h2><p class="sub">Sab se zyada pyaar se banayi hui chai</p>
<div class="menu-grid">
<div class="card"><img src="https://images.unsplash.com/photo-1561336313-0bd5e0b27ec8?w=500"><h3>Kulhad Chai</h3><p>Mitti ki khushboo wali</p><div class="price">Rs 120</div><button class="addBtn" onclick="addToCart('Kulhad Chai',120)">Add to Cart +</button></div>
<div class="card"><img src="https://images.unsplash.com/photo-1571934811356-5cc061b6821f?w=500"><h3>Doodh Patti</h3><p>Full kadak, full pyaar</p><div class="price">Rs 150</div><button class="addBtn" onclick="addToCart('Doodh Patti',150)">Add to Cart +</button></div>
<div class="card"><img src="https://images.unsplash.com/photo-1594631252845-29fc4cc8cde9?w=500"><h3>Elaichi Chai</h3><p>Khushboo hi khushboo</p><div class="price">Rs 180</div><button class="addBtn" onclick="addToCart('Elaichi Chai',180)">Add to Cart +</button></div>
<div class="card"><img src="https://images.unsplash.com/photo-1565958011703-44f9829ba187?w=500"><h3>Kashmiri Chai</h3><p>Pink, special, sab ki fav</p><div class="price">Rs 250</div><button class="addBtn" onclick="addToCart('Kashmiri Chai',250)">Add to Cart +</button></div>
<div class="card"><img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?w=500"><h3>Aloo Paratha</h3><p>Chai ka best friend</p><div class="price">Rs 150</div><button class="addBtn" onclick="addToCart('Aloo Paratha',150)">Add to Cart +</button></div>
<div class="card"><img src="https://images.unsplash.com/photo-1550547660-d9450f859349?w=500"><h3>Bun Kebab</h3><p>Multani style special</p><div class="price">Rs 200</div><button class="addBtn" onclick="addToCart('Bun Kebab',200)">Add to Cart +</button></div>
</div>
</div>

<div class="section" id="offers">
<h2>🔥 Special Offers</h2><p class="sub">Paise bachao, chai zyada piyo</p>
<div class="offers">
<div class="offer"><h3>Student Adda Deal</h3><p>2 Chai + 1 Paratha</p><h2>Rs 300</h2></div>
<div class="offer"><h3>Sham Ki Mehfil</h3><p>Buy 2 Get 1 Free - 5pm to 7pm</p><h2>FREE Chai</h2></div>
<div class="offer"><h3>Friends Combo</h3><p>4 Chai + 2 Paratha + 2 Bun Kebab</p><h2>Rs 999</h2></div>
</div>
</div>

<div class="section">
<h2>📸 Life at Chai Adda</h2><p class="sub">Yahan sirf chai nahi, yaadein banti hain</p>
<div class="gallery">
<img src="https://images.unsplash.com/photo-1521017432531-fbd92d768814?w=400">
<img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?w=400">
<img src="https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb?w=400">
<img src="https://images.unsplash.com/photo-1442512595331-e89e73853f31?w=400">
<img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=400">
<img src="https://images.unsplash.com/photo-1517701550927-30cf4ba1dba5?w=400">
</div>
</div>

<div class="section" id="book">
<h2>🪑 Reserve Your Fav Spot</h2><p class="sub">Apni jagah pehle se book karo</p>
<div class="booking">
<input type="text" id="name" placeholder="Apna Naam">
<input type="date" id="date">
<select id="spot"><option>Window Seat</option><option>Charpai Corner</option><option>Friends Adda - 6 log</option><option>Rooftop - Music Side</option></select>
<button class="btn" style="width:100%" onclick="bookNow()">Book My Spot - WhatsApp Pe</button>
</div>
</div>

<div class="section">
<div class="music">
<h2>🎸 Special Chai Point<br>Where Music Plays</h2>
<p style="margin:15px 0">Har Friday - Live Guitar & Qawwali Night<br>7 PM - 11 PM - Sirf Chai Adda pe</p>
<p>🎶 Tumhari farmaish, hamari chai, aur halki si music 🎶</p>
</div>
</div>

<div class="section">
<h2>⭐ Reviews</h2><p class="sub">Log kya kehte hain</p>
<div class="reviews">
<div class="review">⭐⭐⭐⭐⭐<p>"Multan ki best kulhad chai! Yahan ki vibe hi alag hai."</p><b>- Ahmed Raza</b></div>
<div class="review">⭐⭐⭐⭐⭐<p>"Friday music night is my fav! Friends ke sath best place."</p><b>- Fiza M.</b></div>
<div class="review">⭐⭐⭐⭐⭐<p>"Paratha aur doodh patti ka combo try karo, maza aa jayega."</p><b>- Hassan Ali</b></div>
</div>
</div>

<footer>
<h3>📍 Chai Adda - Multan</h3>
<p>Gulgasht Colony, Multan<br>Timing: 4 PM - 2 AM (Rozana)<br>Phone: 0300-1234567</p>
<br><a href="https://wa.me/923001234567" style="background:#25D366;color:white;padding:12px 25px;border-radius:30px;text-decoration:none;font-weight:700">WhatsApp Pe Order Karo</a>
<p style="margin-top:20px;font-size:12px">Made with ❤️ in Multan</p>
</footer>

<div id="cartBar" onclick="checkout()">🛒 Cart: <span id="count">0</span> items - Rs <span id="total">0</span> - Order Karo</div>

<script>
let cart=[],total=0;
function addToCart(name,price){cart.push(name);total+=price;document.getElementById('count').innerText=cart.length;document.getElementById('total').innerText=total;alert(name+" add ho gaya!");}
function checkout(){if(cart.length==0){alert("Pehle kuch add karo!");return;}let msg="Assalam-o-Alaikum Chai Adda! Mujhe order karna hai:%0A"+cart.join("%0A")+"%0ATotal: Rs "+total;window.open("https://wa.me/923001234567?text="+msg);}
function bookNow(){let n=document.getElementById('name').value;let d=document.getElementById('date').value;let s=document.getElementById('spot').value;window.open("https://wa.me/923001234567?text=Booking: "+n+" - "+s+" - "+d);}
</script>
</body>
</html>