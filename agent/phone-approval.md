---
sidebar_position: 8
title: "Aprobación desde el celular de las acciones riesgosas"
sidebar_label: "Aprobación desde el celular"
description: "SecureAI retiene en la computadora las acciones riesgosas de un agente de IA y las deja pasar solo si el usuario las aprueba desde su celular."
---

# Aprobación desde el celular de las acciones riesgosas

Un agente de código en modo automático (Claude Code y similares) corre comandos de shell y llama herramientas MCP sin preguntar. Con una CLI de nube autenticada, `az group delete`, `terraform destroy` o `az role assignment create` están a un comando de distancia. Si el agente se equivoca, o alguien le inyecta una instrucción, nadie lo ve antes de que corra.

Esta función retiene esas llamadas en el endpoint y le pide al usuario que las apruebe desde su celular. La computadora que maneja el agente no puede dar esa aprobación: la firman la passkey del celular (Face ID, huella o PIN) y una clave que queda en ese aparato y no se puede exportar.

<Warning>
La consola para vincular el celular y la tarjeta en las políticas del agente están **próximamente**. Los pasos de [Cómo se vincula el celular](#cómo-se-vincula-el-celular) dependen de ellas. La retención en el endpoint, el preset y la web app del celular ya están en el producto.
</Warning>

## Qué retiene

El agente de endpoint ([SecureAI OS Agent](/agent/overview)) evalúa cada llamada contra las reglas por herramienta de la política. Una regla con acción `require_step_up` frena la llamada hasta que el usuario responde. La frenan dos puntos:

- El **hook PreToolUse** de los agentes de código que lo soportan.
- El **proxy MCP local** del agente, para los clientes MCP sin hooks.

La solicitud al servidor lleva el hash de la acción, una categoría (compra, pago, permisos, borrado en la nube, lectura de secretos, envío masivo, publicación de código u otra), el nombre de la herramienta y un resumen corto. No lleva los argumentos de la llamada.

## Cómo se prende

La función está **apagada por defecto**. La política del agente necesita el interruptor y las reglas.

### 1. El interruptor

Ponga `stepUp.enabled` en `true` en la política del agente. Con el interruptor apagado, el agente trata las reglas `require_step_up` como `require_approval`: **deniega** la llamada.

Prenderlo amplía lo que la política permite, porque una llamada que una regla denegaba ahora puede correr si el celular la aprueba. Por eso el cambio pide verificación adicional y queda en la auditoría.

### 2. El preset de alto riesgo

Seis reglas de shell que se suman a la política de una vez:

| Categoría | Qué retiene |
|---|---|
| Borrado en la nube | `az group delete` y `az vm delete` |
| Borrado en la nube | `terraform destroy` |
| Permisos | `az role assignment create` |
| Permisos | `aws iam attach-…`, `put-…` y `create-…` |
| Lectura de secretos | `az keyvault secret show` |
| Publicación de código | borrar un repositorio con `gh` |

Cada regla busca su patrón en toda la entrada de las herramientas de shell (`Bash`, `PowerShell` y el PowerShell de Windows MCP), así que vale igual en el hook y en el proxy.

El preset es corto a propósito: cada política tiene un tope de estado por reglas y el preset deja más de la mitad libre para las suyas. No cubre todas las CLIs de nube.

### 3. Reglas propias

Para lo que el preset no nombra (un reembolso de Stripe, otra CLI, una herramienta MCP con nombre propio), agregue reglas por herramienta con acción `require_step_up`. Cada regla indica la herramienta, el campo y el patrón que se busca.

## Cómo se vincula el celular

Cada usuario vincula su propio celular, hasta 3 por usuario.

1. En la computadora, abra **Ajustes > Seguridad > Mi celular** y genere el QR *(próximamente en la consola)*. El QR sirve una vez y vence a los 10 minutos.
2. Escanéelo con el celular. Se abre la web app de aprobaciones (`/aprobar`). Si el celular no tiene sesión, inicie sesión con la cuenta de la empresa y vuelva a abrir el link del QR.
3. Toque **Vincular con Face ID o huella**. El celular crea una passkey y una clave de dispositivo que no se puede exportar, y se suscribe a los avisos.
4. Espere la activación. Un celular recién vinculado **no puede aprobar durante 24 horas**. Al vincularlo, el usuario recibe un mail con el modo de revocarlo si no fue él. El administrador puede exigir además su propia aprobación del celular.

### iPhone

En iOS los avisos web solo llegan si la web app está en la **pantalla de inicio**:

1. Abra el link del QR en Safari.
2. Toque **Compartir > Agregar a inicio**.
3. Abra la app desde el ícono nuevo y vincule desde ahí.

Si vinculó desde Safari, abra la app desde la pantalla de inicio y toque **Activar avisos**. Sin avisos, `/aprobar` se puede abrir a mano, pero hay que acordarse mientras el agente espera.

En Android alcanza con Chrome.

## Qué ve el usuario al aprobar

Cuando una regla retiene una llamada, el celular recibe un aviso sin contenido. Al abrirlo, la web app muestra:

- la categoría de la acción;
- el destino o el nombre de la herramienta, y el monto y la moneda si los hay;
- el agente que la pidió, el servidor y la herramienta;
- hasta cuándo vale el pedido.

Hay dos botones, **Aprobar** y **Rechazar**, y los dos piden Face ID, huella o PIN. La firma cubre ese pedido y esa decisión: no sirve para otra acción ni para convertir un rechazo en aprobación.

Una aprobación se usa **una sola vez**. Si el agente reintenta más tarde, o con otros argumentos, genera un pedido nuevo.

## Qué pasa si no contesta

El agente deniega todo lo que no sea una aprobación explícita.

- El hook espera hasta 60 segundos y el proxy MCP hasta 45. Pasado ese tiempo, el agente recibe un rechazo con el mensaje de aprobar en el celular y reintentar. Si el usuario aprueba después, el reintento de la misma acción pasa una vez.
- El pedido vive 10 minutos. Después vence y la llamada queda denegada.
- Sin celular vinculado y activo, el pedido se deniega de inmediato y el mensaje dice cómo vincularlo.
- Un error del servidor, una firma inválida o una aprobación ya usada también se deniegan.
- Hay topes contra el abuso: 6 pedidos por minuto por dispositivo y 10 pendientes por usuario, para que un agente en bucle no llene el celular de avisos.

Los pedidos y las decisiones quedan en el registro de actividad. Los logs del servidor guardan identificadores y conteos, no el resumen de la acción.

## Límites

- **Un token crudo que la IA ya tiene.** Si el agente tiene una clave de API o un token de nube en su entorno y llama a la API directo, la llamada no pasa por el shell ni por el proxy MCP, y no hay nada que retener.
- **Una IA con administrador en la PC.** Un agente con esos permisos puede desactivar o saltear el agente de endpoint. La función supone que el agente de endpoint sigue corriendo.
- **Lo que ninguna regla describe.** Solo se retiene lo que una regla nombra. Un comando que el preset no cubre pasa si no hay una regla propia.
- **Microsoft Authenticator y Google.** Esas apps no aceptan pushes de terceros. La aprobación va por la web app de SecureAI.
- **iOS sin pantalla de inicio.** Con la web app sin instalar, los avisos no llegan.
- **Quien aprueba sin leer.** El resumen muestra el destino o la herramienta, no el comando completo.
- **Un celular perdido y desbloqueado.** Quien lo use puede aprobar hasta que se revoque.

## Relacionado

- [Políticas y grupos](/agent/policies-and-groups)
- [Agente de endpoint](/agent/overview)
- [Proxy transparente](/agent/transparent-proxy)
