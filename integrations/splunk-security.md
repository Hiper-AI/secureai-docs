---
id: splunk-security
title: "Integración con Splunk Security (HEC)"
sidebarTitle: "Splunk"
icon: "/img/icons/splunk.svg"
sidebar_label: "Splunk Security"
description: "Guía de integración: Conexión de Splunk SIEM con HiperAI a través del recopilador de eventos HTTP (HEC)"
---

# Integración de seguridad de Splunk

Guía de integración: Conexión de Splunk SIEM con HiperAI

Esta guía describe los pasos necesarios para configurar Splunk para recibir registros de seguridad de HiperAI a través del HTTP Event Collector (HEC).

## Elija cómo integrar

Hay dos formas de integrar Splunk con SecureAI. En las dos, SecureAI envía los eventos al HTTP Event Collector (HEC) de su Splunk, así que los pasos 1 a 6 de esta guía se hacen siempre. Lo que cambia es qué hace Splunk con esos eventos.

<Tabs>
<Tab title="Opción 1: App oficial (recomendada)">

Instale la app [HiperAI SecureAI](https://splunkbase.splunk.com/app/10907) de Splunkbase. La publica Hiper AI, es gratuita y funciona en Splunk Enterprise y Splunk Cloud, versiones 9.0 a 10.6. La app agrega:

- Extracción de campos para todos los tipos de fuente `secureai:*`.
- El mapeo al CIM (modelos Authentication, Alerts, Data Loss Prevention y Change), para que Splunk Enterprise Security tome los hallazgos de SecureAI.
- El dashboard **SecureAI Overview**: hallazgos de seguridad, bloqueos de DLP, inicios de sesión fallidos, decisiones del gateway SMLTP, uso de IA por usuario y actividad del agente de endpoint.
- Tres alertas de ejemplo, que vienen deshabilitadas.

<div class="mac-window">
  ![App HiperAI SecureAI en Splunkbase](/img/splunk%20images/0%20-%20Splunkbase%20listing.png)
</div>

Para instalarla, en Splunk vaya a **Apps > Buscar más apps**, busque `HiperAI SecureAI` y haga clic en **Instalar**. También puede descargar el paquete desde [Splunkbase](https://splunkbase.splunk.com/app/10907) y subirlo en **Apps > Administrar apps > Instalar app desde archivo**.

La app busca en el índice `secureai_logs`; si usa otro, cambie el macro `secureai_index` en **Configuración > Búsqueda avanzada > Macros de búsqueda**.

Después siga los pasos 1 a 6 para configurar el HEC.

</Tab>
<Tab title="Opción 2: Solo HEC">

No instala nada en Splunk. Los eventos llegan al índice como JSON y puede buscarlos con SPL, pero sin mapeo al CIM, sin dashboard y sin alertas de ejemplo.

Siga los pasos 1 a 6 para configurar el HEC. Si más adelante instala la app, toma los eventos que ya estén en el índice.

</Tab>
</Tabs>

## Paso 1: crear un nuevo índice

Primero, crearemos un espacio dedicado para almacenar los registros de la aplicación.

### A. Desde la pantalla de inicio de Splunk, navegue hasta Configuración > Índices.

<div class="mac-window">
  ![Índices de configuración de Splunk](/img/splunk%20images/1%20-%20Splunk%20Integration.png)
</div>

### B. Haga clic en el botón Nuevo índice en la esquina superior derecha.

### C. Configurar el índice:

- **Nombre del índice**: `secureai_logs` (es el que usan por defecto la consola de SecureAI y la app; las capturas muestran otro nombre)
- Deje todas las demás opciones con sus valores predeterminados para una configuración estándar.
- Haga clic en **Guardar**.

<div class="mac-window">
  ![Configuración del índice Splunk](/img/splunk%20images/2%20-%20Splunk%20Integration.png)
</div>

Su nuevo índice ahora está creado y listo para recibir datos.

## Paso 2: Habilite el recopilador de eventos HTTP (HEC)

A continuación, nos aseguraremos de que Splunk esté escuchando las solicitudes de datos entrantes.

### A. Vaya a Configuración > Entradas de datos.

<div class="mac-window">
  ![Entradas de datos de Splunk](/img/splunk%20images/3%20-%20Splunk%20Integration.png)
</div>

### B. En "Entradas locales", haga clic en Recopilador de eventos HTTP.

<div class="mac-window">
  ![Recopilador de eventos HTTP de Splunk](/img/splunk%20images/4%20-%20Splunk%20Integration.png)
</div>

### C. En la esquina superior derecha, haga clic en Configuración global.

### D. Verifique la siguiente configuración:

- **Todos los tokens**: debe estar habilitado.
- **Habilitar SSL**: (Opcional) Se recomienda para entornos de producción, pero se puede deshabilitar para las pruebas iniciales.
- **Número de puerto HTTP**: asegúrese de que el puerto sea 8088.
- Haga clic en **Guardar**.

<div class="mac-window">
  ![Configuración global de Splunk HEC](/img/splunk%20images/5%20-%20Splunk%20Integration.png)
</div>

## Paso 3: Crear el token HEC

El token es la clave de acceso seguro que utilizará nuestra aplicación para autenticarse con Splunk.

### A. Regrese a la página del Recopilador de eventos HTTP (Configuración > Entradas de datos > Recopilador de eventos HTTP).

### B. Haga clic en el botón Nuevo token.

<div class="mac-window">
  ![Botón de token nuevo de Splunk](/img/splunk%20images/6%20-%20Splunk%20Integration.png)
</div>

### C. Configuración del token (pestaña 1):

- **Nombre**: `token_secureai_app`
- **Descripción**: (Opcional) Añade una breve descripción.
- **Habilitar reconocimiento del indexador**: **IMPORTANTE**: asegúrese de que esta casilla de verificación no esté marcada.
- Haga clic en **Siguiente**.

<div class="mac-window">
  ![Configuración del token Splunk](/img/splunk%20images/7%20-%20Splunk%20Integration.png)
</div>

### D. Configuración de entrada (pestaña 2):

- **Tipo de fuente**: haga clic en Seleccionar. En el campo de búsqueda, escriba `_json` y selecciónelo de la lista. Esto le dice a Splunk que espere datos en formato JSON.
- **Índices permitidos**: en la columna "Índices disponibles", busque el índice que creamos (`secureai_logs`) y haga clic en él para moverlo a la columna "Índices seleccionados".
- **Índice predeterminado**: seleccione `secureai_logs` en el menú desplegable.

<div class="mac-window">
  ![Configuración de entrada de Splunk](/img/splunk%20images/8%20-%20Splunk%20Integration.png)
</div>

- Haga clic en **Revisar** y luego en **Enviar**.

<div class="mac-window">
  ![Revisión y envío de Splunk](/img/splunk%20images/9%20-%20Splunk%20Integration.png)
</div>

### E. ¡Copia el valor del token!

Splunk ahora mostrará el valor del token. Cópialo inmediatamente y guárdalo en un lugar seguro. Este es el token que necesitarás configurar en nuestra aplicación.

<div class="mac-window">
  ![Valor del token de Splunk](/img/splunk%20images/10%20-%20Splunk%20Integration.png)
</div>

## Paso 4: Finalizar y compartir información

Ya casi has terminado. Sólo un último paso.

### A. Reúna la información

Para completar la integración, la aplicación necesita los siguientes tres datos:

1. **URL HEC**: la dirección de su servidor Splunk y el puerto HEC (por ejemplo, `http://splunk.yourcompany.com:8088/services/collector`).
2. **El token HEC**: el valor que copiaste en el paso anterior.
3. **El nombre del índice**: El nombre del índice que creó (`secureai_logs`).

<div class="mac-window">
  ![Información del índice de Splunk](/img/splunk%20images/11%20-%20Splunk%20Integration.png)
</div>

### B. Revisar las reglas del firewall

Asegúrese de que cualquier firewall entre el servidor de aplicaciones y su servidor Splunk permita el tráfico en el puerto HEC (normalmente TCP 8088).

## Paso 5: Nota sobre el formato de datos (tipo de fuente)

SecureAI pone el tipo de fuente de cada evento según el tipo de evento: `secureai:<tipo_de_evento>`, por ejemplo `secureai:policy_violation` o `secureai:audit_log`. Ese valor reemplaza el `_json` que eligió para el token, así que no tiene que hacer nada más.

Para buscar todos los eventos de SecureAI use `sourcetype="secureai:*"`, o el macro `` `secureai_events` `` si instaló la app. Cada evento llega con su propia hora en `_time` (cuándo ocurrió, no cuándo llegó) y con el índice que cargó en la consola.

## Paso 6: Verificar la integración

Una vez que haya ingresado los detalles de integración en la aplicación SecureAI, podrá verificar que la conexión esté funcionando correctamente.

### A. Pruebe la conexión

Utilice el botón "Probar conexión" dentro de nuestra aplicación. Esto enviará un evento de prueba a su índice Splunk.

<div class="mac-window">
  ![Conexión de prueba de Splunk](/img/splunk%20images/12%20-%20Splunk%20Integration.png)
</div>

Verá un mensaje de éxito si el evento se envió correctamente o un mensaje de error si alguno de los datos proporcionados es incorrecto.

### B. Encuentre el evento de prueba en Splunk

Para ver si el evento llegó a Splunk, vaya a la aplicación Búsqueda e informes.

En la barra de búsqueda, ejecute una búsqueda de su índice (por ejemplo, `index="secureai_logs"`).

Establezca el Intervalo de tiempo en "Últimas 24 horas". Debería ver aparecer el registro de prueba en los resultados.

<div class="mac-window">
  ![Resultados de la búsqueda de Splunk](/img/splunk%20images/13%20-%20Splunk%20Integration.png)
</div>

**Nota**: Dependiendo del tráfico de la red y la carga del sistema, a veces los registros pueden tardar hasta 10 minutos en aparecer en Splunk.

## ¡Listo!

Con estos pasos, su instancia de Splunk estará completamente configurada para integrarse con SecureAI 😎.