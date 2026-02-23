# Adv-prs-3
<!DOCTYPE html>
<html>
<head>
    <title>AI Beauty Product Recommendation</title>
    <style>
        body { font-family: Arial; margin:0; background:#f3f4f6; }
        header { background:#e11d48; color:white; padding:15px; text-align:center; }
        .container { width:95%; margin:auto; margin-top:20px; }
        .section { background:white; padding:15px; border-radius:10px; margin-bottom:20px; }
        input, select { padding:8px; width:100%; margin:5px 0; }
        button { padding:8px; background:#e11d48; color:white; border:none; border-radius:5px; cursor:pointer; }
        .products { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:15px; }
        .card { background:white; padding:10px; border-radius:10px; box-shadow:0 0 8px rgba(0,0,0,0.1); text-align:center; }
        .card img { width:100%; height:160px; object-fit:cover; }
        .rating { color:orange; }
    </style>
</head>
<body>

<header>
    <h1>AI Based Beauty Product Recommendation System 💄</h1>
</header>

<div class="container">

<div class="section">
    <h2>Beauty Customization</h2>

    <label>Skin Type</label>
    <select id="skinType">
        <option value="all">All</option>
        <option value="oily">Oily</option>
        <option value="dry">Dry</option>
        <option value="combination">Combination</option>
        <option value="sensitive">Sensitive</option>
    </select>

    <label>Gender</label>
    <select id="gender">
        <option value="all">All</option>
        <option value="women">Women</option>
        <option value="men">Men</option>
    </select>

    <label>Organic Only</label>
    <select id="organic">
        <option value="all">All</option>
        <option value="true">Yes</option>
    </select>

    <label>Minimum Rating</label>
    <select id="rating">
        <option value="0">All</option>
        <option value="3">3⭐ & above</option>
        <option value="4">4⭐ & above</option>
    </select>

    <button onclick="filterBeauty()">Find Products</button>
</div>

<div class="section">
    <h2>Recommended For You 🤖</h2>
    <div class="products" id="recommended"></div>
</div>

<div class="section">
    <h2>All Beauty Products</h2>
    <div class="products" id="allProducts"></div>
</div>

</div>

<script>

let userPreference = { clicks:{} };

const products = [

{name:"Lakme Face Cream",skin:"dry",gender:"women",organic:false,rating:4.2,price:299,image:"https://m.media-amazon.com/images/I/61rR4bLkJQL._SL1500_.jpg",link:"https://www.amazon.in/"},
{name:"Mamaearth Vitamin C Serum",skin:"oily",gender:"women",organic:true,rating:4.5,price:499,image:"https://m.media-amazon.com/images/I/61V1mN3s8oL._SL1500_.jpg",link:"https://www.amazon.in/"},
{name:"Nivea Men Face Wash",skin:"oily",gender:"men",organic:false,rating:4.1,price:199,image:"https://m.media-amazon.com/images/I/61l3rDwh4qL._SL1500_.jpg",link:"https://www.amazon.in/"},
{name:"Himalaya Neem Face Wash",skin:"sensitive",gender:"women",organic:true,rating:4.3,price:180,image:"https://m.media-amazon.com/images/I/71qv4kZKkML._SL1500_.jpg",link:"https://www.amazon.in/"},
{name:"Maybelline Lipstick",skin:"all",gender:"women",organic:false,rating:4.6,price:399,image:"https://m.media-amazon.com/images/I/61wP6Zl9JmL._SL1500_.jpg",link:"https://www.amazon.in/"}
];

function displayProducts(list,id){
    const container=document.getElementById(id);
    container.innerHTML="";
    if(list.length===0){
        container.innerHTML="<h3>No Products Found</h3>";
        return;
    }
    list.forEach(p=>{
        container.innerHTML+=`
        <div class="card" onclick="trackClick('${p.skin}')">
            <img src="${p.image}">
            <h3>${p.name}</h3>
            <p><b>₹${p.price}</b></p>
            <p>Skin: ${p.skin}</p>
            <p>${p.organic?"🌿 Organic":""}</p>
            <p class="rating">${"⭐".repeat(Math.floor(p.rating))}</p>
            <button onclick="window.open('${p.link}')">Buy</button>
        </div>`;
    });
}

function filterBeauty(){
    let skin=document.getElementById("skinType").value;
    let gender=document.getElementById("gender").value;
    let organic=document.getElementById("organic").value;
    let rating=parseFloat(document.getElementById("rating").value);

    let filtered=products.filter(p=>
        (skin==="all"||p.skin===skin||p.skin==="all") &&
        (gender==="all"||p.gender===gender) &&
        (organic==="all"||p.organic===true) &&
        p.rating>=rating
    );

    displayProducts(filtered,"allProducts");
    generateAIRecommendations();
}

function trackClick(type){
    if(!userPreference.clicks[type]){
        userPreference.clicks[type]=0;
    }
    userPreference.clicks[type]++;
    generateAIRecommendations();
}

function generateAIRecommendations(){
    let scored=products.map(p=>{
        let score=p.rating*2;
        if(userPreference.clicks[p.skin]){
            score+=userPreference.clicks[p.skin]*5;
        }
        return {...p,score:score};
    });

    scored.sort((a,b)=>b.score-a.score);
    displayProducts(scored.slice(0,3),"recommended");
}

displayProducts(products,"allProducts");
generateAIRecommendations();

</script>

</body>
</html>
