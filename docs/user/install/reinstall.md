---
title: "Reinstall Dappnode"
llm_description: "Step-by-step guide to reinstall Dappnode on the same machine: full backup, install from the latest ISO, update, restore the backup and start validators."
---

# Reinstall Dappnode

Reinstalling gives your machine a fresh, up-to-date operating system and brings your Dappnode back the way it was. It is the recommended way to move on when your Dappnode tells you that its operating system **no longer receives security updates**.

It comes down to three things: **back up**, **install**, **restore**.

## What comes back, and what doesn't

| Comes back with the backup | Does not come back |
| --- | --- |
| Your Dappnode settings and admin login | Blockchain data. Your nodes sync again after the reinstall |
| The configuration of all your packages | The data of the packages listed in the yellow box on the backup page |
| Important package data, such as validator keys and their slashing protection | |

## Running validators? Read this first

:::danger Never run the same validators in two places
If the same validator keys sign from two machines at the same time, the network **slashes** them: you lose part of your stake, the validator is expelled, and it cannot be undone.

Your backup contains your validator keys. So:

- **Restore the backup only when the old Dappnode is off for good.** Reinstalling on the same machine takes care of this, because the installation erases the old one. If you restore on a **different** machine, switch the old one off first and never turn it on again with those validators.
- **Do not restore the same backup on two Dappnodes.**
- **Do not import those keys anywhere else** (another Dappnode, another staking service) while they can still run here.
- **When in doubt, wait.** A validator that is offline for a while only misses some rewards. A slashed validator is gone.
:::

:::caution Expect some downtime
Your nodes have to sync again before your validators can work. Depending on the network and your hardware this takes from a few hours to a few days, and your validators miss their duties during that time.
:::

## What you need

- A **USB stick** of 2 GB or more. Everything on it will be erased.
- **Another computer** to download the files and prepare the USB stick.
- A **screen and a keyboard** connected to your Dappnode during the installation.
- An **Ethernet cable** connecting your Dappnode to the router.

## 1. Back up your Dappnode

1. Go to **System > Update** and install any pending update.
2. Go to **System > Backup**.
3. Read the yellow box, if there is one. It lists the packages whose data is **not** in the backup. If one of them holds something you cannot recreate, save it separately first.
4. Type your **admin password** and choose a new **backup password**. The backup is locked with this password, and it cannot be opened without it.
5. Click **Create backup**.
6. If you run validators, Dappnode asks what to do with them. Choose **Stop, I'm moving** (_I am moving or reinstalling this Dappnode_). Your validators stop and stay stopped, so the backup holds exactly what they last signed. Do not choose _Pause and copy_ here: it leaves your validators running on this Dappnode, and they must be stopped before the backup is restored anywhere.
7. The backup file downloads to your computer. Its name ends in `.dnbackup`.

![Full backup](/img/full-backup-create.png)

:::danger Keep the file and the password safe
Check that the `.dnbackup` file is on your computer before you continue, and keep it somewhere other than the Dappnode. The next step erases the Dappnode's disk. If your validator keys were in the backup, this file is the only copy of them, and anyone who has the file and its password has your keys.
:::

## 2. Install Dappnode from the ISO

Follow the [ISO Installation](/docs/user/install/iso) guide. It takes you through downloading the latest Dappnode, preparing the USB stick and installing.

:::danger
The installation erases the Dappnode's disk. Do not start it until your backup file is safely on another computer.
:::

## 3. Open your new Dappnode

1. Connect to your Dappnode. The quickest way is its Wi-Fi: look for **DappnodeWIFI** and use the password `dappnode`. See [Access Dappnode via Wi-Fi](/docs/user/getting-started/access-dappnode-via-wifi), or the [other ways to connect](/docs/user/access-your-dappnode/overview).
2. Open [http://my.dappnode](http://my.dappnode) and [register](/docs/user/getting-started/register) a user. This user is temporary: the restore brings back your old admin login.

## 4. Update it

Go to **System > Update** and install the updates until it says **System up to date**.

:::info Why this matters
A Dappnode can only restore a backup made on its own version or an older one. The ISO can be a few versions behind the Dappnode you backed up, so update first.
:::

## 5. Restore your backup

:::danger Before you restore: is the old Dappnode off?
If you reinstalled on the same machine, the old Dappnode is already gone and you can continue.

If your old Dappnode is **another machine**, switch it off now and keep it off. Restoring this backup while the old Dappnode still runs your validators gets them **slashed**.
:::

1. Go to **System > Backup** and scroll to **Restore**.
2. Click **Choose File** and select your `.dnbackup` file.
3. Type the **backup password** and click **Read backup**.
4. Choose **Exact clone**. This makes the new Dappnode a copy of the old one: settings, admin login and package data.
5. Review what the restore will do. If the backup has validator keys, it asks you to confirm that the old Dappnode is switched off and will stay off. Tick it only if that is true. Then type the admin password of the **new** Dappnode, the one you registered in step 3.
6. Click **Restore**.

When it finishes, log in with the admin password of your **old** Dappnode.

## 6. Start your validators

Validator packages come back **stopped**, so nothing is signed before you decide.

1. Make sure, one last time, that these validators are not running anywhere else. If the old Dappnode was another machine and you are not sure it has been off for at least 15 minutes, wait.
2. Wait until your nodes have synced. You can follow it on the **Dashboard**.
3. Open each validator package and start it.

:::tip You are done
Your Dappnode is back, on an operating system that receives updates. Keep the backup file for a while, until you have seen everything working, and never restore it on another machine while this one runs your validators.
:::

## Need help?

Ask in the support channel of our [Discord](https://discord.gg/dappnode). Tell us at which step you are.
