<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Modelo de datos</span></h1><h2><span>Descripción general</span></h2><p><span>La API utiliza una entidad llamada </span><code><span>Articulo</span></code><span>, que representa los productos almacenados en el almacén de papelería.</span></p><p><span>Cada artículo contiene información que permite identificarlo, conocer su nombre y consultar las unidades disponibles.</span></p><h2><span>Tabla articulo</span></h2>
Campo | Tipo | Descripción
-- | -- | --
id | Integer | Identificador único del artículo
nombre | String | Nombre del artículo
stock | Integer | Unidades disponibles en el almacén

<h2><span>Datos de ejemplo</span></h2><p><span>La base de datos incluye artículos de ejemplo para probar las consultas de la API.</span></p><p><span>Un artículo puede tener stock disponible o estar agotado.</span></p><p><span>Ejemplo de artículo agotado:</span></p><pre><code><span>{
  "id": 3,
  "nombre": "Grapadora metalica",
  "stock": 0
}</span></code></pre><p><span>Cuando un artículo tiene stock igual a cero, el endpoint de consulta básica añade el mensaje </span><code><span>"Agotado"</span></code><span>.</span></p></body></html><!--EndFragment-->
</body>
</html>