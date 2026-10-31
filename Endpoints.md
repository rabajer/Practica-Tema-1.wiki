# Endpoints de la API

La API REST dispone de dos endpoints para consultar los artículos del almacén.

## 1. Listar todos los artículos

**Método:** GET

**Ruta:** `/api/articulos`

Devuelve todos los artículos almacenados en la base de datos.

**Respuesta:** 200 OK

Ejemplo:

```json
[
  {
    "id": 1,
    "nombre": "Bolígrafo azul",
    "precio": 0.45,
    "stock": 500,
    "categoria": "papelería"
  }
]
```

## 2. Consultar datos básicos de un artículo

**Método:** GET

**Ruta:** `/api/articulos/{id}/basico`

Devuelve el identificador, nombre y stock del artículo solicitado.

**Respuesta:** 200 OK

Ejemplo:

```json
{
  "id": 1,
  "nombre": "Bolígrafo azul",
  "stock": 500
}
```

### Artículo agotado

Si el stock es 0, se añade el mensaje `"mensaje": "Agotado"`.

### Artículo inexistente

Si el artículo no existe, devuelve `404 Not Found`.