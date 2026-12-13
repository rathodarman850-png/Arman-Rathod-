<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FAIDA BAZAAR | Wear Your Identity</title>

<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Montserrat,sans-serif;color:#111;background:#fff}
header{
height:75px;display:flex;align-items:center;
justify-content:space-between;padding:0 7%;
border-bottom:1px solid #eee;background:#fff;
position:sticky;top:0;z-index:10
}
.logo{font-size:25px;font-weight:900;letter-spacing:-1.5px}
nav{display:flex;gap:28px}
nav a{text-decoration:none;color:#111;font-size:12px;font-weight:600}
nav a:hover{color:#888}
.cart-btn{background:#111;color:#fff;border:0;padding:12px 18px;cursor:pointer}
.hero{
min-height:580px;display:flex;align-items:center;
padding:70px 9%;
background:linear-gradient(90deg,rgba(0,0,0,.8),rgba(0,0,0,.05)),
url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=1600');
background-size:cover;background-position:center;
color:white
}
.hero-content{max-width:600px}
.hero small{letter-spacing:5px;font-size:12px}
.hero h1{font-size:clamp(55px,9vw,100px);font-weight:900;line-height:.95;margin:25px 0}
.hero p{font-size:14px;line-height:1.8;margin-bottom:30px}
.btn{display:inline-block;background:#fff;color:#111;text-decoration:none;padding:16px 28px;font-size:12px;font-weight:800;border:0;cursor:pointer}
.section{padding:80px 7%}
.heading{text-align:center;margin-bottom:45px}
.heading h2{font-size:36px;font-weight:900}
.heading p{font-size:11px;letter-spacing:3px;color:#888;margin-top:10px}
.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.category{height:280px;position:relative;overflow:hidden}
.category img{width:100%;height:100%;object-fit:cover;transition:.4s}
.category:hover img{transform:scale(1.06)}
.category h3{position:absolute;bottom:20px;left:20px;color:#fff;font-size:24px;text-shadow:0 2px 8px #000}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:22px}
.product{background:#f7f7f7;padding-bottom:20px}
.product img{width:100%;height:270px;object-fit:cover}
.product h3{font-size:14px;margin:17px 12px 8px}
.price{font-size:14px;font-weight:700;margin:0 12px 15px}
.product button{margin-left:12px;background:#111;color:#fff;border:0;padding:12px 17px;font-size:11px;cursor:pointer}
.product button:hover{background:#555}
.banner{background:#111;color:#fff;text-align:center;padding:65px 20px}
.banner h2{font-size:clamp(30px,6vw,55px);font-weight:900}
.banner p{margin:15px 0 25px;color:#ccc;font-size:13px}
.about{text-align:center;max-width:750px;margin:auto;line-height:2;color:#555}
footer{background:#111;color:white;padding:45px 7%;text-align:center}
footer h2{font-size:26px;font-weight:900}
footer p{font-size:11px;color:#aaa;margin-top:15px}
.cart-panel{
display:none;position:fixed;right:0;top:0;width:360px;
max-width:100%;height:100vh;background:white;z-index:30;
padding:25px;overflow:auto;box-shadow:-5px 0 20px #0002
}
.cart-panel h2{margin:20px 0}
.close{float:right;border:0;background:none;font-size:25px;cursor:pointer}
.cart-item{border-bottom:1px solid #ddd;padding:15px 0;font-size:13px}
.cart-item button{padding:5px 10px;margin:8px 5px 0 0}
.total{font-weight:800;margin:25px 0}
.checkout{width:100%;background:#111;color:white;border:0;padding:16px;cursor:pointer}
@media(max-width:900px){
.products{grid-template-columns:repeat(2,1fr)}
.categories{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px){
header{padding:0 4%;height:65px}
.logo{font-size:19px}
nav{display:none}
.hero{min-height:490px;padding:40px 7%}
.section{padding:55px 5%}
.products{gap:10px}
.product img{height:190px}
.product h3{font-size:12px}
.categories{grid-template-columns:1fr 1fr;gap:10px}
.category{height:190px}
}
</style>
</head>

<body>

<header>
<div class="logo">FAIDA BAZAAR.</div>

<nav>
<a href="#home">HOME</a>
<a href="#categories">CATEGORIES</a>
<a href="#shop">SHOP</a>
<a href="#about">ABOUT</a>
</nav>

<button class="cart-btn" onclick="toggleCart()">
BAG (<span id="count">0</span>)
</button>
</header>

<section class="hero" id="home">
<div class="hero-content">
<small>WELCOME TO FAIDA BAZAAR</small>
<h1>STYLE<br>THAT<br>MATTERS.</h1>
<p>
Discover everyday fashion. Shop modern clothing,
fresh styles and premium looks at prices you'll love.
</p>
<a href="#shop" class="btn">SHOP NOW →</a>
</div>
</section>

<section class="section" id="categories">
<div class="heading">
<h2>SHOP BY CATEGORY</h2>
<p>FIND YOUR STYLE</p>
</div>

<div class="categories">
<div class="category">
<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600" alt="T-shirts">
<h3>T-SHIRTS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600" alt="Jackets">
<h3>JACKETS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?w=600" alt="Fashion">
<h3>NEW ARRIVALS</h3>
</div>
</div>
</section>

<section class="section" id="shop">
<div class="heading">
<h2>BEST SELLERS</h2>
<p>YOUR NEXT FAVOURITE LOOK</p>
</div>

<div class="products" id="products"></div>
</section>

<section class="banner">
<h2>LESS ORDINARY.<br>MORE YOU.</h2>
<p>Fashion that speaks before you do.</p>
<a href="#shop" class="btn">EXPLORE COLLECTION</a>
</section>

<section class="section" id="about">
<div class="heading">
<h2>ABOUT FAIDA BAZAAR</h2>
<p>FASHION FOR EVERYDAY</p>
</div>
<p class="about">
FAIDA BAZAAR is all about bringing style, comfort
and value together. Discover clothing that fits
your lifestyle, expresses your personality and
makes every day a little more fashionable.
</p>
</section>

<footer>
<h2>FAIDA BAZAAR.</h2>
<p>WEAR YOUR IDENTITY.</p>
<p>© 2026 FAIDA BAZAAR. ALL RIGHTS RESERVED.</p>
</footer>

<div class="cart-panel" id="cart">
<button class="close" onclick="toggleCart()">×</button>
<h2>YOUR BAG</h2>
<div id="cart-items"></div>
<div class="total">TOTAL: ₹<span id="total">0</span></div>
<button class="checkout" onclick="checkout()">ORDER ON WHATSAPP</button>
</div>

<script>
const products=[
{id:1,name:"Classic White Tee",price:499,image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600"},
{id:2,name:"Black Oversized Tee",price:599,image:"https://images.unsplash.com/photo-1503341504253-dff4815485f1?w=600"},
{id:3,name:"Streetwear Jacket",price:1499,image:"https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600"},
{id:4,name:"Casual Fashion Shirt",price:899,image:"https://images.unsplash.com/photo-1598033129183-c4f50c736f10?w=600"}
];

let cart=[];

document.getElementById("products").innerHTML=products.map(p=>`
<div class="product">
<img src="${p.image}" alt="${p.name}">
<h3>${p.name}</h3>
<div class="price">₹${p.price}</div>
<button onclick="add(${p.id})">ADD TO BAG +</button>
</div>
`).join("");

function add(id){
let p=products.find(x=>x.id===id);
let old=cart.find(x=>x.id===id);
if(old)old.qty++;
else cart.push({...p,qty:1});
update();
}

function update(){
let total=0,count=0;
document.getElementById("cart-items").innerHTML=cart.map(p=>{
total+=p.price*p.qty;
count+=p.qty;
return `<div class="cart-item">
<strong>${p.name}</strong>
<p>₹${p.price} × ${p.qty}</p>
<button onclick="change(${p.id},-1)">−</button>
<button onclick="change(${p.id},1)">+</button>
</div>`;
}).join("");
document.getElementById("total").innerText=total;
document.getElementById("count").innerText=count;
}

function change(id,n){
let p=cart.find(x=>x.id===id);
if(!p)return;
p.qty+=n;
if(p.qty<=0)cart=cart.filter(x=>x.id!==id);
update();
}

function toggleCart(){
let c=document.getElementById("cart");
c.style.display=c.style.display==="block"?"none":"block";
}

function checkout(){
if(!cart.length){alert("Your bag is empty");return;}
const phone="919876543210";
let message="Hello FAIDA BAZAAR! I want to order:%0A";
let total=0;
cart.forEach(p=>{
message+=`${p.name} x ${p.qty} = Rs.${p.price*p.qty}%0A`;
total+=p.price*p.qty;
});
message+=`%0ATotal: Rs.${total}`;
window.open(`https://wa.me/${phone}?text=${message}`,"_blank");
}
</script>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FAIDA BAZAAR | Wear Your Identity</title>

<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Montserrat,sans-serif;color:#111;background:#fff}
header{
height:75px;display:flex;align-items:center;
justify-content:space-between;padding:0 7%;
border-bottom:1px solid #eee;background:#fff;
position:sticky;top:0;z-index:10
}
.logo{font-size:25px;font-weight:900;letter-spacing:-1.5px}
nav{display:flex;gap:28px}
nav a{text-decoration:none;color:#111;font-size:12px;font-weight:600}
nav a:hover{color:#888}
.cart-btn{background:#111;color:#fff;border:0;padding:12px 18px;cursor:pointer}
.hero{
min-height:580px;display:flex;align-items:center;
padding:70px 9%;
background:linear-gradient(90deg,rgba(0,0,0,.8),rgba(0,0,0,.05)),
url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=1600');
background-size:cover;background-position:center;
color:white
}
.hero-content{max-width:600px}
.hero small{letter-spacing:5px;font-size:12px}
.hero h1{font-size:clamp(55px,9vw,100px);font-weight:900;line-height:.95;margin:25px 0}
.hero p{font-size:14px;line-height:1.8;margin-bottom:30px}
.btn{display:inline-block;background:#fff;color:#111;text-decoration:none;padding:16px 28px;font-size:12px;font-weight:800;border:0;cursor:pointer}
.section{padding:80px 7%}
.heading{text-align:center;margin-bottom:45px}
.heading h2{font-size:36px;font-weight:900}
.heading p{font-size:11px;letter-spacing:3px;color:#888;margin-top:10px}
.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.category{height:280px;position:relative;overflow:hidden}
.category img{width:100%;height:100%;object-fit:cover;transition:.4s}
.category:hover img{transform:scale(1.06)}
.category h3{position:absolute;bottom:20px;left:20px;color:#fff;font-size:24px;text-shadow:0 2px 8px #000}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:22px}
.product{background:#f7f7f7;padding-bottom:20px}
.product img{width:100%;height:270px;object-fit:cover}
.product h3{font-size:14px;margin:17px 12px 8px}
.price{font-size:14px;font-weight:700;margin:0 12px 15px}
.product button{margin-left:12px;background:#111;color:#fff;border:0;padding:12px 17px;font-size:11px;cursor:pointer}
.product button:hover{background:#555}
.banner{background:#111;color:#fff;text-align:center;padding:65px 20px}
.banner h2{font-size:clamp(30px,6vw,55px);font-weight:900}
.banner p{margin:15px 0 25px;color:#ccc;font-size:13px}
.about{text-align:center;max-width:750px;margin:auto;line-height:2;color:#555}
footer{background:#111;color:white;padding:45px 7%;text-align:center}
footer h2{font-size:26px;font-weight:900}
footer p{font-size:11px;color:#aaa;margin-top:15px}
.cart-panel{
display:none;position:fixed;right:0;top:0;width:360px;
max-width:100%;height:100vh;background:white;z-index:30;
padding:25px;overflow:auto;box-shadow:-5px 0 20px #0002
}
.cart-panel h2{margin:20px 0}
.close{float:right;border:0;background:none;font-size:25px;cursor:pointer}
.cart-item{border-bottom:1px solid #ddd;padding:15px 0;font-size:13px}
.cart-item button{padding:5px 10px;margin:8px 5px 0 0}
.total{font-weight:800;margin:25px 0}
.checkout{width:100%;background:#111;color:white;border:0;padding:16px;cursor:pointer}
@media(max-width:900px){
.products{grid-template-columns:repeat(2,1fr)}
.categories{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px){
header{padding:0 4%;height:65px}
.logo{font-size:19px}
nav{display:none}
.hero{min-height:490px;padding:40px 7%}
.section{padding:55px 5%}
.products{gap:10px}
.product img{height:190px}
.product h3{font-size:12px}
.categories{grid-template-columns:1fr 1fr;gap:10px}
.category{height:190px}
}
</style>
</head>

<body>

<header>
<div class="logo">FAIDA BAZAAR.</div>

<nav>
<a href="#home">HOME</a>
<a href="#categories">CATEGORIES</a>
<a href="#shop">SHOP</a>
<a href="#about">ABOUT</a>
</nav>

<button class="cart-btn" onclick="toggleCart()">
BAG (<span id="count">0</span>)
</button>
</header>

<section class="hero" id="home">
<div class="hero-content">
<small>WELCOME TO FAIDA BAZAAR</small>
<h1>STYLE<br>THAT<br>MATTERS.</h1>
<p>
Discover everyday fashion. Shop modern clothing,
fresh styles and premium looks at prices you'll love.
</p>
<a href="#shop" class="btn">SHOP NOW →</a>
</div>
</section>

<section class="section" id="categories">
<div class="heading">
<h2>SHOP BY CATEGORY</h2>
<p>FIND YOUR STYLE</p>
</div>

<div class="categories">
<div class="category">
<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600" alt="T-shirts">
<h3>T-SHIRTS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600" alt="Jackets">
<h3>JACKETS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?w=600" alt="Fashion">
<h3>NEW ARRIVALS</h3>
</div>
</div>
</section>

<section class="section" id="shop">
<div class="heading">
<h2>BEST SELLERS</h2>
<p>YOUR NEXT FAVOURITE LOOK</p>
</div>

<div class="products" id="products"></div>
</section>

<section class="banner">
<h2>LESS ORDINARY.<br>MORE YOU.</h2>
<p>Fashion that speaks before you do.</p>
<a href="#shop" class="btn">EXPLORE COLLECTION</a>
</section>

<section class="section" id="about">
<div class="heading">
<h2>ABOUT FAIDA BAZAAR</h2>
<p>FASHION FOR EVERYDAY</p>
</div>
<p class="about">
FAIDA BAZAAR is all about bringing style, comfort
and value together. Discover clothing that fits
your lifestyle, expresses your personality and
makes every day a little more fashionable.
</p>
</section>

<footer>
<h2>FAIDA BAZAAR.</h2>
<p>WEAR YOUR IDENTITY.</p>
<p>© 2026 FAIDA BAZAAR. ALL RIGHTS RESERVED.</p>
</footer>

<div class="cart-panel" id="cart">
<button class="close" onclick="toggleCart()">×</button>
<h2>YOUR BAG</h2>
<div id="cart-items"></div>
<div class="total">TOTAL: ₹<span id="total">0</span></div>
<button class="checkout" onclick="checkout()">ORDER ON WHATSAPP</button>
</div>

<script>
const products=[
{id:1,name:"Classic White Tee",price:499,image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600"},
{id:2,name:"Black Oversized Tee",price:599,image:"https://images.unsplash.com/photo-1503341504253-dff4815485f1?w=600"},
{id:3,name:"Streetwear Jacket",price:1499,image:"https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600"},
{id:4,name:"Casual Fashion Shirt",price:899,image:"https://images.unsplash.com/photo-1598033129183-c4f50c736f10?w=600"}
];

let cart=[];

document.getElementById("products").innerHTML=products.map(p=>`
<div class="product">
<img src="${p.image}" alt="${p.name}">
<h3>${p.name}</h3>
<div class="price">₹${p.price}</div>
<button onclick="add(${p.id})">ADD TO BAG +</button>
</div>
`).join("");

function add(id){
let p=products.find(x=>x.id===id);
let old=cart.find(x=>x.id===id);
if(old)old.qty++;
else cart.push({...p,qty:1});
update();
}

function update(){
let total=0,count=0;
document.getElementById("cart-items").innerHTML=cart.map(p=>{
total+=p.price*p.qty;
count+=p.qty;
return `<div class="cart-item">
<strong>${p.name}</strong>
<p>₹${p.price} × ${p.qty}</p>
<button onclick="change(${p.id},-1)">−</button>
<button onclick="change(${p.id},1)">+</button>
</div>`;
}).join("");
document.getElementById("total").innerText=total;
document.getElementById("count").innerText=count;
}

function change(id,n){
let p=cart.find(x=>x.id===id);
if(!p)return;
p.qty+=n;
if(p.qty<=0)cart=cart.filter(x=>x.id!==id);
update();
}

function toggleCart(){
let c=document.getElementById("cart");
c.style.display=c.style.display==="block"?"none":"block";
}

function checkout(){
if(!cart.length){alert("Your bag is empty");return;}
const phone="919876543210";
let message="Hello FAIDA BAZAAR! I want to order:%0A";
let total=0;
cart.forEach(p=>{
message+=`${p.name} x ${p.qty} = Rs.${p.price*p.qty}%0A`;
total+=p.price*p.qty;
});
message+=`%0ATotal: Rs.${total}`;
window.open(`https://wa.me/${phone}?text=${message}`,"_blank");
}
</script>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FAIDA BAZAAR | Wear Your Identity</title>

<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Montserrat,sans-serif;color:#111;background:#fff}
header{
height:75px;display:flex;align-items:center;
justify-content:space-between;padding:0 7%;
border-bottom:1px solid #eee;background:#fff;
position:sticky;top:0;z-index:10
}
.logo{font-size:25px;font-weight:900;letter-spacing:-1.5px}
nav{display:flex;gap:28px}
nav a{text-decoration:none;color:#111;font-size:12px;font-weight:600}
nav a:hover{color:#888}
.cart-btn{background:#111;color:#fff;border:0;padding:12px 18px;cursor:pointer}
.hero{
min-height:580px;display:flex;align-items:center;
padding:70px 9%;
background:linear-gradient(90deg,rgba(0,0,0,.8),rgba(0,0,0,.05)),
url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=1600');
background-size:cover;background-position:center;
color:white
}
.hero-content{max-width:600px}
.hero small{letter-spacing:5px;font-size:12px}
.hero h1{font-size:clamp(55px,9vw,100px);font-weight:900;line-height:.95;margin:25px 0}
.hero p{font-size:14px;line-height:1.8;margin-bottom:30px}
.btn{display:inline-block;background:#fff;color:#111;text-decoration:none;padding:16px 28px;font-size:12px;font-weight:800;border:0;cursor:pointer}
.section{padding:80px 7%}
.heading{text-align:center;margin-bottom:45px}
.heading h2{font-size:36px;font-weight:900}
.heading p{font-size:11px;letter-spacing:3px;color:#888;margin-top:10px}
.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.category{height:280px;position:relative;overflow:hidden}
.category img{width:100%;height:100%;object-fit:cover;transition:.4s}
.category:hover img{transform:scale(1.06)}
.category h3{position:absolute;bottom:20px;left:20px;color:#fff;font-size:24px;text-shadow:0 2px 8px #000}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:22px}
.product{background:#f7f7f7;padding-bottom:20px}
.product img{width:100%;height:270px;object-fit:cover}
.product h3{font-size:14px;margin:17px 12px 8px}
.price{font-size:14px;font-weight:700;margin:0 12px 15px}
.product button{margin-left:12px;background:#111;color:#fff;border:0;padding:12px 17px;font-size:11px;cursor:pointer}
.product button:hover{background:#555}
.banner{background:#111;color:#fff;text-align:center;padding:65px 20px}
.banner h2{font-size:clamp(30px,6vw,55px);font-weight:900}
.banner p{margin:15px 0 25px;color:#ccc;font-size:13px}
.about{text-align:center;max-width:750px;margin:auto;line-height:2;color:#555}
footer{background:#111;color:white;padding:45px 7%;text-align:center}
footer h2{font-size:26px;font-weight:900}
footer p{font-size:11px;color:#aaa;margin-top:15px}
.cart-panel{
display:none;position:fixed;right:0;top:0;width:360px;
max-width:100%;height:100vh;background:white;z-index:30;
padding:25px;overflow:auto;box-shadow:-5px 0 20px #0002
}
.cart-panel h2{margin:20px 0}
.close{float:right;border:0;background:none;font-size:25px;cursor:pointer}
.cart-item{border-bottom:1px solid #ddd;padding:15px 0;font-size:13px}
.cart-item button{padding:5px 10px;margin:8px 5px 0 0}
.total{font-weight:800;margin:25px 0}
.checkout{width:100%;background:#111;color:white;border:0;padding:16px;cursor:pointer}
@media(max-width:900px){
.products{grid-template-columns:repeat(2,1fr)}
.categories{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px){
header{padding:0 4%;height:65px}
.logo{font-size:19px}
nav{display:none}
.hero{min-height:490px;padding:40px 7%}
.section{padding:55px 5%}
.products{gap:10px}
.product img{height:190px}
.product h3{font-size:12px}
.categories{grid-template-columns:1fr 1fr;gap:10px}
.category{height:190px}
}
</style>
</head>

<body>

<header>
<div class="logo">FAIDA BAZAAR.</div>

<nav>
<a href="#home">HOME</a>
<a href="#categories">CATEGORIES</a>
<a href="#shop">SHOP</a>
<a href="#about">ABOUT</a>
</nav>

<button class="cart-btn" onclick="toggleCart()">
BAG (<span id="count">0</span>)
</button>
</header>

<section class="hero" id="home">
<div class="hero-content">
<small>WELCOME TO FAIDA BAZAAR</small>
<h1>STYLE<br>THAT<br>MATTERS.</h1>
<p>
Discover everyday fashion. Shop modern clothing,
fresh styles and premium looks at prices you'll love.
</p>
<a href="#shop" class="btn">SHOP NOW →</a>
</div>
</section>

<section class="section" id="categories">
<div class="heading">
<h2>SHOP BY CATEGORY</h2>
<p>FIND YOUR STYLE</p>
</div>

<div class="categories">
<div class="category">
<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600" alt="T-shirts">
<h3>T-SHIRTS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600" alt="Jackets">
<h3>JACKETS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?w=600" alt="Fashion">
<h3>NEW ARRIVALS</h3>
</div>
</div>
</section>

<section class="section" id="shop">
<div class="heading">
<h2>BEST SELLERS</h2>
<p>YOUR NEXT FAVOURITE LOOK</p>
</div>

<div class="products" id="products"></div>
</section>

<section class="banner">
<h2>LESS ORDINARY.<br>MORE YOU.</h2>
<p>Fashion that speaks before you do.</p>
<a href="#shop" class="btn">EXPLORE COLLECTION</a>
</section>

<section class="section" id="about">
<div class="heading">
<h2>ABOUT FAIDA BAZAAR</h2>
<p>FASHION FOR EVERYDAY</p>
</div>
<p class="about">
FAIDA BAZAAR is all about bringing style, comfort
and value together. Discover clothing that fits
your lifestyle, expresses your personality and
makes every day a little more fashionable.
</p>
</section>

<footer>
<h2>FAIDA BAZAAR.</h2>
<p>WEAR YOUR IDENTITY.</p>
<p>© 2026 FAIDA BAZAAR. ALL RIGHTS RESERVED.</p>
</footer>

<div class="cart-panel" id="cart">
<button class="close" onclick="toggleCart()">×</button>
<h2>YOUR BAG</h2>
<div id="cart-items"></div>
<div class="total">TOTAL: ₹<span id="total">0</span></div>
<button class="checkout" onclick="checkout()">ORDER ON WHATSAPP</button>
</div>

<script>
const products=[
{id:1,name:"Classic White Tee",price:499,image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600"},
{id:2,name:"Black Oversized Tee",price:599,image:"https://images.unsplash.com/photo-1503341504253-dff4815485f1?w=600"},
{id:3,name:"Streetwear Jacket",price:1499,image:"https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600"},
{id:4,name:"Casual Fashion Shirt",price:899,image:"https://images.unsplash.com/photo-1598033129183-c4f50c736f10?w=600"}
];

let cart=[];

document.getElementById("products").innerHTML=products.map(p=>`
<div class="product">
<img src="${p.image}" alt="${p.name}">
<h3>${p.name}</h3>
<div class="price">₹${p.price}</div>
<button onclick="add(${p.id})">ADD TO BAG +</button>
</div>
`).join("");

function add(id){
let p=products.find(x=>x.id===id);
let old=cart.find(x=>x.id===id);
if(old)old.qty++;
else cart.push({...p,qty:1});
update();
}

function update(){
let total=0,count=0;
document.getElementById("cart-items").innerHTML=cart.map(p=>{
total+=p.price*p.qty;
count+=p.qty;
return `<div class="cart-item">
<strong>${p.name}</strong>
<p>₹${p.price} × ${p.qty}</p>
<button onclick="change(${p.id},-1)">−</button>
<button onclick="change(${p.id},1)">+</button>
</div>`;
}).join("");
document.getElementById("total").innerText=total;
document.getElementById("count").innerText=count;
}

function change(id,n){
let p=cart.find(x=>x.id===id);
if(!p)return;
p.qty+=n;
if(p.qty<=0)cart=cart.filter(x=>x.id!==id);
update();
}

function toggleCart(){
let c=document.getElementById("cart");
c.style.display=c.style.display==="block"?"none":"block";
}

function checkout(){
if(!cart.length){alert("Your bag is empty");return;}
const phone="919876543210";
let message="Hello FAIDA BAZAAR! I want to order:%0A";
let total=0;
cart.forEach(p=>{
message+=`${p.name} x ${p.qty} = Rs.${p.price*p.qty}%0A`;
total+=p.price*p.qty;
});
message+=`%0ATotal: Rs.${total}`;
window.open(`https://wa.me/${phone}?text=${message}`,"_blank");
}
</script>

</body>
</html><!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FAIDA BAZAAR | Wear Your Identity</title>

<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{font-family:Montserrat,sans-serif;color:#111;background:#fff}
header{
height:75px;display:flex;align-items:center;
justify-content:space-between;padding:0 7%;
border-bottom:1px solid #eee;background:#fff;
position:sticky;top:0;z-index:10
}
.logo{font-size:25px;font-weight:900;letter-spacing:-1.5px}
nav{display:flex;gap:28px}
nav a{text-decoration:none;color:#111;font-size:12px;font-weight:600}
nav a:hover{color:#888}
.cart-btn{background:#111;color:#fff;border:0;padding:12px 18px;cursor:pointer}
.hero{
min-height:580px;display:flex;align-items:center;
padding:70px 9%;
background:linear-gradient(90deg,rgba(0,0,0,.8),rgba(0,0,0,.05)),
url('https://images.unsplash.com/photo-1523398002811-999ca8dec234?w=1600');
background-size:cover;background-position:center;
color:white
}
.hero-content{max-width:600px}
.hero small{letter-spacing:5px;font-size:12px}
.hero h1{font-size:clamp(55px,9vw,100px);font-weight:900;line-height:.95;margin:25px 0}
.hero p{font-size:14px;line-height:1.8;margin-bottom:30px}
.btn{display:inline-block;background:#fff;color:#111;text-decoration:none;padding:16px 28px;font-size:12px;font-weight:800;border:0;cursor:pointer}
.section{padding:80px 7%}
.heading{text-align:center;margin-bottom:45px}
.heading h2{font-size:36px;font-weight:900}
.heading p{font-size:11px;letter-spacing:3px;color:#888;margin-top:10px}
.categories{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.category{height:280px;position:relative;overflow:hidden}
.category img{width:100%;height:100%;object-fit:cover;transition:.4s}
.category:hover img{transform:scale(1.06)}
.category h3{position:absolute;bottom:20px;left:20px;color:#fff;font-size:24px;text-shadow:0 2px 8px #000}
.products{display:grid;grid-template-columns:repeat(4,1fr);gap:22px}
.product{background:#f7f7f7;padding-bottom:20px}
.product img{width:100%;height:270px;object-fit:cover}
.product h3{font-size:14px;margin:17px 12px 8px}
.price{font-size:14px;font-weight:700;margin:0 12px 15px}
.product button{margin-left:12px;background:#111;color:#fff;border:0;padding:12px 17px;font-size:11px;cursor:pointer}
.product button:hover{background:#555}
.banner{background:#111;color:#fff;text-align:center;padding:65px 20px}
.banner h2{font-size:clamp(30px,6vw,55px);font-weight:900}
.banner p{margin:15px 0 25px;color:#ccc;font-size:13px}
.about{text-align:center;max-width:750px;margin:auto;line-height:2;color:#555}
footer{background:#111;color:white;padding:45px 7%;text-align:center}
footer h2{font-size:26px;font-weight:900}
footer p{font-size:11px;color:#aaa;margin-top:15px}
.cart-panel{
display:none;position:fixed;right:0;top:0;width:360px;
max-width:100%;height:100vh;background:white;z-index:30;
padding:25px;overflow:auto;box-shadow:-5px 0 20px #0002
}
.cart-panel h2{margin:20px 0}
.close{float:right;border:0;background:none;font-size:25px;cursor:pointer}
.cart-item{border-bottom:1px solid #ddd;padding:15px 0;font-size:13px}
.cart-item button{padding:5px 10px;margin:8px 5px 0 0}
.total{font-weight:800;margin:25px 0}
.checkout{width:100%;background:#111;color:white;border:0;padding:16px;cursor:pointer}
@media(max-width:900px){
.products{grid-template-columns:repeat(2,1fr)}
.categories{grid-template-columns:repeat(2,1fr)}
}
@media(max-width:600px){
header{padding:0 4%;height:65px}
.logo{font-size:19px}
nav{display:none}
.hero{min-height:490px;padding:40px 7%}
.section{padding:55px 5%}
.products{gap:10px}
.product img{height:190px}
.product h3{font-size:12px}
.categories{grid-template-columns:1fr 1fr;gap:10px}
.category{height:190px}
}
</style>
</head>

<body>

<header>
<div class="logo">FAIDA BAZAAR.</div>

<nav>
<a href="#home">HOME</a>
<a href="#categories">CATEGORIES</a>
<a href="#shop">SHOP</a>
<a href="#about">ABOUT</a>
</nav>

<button class="cart-btn" onclick="toggleCart()">
BAG (<span id="count">0</span>)
</button>
</header>

<section class="hero" id="home">
<div class="hero-content">
<small>WELCOME TO FAIDA BAZAAR</small>
<h1>STYLE<br>THAT<br>MATTERS.</h1>
<p>
Discover everyday fashion. Shop modern clothing,
fresh styles and premium looks at prices you'll love.
</p>
<a href="#shop" class="btn">SHOP NOW →</a>
</div>
</section>

<section class="section" id="categories">
<div class="heading">
<h2>SHOP BY CATEGORY</h2>
<p>FIND YOUR STYLE</p>
</div>

<div class="categories">
<div class="category">
<img src="https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600" alt="T-shirts">
<h3>T-SHIRTS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600" alt="Jackets">
<h3>JACKETS</h3>
</div>
<div class="category">
<img src="https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?w=600" alt="Fashion">
<h3>NEW ARRIVALS</h3>
</div>
</div>
</section>

<section class="section" id="shop">
<div class="heading">
<h2>BEST SELLERS</h2>
<p>YOUR NEXT FAVOURITE LOOK</p>
</div>

<div class="products" id="products"></div>
</section>

<section class="banner">
<h2>LESS ORDINARY.<br>MORE YOU.</h2>
<p>Fashion that speaks before you do.</p>
<a href="#shop" class="btn">EXPLORE COLLECTION</a>
</section>

<section class="section" id="about">
<div class="heading">
<h2>ABOUT FAIDA BAZAAR</h2>
<p>FASHION FOR EVERYDAY</p>
</div>
<p class="about">
FAIDA BAZAAR is all about bringing style, comfort
and value together. Discover clothing that fits
your lifestyle, expresses your personality and
makes every day a little more fashionable.
</p>
</section>

<footer>
<h2>FAIDA BAZAAR.</h2>
<p>WEAR YOUR IDENTITY.</p>
<p>© 2026 FAIDA BAZAAR. ALL RIGHTS RESERVED.</p>
</footer>

<div class="cart-panel" id="cart">
<button class="close" onclick="toggleCart()">×</button>
<h2>YOUR BAG</h2>
<div id="cart-items"></div>
<div class="total">TOTAL: ₹<span id="total">0</span></div>
<button class="checkout" onclick="checkout()">ORDER ON WHATSAPP</button>
</div>

<script>
const products=[
{id:1,name:"Classic White Tee",price:499,image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=600"},
{id:2,name:"Black Oversized Tee",price:599,image:"https://images.unsplash.com/photo-1503341504253-dff4815485f1?w=600"},
{id:3,name:"Streetwear Jacket",price:1499,image:"https://images.unsplash.com/photo-1551028719-00167b16eac5?w=600"},
{id:4,name:"Casual Fashion Shirt",price:899,image:"https://images.unsplash.com/photo-1598033129183-c4f50c736f10?w=600"}
];

let cart=[];

document.getElementById("products").innerHTML=products.map(p=>`
<div class="product">
<img src="${p.image}" alt="${p.name}">
<h3>${p.name}</h3>
<div class="price">₹${p.price}</div>
<button onclick="add(${p.id})">ADD TO BAG +</button>
</div>
`).join("");

function add(id){
let p=products.find(x=>x.id===id);
let old=cart.find(x=>x.id===id);
if(old)old.qty++;
else cart.push({...p,qty:1});
update();
}

function update(){
let total=0,count=0;
document.getElementById("cart-items").innerHTML=cart.map(p=>{
total+=p.price*p.qty;
count+=p.qty;
return `<div class="cart-item">
<strong>${p.name}</strong>
<p>₹${p.price} × ${p.qty}</p>
<button onclick="change(${p.id},-1)">−</button>
<button onclick="change(${p.id},1)">+</button>
</div>`;
}).join("");
document.getElementById("total").innerText=total;
document.getElementById("count").innerText=count;
}

function change(id,n){
let p=cart.find(x=>x.id===id);
if(!p)return;
p.qty+=n;
if(p.qty<=0)cart=cart.filter(x=>x.id!==id);
update();
}

function toggleCart(){
let c=document.getElementById("cart");
c.style.display=c.style.display==="block"?"none":"block";
}

function checkout(){
if(!cart.length){alert("Your bag is empty");return;}
const phone="919876543210";
let message="Hello FAIDA BAZAAR! I want to order:%0A";
let total=0;
cart.forEach(p=>{
message+=`${p.name} x ${p.qty} = Rs.${p.price*p.qty}%0A`;
total+=p.price*p.qty;
});
message+=`%0ATotal: Rs.${total}`;
window.open(`https://wa.me/${phone}?text=${message}`,"_blank");
}
</script>

</body>
</html>
