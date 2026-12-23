---
sidebar_position: 5
title: "Credenciales de nube cortas para agentes de IA"
sidebar_label: "Credenciales de nube cortas"
description: "SecureAI entrega a las herramientas de AWS, Google Cloud y Azure credenciales que duran minutos, a nombre de un usuario, y puede pedir la aprobación del celular antes de entregarlas."
---

# Credenciales de nube cortas para agentes de IA

`aws configure`, `gcloud auth login` y `az login` dejan en el perfil del desarrollador credenciales que duran meses. Un agente de IA corre como ese usuario: puede leerlas y llamar a la nube directamente, sin pasar por ningún control de SecureAI.

Con las credenciales cortas, la herramienta de nube le pide la credencial al agente de endpoint cada vez que la necesita. SecureAI entrega una que dura entre 3 y 15 minutos, queda a nombre de un usuario y puede exigir la aprobación del celular.

<Warning>
Las credenciales de nube cortas están **próximamente**. Esta página describe cómo funcionan cuando lleguen al producto. La primera versión se configura por API y corre en Windows.
</Warning>

## Cómo funciona

Su instancia de SecureAI actúa como emisor OIDC. Usted configura cada nube una sola vez para que confíe en ese emisor, y SecureAI no guarda ningún secreto de la nube.

| Nube | Qué configura usted en la nube | Qué recibe la herramienta |
|---|---|---|
| AWS | Un proveedor OIDC de IAM con la URL del emisor y un rol que confía en él | Credenciales de sesión de STS, por `credential_process` |
| Google Cloud | Un pool de workload identity con el emisor y una cuenta de servicio | Un access token de esa cuenta de servicio |
| Azure | Un registro de aplicación con una credencial federada | Un token para `az login --federated-token` |

Un **perfil** es una identidad en la nube: `prod-lectura` y `prod-admin` son dos perfiles con dos roles distintos. El permiso lo decide la nube, y el cliente no puede cambiarlo con un parámetro.

El pedido sigue este camino:

1. La herramienta de nube corre el ayudante del agente de endpoint.
2. El agente identifica al usuario de Windows que pidió y recorre la cadena de procesos hasta encontrar si hay un agente de código (Claude Code, Cursor, Codex) arriba.
3. SecureAI decide. Si el perfil pide aprobación, o si el pedido viene de un agente de código, manda el pedido al celular del usuario.
4. La credencial vuelve a la herramienta. El agente la guarda solo en memoria y la descarta antes de que venza.

Si SecureAI no responde, no hay celular vinculado o la persona no contesta, la herramienta no recibe ninguna credencial.

## Quién fue, en los registros de la nube

- **AWS**: cada llamada lleva `SourceIdentity` con el mail del usuario, y CloudTrail lo muestra. Con las etiquetas de sesión prendidas, la sesión lleva además el usuario, el equipo, el perfil y, si pidió un agente de código, su nombre. Un rol puede negar acciones con una condición sobre esa etiqueta.
- **Google Cloud y Azure**: los registros de la nube muestran la cuenta de servicio o la aplicación, y el perfil. El usuario y el agente quedan en los registros de actividad de SecureAI.

## Controles en AWS

Cada sesión de AWS lleva una política que niega crear identidades, pasar roles y abrir recursos a otras cuentas. Un perfil que pide aprobación exige además una política de sesión suya, con lo que la tarea necesita: la sesión obtiene la intersección de esa política con el rol, nunca la suma.

Al guardar un perfil de Google Cloud o de Azure, SecureAI le pregunta a la nube si esa identidad puede darse a sí misma algo que dure más (crear una clave de cuenta de servicio, agregarse un secreto) y muestra un aviso por cada permiso de ese tipo. En AWS ese chequeo no existe.

## Credenciales viejas en el equipo

Con la búsqueda prendida, el agente revisa cada hora los perfiles de usuario del equipo y reporta qué clases de credenciales de larga vida encontró: claves de acceso de AWS, sesiones de `az`, credenciales de `gcloud`, variables de entorno persistentes. Reporta la clase y la cantidad, nunca la ruta ni el valor. Viene apagada.

## Límites

Lea esta sección antes de decidir qué perfiles crear.

- **Una credencial de larga vida en el disco o en una variable de entorno saltea todo esto.** Si `~/.aws/credentials` tiene una clave, o `AZURE_CLIENT_SECRET` está en el entorno, el agente de IA puede usarla sin pedirle nada a SecureAI. Las credenciales cortas reemplazan a esas credenciales: sirven cuando usted saca las viejas. La búsqueda de cachés le dice dónde quedan.
- **Un administrador local puede apagar el agente de endpoint.** Sin el agente, la herramienta no recibe credenciales cortas, pero tampoco hay nada que frene el uso de una credencial que ya esté en el equipo.
- **El agente de IA puede correr el ayudante.** Corre como el usuario, igual que el CLI de la nube. Lo que obtiene es lo que el perfil permite: minutos, un rol acotado, a nombre del usuario. Si SecureAI ve un agente de código en la cadena de procesos, pide el celular aunque el perfil no lo exija. Un agente decidido puede lanzar el comando por un camino que corta esa cadena. Por eso los perfiles que escriben deben pedir aprobación siempre.
- **La aprobación vale para el perfil, no para un comando.** La herramienta no dice para qué pide la credencial. Con aprobación obligatoria, la credencial aprobada la usa solo el proceso que la pidió.
- **Revocar no corta lo que ya salió.** Apagar un perfil frena las emisiones nuevas. Una credencial emitida vive hasta su vencimiento: 15 minutos como mucho en AWS y Google Cloud. En Azure, el token de acceso que `az` obtiene dura entre 60 y 90 minutos, según la política de su directorio.
- **La política de AWS es una lista de acciones negadas.** No puede nombrar cada servicio. Un rol amplio todavía puede escalar por un recurso que ya existe (una función Lambda, una instancia con un perfil más alto) o sacar datos a otra cuenta. La defensa es un rol acotado y una política de sesión con lo mínimo.
- **La instancia necesita una URL pública https.** Las nubes leen de ahí la configuración del emisor. Si cambia el dominio de la instancia, cambia el emisor, y hay que actualizar la confianza en cada nube.
- **Sin pantalla en la consola todavía.** Los perfiles y los ajustes se cargan por API.
- **Solo Windows.** En macOS el ayudante todavía niega todos los pedidos. Las credenciales dentro de WSL no se revisan.

## Relacionado

- [Motor de riesgo](/security/risk-engine)
- [Recibos verificables de aprobaciones](/security/approval-receipts)
