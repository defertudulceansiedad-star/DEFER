# DEFER
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>DEFER - Catálogo</title>

<style>
body {
  font-family: Arial, sans-serif;
  background:#e8d9f1;
  margin:0;
}

header {
  background:#a020f0;
  color:white;
  text-align:center;
  padding:20px;
}

select, input {
  padding:8px;
  margin:5px;
}

.catalogo {
  display:grid;
  grid-template-columns: repeat(auto-fit,minmax(200px,1fr));
  gap:15px;
  padding:20px;
}

.producto {
  background:white;
  border-radius:10px;
  padding:10px;
  text-align:center;
  box-shadow:0 0 5px gray;
}

.producto img {
  width:100%;
  border-radius:10px;
}

.contacto {
  background:#d6b3f0;
  padding:20px;
}

iframe {
  width:100%;
  height:300px;
  border:0;
}
</style>
</head>

<body>

<header>
<h1>DEFER - Tu dulce ansiedad</h1>
<p>Catálogo sin precios</p>

<input type="text" id="buscador" placeholder="Buscar por nombre...">

<select id="filtroCategoria">
<option value="">Todas las categorías</option>
<option value="Chocolate">Chocolate</option>
<option value="Dulces">Dulces</option>
<option value="Gominolas">Gominolas</option>
<option value="Galletas">Galletas</option>
<option value="Bebidas">Bebidas</option>
<option value="Chicles">Chicles</option>
<option value="Frutos Secos">Frutos Secos</option>
</select>

<select id="filtroMarca">
<option value="">Todas las marcas</option>
<option value="Marca A">Marca A</option>
<option value="Marca B">Marca B</option>
<option value="Marca C">Marca C</option>
</select>
</header>

<div class="catalogo" id="catalogo"></div>

<div class="contacto">
<h2>Contacto</h2>
<p>📍 La puente 37, Ferrol, La Coruña</p>
<p>📞 +34 604008660</p>
<p>✉️ defer.empresa@gmail.com</p>
<p>🕒 Lunes a viernes 8:00 - 19:00</p>

<h3>Ubicación</h3>
<iframe src="https://www.google.com/maps?q=La%20puente%2037%20Ferrol%20La%20Coruña&output=embed"></iframe>
</div>

<script>
let productos = [
  {nombre:"Kinder", categoria:"Chocolate", marca:"Marca A", imagen:"https://via.placeholder.com/200"},
  {nombre:"Chupetin", categoria:"Dulces", marca:"Marca B", imagen:"https://via.placeholder.com/200"},
  {nombre:"Gominola Fresa", categoria:"Gominolas", marca:"Marca C", imagen:"https://via.placeholder.com/200"},
  {nombre:"Galleta Oreo", categoria:"Galletas", marca:"Marca A", imagen:"https://via.placeholder.com/200"},
  {nombre:"Red Bull", categoria:"Bebidas", marca:"Marca B", imagen:"https://via.placeholder.com/200"},
];

function mostrarProductos() {
  let catalogo = document.getElementById("catalogo");
  catalogo.innerHTML = "";

  let texto = document.getElementById("buscador").value.toLowerCase();
  let categoria = document.getElementById("filtroCategoria").value;
  let marca = document.getElementById("filtroMarca").value;

  productos.forEach(p => {
    if (
      (p.nombre.toLowerCase().includes(texto)) &&
      (categoria=="" || p.categ
let productos = [
 {nombre:"Kinder", categoria:"Chocolate", marca:"Marca A", imagen:"URL"},
];
{nombre:"Colacao", categoria:"Bebidas", marca:"Nestlé", imagen:"foto.jpg"},
{nombre:"Chicles", categoria:"Chicles", marca:"Trident", imagen:"foto2.jpg"},
{nombre:"Colacao", categoria:"Bebidas", marca:"Nestlé", imagen:"foto.jpg"},
{nombre:"Chicles", categoria:"Chicles", marca:"Trident", imagen:"foto2.jpg"},
