---
sidebar_position: 5
title: "Apps OAuth y SSO autorizadas en su proveedor de identidad"
sidebar_label: "Apps OAuth"
description: "Vea qué apps de terceros, en especial las de IA, autorizó su gente en Microsoft Entra ID, Google Workspace u Okta, con qué permisos, y revóquelas desde SecureAI."
---

# Apps OAuth y SSO

Un empleado conecta una IA a su correo o a su Drive con dos clics: la app pide permiso, el empleado acepta y desde ese momento la app lee sus datos desde la nube del proveedor. Ese acceso no pasa por el navegador ni por la red de la empresa.

**Inventario → Apps OAuth** lista las apps que su gente autorizó en su proveedor de identidad (IdP), marca las de IA y las que piden lectura amplia (correo, archivos, calendario, directorio), y le permite revocar el acceso por persona o para todos. SecureAI lee Microsoft Entra ID, Google Workspace y Okta.

## Qué muestra

- **Apps de IA**, marcadas con el catálogo de SecureAI. Una app cuenta como IA si su dominio está en el catálogo de sitios o APIs de IA, si la publica un proveedor de IA (OpenAI, Anthropic, Mistral, Perplexity y otros) o, con confianza baja, por su nombre. Las apps de Google, Microsoft, Slack o Notion no cuentan como IA solo por quién las publica.
- **Permisos** de cada app, con los de lectura amplia destacados (por ejemplo `Mail.Read`, `Files.Read.All`, `gmail.readonly`, `drive`).
- **Personas** que la autorizaron y desde cuándo. **Toda la organización** indica que un administrador dio el consentimiento para todos.
- **Acceso**: OAuth, SSO o los dos.

SecureAI sincroniza cada 6 horas y cuando usted pulsa **Sincronizar ahora** en el conector. Si un listado del IdP falla o llega incompleto, SecureAI no borra nada de lo que ya tenía.

## Conectar el proveedor de identidad

Vaya a **Admin → Integraciones**, categoría **IAM**, grupo **Acceso de apps (OAuth y SSO)**, y abra la tarjeta de su IdP. **Probar conexión** le dice qué permisos faltan antes de guardar. Guardar las credenciales pide su segundo factor. Los secretos se guardan cifrados y nunca se vuelven a mostrar.

Los permisos de escritura solo hacen falta para revocar. Sin ellos, SecureAI muestra el inventario y la revocación falla con un aviso del permiso que falta.

### Microsoft Entra ID

1. En el centro de administración de Entra cree un **registro de aplicación** de un solo inquilino y genere un **secreto de cliente**.
2. En **Permisos de API → Microsoft Graph → Permisos de aplicación** agregue:

| Permiso | Para qué |
|---|---|
| `Application.Read.All` | Listar las apps (entidades de servicio) y dejar afuera las de Microsoft. |
| `Directory.Read.All` | Resolver los usuarios y grupos que autorizaron o tienen asignada cada app. |
| `DelegatedPermissionGrant.ReadWrite.All` | Leer y borrar los consentimientos de usuarios y de administrador. Hace falta para revocar. |
| `AppRoleAssignment.ReadWrite.All` | Leer y quitar asignaciones SSO y permisos de aplicación. Hace falta para revocar. |

3. Otorgue el **consentimiento de administrador**. Necesita el rol **Administrador de roles con privilegios** o **Administrador global**.
4. En SecureAI cargue el **Id. de directorio (inquilino)**, el **Id. de aplicación (cliente)** y el **valor del secreto**.

### Google Workspace

1. En Google Cloud cree una **cuenta de servicio** y descargue su clave JSON.
2. En la consola de administración de Google, **Seguridad → Acceso y control de datos → Controles de API → Delegación de todo el dominio**, autorice el **ID de cliente** de la cuenta de servicio con estos scopes:

| Scope | Para qué |
|---|---|
| `https://www.googleapis.com/auth/admin.directory.user.readonly` | Listar los usuarios del dominio. |
| `https://www.googleapis.com/auth/admin.directory.user.security` | Leer los tokens OAuth de cada usuario y revocarlos. |

3. En SecureAI pegue la clave JSON, el email de un **superadministrador** (la cuenta de servicio actúa en su nombre) y, si tiene varios, el **ID de cliente** de Google Workspace.

Google no publica por API las apps SAML, así que para Google SecureAI muestra solo las apps OAuth.

### Okta

1. Inicie sesión en Okta con un administrador que tenga el rol **Super Administrator** o **Application Administrator**. Un token de API de Okta hereda los permisos del administrador que lo crea.
2. En **Security → API → Tokens** cree un token.
3. En SecureAI cargue la **URL de su org** (`https://<su-org>.okta.com`, también `oktapreview.com` u `okta-emea.com`) y el token. SecureAI solo acepta dominios de Okta.

SecureAI lee las apps, quién las tiene asignadas y los permisos de API que cada app recibió para toda la org.

## Revocar

Desde la tabla (**Revocar** revoca para todos) o desde el detalle de la app (una persona o todos):

1. Escriba el **motivo**. Es obligatorio y queda en Activity Logs.
2. Confirme con su segundo factor si no lo usó en los últimos minutos.

SecureAI borra el permiso en el IdP y actualiza el inventario. En Activity Logs queda el evento **identity_app_grant_revoked** con el proveedor, la app, la persona (o "todos"), el motivo y cuántos permisos se revocaron.

Qué borra en cada IdP:

| IdP | Por persona | Para todos |
|---|---|---|
| Entra ID | Todos los consentimientos y asignaciones de esa persona en la app | Además, el consentimiento de administrador y los permisos de aplicación |
| Google Workspace | El token OAuth de esa persona | El token de cada persona que la autorizó |
| Okta | La asignación de esa persona | Todas las asignaciones y los permisos de API de la app |

Límites:

- Un consentimiento dado **para toda la organización** y una **asignación a un grupo** de Entra solo se revocan para todos: por persona alcanzarían a más gente que la elegida.
- La persona puede volver a autorizar la app. Para impedirlo, restrinja el consentimiento de usuarios en su IdP.
- Si el IdP devolvió más usuarios de los que SecureAI guarda para una app, revocar para todos no se da por completo y el aviso le pide revisar la app en el IdP.

## Alerta de app de IA nueva

La protección **Aviso de apps de IA autorizadas con lectura amplia** (Admin → Protecciones) avisa cuando alguien autoriza una app de IA que pide lectura amplia, o cuando una app así suma una persona nueva. Nace apagada. La primera sincronización de un conector no alerta: arma la línea de base. El aviso sale por los canales de las alertas de riesgo de IA (email, Slack, webhook) y queda en Activity Logs como **identity_ai_app_alert**.

## Relacionado

- [Inventario de NHIs](/discovery/nhi-inventory)
- [Microsoft Entra ID (SSO)](/iam/microsoft-entra-id)
- [Google Workspace (SSO)](/iam/google-workspace)
