---
title: "HyTrust KeyControl – Instalación del servidor de administración de claves"
date: 2021-03-23T08:39:31-04:00
author: 'Jonathan Colon Feliciano'
draft: false
tags:
  - "KMS"
  - "Encryption"
---

`HyTrust KeyControl` permite administrar claves de cifrado a escala. Está disponible como un archivo OVA para facilitar su instalación y configuración en VMware vCenter. En este artículo muestro cómo instalar y configurar el servicio KMS en un ambiente `vSphere`.

##### Paso 1 – Desplegar el paquete OVA

![Texto](/img/2021-03-13_15-51-1024x727.webp#center)

Busca la ubicación del archivo OVA.

![Texto](/img/2021-03-13_15-52-1024x445.webp#center)

Especifica el nombre de la nueva máquina virtual.

![Texto](/img/2021-03-13_15-53-1024x574.webp#center)

Selecciona dónde se ejecutará la nueva máquina virtual.

![Texto](/img/2021-03-13_15-54-1024x582.webp#center)

Revisa los requisitos de hardware.

![Texto](/img/2021-03-13_15-55-1024x576.webp#center)

Acepta el acuerdo de licencia.

![Texto](/img/2021-03-13_15-56-1024x578.webp#center)

Selecciona la configuración de la máquina virtual. Como este es un laboratorio, se utiliza la configuración de demostración.

#### Nota: La configuración de demostración no se recomienda para ambientes de producción.

![Texto](/img/2021-03-13_15-56_1-1024x575.webp#center)

Selecciona el almacenamiento y la red donde se ejecutará la nueva máquina virtual.

![Texto](/img/2021-03-13_15-57-1024x575.webp#center)

Especifica los parámetros de red de la máquina virtual.

![Texto](/img/2021-03-13_16-01-1024x575.webp#center)

##### Paso 2 – Configurar el dispositivo KMS

Enciende la máquina virtual desplegada. El sistema solicitará una contraseña para la cuenta `htadmin`.

![Texto](/img/2021-03-13_16-17-1024x757.webp#center)

Espera a que finalice el proceso de configuración.

![Texto](/img/2021-03-13_16-17_1-1024x764.webp#center)

Accede a la consola de administración KMS mediante `https://kms-ip-address` y especifica las credenciales predeterminadas.

![Texto](/img/2021-03-13_16-35.webp#center)

Completa el asistente de configuración seleccionando el tipo de instancia y especificando una contraseña nueva.

![Texto](/img/2021-03-13_16-37_1-1024x281.webp#center)

De manera opcional, configura las notificaciones por correo electrónico.

![Texto](/img/2021-03-13_16-39-1-1024x982.webp#center)

Descarga y guarda la clave de administrador en una ubicación segura. Esta clave se utiliza principalmente para recuperación.

##### Paso 3 – Habilitar el servicio KMIP

![Texto](/img/2021-03-13_16-39_1-1024x379.webp#center)

El `Key Management Interoperability Protocol (KMIP)` permite la comunicación entre sistemas de administración de claves y aplicaciones criptográficas, incluyendo correo electrónico, bases de datos y dispositivos de almacenamiento. Selecciona `KMIP` en la barra superior, cambia `State` a `Enabled` y selecciona `Version 1.1` en `Protocol`. Finalmente, habilita `Restrict TLS` para asegurar que el tráfico utilice TLS 1.2 y presiona `Apply`.

![Texto](/img/2021-03-13_20-34-1024x403.webp#center)

### Resumen

El servidor KMS ya está configurado y puede proporcionar capacidades adicionales de seguridad para la infraestructura y las aplicaciones criptográficas.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
