<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>xuan.vn - SIÊU SHOP</title>

<style>
body{
margin:0;
font-family:Arial;
background:#f5f5f5;
}

header{
background:#ee4d2d;
color:white;
padding:15px;
display:flex;
align-items:center;
justify-content:center;
}

.search{
width:60%;
}

.search input{
width:100%;
padding:10px;
border:none;
border-radius:5px;
}

.cart-btn{
position:absolute;
right:20px;
top:15px;
background:white;
padding:8px 15px;
border-radius:8px;
cursor:pointer;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fill,minmax(180px,1fr));
gap:15px;
padding:20px;
}

.product{
background:white;
border-radius:10px;
padding:10px;
box-shadow:0 0 5px rgba(0,0,0,0.1);
text-align:center;
}

.product img{
width:100%;
border-radius:5px;
}

.price{
color:#ee4d2d;
font-weight:bold;
}

button{
background:#ee4d2d;
color:white;
border:none;
padding:8px;
border-radius:5px;
cursor:pointer;
}

.cart{
display:none;
position:fixed;
right:20px;
top:70px;
width:320px;
background:white;
border-radius:10px;
padding:15px;
box-shadow:0 0 10px rgba(0,0,0,0.3);
max-height:400px;
overflow:auto;
}

.cart-item{
display:flex;
justify-content:space-between;
margin-bottom:10px;
}

.qty button{
padding:2px 6px;
}

footer{
background:#222;
color:white;
text-align:center;
padding:15px;
margin-top:20px;
}

.qr{
text-align:center;
margin-top:10px;
}

</style>
</head>

<body>

<header>

<h2>xuan.vn</h2>

<div class="search">
<input type="text" placeholder="Tìm sản phẩm..." onkeyup="searchProduct(this.value)">
</div>

<div class="cart-btn" onclick="toggleCart()">
🛒 <span id="cart-count">0</span>
</div>

</header>

<div class="cart" id="cart">

<h3>Giỏ hàng</h3>

<div id="cart-items"></div>

<hr>

<strong>Tổng: <span id="total">0</span> đ</strong>

<div class="qr">
<p>Thanh toán QR</p>
<img src="https://api.qrserver.com/v1/create-qr-code/?size=150x150&data=ThanhToanXuanVN">
</div>

</div>

<div class="products">

<div class="product">
<img src="https://via.placeholder.com/200">
<h4>Áo thun nam</h4>
<p class="price">150000 đ</p>
<button onclick="addToCart('Áo thun nam',150000)">Thêm giỏ</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/200">
<h4>Giày thể thao</h4>
<p class="price">500000 đ</p>
<button onclick="addToCart('Giày thể thao',500000)">Thêm giỏ</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/200">
<h4>Balo du lịch</h4>
<p class="price">300000 đ</p>
<button onclick="addToCart('Balo du lịch',300000)">Thêm giỏ</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/200">
<h4>Đồng hồ nam</h4>
<p class="price">700000 đ</p>
<button onclick="addToCart('Đồng hồ nam',700000)">Thêm giỏ</button>
</div>

</div>

<footer>
© 2026 xuan.vn
</footer>

<script>

let cart = JSON.parse(localStorage.getItem("cart")) || []

function saveCart(){
localStorage.setItem("cart",JSON.stringify(cart))
}

function addToCart(name,price){

let item=cart.find(p=>p.name===name)

if(item){
item.qty++
}else{
cart.push({name,price,qty:1})
}

saveCart()
updateCart()

}

function changeQty(name,delta){

let item=cart.find(p=>p.name===name)

item.qty+=delta

if(item.qty<=0){
cart=cart.filter(p=>p.name!==name)
}

saveCart()
updateCart()

}

function updateCart(){

let items=document.getElementById("cart-items")
items.innerHTML=""

let total=0

cart.forEach(p=>{

total+=p.price*p.qty

let div=document.createElement("div")
div.className="cart-item"

div.innerHTML=`
<div>
${p.name}
<div class="qty">
<button onclick="changeQty('${p.name}',-1)">-</button>
${p.qty}
<button onclick="changeQty('${p.name}',1)">+</button>
</div>
</div>
<span>${p.price*p.qty}đ</span>
`

items.appendChild(div)

})

document.getElementById("cart-count").innerText=cart.length
document.getElementById("total").innerText=total

}

function toggleCart(){

let box=document.getElementById("cart")

box.style.display=box.style.display==="block"?"none":"block"

}

function searchProduct(text){

let products=document.querySelectorAll(".product")

products.forEach(p=>{

let name=p.querySelector("h4").innerText.toLowerCase()

if(name.includes(text.toLowerCase())){
p.style.display="block"
}else{
p.style.display="none"
}

})

}

updateCart()

</script>

</body>
</html># khaxuan
Mua bán nhanh
