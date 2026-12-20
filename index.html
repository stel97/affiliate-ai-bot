
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Affiliate AI Bot</title>
<style>
*{box-sizing:border-box}
body{margin:0;padding:20px;background:#101827;color:white;font-family:Arial}
header{padding:20px 0;border-bottom:1px solid #344256}
h1,h2{color:#42e6a4}
.card{background:#1c293b;padding:20px;border-radius:14px;margin-top:20px}
input,select,textarea{width:100%;padding:13px;margin:8px 0;border-radius:8px;border:1px solid #46566c;background:#101827;color:white;font-size:15px}
button{width:100%;padding:14px;background:#20bd83;color:#071b15;border:0;border-radius:8px;font-weight:bold;font-size:16px;margin-top:10px}
.stat{font-size:25px;font-weight:bold;color:#42e6a4}
.result{background:#101827;padding:15px;border-radius:8px;white-space:pre-wrap;overflow-wrap:anywhere}
</style>
</head>
<body>

<header>
<h1>🤖 AFFILIATE AI BOT</h1>
<p>Ton assistant intelligent d'affiliation</p>
</header>

<div class="card">
<h2>📊 Tableau de bord</h2>
<p>Produits enregistrés</p>
<div class="stat" id="total">0</div>
<p>Publicités créées</p>
<div class="stat" id="campaigns">0</div>
</div>

<div class="card">
<h2>➕ Ajouter un produit</h2>
<input id="product" placeholder="Nom du produit">
<input id="link" placeholder="Lien affilié">
<select id="platform">
<option>Facebook</option>
<option>Instagram</option>
<option>TikTok</option>
<option>Pinterest</option>
</select>
<button onclick="addProduct()">Enregistrer le produit</button>
<p id="message"></p>
</div>

<div class="card">
<h2>🧠 Générateur publicitaire</h2>
<input id="adproduct" placeholder="Nom du produit">
<textarea id="description" placeholder="Décris les avantages du produit"></textarea>
<input id="adlink" placeholder="Lien affilié">
<button onclick="generateAd()">Générer une publicité</button>
<div class="result" id="result">Ta publicité apparaîtra ici.</div>
<button onclick="copyAd()">Copier la publicité</button>
</div>

<div class="card">
<h2>📦 Produits enregistrés</h2>
<div id="products">Aucun produit enregistré.</div>
</div>

<script>
let products=[];
let campaigns=0;

function escapeHTML(s){
return String(s).replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",
'"':"&quot;","'":"&#39;"
}[c]));
}

function addProduct(){
let name=document.getElementById("product").value.trim();
let link=document.getElementById("link").value.trim();
let platform=document.getElementById("platform").value;

if(!name||!link){
alert("Remplis le nom et le lien.");
return;
}

products.push({name,link,platform});
document.getElementById("total").textContent=products.length;
document.getElementById("message").textContent="Produit enregistré !";

document.getElementById("products").innerHTML=
products.map((p,i)=>
"<p>"+(i+1)+". "+escapeHTML(p.name)+" — "+escapeHTML(p.platform)+"</p>"
).join("");

document.getElementById("product").value="";
document.getElementById("link").value="";
}

function generateAd(){
let name=document.getElementById("adproduct").value.trim();
let description=document.getElementById("description").value.trim();
let link=document.getElementById("adlink").value.trim();

if(!name||!description||!link){
alert("Remplis tous les champs.");
return;
}

let ad="🔥 DÉCOUVRE "+name+" !\n\n"+
description+"\n\n👉 Découvre le produit ici :\n"+
link+"\n\n#BonPlan #Découverte #Affiliation\n\n"+
"Ce lien est affilié : je peux percevoir une commission si tu effectues un achat.";

document.getElementById("result").textContent=ad;
campaigns++;
document.getElementById("campaigns").textContent=campaigns;
}

function copyAd(){
let text=document.getElementById("result").textContent;
if(navigator.clipboard){
navigator.clipboard.writeText(text)
.then(()=>alert("Publicité copiée !"))
.catch(()=>alert("Copie non disponible."));
}else{
alert("Sélectionne le texte pour le copier.");
}
}
</script>

</body>
</html>
