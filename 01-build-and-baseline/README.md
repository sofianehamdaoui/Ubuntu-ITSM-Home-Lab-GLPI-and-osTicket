# Lab 01 - Build and secure the Ubuntu Server baseline

**Started:** November 27, 2026  
**Purpose:** Prepare an Ubuntu Server VM as a reusable starting point for the planned GLPI and osTicket deployments.  
**Environment recorded:** Proxmox VM named `itsm-lab`, 4 vCPUs, 6 GiB RAM, 40 GiB virtual disk.  
**Snapshot recorded:** `glpi-osticket-01-after-install` — an Ubuntu installation snapshot, not an application-deployment snapshot.

I used one interface for management and a separate interface for outbound connectivity. I administered the VM from a Fedora workstation over the management network. The second interface received its address through DHCP.

## 1. Download and verify the Ubuntu Server ISO

I downloaded the Ubuntu Server 24.04.3 ISO to Proxmox's ISO storage and compared its SHA-256 checksum with the published value. My first comparison failed, because I copied the hash of another version of Ubuntu; a later comparison returned `OK`.

![Ubuntu download page](./screenshots/01-ubuntu-web-site.png)

![Select an Ubuntu version and checksum](./screenshots/02-download-ubuntu-iso.png)

![Locate and compare the ISO checksum - failed](./screenshots/03-iso-hash-fail.png)

![Locate and compare the ISO checksum](./screenshots/03-iso-hash-ok.png)

```bash
cd /var/lib/vz/template/iso/
wget https://releases.ubuntu.com/24.04/ubuntu-24.04.3-live-server-amd64.iso

echo "<published-sha256>  ubuntu-24.04.3-live-server-amd64.iso" | sha256sum -c
```

```bash
$:/var/lib/vz/template/iso# echo "e907d92eeec9df64163a7e454cbc8d7755e8ddc7ed42f99dbc80c40f1a138433  ubuntu-24.04.3-live-server-amd64.iso" | sha256sum -c
ubuntu-24.04.3-live-server-amd64.iso: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
$:/var/lib/vz/template/iso# echo "c3514bf0056180d09376462a7a1b4f213c1d6e8ea67fae5c25099c6fd3d8274b  ubuntu-24.04.3-live-server-amd64.iso" | sha256sum -c
ubuntu-24.04.3-live-server-amd64.iso: OK 
```

## 2. Create and install the VM

I created a Proxmox VM with two VirtIO network interfaces on the lab's management and outbound bridges, then installed Ubuntu Server through the Proxmox console. I set the management address without a default gateway, installed OpenSSH, and rebooted after installation.

```bash
qm create 110 --name itsm-lab --memory 6144 --cores 4 --cpu host \
  --net0 virtio,bridge=vmbr0 \
  --net1 virtio,bridge=vmbr1 \
  --scsihw virtio-scsi-single --scsi0 vm-storage:40 \
  --ide2 local:iso/ubuntu-24.04.3-live-server-amd64.iso,media=cdrom \
  --boot order='ide2;scsi0' --ostype l26 --agent enabled=1
```

![Ubuntu VM in Proxmox](./screenshots/04-ubuntu-vm.png)

## 3. Establish SSH access from Fedora

I created a dedicated Ed25519 client key on Fedora, protected its passphrase in my password manager, copied the public key to the VM, and added a host alias to `~/.ssh/config`.

```bash
ssh-keygen -t ed25519 -a 100 -C "GLPI-osTicket-Lab" -f ~/.ssh/id_ed25519_itsm
ssh-copy-id -i ~/.ssh/id_ed25519_itsm.pub <admin-user>@<management-ip>
```

I accepted the new server host key, then checked its fingerprint on the server.

![Check the Ubuntu server SSH fingerprint](./screenshots/05-server-ssh-finger-print.png)

![SSH session to the Ubuntu VM](./screenshots/06-connected-by-ssh.png)

Example client configuration:

```sshconfig
Host ITSM-GLPI
    HostName <management-ip>
    User <admin-user>
    IdentityFile ~/.ssh/id_ed25519_itsm

Host *
    AddKeysToAgent yes
    IdentitiesOnly yes
```

I then connected with `ssh ITSM-GLPI`.

## 4. Harden SSH

I checked the daemon configuration and effective settings, then added a drop-in to disable password authentication and root login. I validated the effective settings and reloaded the SSH service.

```bash
sudo sshd -t
sudo sshd -T | grep -Ei 'passwordauth|permitroot|listenaddress'

$ sudo tee /etc/ssh/sshd_config.d/01-hardening.conf << 'EOF'
> PasswordAuthentication no
> PermitRootLogin no
> EOF
[sudo] password for sofiane: 
PasswordAuthentication no
PermitRootLogin no

sudo sshd -t
sudo sshd -T | grep -Ei 'passwordauth|permitroot'
sudo systemctl reload ssh
```

The recorded pre-change output showed password authentication enabled, and root login set to `without-password`; post-change output showed both set to `no`. Before reusing this sequence remotely, keep a tested key-based session open and verify a second key-based login before closing it.

A connection attempt without a client key was rejected with `Permission denied (publickey)`.

```bash
$ ssh sofiane@192.168.2.33
sofiane@192.168.2.33: Permission denied (publickey).
```

## 5. Limit inbound SSH with UFW

The initial checks showed UFW inactive and no existing user-added rules. I configured default-deny inbound traffic, allowed outbound traffic, and allowed SSH only on the management interface from the management subnet. I enabled UFW and confirmed its recorded status showed that single SSH allow rule.

>```bash
>sudo ufw status
>sudo ufw show added
>sudo ufw default deny incoming
>sudo ufw default allow outgoing
>sudo ufw allow in on ens18 from 192.0.2.0/24 to any port 22 proto tcp
>sudo ufw enable
>sudo ufw status verbose
>```

```bash
sofiane@itsm:~$ sudo ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)

sofiane@itsm:~$ sudo ufw default allow outgoing 
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)

sofiane@itsm:~$ sudo ufw allow in on ens18 from 192.168.2.0/24 to any port 22 proto tcp
Rules updated

sofiane@itsm:~$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup

sofiane@itsm:~$ sudo ufw status verbose 
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp on ens18            ALLOW IN    192.168.2.0/24    
```

Before applying firewall changes over SSH, confirm the management interface, subnet, and allow rule, and retain console access. The original logs also showed an attempted SSH connection over the outbound interface timing out and a UFW log entry blocking it. This supports only the conclusion that this tested request was blocked; it does not prove every other inbound path is unreachable.

I verified SSH access over the management network, then tested the VM’s uplink address from my laptop over Wi-Fi. The uplink connection timed out. On the VM, a UFW log entry showed the laptop’s TCP request to port 22 being blocked on ens19.

From my Fedora:

```bash
~$ ssh -4 -o ConnectTimeout=5 sofiane@192.168.4.38
ssh: connect to host 192.168.4.38 port 22: Connection timed out
```

UFW logs on the VM:

```bash
sofiane@itsm:~$ sudo journalctl -k --since "2 minutes ago" --no-pager | grep -F '[UFW BLOCK]'
[sudo] password for sofiane: 
Dec 06 16:09:56 itsm kernel: [UFW BLOCK] IN=ens19 OUT= MAC=bc:24:11:f7:95:60:ce:9f:cc:54:b1:c8:08:00 SRC=192.168.4.84 DST=192.168.4.38 LEN=60 TOS=0x18 PREC=0xA0 TTL=64 ID=62306 DF PROTO=TCP SPT=54784 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0 
sofiane@itsm:~$ 
```

## 6. Update, set the hostname, and record checks

### Update

I refreshed Ubuntu’s package lists with `apt update`, then upgraded the installed packages with `apt upgrade`. The `&&` meant the upgrade would only run if the package list refresh succeeded, and `-y` accepted the upgrade prompts automatically. I rebooted afterward; so the VM could start with any newly installed kernel before I continued configuring it.

```bash
sofiane@itsm:~$ sudo apt update && sudo apt upgrade -y
[sudo] password for sofiane: 
Hit:1 http://ca.archive.ubuntu.com/ubuntu noble InRelease
.
.(Output excerpt)
.
Systems on them will not be added to the GRUB boot configuration.
Check GRUB_DISABLE_OS_PROBER documentation entry.
Adding boot menu entry for UEFI Firmware Settings ...
done
sofiane@itsm:~$ sudo reboot now
```

### Setting the hostname to glpi

I renamed VM 110 from `itsm` to `glpi` so I could tell which server I was working on when switching between the `GLPI` and `osTicket` VMs. After running `hostnamectl`, I checked `/etc/hosts` and found that the `127.0.1.1` entry still pointed to the old name. I changed that entry to `glpi` so the local hostname mapping matched the new name, then ran exec bash to refresh the shell prompt. I used `hostnamectl --static` to confirm the configured hostname rather than relying on the prompt alone.

```bash
sofiane@itsm:~$ sudo hostnamectl set-hostname glpi
[sudo] password for sofiane: 
sofiane@itsm:~$ grep -nE '127\.0\.1\.1|itsm|glpi' /etc/hosts
2:127.0.1.1 itsm
```

```bash
sofiane@itsm:~$ sudo nano /etc/hosts
sofiane@itsm:~$ grep -nE '127\.0\.1\.1|itsm|glpi' /etc/hosts
2:127.0.1.1 glpi
sofiane@itsm:~$ exec bash
```

## Verification

Before installing GLPI, I recorded the VM’s baseline; so I’d have a known configuration to compare against if something broke later.

```bash
sofiane@glpi:~$ hostnamectl --static 
glpi
```

>Hostname: `hostnamectl --static` returned `glpi`, confirming the rename.

```bash
sofiane@glpi:~$ ip -br -4 addr
lo               UNKNOWN        127.0.0.1/8 
ens18            UP             192.168.2.33/24 
ens19            UP             192.168.4.29/22 metric 100 
```

> Interface addresses: `ip -br -4 addr` showed the static management address `192.168.2.33/24` on `ens18` and the current `DHCP` address `192.168.4.29/22` on `ens19`. The uplink address is what I observed during this check, not a fixed address.

```bash
sofiane@glpi:~$ ip -4 route get 192.168.2.10
192.168.2.10 dev ens18 src 192.168.2.33 uid 1000 
    cache 

sofiane@glpi:~$ ip -4 route get 1.1.1.1
1.1.1.1 via 192.168.4.1 dev ens19 src 192.168.4.29 uid 1000 
    cache 
```

> Route selection: The route to my Fedora laptop at `192.168.2.10` used `ens18`, while the route to `1.1.1.1` used `ens19` through `192.168.4.1`. This confirmed which interface Ubuntu would choose for each destination. It didn’t test whether either destination was reachable.

```bash
sofiane@glpi:~$ sudo ufw status verbose 
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp on ens18            ALLOW IN    192.168.2.0/24            
```

>Firewall: UFW was active and denied incoming traffic by default. The only listed inbound allow rule was for `SSH` on `ens18` from `192.168.2.0/24`. This confirmed the configured policy; the separate `SSH` attempt and `UFW` log check showed that the uplink attempt was actually blocked.

```bash
sofiane@glpi:~$ ls -l /etc/netplan/
total 4
-rw------- 1 root root 118 Dec  4 19:46 50-cloud-init.yaml
```

>Netplan file: `ls -l` showed that `50-cloud-init.yaml` was owned by root and had `0600` permissions, meaning only root had read and write permissions on the file.

## What broke and what I learned

- **The first ISO checksum comparison failed.** I checked the image against another checksum candidate, which returned `OK`. I learned not to treat a downloaded image as verified until its checksum comparison succeeds.
- **A test SSH connection through the outbound-facing interface timed out.** The VM's UFW log recorded the request being blocked on that interface, while the configured SSH allow rule was tied to the management interface and subnet. That taught me to validate both the intended management path and a disallowed path, and to treat the firewall log as supporting evidence rather than relying on a timeout alone.
- **I separated SSH configuration validation from reachability testing.** `sshd -t` checks configuration syntax, `sshd -T` shows effective settings, and a client login attempt tests an access path. I now record which claim each check actually supports.