---
title: "VMware vSphere Native Key Provider"
date: 2021-03-16T08:39:31-04:00
author: 'Jonathan Colon Feliciano'
draft: false
tags:
  - "VMware"
  - "KMS"
  - "Encryption"
---

Esta es una de mis funcionalidades favoritas de vSphere 7 Update 2. VMware incorporó un proveedor de claves nativo que permite utilizar cifrado de vSAN, cifrado de máquinas virtuales y vTPM sin desplegar un proveedor de claves externo. Antes, esta capacidad solo podía obtenerse mediante una solución de terceros como `HyTrust KeyControl`. En este artículo explico lo sencillo que es configurar y utilizar esta funcionalidad.

Accede a `[Configure > Key Providers]` para añadir el proveedor de claves local.

![Texto](/img/2021-03-10_21-08-1024x402.webp#center)

Selecciona `[ADD > Add Native Key Provider]`.

![Texto](/img/2021-03-10_21-08-1024x402.webp#center)

Especifica un nombre y presiona `[ADD KEY PROVIDER]`.

![Texto](/img/2021-03-10_21-10-1024x608.webp#center)

Realiza un respaldo de las claves maestras.

![Texto](/img/2021-03-10_21-25-1024x449.webp#center)

Guarda el proveedor de claves nativo en una ubicación segura. Opcionalmente, protege el archivo con una contraseña robusta.

![Texto](/img/2021-03-10_21-26-1024x318.webp#center)

Verifica que el modo de cifrado del host ESXi esté en [Enable].

![Texto](/img/2021-03-10_21-27-1024x460.webp#center)

Prueba la configuración cifrando una máquina virtual existente.

![Texto](/img/2021-03-10_21-30-1024x478.webp#center)

Cambia la política de almacenamiento predeterminada a [VM Encryption Policy].

![Texto](/img/2021-03-10_21-31-1024x630.webp#center)

La máquina virtual ahora está cifrada con el proveedor de claves nativo. `Una funcionalidad excelente`.

![Texto](/img/2021-03-10_21-35-1024x470.webp#center)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
