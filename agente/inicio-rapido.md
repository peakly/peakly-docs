---
description: >-
  Conectá tu cuenta de Telegram a Peakly y empezá a gestionar tu negocio
  por chat en menos de 5 minutos.
---

# Inicio rápido — Agente Peakly

El Agente Peakly es un asistente conversacional que te permite operar tu empresa directamente desde Telegram: crear comprobantes, consultar saldos, buscar clientes y más, sin abrir el navegador.

## Requisitos previos

* Una cuenta activa en [app.peakly.co](https://app.peakly.co)
* La aplicación Telegram instalada en tu celular o computadora

## Paso 1 — Generá tu código de vinculación

1. Iniciá sesión en Peakly y accedé a **Configuración → Agente**.
2. Hacé clic en **Generar código de vinculación**.
3. Se mostrará un código de 6 dígitos válido por **5 minutos**.

{% hint style="warning" %}
El código expira a los 5 minutos. Si no lo usás a tiempo, generá uno nuevo.
{% endhint %}

## Paso 2 — Conectate al bot de Telegram

1. Abrí Telegram y buscá **@PeaklyBot** (o hacé clic en el enlace que aparece en la pantalla de vinculación).
2. Enviá el comando `/vincular` seguido de tu código:

```
/vincular 123456
```

3. El bot confirmará la vinculación:

```
✅ Tu cuenta de Peakly fue vinculada correctamente.
Organización: Mi Empresa S.A.
```

## Paso 3 — Probá tu primer comando

Una vez vinculado, podés enviarle un mensaje al bot en lenguaje natural:

```
¿Cuál es el saldo de Distribuidora López?
```

El agente buscará al cliente y te responderá con el saldo pendiente.

{% hint style="info" %}
Podés escribir en español, sin necesidad de usar comandos exactos. El agente entiende el contexto de la conversación.
{% endhint %}

## Comandos de ayuda

| Comando | Descripción |
|---------|-------------|
| `/ayuda` | Lista todos los comandos disponibles |
| `/vincular <código>` | Vincula tu cuenta de Telegram a Peakly |
| `/desvincular` | Desvincula tu cuenta |
| `/estado` | Muestra el estado de conexión y la organización activa |

## Seguridad

* Cada cuenta de Telegram puede vincularse a **una sola** cuenta Peakly por vez.
* Las operaciones de escritura (crear comprobantes, confirmar, anular) requieren **confirmación explícita** antes de ejecutarse.
* Todas las operaciones quedan registradas en el log de auditoría de tu organización.
* Si sospechás que tu bot fue comprometido, usá `/desvincular` inmediatamente y generá un nuevo código desde el panel.

## Próximos pasos

Consultá la guía de [Recetas de flujo de trabajo](recetas.md) para ver ejemplos de las operaciones más comunes que podés realizar con el agente.
