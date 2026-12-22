# Conectar el mandala con Mis Finanzas

`index.html` es una sola página sin dependencias. Si la sirve la app Mis Finanzas,
pide `GET /api/mandala` al abrir y cada vez que la ventana recupera el foco.
Con respuesta, las deudas y el dinero apartado salen de ahí y no se editan en el mandala.
Sin respuesta, el mandala usa sus propios datos.

```json
{
  "deudas": [{ "nombre": "Tarjeta", "saldo": 8000, "interes": 45, "minimo": 400 }],
  "apartado": [{ "monto": 1250, "fecha": "2026-12-22", "nota": "Clase" }]
}
```

- `interes` es anual, en porcentaje. Montos en quetzales.
- `apartado` es el dinero destinado a deudas, no todos los ingresos.
- El mandala solo lee. Nunca escribe en Mis Finanzas.
