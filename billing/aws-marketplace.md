---
title: "Comprar por AWS Marketplace"
sidebarTitle: "AWS Marketplace"
description: "Cómo comprar SecureAI con una oferta privada de AWS, registrar la cuenta y qué cambia en la facturación y al terminar el contrato"
---

Podés comprar SecureAI por AWS Marketplace y pagarlo en tu factura de AWS. El listing es limitado y no tiene precio
público: comprás con una **oferta privada** que Hiper AI arma para tu cuenta de AWS.

## 1. Pedí una oferta privada

Pedile una oferta a tu contacto en Hiper AI o escribí a [support@hiperai.com](mailto:support@hiperai.com). Incluí el
ID de 12 dígitos de la cuenta de AWS que va a comprar.

La oferta trae el plan, los asientos que comprás además de los que incluye el plan, los add-ons y el plazo del
contrato. Para cambiar algo de eso más adelante, pedís una oferta nueva.

## 2. Aceptá la oferta y configurá la cuenta

1. Abrí la oferta en AWS Marketplace y aceptala.
2. Tocá **Set up your account**. AWS lleva el navegador a `https://aws.hiperai.com/register`, que confirma la compra
   con AWS y abre el formulario de registro.
3. Completá el formulario:

| Campo | |
|---|---|
| **Work email** | Obligatorio. El mail de quien va a administrar SecureAI |
| **Full name** | Opcional |
| **Company** | Opcional |
| **Company domain** | Opcional, por ejemplo `example.com` |
| **Preferred data region** | Estados Unidos (`us-east-1`) o Sudamérica, São Paulo (`sa-east-1`) |

El formulario tiene una verificación humana de Cloudflare Turnstile. Nunca pide datos de pago: la compra la cobra AWS.

Si la página dice que el link de registro venció o no es válido, volvé a tu compra en AWS Marketplace y tocá
**Set up your account** otra vez. Después de enviar el formulario, el mismo link muestra la página de confirmación.

## 3. Hiper AI revisa y activa la cuenta

La activación no es instantánea. Una persona de Hiper AI revisa cada compra, compara el plan y los asientos con lo
que AWS informa de tu licencia y crea tu tenant de SecureAI. La página de confirmación dice que Hiper AI te contacta
dentro de un día hábil.

Con el tenant listo, Hiper AI le manda al mail del formulario un link para elegir la contraseña. El link sirve una
vez y vence 10 minutos después de que Hiper AI lo genera; si ya no funciona, pedí otro a
[support@hiperai.com](mailto:support@hiperai.com). Con la contraseña elegida, entrás con un código de verificación
que llega a tu mail.

## La facturación en la consola

La factura la manda AWS. En la consola de administración, **Billing** muestra:

- Un aviso de que la suscripción se compró por AWS Marketplace, con tu plan y, cuando AWS lo informa, la fecha de fin
  del contrato.
- Los asientos en uso contra los comprados.

La consola no cobra con tarjeta una suscripción de Marketplace. No ofrece la recarga de la billetera, y la API la
rechaza con `409` y el código `SAI-SEAT-014`. Para sumar asientos o add-ons, pedile a Hiper AI una oferta privada
nueva en AWS.

## Cuando termina el contrato

AWS le avisa a Hiper AI cuando tu acuerdo termina o se retira tu licencia. Entonces Hiper AI pausa tu tenant y tus
usuarios dejan de poder usar SecureAI. La pausa detiene el servicio y conserva tus datos y la configuración, así Hiper
AI puede reanudar el tenant si volvés a comprar.

Una renovación no termina el contrato: AWS reemplaza el acuerdo viejo por el nuevo y tu tenant sigue funcionando.

Cuánto tiempo guarda Hiper AI tus datos después del fin de la suscripción y cómo los borra está en el
[Data Processing Addendum](https://hiperai.com/trust/dpa) y en la [página de privacidad](https://hiperai.com/trust/privacy)
del Trust Center.

## Qué guarda Hiper AI de la compra

Hiper AI guarda un registro de cada compra en su propia cuenta de AWS, en `us-east-1`: lo que cargaste en el
formulario, el ID de tu cuenta de AWS y la licencia, el acuerdo y los entitlements que informa AWS. Lo usa para
revisar la compra, crear el tenant y actuar cuando termina el contrato. Los logs de este circuito registran ids y
estados, no tu mail ni lo que escribiste en el formulario.

## Soporte

- Preguntas sobre una compra, una oferta o tu cuenta: [support@hiperai.com](mailto:support@hiperai.com).
- Preguntas sobre los cargos de tu factura de AWS: la consola de AWS Billing and Cost Management de la cuenta que
  compró.
