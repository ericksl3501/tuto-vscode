# Conectar Mis Finanzas con el mandala

Mis Finanzas envía una foto completa de sus datos. El mandala solo la lee.

- **Mandala en Claude (computadora, teléfono y widget):** documento `finanzas/actual`
  en la base de datos del artifact del mandala. Se reemplaza entero en cada envío.
- **Mandala dentro de Mis Finanzas (opcional):** `GET /api/mandala` devuelve el mismo JSON.

```json
{
  "at": "2026-12-23T12:30:00Z",
  "deudas":   [{ "nombre": "", "saldo": 0, "interes": 0, "minimo": 0 }],
  "apartado": [{ "monto": 0, "fecha": "AAAA-MM-DD", "nota": "" }],
  "cuentas":  [{ "nombre": "", "saldo": 0 }],
  "ingresos": [{ "monto": 0, "fecha": "AAAA-MM-DD", "nota": "" }],
  "gastos":   [{ "monto": 0, "fecha": "AAAA-MM-DD", "categoria": "", "nota": "" }],
  "pagos":    [{ "monto": 0, "fecha": "AAAA-MM-DD", "deuda": "", "nota": "" }],
  "otros":    [{ "titulo": "", "valor": "" }]
}
```

- `deudas` y `apartado` son obligatorias; las demás pueden faltar. Montos en quetzales, como números positivos.
- `interes` es anual, en porcentaje. `apartado` es dinero destinado a deudas, no todo ingreso.
- `pagos` son abonos a deudas y no se repiten en `gastos`.
- Movimientos: últimos 60 días. `apartado`: completo.
- `otros` recibe lo que no quepa arriba.
- Nunca números de cuenta, de tarjeta, DPI ni contraseñas. Nunca datos reales en este repositorio.
