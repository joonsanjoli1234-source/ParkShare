<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ParkShare | Parking Rental</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f5f7fb;color:#17243b}
header{background:white;padding:18px 7%;display:flex;justify-content:space-between;align-items:center;box-shadow:0 2px 12px #0001}
.logo{font-size:27px;font-weight:bold;color:#17243b}
.logo span{color:#3264f5}
nav a{margin-left:20px;text-decoration:none;color:#17243b;font-weight:bold}
button{background:#3264f5;color:white;border:0;padding:13px 20px;border-radius:8px;cursor:pointer;font-weight:bold}
.hero{padding:80px 8%;background:linear-gradient(120deg,#142747,#3264f5);color:white}
.hero h1{font-size:48px;margin:0 0 15px}
.hero p{font-size:18px;line-height:1.6}
.search{background:white;padding:15px;border-radius:12px;display:flex;gap:10px;max-width:650px;margin-top:25px}
input,select,textarea{padding:13px;border:1px solid #ddd;border-radius:8px;width:100%;font-size:15px}
.search input{flex:1}
section{padding:45px 8%}
h2{font-size:30px}
.spaces{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:22px}
.card{background:white;border-radius:14px;overflow:hidden;box-shadow:0 5px 20px #0001}
.card img{width:100%;height:180px;object-fit:cover}
.card-content{padding:18px}
.price{font-size:22px;color:#3264f5;font-weight:bold}
.panel{background:white;padding:25px;border-radius:14px;max-width:650px;box-shadow:0 5px 20px #0001}
.panel input,.panel textarea,.panel select{margin:8px 0 15px}
footer{background:#142747;color:white;text-align:center;padding:25px}
.modal{display:none;position:fixed;inset:0;background:#0009;align-items:center;justify-content:center;padding:20px}
.modal-box{background:white;padding:25px;border-radius:14px;width:100%;max-width:400px}
@media(max-width:600px){
 header{padding:15px;flex-wrap:wrap;gap:12px}
 nav a{margin-left:8px;font-size:12px}
 .hero{padding:55px 6%}
 .hero h1{font-size:36px}
 .search{flex-direction:column}
 section{padding:35px 6%}
}
</style>
</head>
<body>

<header>
 <div class="logo">Park<span>Share</span></div>
 <nav>
  <a href="#find">Find Parking</a>
  <a href="#list">List Space</a>
  <button onclick="showLogin()">Login</button>
 </nav>
</header>

<div class="hero">
 <h1>Your Space.<br>Someone's Spot.</h1>
 <p>Find affordable parking near you or earn money<br>by renting your unused parking space.</p>
 <div class="search">
  <input id="search" placeholder="Enter city, area or ZIP code">
  <button onclick="showSpaces()">Search Parking</button>
 </div>
</div>

<section id="find">
 <h2>Available Parking Spaces</h2>
 <div class="spaces" id="spaces"></div>
</section>

<section id="list">
 <h2>List Your Parking Space</h2>
 <p>Have an empty parking spot? Start earning today.</p>
 <div class="panel">
  <form id="parkingForm">
   <input id="title" placeholder="Parking space title" required>
   <input id="address" placeholder="Parking address / location" required>
   <input id="price" type="number" min="1" placeholder="Price in USD" required>
   <select id="period">
    <option value="hour">Per Hour</option>
    <option value="day">Per Day</option>
   </select>
   <input id="photo" type="url" placeholder="Parking photo URL">
   <textarea id="description" placeholder="Parking details"></textarea>
   <button type="submit">Publish Parking Space</button>
  </form>
  <p id="message"></p>
 </div>
</section>

<footer>
 <h2>ParkShare</h2>
 <p>Find Parking. Share Parking. Earn Money.</p>
 <p>© 2026 ParkShare</p>
</footer>

<div class="modal" id="loginModal">
 <div class="modal-box">
  <h2>Welcome to ParkShare</h2>
  <input id="email" type="email" placeholder="Email address">
  <input id="password" type="password" placeholder="Password">
  <select id="role">
   <option value="driver">I need parking</option>
   <option value="host">I want to rent parking</option>
  </select>
  <button onclick="login()">Continue</button>
  <button onclick="closeLogin()" style="background:#777">Close</button>
  <p id="loginMessage"></p>
 </div>
</div>

<script>
let parkingSpaces = JSON.parse(localStorage.getItem("parkSpaces") || "[]");

function showSpaces(){
 const query=document.getElementById("search").value.toLowerCase();
 const results=parkingSpaces.filter(p=>
  (p.address+" "+p.title).toLowerCase().includes(query)
 );
 const container=document.getElementById("spaces");
 container.innerHTML="";

 if(!results.length){
  container.innerHTML="<p>No parking spaces found. Try another location.</p>";
  return;
 }

 results.forEach(p=>{
  const card=document.createElement("div");
  card.className="card";
  const img=document.createElement("img");
  img.src=p.photo || "https://images.unsplash.com/photo-1506521781263-d8422e82f27a?w=800";
  img.alt="Parking space";
  const content=document.createElement("div");
  content.className="card-content";
  const h=document.createElement("h3");
  h.textContent=p.title;
  const location=document.createElement("p");
  location.textContent=p.address;
  const price=document.createElement("p");
  price.className="price";
  price.textContent="$"+p.price+" / "+p.period;
  const desc=document.createElement("p");
  desc.textContent=p.description;
  const book=document.createElement("button");
  book.textContent="Book Parking";
  book.onclick=()=>bookParking(p);
  content.append(h,location,price,desc,book);
  card.append(img,content);
  container.appendChild(card);
 });
}

document.getElementById("parkingForm").addEventListener("submit",function(e){
 e.preventDefault();
 const user=JSON.parse(localStorage.getItem("parkUser")||"null");
 if(!user || user.role!=="host"){
  document.getElementById("message").textContent="Please log in with a host account first.";
  showLogin();
  return;
 }

 const p={
  id:Date.now(),
  title:document.getElementById("title").value,
  address:document.getElementById("address").value,
  price:document.getElementById("price").value,
  period:document.getElementById("period").value,
  photo:document.getElementById("photo").value,
  description:document.getElementById("description").value
 };

 parkingSpaces.push(p);
 localStorage.setItem("parkSpaces",JSON.stringify(parkingSpaces));
 this.reset();
 document.getElementById("message").textContent="Parking space published successfully!";
 showSpaces();
});

function showLogin(){
 document.getElementById("loginModal").style.display="flex";
}
function closeLogin(){
 document.getElementById("loginModal").style.display="none";
}
function login(){
 const email=document.getElementById("email").value;
 const password=document.getElementById("password").value;
 const role=document.getElementById("role").value;
 if(!email || password.length<6){
  document.getElementById("loginMessage").textContent="Enter email and a password of at least 6 characters.";
  return;
 }
 const user={email,role};
 localStorage.setItem("parkUser",JSON.stringify(user));
 document.getElementById("loginMessage").textContent="Demo login successful!";
 setTimeout(closeLogin,800);
}
function bookParking(p){
 const user=JSON.parse(localStorage.getItem("parkUser")||"null");
 if(!user){
  showLogin();
  return;
 }
 if(user.role!=="driver"){
  alert("Please log in as a driver to book parking.");
  return;
 }
 alert("Booking selected: "+p.title+". Online payment must be connected before accepting real bookings.");
}

showSpaces();
</script>
</body>
</html>

