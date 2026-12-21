---
title: 'Veeam: Recovery Orchestrator initial configuration'
date: '2024-12-05T00:00:00-00:00'
author: 'Jonathan Colon'
draft: false
tags:
    - VEEAM
    - Powershell
    - Recovery Orchestration
---

Hello everyone,

In [part 1]({{< ref "/posts/veeam-vro-install" >}} "Recovery Orchestrator installation") of this lab series about `Veeam Recovery Orchestrator (VRO)`, I showed how to perform a basic product installation. This time I will show how to complete the initial VRO configuration.

After logging in to the VRO portal, a series of steps is displayed to configure the application.

![vro_install_00](/img/2024/vro_initial_config/vbo_initial_config_00.webp)

On the initial `Initial Configuration Wizard` screen, select `Next`.

![vro_install_01](/img/2024/vro_initial_config/vbo_initial_config_01.webp)

Add an account that can administer the platform.

![vro_install_02](/img/2024/vro_initial_config/vbo_initial_config_02.webp)

Specify the domain account in `Domain\Username` format and provide its credentials.

![vro_install_03](/img/2024/vro_initial_config/vbo_initial_config_03.webp)

Select `Add` to add the account.

![vro_install_04](/img/2024/vro_initial_config/vbo_initial_config_04.webp)

After adding all accounts that will administer VRO, select `Apply`.

![vro_install_05](/img/2024/vro_initial_config/vbo_initial_config_05.webp)

Specify the VRO server details. This information is used in reports.

![vro_install_06](/img/2024/vro_initial_config/vbo_initial_config_06.webp)

When finished, select `Next`.

![vro_install_07](/img/2024/vro_initial_config/vbo_initial_config_07.webp)

The next step is to install the VRO agent on the `Veeam Backup & Replication (VBR)` server. Select `Deploy Orchestrator agent`.

![vro_install_08](/img/2024/vro_initial_config/vbo_initial_config_08.webp)

Select `Add`.

![vro_install_09](/img/2024/vro_initial_config/vbo_initial_config_09.webp)

Specify the VBR server connection parameters. If necessary, create a new credential to authenticate to the VBR server. Finally, select `Add`.

![vro_install_10](/img/2024/vro_initial_config/vbo_initial_config_10.webp)

After adding the VBR server, select `Apply`.

![vro_install_11](/img/2024/vro_initial_config/vbo_initial_config_11.webp)

The next step is to add the VMware infrastructure by selecting `Connect vCenter Server`.

![vro_install_12](/img/2024/vro_initial_config/vbo_initial_config_12.webp)

Select `Add`.

![vro_install_13](/img/2024/vro_initial_config/vbo_initial_config_13.webp)

Specify the vCenter Server connection parameters.

![vro_install_14](/img/2024/vro_initial_config/vbo_initial_config_14.webp)

Create a new credential to authenticate to vCenter Server.

![vro_install_16](/img/2024/vro_initial_config/vbo_initial_config_16.webp)

Select `Add` to add the server.

![vro_install_17](/img/2024/vro_initial_config/vbo_initial_config_17.webp)

After adding vCenter Server, select `Apply` to save the changes.

![vro_install_18](/img/2024/vro_initial_config/vbo_initial_config_18.webp)

In a future lab we will add a `Storage System`; for this lab, select `Next`.

![vro_install_19](/img/2024/vro_initial_config/vbo_initial_config_19.webp)

Review the parameters used during the initial configuration and select `Finish` to save the changes and complete the VRO server configuration.

![vro_install_20](/img/2024/vro_initial_config/vbo_initial_config_20.webp)

Finally, the `Overview` screen displays the infrastructure added through the `Initial Configuration Wizard`.

![vro_install_21](/img/2024/vro_initial_config/vbo_initial_config_21.webp)

I hope this lab is useful in your professional work.

### See you next time

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
