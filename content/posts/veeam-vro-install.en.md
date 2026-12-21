---
title: 'Veeam: Recovery Orchestrator installation'
date: '2024-12-03T00:00:00-00:00'
author: 'Jonathan Colon'
draft: false
tags:
    - VEEAM
    - Powershell
    - Recovery Orchestration
---

Hello everyone,

In this lab I will show how to perform a basic installation of `Veeam Recovery Orchestrator (VRO)`. This application is a viable alternative to `VMware Site Recovery Manager`; in my opinion, VRO provides greater capabilities.

The installation files can be downloaded from the Veeam website. For this lab I will use the 30-day trial version. Register through the [Recovery Orchestrator Trial](https://www.veeam.com/products/veeam-data-platform/recovery-orchestration.html) page.

![vro_install_00](/img/2024/vro_install/vro_install_00.webp#center)

Review the [system requirements](https://helpcenter.veeam.com/docs/vro/userguide/system_requirements.html?ver=70) before beginning. In this lab I use the minimum requirements on a local server.

```powershell
PS /home/rebelinux> Get-VM -Name VEEAM-DRO-01V | Select-Object -Property Name,NumCpu,MemoryGB,ProvisionedSpaceGB

Name NumCpu MemoryGB ProvisionedSpaceGB
---- ------ -------- ------------------
VEEAM-DRO-01V      2    8.000            204.263

PS /home/rebelinux>
```

Run `Setup.exe` to begin.

![vro_install_01](/img/2024/vro_install/vro_install_01.webp#center)

Select `Install`.

![vro_install_02](/img/2024/vro_install/vro_install_02.webp#center)

Select `Veeam Recovery Orchestrator 7.1`.

![vro_install_03](/img/2024/vro_install/vro_install_03.webp#center)

Read and accept the license agreement.

![vro_install_05](/img/2024/vro_install/vro_install_05.webp#center)

Select the products to install.

![vro_install_06](/img/2024/vro_install/vro_install_06.webp#center)

Choose the licensing method.

![vro_install_07](/img/2024/vro_install/vro_install_07.webp#center)

Select the license to use.

![vro_install_08](/img/2024/vro_install/vro_install_08.webp#center)

Continue after the license has been identified.

![vro_install_09](/img/2024/vro_install/vro_install_09.webp#center)

Select an account with local administrator privileges on the target server.

![vro_install_10](/img/2024/vro_install/vro_install_10.webp#center)

Configure the SQL server. In this lab SQL is installed on the VRO server, but a remote SQL instance can also be specified.

![vro_install_10_2](/img/2024/vro_install/vro_install_10_2.webp#center)

Review and resolve any prerequisite or configuration issues.

![vro_install_11](/img/2024/vro_install/vro_install_11.webp#center)

Review the configuration and continue if all requirements are met.

![vro_install_12](/img/2024/vro_install/vro_install_12.webp#center)

Wait for the installation to complete.

![vro_install_13](/img/2024/vro_install/vro_install_13.webp#center)

Select `Finish`.

![vro_install_14](/img/2024/vro_install/vro_install_14.webp#center)

If prompted, restart the server to apply the configuration.

![vro_install_15](/img/2024/vro_install/vro_install_15.webp#center)

After the server initializes, open the management portal using the desktop shortcut.

![vro_install_16](/img/2024/vro_install/vro_install_16.webp#center)

The management portal will guide you through the remaining configuration, which will be covered in a future lab.

![vro_install_17](/img/2024/vro_install/vro_install_17.webp#center)

I hope this lab is useful in your professional work.

### See you next time

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
