---
sidebar_position: 6
title: "Recibos verificables de aprobaciones"
sidebar_label: "Recibos de aprobación"
description: "Cada aprobación o rechazo desde el celular deja un recibo firmado que su auditor verifica con un script, sin cuenta en SecureAI y sin confiar en la instancia que lo emitió."
---

# Recibos verificables de aprobaciones

Cuando una persona aprueba o rechaza desde su celular una acción de un agente de IA, SecureAI emite un recibo. Con ese recibo, un archivo de raíces y un script de Node, su auditor comprueba qué se aprobó, desde qué celular y a qué hora, y que nadie cambió el registro después. No necesita cuenta en SecureAI.

<Warning>
Los recibos verificables están **próximamente**. Esta página describe cómo funcionan cuando lleguen al producto.
</Warning>

## Qué hay en un recibo

- La decisión (aprobada, rechazada o vencida) y sus horas.
- Un hash de la acción y un hash de lo que mostró la tarjeta del celular. El recibo no lleva el comando ni sus argumentos.
- La firma del celular y la de su passkey sobre esa decisión.
- La firma de la clave de anclaje de su instancia.
- La prueba de que el recibo está en un lote, y la entrada de ese lote en Rekor, el log público de transparencia de Sigstore.

Cada hora SecureAI cierra un lote con los recibos nuevos y ancla su raíz en Rekor. Cada celular vinculado y cada rotación de clave también quedan anclados.

A Rekor llegan un hash y una firma por lote, por celular y por rotación. No llegan personas, acciones ni el nombre de su organización. Quien conozca la clave pública de su instancia puede contar cuántos lotes cerró y cuántos celulares vinculó.

## Qué necesita el auditor

| Qué | De dónde sale |
|---|---|
| El recibo | Usted lo descarga de la consola, en cada acción decidida. Cada usuario puede bajar los suyos. |
| El archivo de raíces | Usted lo descarga una vez, al configurar, y se lo entrega al auditor por un canal en el que ambos confíen. Alcanza con dictarle la huella de la clave. |
| La clave del log | La publica Sigstore. El auditor no la recibe de usted. |
| El verificador | Está publicado en el repositorio público [Hiper-AI/smltp](https://github.com/Hiper-AI/smltp), en `verify/stepup-receipt`, con su `SHA256SUMS`. Su instancia no lo sirve: una instancia que quisiera mentir podría servir un verificador que miente. |

El verificador es un solo archivo, sin dependencias, y no toma ninguna clave del recibo que verifica.

```bash
node verify-stepup-receipt.mjs recibo.json --roots raices.json --rekor-key rekor.pub
```

| Resultado | Qué significa |
|---|---|
| Verificado | Todas las comprobaciones cerraron contra las raíces fijadas. |
| Alterado | Una comprobación falló: el recibo cambió, es falso o se ancló antes de la decisión. |
| Incompleto | El lote todavía no llegó a Rekor, o falta la clave del log. |
| Anclado tarde | Rekor registró el lote más de 3 horas después de la decisión. Puede ser una caída o un registro retrofechado: el verificador muestra el atraso. |
| No verificable | El auditor no fijó ninguna clave de anclaje. |
| Sin firma de persona | La decisión venció o llegó por otro canal. SecureAI la registró y la ancló, pero ningún celular la firmó. |

Con un tramo de la cadena, el verificador comprueba además que nadie borró, reordenó ni duplicó recibos. Con conexión, busca en Rekor todas las entradas firmadas por la clave de su instancia y falla si aparece una que el tramo no lista. El auditor puede guardar un punto de control de esa búsqueda para que cada corrida lea solo las entradas nuevas.

## Qué prueba un recibo verificado

- Que el celular que la persona vinculó firmó esa decisión sobre esa acción, a esa hora.
- Que la persona desbloqueó la passkey, con biometría o PIN, al decidir.
- Que el registro existía, sin cambios, a más tardar 3 horas después de la decisión.
- Que el tramo verificado es coherente con sus anclas.

## Límites

- **La primera fijación es confianza en el primer uso.** El resultado vale lo que vale el canal por el que el auditor recibió las raíces. Un archivo de raíces armado por un atacante verifica contra sí mismo.
- **El recibo no prueba que el celular sea de la persona.** Quien controle la clave de anclaje puede vincular un celular falso a nombre de alguien, anclar esa alta y firmar con él: el verificador da verificado. Para detectarlo, cruce las altas de celulares con su inventario de equipos y con su proveedor de identidad.
- **Sin conexión, no queda probado que nadie reescribió la cadena.** Quien tenga la clave de anclaje puede rehacer los recibos y anclarlos de nuevo. Si lo hace pasadas las 3 horas, el resultado es anclado tarde. Si lo hace enseguida, solo lo delata la búsqueda en Rekor.
- **La búsqueda en Rekor depende de su índice**, que Sigstore no garantiza completo. Un resultado correcto quiere decir que no apareció ninguna entrada sin explicar.
- **La clave de anclaje vive en la base de su instancia, cifrada.** Quien controle a la vez el backend y esa clave de cifrado puede firmar recibos nuevos. No puede cambiar los ya anclados sin que Rekor lo muestre.
- **El recibo cubre la decisión.** No prueba que el agente haya corrido después solo esa acción, ni cubre lo que un agente hace por fuera de SecureAI, por ejemplo con una credencial que ya estaba en el equipo.
- **El modelo de la passkey no se certifica.** El registro guarda la attestation, pero el verificador no la valida contra el fabricante.

## Relacionado

- [Motor de riesgo](/security/risk-engine)
- [Credenciales de nube cortas](/security/cloud-credentials)
- [Registros inmutables](/security/immutable-logs)
