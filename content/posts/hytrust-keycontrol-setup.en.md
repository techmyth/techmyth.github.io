---
title: "HyTrust KeyControl – Key Management Server Setup"
date: 2021-03-23T08:39:31-04:00
author: 'Jonathan Colon Feliciano'
draft: false
tags:
  - "KMS"
  - "Encryption"
---

`HyTrust KeyControl` enables users to manage encryption keys at scale. It is available as an OVA for quick deployment and configuration in VMware vCenter. This article shows how to install and configure the KMS service in a `vSphere` environment.

##### Step 1 – Deploy the OVA package

![Text](/img/2021-03-13_15-51-1024x727.webp#center)

Browse to the OVA location.

![Text](/img/2021-03-13_15-52-1024x445.webp#center)

Enter a name for the new VM.

![Text](/img/2021-03-13_15-53-1024x574.webp#center)

Select where the new VM will run.

![Text](/img/2021-03-13_15-54-1024x582.webp#center)

Review the hardware requirements.

![Text](/img/2021-03-13_15-55-1024x576.webp#center)

Accept the license agreement.

![Text](/img/2021-03-13_15-56-1024x578.webp#center)

Select the VM configuration. Since this is a lab, the demo configuration is used.

#### Note: The demo configuration is not recommended for production environments.

![Text](/img/2021-03-13_15-56_1-1024x575.webp#center)

Select the storage and network for the new VM.

![Text](/img/2021-03-13_15-57-1024x575.webp#center)

Specify the VM network parameters.

![Text](/img/2021-03-13_16-01-1024x575.webp#center)

##### Step 2 – Configure the deployed KMS appliance

Power on the VM. You will be prompted to set a password for the `htadmin` account.

![Text](/img/2021-03-13_16-17-1024x757.webp#center)

Wait for the configuration process to complete.

![Text](/img/2021-03-13_16-17_1-1024x764.webp#center)

Open the KMS management console at `https://kms-ip-address` and provide the default credentials.

![Text](/img/2021-03-13_16-35.webp#center)

Complete the configuration wizard by selecting the instance type and setting a new password.

![Text](/img/2021-03-13_16-37_1-1024x281.webp#center)

Optionally configure email notifications.

![Text](/img/2021-03-13_16-39-1-1024x982.webp#center)

Download and store the Admin Key securely. This key is primarily used for recovery.

##### Step 3 – Enable the KMIP service

![Text](/img/2021-03-13_16-39_1-1024x379.webp#center)

The `Key Management Interoperability Protocol (KMIP)` enables communication between key management systems and cryptographic applications, including email, databases, and storage devices. Select `KMIP` in the top banner, set `State` to `Enabled`, and select `Version 1.1` under `Protocol`. Finally, enable `Restrict TLS` to ensure traffic uses TLS 1.2, then select `Apply`.

![Text](/img/2021-03-13_20-34-1024x403.webp#center)

### Summary

The KMS server is now configured and can provide additional security capabilities for infrastructure and cryptographic applications.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/F1F8DEV80)
