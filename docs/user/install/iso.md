---
title: "ISO Installation"
llm_description: "Guide to install Dappnode from the ISO: what you need, which file to download, preparing the USB stick, booting from it and the first start."
---

# ISO Installation

The ISO installs Dappnode together with its operating system (Debian) on a machine of its own. It is the recommended way to install on a dedicated machine.

:::danger The installation erases the machine
Everything on the machine's disk is deleted. If it already runs a Dappnode, follow [Reinstall Dappnode](/docs/user/install/reinstall) first, so you have a backup to restore.
:::

## What you need

- A **USB stick** of 2 GB or more. Everything on it will be erased.
- **Another computer** to download the ISO and prepare the USB stick.
- A **screen and a keyboard** connected to the machine during the installation.
- An **Ethernet cable** connecting the machine to your router. The installer downloads part of the system, so it fails without internet.

## 1. Download the ISO

Go to the [latest Dappnode release](https://github.com/dappnode/DAppNode/releases/latest). Under **Assets** there are two files that end in `.iso`. Download one:

| ISO | What it does | Choose it if |
| --- | --- | --- |
| **Unattended** | Installs everything by itself, without asking anything | You want the simplest path (**recommended**) |
| **Attended** | Asks you about language, disk and user during the installation | The machine has more than one disk, or you want to decide those details |

:::caution More than one disk?
The unattended ISO uses **every** internal disk of the machine and erases all of them without asking. If one of your disks holds data you want to keep, use the attended ISO or unplug that disk first.
:::

## 2. Prepare the USB stick

1. Download and open [Balena Etcher](https://etcher.balena.io/#download-etcher).
2. Plug in the USB stick.
3. Select the ISO you downloaded, select the USB stick, and click **Flash!**.

![Open Etcher](/img/Open_Etcher.png)

## 3. Start the machine from the USB stick

1. Plug the USB stick, the Ethernet cable, the screen and the keyboard into the machine.
2. Turn it on and open the **boot menu**. The key depends on the manufacturer: usually **F2**, **F10**, **F12**, **ESC** or **DEL**, pressed right after turning it on.
3. Select the USB stick.

## 4. Install

- **Unattended ISO**: the installation runs by itself. Wait until it finishes.
- **Attended ISO**: follow the questions on the screen.

When it finishes, remove the USB stick and let the machine restart. It may restart twice before Dappnode is ready.

:::tip User and password of the machine
The unattended ISO creates the user `dappnode` with the password `dappnode.s0`. You only need them to log in on the machine itself. Change the password during the [setup](/docs/user/getting-started/setup#change-host-user-password).
:::

## 5. Open your Dappnode

After a few minutes Dappnode is running. You no longer need the screen and the keyboard: you use Dappnode from another device.

- **New Dappnode?** Continue with [Access Dappnode via Wi-Fi](/docs/user/getting-started/access-dappnode-via-wifi).
- **Reinstalling?** Go back to [Reinstall Dappnode](/docs/user/install/reinstall#3-open-your-new-dappnode) and continue with step 3.
