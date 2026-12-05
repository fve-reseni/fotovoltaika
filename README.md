[index.html](https://github.com/user-attachments/files/35908395/index.html)
<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Nezávazná kalkulace fotovoltaiky</title>

<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
}

body{
font-family:'Inter',sans-serif;
background:#0f172a;
color:#ffffff;
line-height:1.6;
}

.hero{
min-height:100vh;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
padding:60px 20px;
background:
linear-gradient(rgba(15,23,42,.55),rgba(15,23,42,.75)),
url('střecha_fve_zet_solar.png');
background-size:cover;
background-position:center;
}

.hero-content{
max-width:1000px;
}

.hero h1{
font-size:clamp(40px,6vw,80px);
font-weight:800;
margin-bottom:25px;
}

.hero h2{
font-size:clamp(20px,2.4vw,32px);
font-weight:400;
color:#cbd5e1;
margin-bottom:30px;
}

.hero p{
font-size:20px;
color:#e2e8f0;
max-width:800px;
margin:auto;
margin-bottom:40px;
}

.btn{
display:inline-block;
padding:18px 35px;
background:#16a34a;
color:white;
text-decoration:none;
font-weight:700;
border-radius:50px;
transition:.3s;
}

.btn:hover{
background:#15803d;
}

section{
padding:100px 20px;
}

.container{
max-width:1200px;
margin:auto;
}

h2.section-title{
text-align:center;
font-size:42px;
margin-bottom:60px;
}

.features{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:#1e293b;
padding:30px;
border-radius:20px;
}

.card h3{
margin-bottom:15px;
color:#4ade80;
}

.steps{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
gap:25px;
}

.step{
background:#1e293b;
padding:30px;
border-radius:20px;
}

.step-number{
font-size:40px;
font-weight:800;
color:#4ade80;
margin-bottom:15px;
}

.form-wrapper{
max-width:900px;
margin:auto;
background:#1e293b;
padding:40px;
border-radius:25px;
}

.form-grid{
display:grid;
grid-template-columns:1fr 1fr;
gap:20px;
}

input,
textarea,
select{
width:100%;
padding:16px;
border:none;
border-radius:12px;
background:#334155;
color:white;
margin-top:8px;
}

textarea{
min-height:120px;
resize:vertical;
}

.full{
grid-column:1 / -1;
}

label{
display:block;
margin-top:10px;
}

.checkbox-grid{
display:grid;
grid-template-columns:1fr 1fr;
gap:10px;
margin-top:15px;
}

.checkbox-grid label{
background:#334155;
padding:12px;
border-radius:10px;
}

.roof-grid{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:10px;
margin-top:15px;
}

.roof-grid label{
background:#334155;
padding:12px;
border-radius:10px;
}


.submit{
width:100%;
padding:20px;
margin-top:30px;
background:#16a34a;
color:white;
font-size:18px;
font-weight:700;
border:none;
border-radius:14px;
cursor:pointer;
}

.references{
text-align:center;
}

.references a{
display:inline-block;
margin:10px;
padding:15px 30px;
border-radius:50px;
text-decoration:none;
font-weight:700;
}

.ref-btn{
background:#16a34a;
color:white;
}

.web-btn{
background:#334155;
color:white;
}

footer{
padding:40px 20px;
text-align:center;
color:#94a3b8;
border-top:1px solid #334155;
}

@media(max-width:768px){

.form-grid{
grid-template-columns:1fr;
}

.checkbox-grid{
grid-template-columns:1fr;
}

}

</style>

</head>

<body>

<section class="hero">

<div class="hero-content">

<h1>Nezávazná kalkulace fotovoltaiky</h1>

<h2>
Zbavte se závislosti na rostoucích cenách elektřiny.
Využijte potenciál své nemovitosti a získejte větší kontrolu nad svými výdaji za energie.
</h2>

<p>
Nechte si bezplatně posoudit vhodnost fotovoltaické elektrárny
pro Váš dům, firmu nebo pozemek určený pro pozemní instalaci.
</p>

<a href="#formular" class="btn">
Chci nezávazný a odborný návrh, včetně kalkulace.
</a>

</div>

</section>

<section>

<div class="container">

<h2 class="section-title">
Proč využít bezplatné posouzení?
</h2>

<div class="features">

<div class="card">
<h3>500+ realizací</h3>
<p>Zkušenosti s realizací fotovoltaických elektráren po celé ČR.</p>
</div>

<div class="card">
<h3>Od roku 2017</h3>
<p>Ověřené zkušenosti v oboru.</p>
</div>

<div class="card">
<h3>Individuální přístup</h3>
<p>Každá nemovitost je jiná.</p>
</div>

<div class="card">
<h3>Bez závazků</h3>
<p>Rozhodnutí je vždy na Vás.</p>
</div>

</div>

</div>

</section>

<section>

<div class="container">

<h2 class="section-title">
Jak probíhá spolupráce
</h2>

<div class="steps">

<div class="step">
<div class="step-number">1</div>
Vyplníte formulář.
</div>

<div class="step">
<div class="step-number">2</div>
Posoudíme možnosti Vaší nemovitosti.
</div>

<div class="step">
<div class="step-number">3</div>
Připravíme nezávazné doporučení.
</div>

<div class="step">
<div class="step-number">4</div>
Rozhodnete se v klidu.
</div>

</div>

</div>

</section>

<section id="formular">

<div class="container">

<h2 class="section-title">
Nezávazný formulář
</h2>

<div class="form-wrapper">

<form id="kontaktni-formular">

<input type="hidden" name="access_key" value="179c793f-1ba2-47dc-9e46-d2f107bdd00d">

<input type="hidden" name="subject" value="Nová poptávka - Nezávazná kalkulace fotovoltaiky">

<input type="hidden" name="from_name" value="Nezávazná kalkulace fotovoltaiky">

<div class="form-grid">

<div>
<label>Jméno a příjmení *</label>
<input type="text" name="Jmeno" required>
</div>

<div>
<label>Telefon *</label>
<input type="tel" name="Telefon" required>
</div>

<div>
<label>E-mail *</label>
<input type="email" name="Email" required>
</div>

<div>
<label>PSČ *</label>
<input type="text" name="PSC" required>
</div>

<div class="full">
<label>Obec / Město *</label>
<input type="text" name="Obec" required>
</div>

<div>
<label>Kraj *</label>

<select name="Kraj" required>

<option value="">Vyberte kraj</option>

<option>Hlavní město Praha</option>

<option>Středočeský kraj</option>

<option>Jihočeský kraj</option>

<option>Plzeňský kraj</option>

<option>Karlovarský kraj</option>

<option>Ústecký kraj</option>

<option>Liberecký kraj</option>

<option>Královéhradecký kraj</option>

<option>Pardubický kraj</option>

<option>Kraj Vysočina</option>

<option>Jihomoravský kraj</option>

<option>Olomoucký kraj</option>

<option>Zlínský kraj</option>

<option>Moravskoslezský kraj</option>

</select>

</div>

<div class="full">
<label>Typ objektu</label>

<div class="checkbox-grid">

<label><input type="radio" name="Objekt" value="Rodinný dům"> Rodinný dům</label>

<label><input type="radio" name="Objekt" value="Novostavba"> Novostavba</label>

<label><input type="radio" name="Objekt" value="Chata / Chalupa"> Chata / Chalupa</label>

<label><input type="radio" name="Objekt" value="Firemní objekt"> Firemní objekt</label>

<label><input type="radio" name="Objekt" value="Pozemek vhodný pro pozemní instalaci"> Pozemek vhodný pro pozemní instalaci</label>

</div>
</div>

<div class="full">
<label>Přibližná roční spotřeba elektřiny</label>

<p style="color:#cbd5e1; margin-top:10px;">
Součet vysokého a nízkého tarifu podle posledního ročního vyúčtování (VT + NT).
</p>

<div class="checkbox-grid">

<label><input type="radio" name="Spotreba" value="do 3 000 kWh"> do 3 000 kWh</label>

<label><input type="radio" name="Spotreba" value="3 000 až 4 000 kWh"> 3 000 až 4 000 kWh</label>

<label><input type="radio" name="Spotreba" value="4 000 až 5 000 kWh"> 4 000 až 5 000 kWh</label>

<label><input type="radio" name="Spotreba" value="5 000 až 6 000 kWh"> 5 000 až 6 000 kWh</label>

<label><input type="radio" name="Spotreba" value="6 000 až 7 000 kWh"> 6 000 až 7 000 kWh</label>

<label><input type="radio" name="Spotreba" value="7 000 až 8 000 kWh"> 7 000 až 8 000 kWh</label>

<label><input type="radio" name="Spotreba" value="8 000 až 9 000 kWh"> 8 000 až 9 000 kWh</label>

<label><input type="radio" name="Spotreba" value="9 000 až 10 000 kWh"> 9 000 až 10 000 kWh</label>

<label><input type="radio" name="Spotreba" value="10 000 až 11 000 kWh"> 10 000 až 11 000 kWh</label>

<label><input type="radio" name="Spotreba" value="11 000 až 12 000 kWh"> 11 000 až 12 000 kWh</label>

<label><input type="radio" name="Spotreba" value="více než 12 000 kWh"> více než 12 000 kWh</label>

</div>

</div>

</div>

<div class="full">

<label>Orientace střechy / plochy pro instalaci</label>

<div class="checkbox-grid">

<label><input type="checkbox" name="Orientace" value="Východ"> Východ</label>

<label><input type="checkbox" name="Orientace" value="Jihovýchod"> Jihovýchod</label>

<label><input type="checkbox" name="Orientace" value="Jih"> Jih</label>

<label><input type="checkbox" name="Orientace" value="Jihozápad"> Jihozápad</label>

<label><input type="checkbox" name="Orientace" value="Západ"> Západ</label>

</div>

</div>

<div class="full">

<label>Typ střechy</label>

<div class="roof-grid">

<label><input type="radio" name="Strecha" value="Sedlová"> Sedlová</label>

<label><input type="radio" name="Strecha" value="Valbová"> Valbová</label>

<label><input type="radio" name="Strecha" value="Stanová"> Stanová</label>

<label><input type="radio" name="Strecha" value="Rovná"> Rovná</label>

<label><input type="radio" name="Strecha" value="Pultová"> Pultová</label>

</div>

</div>

<div class="full">
<label>Poznámka</label>
<textarea name="Poznamka" placeholder="Doplňující informace nebo dotaz..."></textarea>
</div>

<div class="full">
<label>
<input type="checkbox" required>
Souhlasím se zpracováním osobních údajů za účelem zpracování poptávky.
</label>
</div>

<div class="full">
<label>
<input type="checkbox" required>
Souhlasím s kontaktováním specialistou za účelem vyřízení nezávazné kalkulace.
</label>
</div>

<div class="full">
<button class="submit">
Chci bezplatné posouzení své nemovitosti
</button>
</div>

</section>

<section class="references">

<div class="container">

<h2 class="section-title">
Ověřené zkušenosti zákazníků
</h2>

<p>Nevěřte reklamám. Seznamte se s ověřenými recenzemi od našich zákazníků.</p>

<br>

<a href="https://refsite.info/companies/zet-solar/reviews?page=3"
target="_blank"
class="ref-btn">
Zobrazit ověřené reference
</a>

<a href="https://www.zetsolar.cz" target="_blank" class="web-btn">
Oficiální stránky ZET Solar
</a>

</div>

</section>

<footer>

Tento web slouží k nezávaznému posouzení vhodnosti fotovoltaické elektrárny a zpracování individuální nabídky.

</footer>

<script>

const form = document.getElementById("kontaktni-formular");

form.addEventListener("submit", async function(e) {

e.preventDefault();

const formData = new FormData(form);

const response = await fetch(
"https://api.web3forms.com/submit",
{
method: "POST",
body: formData
}
);

const result = await response.json();

if(result.success){

window.location.href =
"https://fve-reseni.github.io/fotovoltaika/dekujeme.html";

}else{

alert("Při odesílání formuláře došlo k chybě.");

}

});

</script>

</body>
</html>
