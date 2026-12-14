---
sidebar_position: 4
title: "Motor de riesgo para acciones de agentes de IA"
sidebar_label: "Motor de riesgo"
description: "El motor de riesgo decide si una acción de un agente de IA pasa, queda registrada, espera la aprobación de una persona o se bloquea, con la misma política en el endpoint, la extensión, el gateway MCP y el chat."
---

# Motor de riesgo para acciones de agentes de IA

Un agente de IA con herramientas puede pagar, borrar recursos de nube, asignar permisos o mandar mails. El motor de riesgo mira cada una de esas acciones antes de que corra y responde una de cuatro cosas:

| Veredicto | Qué pasa |
|---|---|
| Permitir | La acción corre. |
| Registrar | La acción corre y la decisión queda en la auditoría. |
| Pedir aprobación | La acción espera a que una persona la apruebe. |
| Bloquear | La acción no corre, y el agente recibe el motivo. |

Usted escribe la política una vez y vale en todas las superficies.

<Note>
El motor de riesgo está en **beta** desde la versión v26.12.14. Se activa en **Seguridad › Protecciones** y arranca en **Solo observar**: registra lo que decidiría sin frenar ninguna acción hasta que usted cambie el modo.
</Note>

## Dónde decide

| Superficie | Qué hace cuando hay que pedir aprobación |
|---|---|
| Agente de endpoint ([SecureAI OS Agent](/agent/overview)) | Pide la aprobación en el celular del usuario ([Aprobación desde el celular](/agent/phone-approval)). |
| Extensión del navegador | Igual, por ejemplo antes de que un agente pague en un sitio. |
| Gateway MCP | Abre la revisión humana de la consola, aunque el nivel de autonomía del agente no la pida. |
| Herramientas del chat y conectores | Igual que el gateway. Sin un agente al que mandar la revisión, la llamada no corre. |

El motor solo agrega controles. Con el motor apagado (el valor por defecto) o si la política no se puede leer, cada superficie decide como antes.

### Modo observación

Para prenderlo sin frenar a nadie, elija **Solo observar**. El motor decide igual y guarda en Decisiones lo que habría hecho, marcado como observación, pero deja pasar todas las acciones: ningún celular recibe un pedido y nada se bloquea. Arriba de **Decisiones**, una tarjeta resume cuántas acciones habrían pedido aprobación o se habrían bloqueado en los últimos 30 días, por categoría, y filtra la tabla a esas decisiones. Revíselas, ajuste la política y después pase a **Aplicar**.

## Cómo decide

La decisión sale de cuatro capas:

| Capa | Tipo | Qué mira |
|---|---|---|
| Reglas | Determinística | La acción sola: si es una acción sensible, si mueve plata, si es masiva y las reglas de su empresa. |
| Secuencias | Determinística | Lo que hizo la sesión antes: leyó un secreto y después saca datos, leyó contenido de afuera (un mail, una página) y después borra o manda, demasiadas acciones de un tipo en poco tiempo. |
| Anomalía | Probabilística | Cuánto se aleja la acción del uso habitual del usuario y, para un agente registrado, de su propia línea base. |
| Intención | Probabilística | Si la acción encaja con la tarea que se le pidió al agente. Apagada por defecto. |

Cada capa suma puntaje de 0 a 100 y puede imponer un veredicto. Los umbrales por defecto son 25 para registrar, 70 para pedir aprobación y 95 para bloquear. Una capa determinística puede bloquear sola. Una probabilística llega como mucho a pedir aprobación, salvo que usted la habilite para bloquear.

Si una capa determinística falla o tarda de más, la decisión es pedir aprobación. Usted puede cambiarla a bloquear.

### Acciones sensibles

El motor reconoce estas categorías:

| Categoría | Veredicto por defecto |
|---|---|
| Pago | Pedir aprobación |
| Compra | Pedir aprobación |
| Borrado en la nube | Pedir aprobación |
| Permisos (IAM) | Pedir aprobación |
| Lectura de secretos | Pedir aprobación |
| Envío masivo | Pedir aprobación |
| Publicación de código | Pedir aprobación |
| Exportación de datos | Registrar |

El endpoint y la extensión traen la categoría de su propio catálogo. El gateway MCP y el chat solo conocen el nombre de la herramienta, y el motor la deduce de él con un verbo y un objeto de la misma familia: `delete_repository` es borrado en la nube, `get_secret` es lectura de secretos, `rotate_api_key` es permisos. Una herramienta con un nombre que el motor no reconoce queda sin categoría. Para esas, escriba una regla propia por el nombre de la herramienta.

### Secuencias

| Ajuste | Por defecto |
|---|---|
| Cuánto recuerda la sesión un secreto o contenido de afuera | 120 minutos |
| Secreto y después salida de datos | Pedir aprobación |
| Contenido de afuera, secreto y salida de datos | Pedir aprobación |
| Ventana de velocidad | 60 segundos |
| Más escrituras que esto en la ventana pide aprobación | 30 |
| Más borrados que esto en la ventana pide aprobación | 10 |
| Más envíos que esto en la ventana pide aprobación | 10 |

Por velocidad, el motor no bloquea salvo que usted fije un límite para bloquear.

### Agentes sin nadie delante

Un agente que corre solo (un pipeline, una tarea programada) no tiene a nadie mirando la pantalla. Quien lo lanzó tampoco puede aprobar sus acciones: sería aprobarse a sí mismo.

Usted elige a quién le llega el pedido de esos agentes: un usuario, un grupo de guardia de su directorio o el dueño del equipo. Lo fija para toda la organización, para un grupo de equipos o para un equipo. Si no elige a nadie, el motor niega la acción. Quien lanzó la corrida y los usuarios vinculados a ese equipo no pueden aprobarla.

Cada corrida tiene un presupuesto de aprobaciones en una ventana de 240 minutos:

| Tope por corrida | Por defecto |
|---|---|
| Acciones aprobadas | 5 |
| Destinos distintos | 3 |
| Escrituras | 3 |

Pasado un tope, el motor niega el resto de la corrida. Un rechazo también la corta. Cada aprobación vale para una sola acción: no deja un permiso de 15 minutos y el motor no aprende de ella.

El agente de endpoint declara que la corrida es desatendida. Una versión anterior del agente no lo declara, y el motor trata sus corridas como atendidas.

## Reglas propias

Cada regla coincide por superficie, tipo de acción, categoría, herramienta, servidor MCP, agente (Claude Code, Cursor…), host de destino o un patrón sobre el comando, y fija un veredicto o suma puntaje. Si coinciden varias, gana la más estricta. La política admite hasta 200 reglas, y cada patrón hasta 200 caracteres. Al guardar, el servidor prueba cada patrón con tiempo limitado y rechaza el que podría colgarse.

La regla por agente compara contra el nombre que informa la superficie: `claude_code`, `cursor` o `codex` en el endpoint, `agent:<id>` en el gateway, `agent:<id>` o `chat` en el chat. Puede ser exacto o un prefijo que termina en `*`, de hasta 64 caracteres, y `claude-code` y `claude_code` cuentan igual. Ese nombre lo informa la superficie y no prueba la identidad del agente: úselo para acotar una regla que frena, nunca para eximir a un agente.

Una regla en **Solo observar** registra en Decisiones lo que habría hecho y no frena nada, mientras el resto de la política sigue aplicando. Sirve para probar una regla nueva con tráfico real antes de prenderla. El agente y el celular no ven los motivos de esa regla. La lista de reglas muestra cuántas veces coincidió cada una en los últimos 30 días.

## En la consola

En **Inventario › Motor de riesgo**:

- **Política**: prender el motor, aplicar o solo observar, los umbrales, las capas, el veredicto de cada acción sensible, desde cuántos elementos una acción es masiva (25 por defecto), los límites de secuencias y las reglas propias.
- **Probar una acción**: corre la política que está editando sobre una acción de ejemplo, con lo que hizo la sesión antes, y muestra el veredicto, el puntaje y los motivos. Si la política guardada decidiría otra cosa, también lo muestra. No guarda ni registra nada.
- **Exportar e importar**: la política como archivo JSON, por ejemplo para pasar a producción una política probada en otro ambiente. Importar carga el borrador; nada cambia hasta que guarde.
- **Decisiones**: todas las decisiones distintas de permitir de los últimos 90 días, con el usuario, los motivos, el host y si una persona aprobó o rechazó el pedido. Se pueden bajar a CSV.
- **Pedidos de aprobación**: cuántos pedidos de cada motivo se aprobaron en los últimos 30 días y cuántos quedaron sin respuesta. Un motivo que casi siempre se aprueba agrega fricción sin frenar nada. Con 90 % de aprobaciones sobre 10 pedidos o más, la consola ofrece bajar esa categoría a registrar. Nunca lo ofrece para pagos, compras, borrado en la nube ni permisos.

Ver la política y las decisiones pide acceso de lectura al inventario. Cambiarla pide acceso de administrador y un segundo factor reciente.

## Qué se guarda

Cada decisión distinta de permitir queda 90 días con los códigos de los motivos, sus medidas (cantidades, minutos, un host), la superficie, el puntaje y la respuesta de la persona. Pedir aprobación y bloquear también quedan en los registros de actividad. El motor nunca guarda el comando, el destino completo ni los argumentos de la llamada: de una URL guarda solo el host, y de la acción, un hash que no sale por la API ni en el CSV.

## Límites

- En el gateway MCP y el chat, la categoría sale del nombre de la herramienta. El motor la deduce de forma conservadora: ante la duda, no pone categoría. Las reglas propias cubren lo que el nombre no dice.
- Las capas probabilísticas no reemplazan a las reglas. Por defecto solo piden aprobación.
- El motor decide sobre lo que las superficies le muestran. Un agente que llama a una API directamente, sin pasar por el endpoint, la extensión, el gateway o el chat, queda fuera de su alcance.
- Un token en el disco o en una variable de entorno saltea el gateway MCP. El agente que lo lee llama al servicio sin pasar por SecureAI. Las [credenciales de nube cortas](/security/cloud-credentials) cubren ese caso para AWS, Google Cloud y Azure, cuando usted saca las credenciales viejas del equipo.
- Un administrador local puede apagar el agente de endpoint. Desde ese momento el motor no ve las acciones de ese equipo.
- Que una corrida es desatendida lo declara el agente de endpoint. El motor no lo comprueba por otro medio.

## Relacionado

- [Credenciales de nube cortas](/security/cloud-credentials)
- [Recibos verificables de aprobaciones](/security/approval-receipts)
