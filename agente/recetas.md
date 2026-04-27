---
description: >-
  Ejemplos de las operaciones más comunes que podés realizar con el
  Agente Peakly por chat.
---

# Recetas de flujo de trabajo

Esta guía muestra conversaciones reales para las tareas más frecuentes. En cada caso, el texto del usuario está en _cursiva_ y la respuesta del agente en bloque de código.

{% hint style="info" %}
No hace falta copiar los mensajes exactos — el agente entiende lenguaje natural. Estos ejemplos muestran el flujo típico.
{% endhint %}

---

## Crear una factura

**Flujo básico: cliente conocido, productos por nombre**

> _Haceme una factura para Distribuidora López, 10 cajas de galletitas y 5 de alfajores_

```
🔍 Encontré al cliente:
   Distribuidora López S.A. — CUIT 20-12345678-9

📦 Productos:
   • Galletitas x 10  →  $12.500,00
   • Alfajores x 5    →   $4.750,00

💰 Total: $17.250,00 + IVA 21% = $20.872,50

¿Confirmo la factura B? Respondé Sí para crear o No para cancelar.
```

> _Sí_

```
✅ Factura creada correctamente
   FC B 0001-00000312 — $20.872,50
   PDF disponible: https://app.peakly.co/comprobantes/312
```

{% hint style="warning" %}
El agente siempre pide confirmación antes de crear, confirmar o anular un comprobante. No se puede omitir este paso.
{% endhint %}

---

## Consultar el saldo de un cliente

> _¿Cuánto debe López?_

```
Cliente: Distribuidora López S.A.
Saldo pendiente: $185.430,00

Últimos comprobantes:
  • FC B 0001-00000234 — $45.200,00  (vence 15/05/2026)
  • FC B 0001-00000298 — $85.130,00  (vence 30/04/2026)  ⚠️ vence pronto
  • FC B 0001-00000312 — $55.100,00  (vence 20/05/2026)
```

---

## Buscar un cliente por nombre o CUIT

> _Buscame el CUIT de Tecno Sur_

```
🔍 Resultados para "Tecno Sur":
  1. Tecno Sur S.R.L.    — CUIT 30-87654321-0
  2. Tecno Sur Express   — CUIT 27-11223344-5

¿Es alguno de estos? Indicá el número.
```

> _El 1_

```
Tecno Sur S.R.L.
CUIT: 30-87654321-0
Condición IVA: Responsable Inscripto
Dirección: Av. San Martín 1450, Córdoba
```

---

## Verificar el estado de un comprobante

> _¿Llegó a estar aprobada la factura 312?_

```
FC B 0001-00000312
Estado: ✅ Aprobada (CAE obtenido)
CAE: 73012345678901
Vencimiento CAE: 08/05/2026
Cliente: Distribuidora López S.A.
Total: $20.872,50
```

---

## Resumen de ventas del día

> _¿Cuánto vendí hoy?_

```
📊 Resumen de hoy — 27/04/2026

Comprobantes emitidos: 8
Total facturado:       $312.480,00

Por tipo:
  Facturas A:  $145.200,00 (3 comp.)
  Facturas B:  $167.280,00 (5 comp.)

Top clientes:
  1. Distribuidora López  →  $85.130,00
  2. Tecno Sur S.R.L.     →  $62.400,00
  3. Consumidor Final     →  $42.150,00
```

---

## Anular un comprobante

> _Necesito anular la nota de crédito 45_

```
NC B 0001-00000045
Cliente: Almacenes Rodríguez
Total: $8.200,00
Fecha: 25/04/2026

⚠️ Esta operación es irreversible. ¿Confirmás la anulación? (Sí / No)
```

> _Sí_

```
✅ Nota de Crédito NC B 0001-00000045 anulada.
```

---

## Límites y restricciones

| Operación | Límite por defecto |
|-----------|-------------------|
| Monto máximo por comprobante | $5.000.000,00 |
| Comprobantes por hora | 50 |
| Operaciones de escritura por sesión | 20 |

Los límites pueden configurarse desde **Configuración → Agente → Límites de operación** en el panel web.

{% hint style="info" %}
Si necesitás superar algún límite, contactá al soporte de Peakly.
{% endhint %}

---

## Solución de problemas frecuentes

**El agente no reconoce al cliente**

Verificá que el nombre esté cargado exactamente como en el sistema. Podés buscar por fragmento de nombre o directamente por CUIT:

> _Buscame el CUIT 20-12345678-9_

**El agente dice que no tiene permisos**

Tu usuario de Peakly debe tener habilitado el permiso **Agente — Operaciones de escritura** en la configuración de la organización.

**La vinculación de Telegram falló**

El código expira a los 5 minutos. Generá uno nuevo desde **Configuración → Agente** y reintentá.
