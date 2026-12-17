---
sidebar_position: 4
title: "Microsoft Entra ID (SAML)"
sidebar_label: "Microsoft Entra ID (SAML)"
---

# Inicio de sesión único con Microsoft Entra ID por SAML

Sus usuarios entran a SecureAI con su cuenta de trabajo de Microsoft, desde la página de login de SecureAI o desde el ícono de SecureAI en Mis aplicaciones. Usted agrega SecureAI como aplicación empresarial en su tenant de Microsoft Entra y pega tres datos de Entra en SecureAI.

Tiempo estimado: 15 minutos.

Si prefiere OpenID Connect con un registro de aplicación, siga [Microsoft Entra ID (SSO)](/iam/microsoft-entra-id). Use uno de los dos métodos, no los dos.

## Requisitos previos

- En Microsoft Entra ID: el rol **Administrador de aplicaciones en la nube**, **Administrador de aplicaciones** o **Administrador global**.
- En SecureAI: una cuenta de administrador del sistema. Guardar la configuración de identidad pide su segundo factor.
- Cada persona que entra por SAML necesita una cuenta activa de SecureAI con el mismo email que su cuenta de Entra. SecureAI no crea cuentas en el primer inicio de sesión. Para crearlas y desactivarlas desde Entra, configure [el aprovisionamiento SCIM](#opcional-aprovisionar-usuarios-con-scim).

## Cómo funciona

- SecureAI es el proveedor de servicio y admite el inicio **iniciado por el SP**. El ícono de SecureAI en Mis aplicaciones también arranca ese flujo, a través de la URL de inicio de sesión.
- Entra firma cada aserción SAML. SecureAI verifica la firma contra el certificado que usted carga, además del emisor, la audiencia, el destinatario y la ventana de validez, y acepta cada aserción una sola vez.
- En el primer inicio por SAML, SecureAI vincula la cuenta con el **Id. de objeto** del usuario en Entra (la notificación `objectidentifier`). Desde ahí, solo ese usuario de Entra entra a esa cuenta, aunque otra persona reciba después el mismo email.

## Paso 1: Copiar los valores de SecureAI

1. Inicie sesión en SecureAI como administrador.
2. Vaya a **Admin → Identidad y acceso**.
3. En la fila **Inicio de sesión único con SAML**, haga clic en **Editar**.
4. En **En tu proveedor de identidad**, copie los tres valores. Tienen esta forma, con el dominio de su instancia:

| Valor de SecureAI | Ejemplo |
|---|---|
| Identificador (Entity ID) | `https://<su-empresa>.hiperai.ai/saml/metadata` |
| URL de respuesta (Assertion Consumer Service URL) | `https://<su-empresa>.hiperai.ai/api/auth/saml/acs` |
| URL de inicio de sesión | `https://<su-empresa>.hiperai.ai/api/auth/saml/login` |

Use siempre los valores que muestra su instancia. Entra los compara carácter por carácter.

Deje esta ventana abierta: vuelve en el paso 5.

## Paso 2: Agregar SecureAI a Microsoft Entra ID

1. Abra el [centro de administración de Microsoft Entra](https://entra.microsoft.com).
2. Vaya a **Identidad → Aplicaciones → Aplicaciones empresariales** y haga clic en **Nueva aplicación**.
3. Busque **SecureAI** en la galería y selecciónela. Si su tenant todavía no la muestra, haga clic en **Crear su propia aplicación**, póngale `SecureAI`, elija **Integrar cualquier otra aplicación que no se encuentre en la galería (no en la galería)** y haga clic en **Crear**.
4. En la aplicación, abra **Inicio de sesión único** y elija **SAML**.

## Paso 3: Completar la configuración básica de SAML

1. En el cuadro **Configuración básica de SAML**, haga clic en **Editar**.
2. Pegue los valores del paso 1:
   - **Identificador (Id. de entidad)**: el identificador de SecureAI. Márquelo como **Predeterminado**.
   - **URL de respuesta (URL del Servicio de consumidor de aserciones)**: la URL de respuesta de SecureAI.
   - **URL de inicio de sesión**: la URL de inicio de sesión de SecureAI.
3. Deje vacíos **Estado de la retransmisión** y **URL de cierre de sesión** y haga clic en **Guardar**.

## Paso 4: Revisar las notificaciones y descargar el certificado

1. En **Atributos y notificaciones**, deje las notificaciones predeterminadas. SecureAI lee:
   - el email de `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/emailaddress` (`user.mail` por defecto);
   - el Id. de objeto de `http://schemas.microsoft.com/identity/claims/objectidentifier`, que Entra manda siempre.

   Si sus usuarios no tienen el atributo `mail`, edite la notificación emailaddress y ponga como origen `user.userprincipalname`, siempre que el UPN sea el email de su cuenta de SecureAI.
2. En **Certificados SAML**, descargue **Certificado (Base64)**.
3. En **Configurar SecureAI**, copie **URL de inicio de sesión** e **Identificador de Microsoft Entra**.
4. En **Usuarios y grupos**, asigne los usuarios o grupos que pueden entrar a SecureAI.

## Paso 5: Pegar los datos de Entra en SecureAI

1. De vuelta en el panel **Inicio de sesión único con SAML** de SecureAI, en **De tu proveedor de identidad**, complete:
   - **Identificador del proveedor**: el **Identificador de Microsoft Entra** (`https://sts.windows.net/<id-del-tenant>/`).
   - **URL de inicio de sesión del proveedor**: la **URL de inicio de sesión** de Entra (`https://login.microsoftonline.com/<id-del-tenant>/saml2`).
   - **Certificado de firma**: abra el archivo `.cer` descargado con un editor de texto y pegue todo su contenido, incluidas las líneas `-----BEGIN CERTIFICATE-----` y `-----END CERTIFICATE-----`.
2. Haga clic en **Guardar** y confirme su segundo factor.
3. Prenda el interruptor de la fila **Inicio de sesión único con SAML**.

## Paso 6: Probar el inicio de sesión

1. Abra SecureAI en una ventana privada del navegador.
2. Haga clic en **Continuar con tu organización (SSO)**. También puede abrir el ícono de SecureAI en [Mis aplicaciones](https://myapps.microsoft.com) o usar **Probar** en la página de inicio de sesión único de Entra.
3. Entre con un usuario de Entra asignado. SecureAI abre la cuenta de ese usuario.

## Renovar el certificado

Los certificados de firma de Entra vencen, por defecto a los tres años de creados. Antes de la fecha que muestra la fila en SecureAI:

1. En Entra, en **Certificados SAML**, cree un certificado nuevo y descargue su **Certificado (Base64)**.
2. En SecureAI, pegue el certificado nuevo en el panel **Inicio de sesión único con SAML** y guarde.
3. En Entra, active el certificado nuevo.

Haga los pasos 2 y 3 uno detrás del otro: SecureAI confía en un certificado a la vez. Con el certificado vencido, SecureAI rechaza los inicios por SAML hasta que cargue uno válido.

## Opcional: aprovisionar usuarios con SCIM

SCIM crea, actualiza y desactiva cuentas de SecureAI desde Entra. En SecureAI, abra **Admin → Identidad y acceso → Aprovisionamiento SCIM**, cree un token y copie la **URL del tenant**. En la aplicación empresarial de Entra, abra **Aprovisionamiento**, elija el modo **Automático** y pegue la URL del tenant y el token como **Token secreto**.

## Solución de problemas

| Mensaje en SecureAI | Causa y solución |
|---|---|
| Este método de inicio de sesión no está habilitado para tu organización. | El interruptor de SAML está apagado, falta un dato o venció el certificado. Abra el panel de SAML y revise los tres datos de Entra y la fecha del certificado. |
| No se pudo completar el inicio de sesión único. | SecureAI rechazó la aserción. Revise que el identificador y la URL de respuesta en Entra coincidan con los de SecureAI y que el certificado cargado en SecureAI sea el activo en Entra. |
| La sesión de inicio expiró o no se inició desde este navegador. | El inicio tardó más de 10 minutos o empezó en otro navegador. Vuelva a empezar desde el login de SecureAI o desde Mis aplicaciones. |
| Usuario no encontrado en la base de datos de SecureAI. | La persona no tiene cuenta de SecureAI con ese email. Créela o configure SCIM. |
| Esta cuenta de SecureAI está vinculada a otro usuario de tu proveedor de identidad. | Otro usuario de Entra entró antes a esta cuenta. Si la cuenta cambió de dueño a propósito, pida al soporte de Hiper AI que borre el vínculo. |

Los errores de Entra como `AADSTS50105` (usuario no asignado) o `AADSTS50011` (URL de respuesta que no coincide) aparecen en la página de Microsoft, antes de llegar a SecureAI. Se corrigen en la aplicación empresarial.
