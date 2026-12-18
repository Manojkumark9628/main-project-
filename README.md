<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Velocity Motors | Premium Bike Showroom</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', sans-serif;
    scroll-behavior: smooth;
}

body {
    background: #090d16;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 7%;
    background: #101827;
    position: sticky;
    top: 0;
    z-index: 100;
    border-bottom: 1px solid #27364b;
}

.logo {
    font-size: 27px;
    font-weight: 900;
    color: #ff4d24;
}

.logo span { color: white; }

nav a {
    color: white;
    text-decoration: none;
    margin-left: 25px;
    transition: .3s;
}

nav a:hover { color: #ff4d24; }

.hero {
    min-height: 540px;
    display: flex;
    align-items: center;
    padding: 70px 8%;
    background:
    linear-gradient(90deg,rgba(5,10,20,.95),rgba(5,10,20,.35)),
    url('https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=1600');
    background-size: cover;
    background-position: center;
}

.hero-content { max-width: 650px; }

.hero h1 {
    font-size: clamp(42px,7vw,76px);
    line-height: 1.05;
}

.hero h1 span { color: #ff4d24; }

.hero p {
    color: #d0d4dc;
    margin: 22px 0;
    font-size: 17px;
}

.btn {
    display: inline-block;
    padding: 14px 28px;
    background: #ff4d24;
    border: none;
    color: white;
    border-radius: 7px;
    text-decoration: none;
    font-weight: bold;
    cursor: pointer;
    transition: .3s;
}

.btn:hover {
    background: white;
    color: #ff4d24;
    transform: translateY(-4px);
}

.section {
    padding: 75px 7%;
}

.section-title {
    text-align: center;
    font-size: 36px;
    margin-bottom: 12px;
}

.section-title span { color: #ff4d24; }

.subtitle {
    text-align: center;
    color: #9da9ba;
    margin-bottom: 35px;
}

.filters {
    display: flex;
    gap: 12px;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 25px;
}

.filters button {
    background: #172235;
    border: 1px solid #35445a;
    color: white;
    padding: 10px 20px;
    border-radius: 25px;
    cursor: pointer;
}

.filters button.active,
.filters button:hover {
    background: #ff4d24;
    border-color: #ff4d24;
}

.search {
    display: block;
    width: min(450px,100%);
    margin: 0 auto 35px;
    padding: 14px;
    border-radius: 8px;
    border: 1px solid #35445a;
    background: #131e30;
    color: white;
    outline: none;
}

.bike-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(250px,1fr));
    gap: 25px;
}

.bike-card {
    background: #131e30;
    border: 1px solid #27364b;
    border-radius: 14px;
    overflow: hidden;
    transition: .35s;
}

.bike-card:hover {
    transform: translateY(-9px);
    border-color: #ff4d24;
    box-shadow: 0 15px 35px #0008;
}

.bike-card img {
    width: 100%;
    height: 205px;
    object-fit: cover;
    transition: .5s;
}

.bike-card:hover img { transform: scale(1.06); }

.bike-info { padding: 20px; }

.category {
    color: #ff795a;
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 2px;
}

.bike-info h3 {
    font-size: 22px;
    margin: 8px 0;
}

.specs {
    color: #aeb8c7;
    font-size: 13px;
    margin: 12px 0;
}

.price {
    color: #ff5935;
    font-size: 23px;
    font-weight: bold;
    margin-bottom: 15px;
}

.bike-info button {
    width: 100%;
}

.empty {
    grid-column: 1/-1;
    text-align: center;
    color: #aaa;
    padding: 30px;
}

.features {
    background: #111b2b;
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
    gap: 20px;
    text-align: center;
}

.feature {
    padding: 30px 15px;
    border: 1px solid #293950;
    border-radius: 12px;
}

.feature .icon { font-size: 40px; }
.feature h3 { margin: 15px 0; color: #ff5935; }
.feature p { color: #abb5c5; }

.booking {
    background: linear-gradient(135deg,#172235,#0c111c);
    border-radius: 18px;
    padding: 40px;
    max-width: 650px;
    margin: auto;
}

.booking input, .booking select {
    width: 100%;
    padding: 14px;
    margin: 10px 0;
    border-radius: 7px;
    border: 1px solid #35445a;
    background: #0b1422;
    color: white;
}

.booking button { width: 100%; margin-top: 12px; }

footer {
    text-align: center;
    padding: 30px;
    background: #050911;
    color: #9da9ba;
}

.modal {
    display: none;
    position: fixed;
    inset: 0;
    background: #000c;
    z-index: 200;
    align-items: center;
    justify-content: center;
    padding: 20px;
}

.modal-content {
    background: #172235;
    padding: 30px;
    max-width: 450px;
    width: 100%;
    border-radius: 15px;
    border: 1px solid #ff4d24;
}

.modal-content h2 { color: #ff5935; margin-bottom: 15px; }
.modal-content p { margin: 12px 0; color: #d1d8e3; }
.close { float: right; cursor: pointer; font-size: 25px; }

@media(max-width:650px) {
    header { flex-direction: column; gap: 15px; }
    nav a { margin: 0 7px; font-size: 13px; }
    .hero { min-height: 450px; }
    .section { padding: 55px 5%; }
    .booking { padding: 22px; }
}
</style>
</head>

<body>

<header>
    <div class="logo">VELOCITY<span> MOTORS.</span></div>
    <nav>
        <a href="#home">Home</a>
        <a href="#bikes">Bikes</a>
        <a href="#services">Services</a>
        <a href="#booking">Test Ride</a>
    </nav>
</header>

<section class="hero" id="home">
    <div class="hero-content">
        <h1>RIDE YOUR<br><span>DREAM.</span></h1>
        <p>Discover premium motorcycles. Experience power, freedom and unmatched performance with Velocity Motors.</p>
        <a href="#bikes" class="btn">EXPLORE COLLECTION</a>
    </div>
</section>

<section class="section" id="bikes">
    <h2 class="section-title">OUR <span>COLLECTION</span></h2>
    <p class="subtitle">Find the perfect machine for your next adventure.</p>

    <input class="search" id="search" placeholder="🔍 Search your favourite bike..." oninput="renderBikes()">

    <div class="filters">
        <button class="active" onclick="filterBikes('All',this)">All Bikes</button>
        <button onclick="filterBikes('Sport',this)">Sport</button>
        <button onclick="filterBikes('Cruiser',this)">Cruiser</button>
        <button onclick="filterBikes('Adventure',this)">Adventure</button>
        <button onclick="filterBikes('Street',this)">Street</button>
    </div>

    <div class="bike-grid" id="bikeGrid"></div>
</section>

<section class="section features" id="services">
    <div class="feature">
        <div class="icon">🏍️</div>
        <h3>Premium Collection</h3>
        <p>Explore exciting motorcycle collections.</p>
    </div>
    <div class="feature">
        <div class="icon">🔧</div>
        <h3>Expert Service</h3>
        <p>Professional bike maintenance support.</p>
    </div>
    <div class="feature">
        <div class="icon">💳</div>
        <h3>Easy Finance</h3>
        <p>Explore flexible finance options.</p>
    </div>
    <div class="feature">
        <div class="icon">🛡️</div>
        <h3>Warranty Support</h3>
        <p>Get support for your motorcycle.</p>
    </div>
</section>

<section class="section" id="booking">
    <h2 class="section-title">BOOK A <span>TEST RIDE</span></h2>
    <p class="subtitle">Experience your dream bike before you buy.</p>

    <form class="booking" onsubmit="bookRide(event)">
        <input type="text" id="customer" placeholder="Your Full Name" required>
        <input type="tel" id="phone" placeholder="Mobile Number" pattern="[0-9]{10}" required>
        <select id="selectedBike" required>
            <option value="">Select Your Bike</option>
        </select>
        <input type="date" id="rideDate" required>
        <button class="btn" type="submit">CONFIRM TEST RIDE</button>
    </form>
</section>

<div class="modal" id="bikeModal" onclick="closeOutside(event)">
    <div class="modal-content">
        <span class="close" onclick="closeModal()">×</span>
        <h2 id="modalName"></h2>
        <p id="modalCategory"></p>
        <p id="modalEngine"></p>
        <p id="modalPower"></p>
        <p id="modalPrice"></p>
        <button class="btn" onclick="closeModal();document.getElementById('booking').scrollIntoView()">Book Test Ride</button>
    </div>
</div>

<footer>
    <h3 class="logo">VELOCITY MOTORS</h3>
    <p>Power Your Journey. Ride With Passion.</p>
    <p>© 2026 Velocity Motors. Demo showroom website.</p>
</footer>

<script>
const bikes = [
 {name:"Yamaha R15 V4",category:"Sport",engine:"155cc",power:"18.4 PS",price:"₹1.85 Lakh",image:"https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600"},
 {name:"KTM Duke 390",category:"Street",engine:"399cc",power:"46 PS",price:"₹3.20 Lakh",image:"https://images.unsplash.com/photo-1558981403-c5f9899a28bc?w=600"},
 {name:"Royal Enfield Classic 350",category:"Cruiser",engine:"349cc",power:"20.2 PS",price:"₹1.95 Lakh",image:"https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600"},
 {name:"Kawasaki Ninja 650",category:"Sport",engine:"649cc",power:"68 PS",price:"₹7.16 Lakh",image:"https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?w=600"},
 {name:"BMW G 310 GS",category:"Adventure",engine:"313cc",power:"34 PS",price:"₹3.30 Lakh",image:"https://images.unsplash.com/photo-1558981403-c5f9899a28bc?w=600"},
 {name:"Honda CB350",category:"Cruiser",engine:"348cc",power:"21 PS",price:"₹1.97 Lakh",image:"https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600"},
 {name:"TVS Apache RR 310",category:"Sport",engine:"312cc",power:"38 PS",price:"₹2.75 Lakh",image:"https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?w=600"},
 {name:"Bajaj Dominar 400",category:"Adventure",engine:"373cc",power:"40 PS",price:"₹2.40 Lakh",image:"https://images.unsplash.com/photo-1558981403-c5f9899a28bc?w=600"},
 {name:"Triumph Speed 400",category:"Street",engine:"398cc",power:"40 PS",price:"₹2.40 Lakh",image:"https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600"},
 {name:"Suzuki Hayabusa",category:"Sport",engine:"1340cc",power:"190 PS",price:"₹17.70 Lakh",image:"https://images.unsplash.com/photo-1568772585407-9361f9bf3a87?w=600"},
 {name:"Royal Enfield Himalayan",category:"Adventure",engine:"452cc",power:"40 PS",price:"₹3.05 Lakh",image:"https://images.unsplash.com/photo-1558981403-c5f9899a28bc?w=600"},
 {name:"Harley Davidson X440",category:"Cruiser",engine:"440cc",power:"27 PS",price:"₹2.40 Lakh",image:"https://images.unsplash.com/photo-1558981806-ec527fa84c39?w=600"}
];

let currentFilter = "All";

function renderBikes() {
    const search = document.getElementById("search").value.toLowerCase();
    const grid = document.getElementById("bikeGrid");

    const filtered = bikes.filter(b =>
        (currentFilter === "All" || b.category === currentFilter) &&
        b.name.toLowerCase().includes(search)
    );

    grid.innerHTML = "";

    if(filtered.length === 0) {
        grid.innerHTML = '<div class="empty">No bikes found!</div>';
        return;
    }

    filtered.forEach(b => {
        const index = bikes.indexOf(b);
        grid.innerHTML += `
        <div class="bike-card">
            <img src="${b.image}" alt="${b.name}" loading="lazy">
            <div class="bike-info">
                <span class="category">${b.category}</span>
                <h3>${b.name}</h3>
                <p class="specs">⚙ ${b.engine} &nbsp; | &nbsp; ⚡ ${b.power}</p>
                <div class="price">${b.price}</div>
                <button class="btn" onclick="showDetails(${index})">VIEW DETAILS</button>
            </div>
        </div>`;
    });
}

function filterBikes(category,button) {
    currentFilter = category;
    document.querySelectorAll(".filters button").forEach(b=>b.classList.remove("active"));
    button.classList.add("active");
    renderBikes();
}

function showDetails(index) {
    const b = bikes[index];
    document.getElementById("modalName").textContent = b.name;
    document.getElementById("modalCategory").textContent = "Category: " + b.category;
    document.getElementById("modalEngine").textContent = "Engine: " + b.engine;
    document.getElementById("modalPower").textContent = "Power: " + b.power;
    document.getElementById("modalPrice").textContent = "Price: " + b.price;
    document.getElementById("bikeModal").style.display = "flex";
}

function closeModal() {
    document.getElementById("bikeModal").style.display = "none";
}

function closeOutside(event) {
    if(event.target.id === "bikeModal") closeModal();
}

const bikeSelect = document.getElementById("selectedBike");
bikes.forEach(b => {
    bikeSelect.innerHTML += `<option value="${b.name}">${b.name}</option>`;
});

document.getElementById("rideDate").min = new Date().toISOString().split("T")[0];

function bookRide(event) {
    event.preventDefault();

    const name = document.getElementById("customer").value;
    const bike = bikeSelect.value;
    const date = document.getElementById("rideDate").value;

    alert("TEST RIDE REQUEST SUBMITTED!\n\nName: " + name +
          "\nBike: " + bike + "\nDate: " + date +
          "\n\nThank you for choosing Velocity Motors!");

    event.target.reset();
}

renderBikes();
</script>

</body>
</html>
