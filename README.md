# 7eleven-order
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>7.ELEVEN - Order Now</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: black;
    color: white;
}

header {
    text-align: center;
    padding: 20px;
    font-size: 28px;
    color: red;
    font-weight: bold;
}

.menu {
    padding: 15px;
}

.item {
    display: flex;
    justify-content: space-between;
    background: #111;
    padding: 12px;
    margin: 8px 0;
    border-radius: 8px;
}

button {
    background: red;
    border: none;
    color: white;
    padding: 6px 10px;
    border-radius: 5px;
}

.cart {
    position: fixed;
    bottom: 0;
    width: 100%;
    background: #111;
    padding: 15px;
}

.order-btn {
    width: 100%;
    padding: 12px;
    font-size: 16px;
    background: red;
}
</style>
</head>

<body>

<header>7.ELEVEN</header>

<div class="menu" id="menu"></div>

<div class="cart">
    <button class="order-btn" onclick="sendOrder()">Order on WhatsApp</button>
</div>

<script>
let menuItems = [
    {name:"Papad", price:20},
    {name:"Masala Papad", price:30},
    {name:"Hot Chinese Bhel", price:100},
    {name:"Channa Koliwada", price:135},
    {name:"Veg Tikki", price:140},
    {name:"Veg Manchurian", price:145},
    {name:"Veg Crispy", price:160},
    {name:"Veg Chilly", price:160}
];

let cart = [];

function loadMenu() {
    let menuDiv = document.getElementById("menu");
    menuItems.forEach((item, index) => {
        menuDiv.innerHTML += `
        <div class="item">
            <span>${item.name} - ₹${item.price}</span>
            <button onclick="addToCart(${index})">Add</button>
        </div>`;
    });
}

function addToCart(index) {
    cart.push(menuItems[index]);
    alert(menuItems[index].name + " added!");
}

function sendOrder() {
    if(cart.length === 0){
        alert("Cart is empty!");
        return;
    }

    let message = "Hello, I want to order:%0A";
    let total = 0;

    cart.forEach(item => {
        message += item.name + " - ₹" + item.price + "%0A";
        total += item.price;
    });

    message += "%0ATotal: ₹" + total;

    window.open("https://wa.me/918265060271?text=" + message);
}

loadMenu();
</script>

</body>
</html>
