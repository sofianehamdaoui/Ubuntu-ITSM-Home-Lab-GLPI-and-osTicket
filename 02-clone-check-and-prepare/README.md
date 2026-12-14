# Lab 02 - Clone, check, and prepare the osTicket VM

**Date in notes:** December 6, 2026  
**Purpose:** Create an isolated full clone of the Ubuntu baseline and prepare its identity, management network, SSH access, and firewall for a later osTicket installation.  
**Source and clone:** Proxmox guests recorded as VM `110` (`itsm-lab`) and VM `111` (`osticket`); IDs and network identifiers have been generalized in commands below.  
**Snapshot recorded:** `lab-03-before` (snapshot scope and timing need confirmation before publication).

## 1. Check the source VM and available storage

On the Proxmox host, I reviewed the guest list, the baseline guest configuration, and storage capacity. I shut down the baseline and confirmed it was stopped before making a full clone. The transcript recorded a guest-agent timeout during shutdown, followed by a stopped status. The timeout does not establish why the agent was unavailable; the status check is evidence that the guest was stopped at that point.

```bash
$:~# qm list
      VMID NAME                 STATUS     MEM(MiB)   BOOTDISK(GiB) PID       
       102 AI-VM                stopped    22528            150.00 0         
       103 WinSRV               stopped    4096              40.00 0         
       105 alma-sysadmin-01     stopped    4096              40.00 0         
       106 Win10-1              stopped    4096              32.00 0         
       110 itsm-lab             running    6144              40.00 28753     

$:~# qm config 110
name: itsm-lab
net0: virtio=BC:24:11:2E:5C:C2,bridge=vmbr0
net1: virtio=BC:24:11:F7:95:60,bridge=vmbr1
scsi0: vm-storage:vm-110-disk-0,size=40G

$:~# pvesm status 
Name              Type     Status     Total (KiB)      Used (KiB) Available (KiB)        %
local              dir     active       117334612        47912152        64289276   40.83%
vm-storage     zfspool     active       471506228       310862844       160643384   65.93%
```

Then I stopped it and checked its status:

```bash
$:~# qm shutdown 110
QEMU Guest Agent is not running - VM 110 qga command 'guest-ping' failed - got timeout
$:~# qm status 110
status: stopped
```

## 2. Create a full clone and compare its virtual hardware

I made a full clone with a new VM ID and name. The recorded Proxmox output showed a newly allocated disk volume distinct from the baseline disk. The clone configuration also showed different virtual NIC MAC addresses from the source. These checks establish separate virtual disk and NIC identities; they do not establish unique guest OS identity.

>```bash
>qm clone <BASELINE-VMID> <CLONE-VMID> --name osticket --full 1 --storage <storage>
>qm status <CLONE-VMID>
>qm config <CLONE-VMID>
>```

```bash
$:~# qm clone 110 111 --name osticket --full 1 --storage vm-storage
creating a clone of VM 110 with ID 111
create full clone of drive scsi0 (vm-storage:vm-110-disk-0)
allocated target volume 'vm-storage:vm-111-disk-0'
transferred 0.0 B of 40.0 GiB (0.00%)
transferred 409.6 MiB of 40.0 GiB (1.00%)
.
.(Output excerpt)
.
transferred 40.0 GiB of 40.0 GiB (100.00%)
$:~# 
```

Before first boot, I disconnected both cloned NICs in Proxmox to prevent the clone from appearing on the network with the baseline's management address.

![Disconnect the clone's NICs](./screenshots/07-disconnect-111-mv-nics.png)

- I checked the baseline VM machine ID and SSH host key fingerprint:
  
```bash
sofiane@itsm:~$ cat /etc/machine-id 
**the machine ID was printed here**
sofiane@itsm:~$ sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key
256 SHA256:PwQXx1vtbGEZ04V8q64WApszBPHAaHBjt8uXnkSp0r8 root@itsm (ED25519)
```

- The cloned VM check was done from its Proxmox console:

![Compare the source and clone VM parameters](./screenshots/08-machine-id-ssh-host-key.png)

I checked that both links were down and the clone remained stopped.

>```bash
>qm config <CLONE-VMID> | grep -E '^net[01]'
>qm status <CLONE-VMID>
>```

```bash
$:~# qm config 111 | grep -E '^net[01]'
net0: virtio=BC:24:11:0F:1F:62,bridge=vmbr0,link_down=1
net1: virtio=BC:24:11:28:5D:7B,bridge=vmbr1,link_down=1

$:~# qm status 111
status: stopped
```

As expected two clone NICs marked `link_down=1`, attached to the intended bridges, and a stopped VM.

## 3. Give the guest its own identity

The full clone carried guest-level identifiers and SSH host keys from its source. I changed the clone's hostname to `osticket` and used `hostnamectl --static` as a check; then I changed its `127.0.1.1` entry in `/etc/hosts` to match. Finally, I refreshed the shell with `exec bash`.

>```bash
>sudo hostnamectl set-hostname osticket
>hostnamectl --static
># Edit /etc/hosts so its 127.0.1.1 entry names osticket.
>exec bash
>```

![Clone hostname settings](./screenshots/09-hostname-edit.png)

![Edit the local hosts entry](./screenshots/10-etc-hosts-edit.png)

![Updated hosts entry](./screenshots/11-etc-hosts-named-osticket.png)

![Console after changing the hostname](./screenshots/12-consol-name-changed.png)

I then regenerated the clone's machine ID and SSH server host keys from the Proxmox console with both NICs disconnected. I linked `/var/lib/dbus/machine-id` to `/etc/machine-id`, removed the `SSH` host keys, used `ssh-keygen -A` to create server host keys and checked the SSH daemon configuration files for syntax errors with `sudo sshd -t`. These server keys are not the Fedora user's client login key.

>```bash
>sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
>sudo systemd-machine-id-setup
>sudo ln -s /etc/machine-id /var/lib/dbus/machine-id
>sudo rm -f /etc/ssh/ssh_host_*
>sudo ssh-keygen -A
>sudo sshd -t
>```

![Regenerate guest machine ID and SSH server keys](./screenshots/13-renew-id-ssh-keys.png)

### Verify unique guest identity before reconnecting

I rebooted VM 111 with both virtual `NICs` still disconnected and checked it from the Proxmox console. The hostname was still `osticket` after the reboot. I compared its machine ID with VM 110’s and confirmed they were different. I kept both machine IDs out of the write-up and redacted them in the screenshot.
I also checked that the two VMs had different `SSH` host keys. These keys identify the SSH server to the client; they aren’t the keys I use to log in. On each VM, I ran the following command to print fingerprints from the public host-key files:

>```bash
>for key in /etc/ssh/ssh_host_*_key.pub; do
>    ssh-keygen -lf "$key"
>done
>```

**VM 111 — clone (osticket), captured in the Proxmox console**

![Clone identity verification](./screenshots/15-modification-check.png)

Proxmox console showing the identity checks on VM 111

**VM 110 — source (itsm at the time of the check)**

```bash
sofiane@itsm:~$ cat /etc/machine-id 
**the machine ID was printed here**
sofiane@itsm:~$ 

sofiane@itsm:~$ for key in /etc/ssh/ssh_host_*_key.pub; 
> do ssh-keygen -lf "$key";
> done
256 SHA256:g+LNJW5GggTBZP8YuPwTjAIBZrtPfUgUl5Lz8w3vz3c root@itsm (ECDSA)
256 SHA256:PwQXx1vtbGEZ04V8q64WApszBPHAaHBjt8uXnkSp0r8 root@itsm (ED25519)
3072 SHA256:wu4YyJECEeQc4+hkXDxueTPzN3gCLtEnvb0QSGXenBY root@itsm (RSA)
```

The `root@itsm` lines are from the **source VM**, not the clone. Comparing the screenshot and the transcript by key type - `ECDSA` with `ECDSA`, `ED25519` with `ED25519`, and `RSA` with `RSA` - I confirmed that the `SHA256`: fingerprints differed for all three. The fingerprints are what I compared, not the hostname labels.
VM 110 remained reachable over `SSH`. I left both `NICs` on VM 111 disconnected until I could configure its network settings.

## 4. Configure the clone's management network

The clone inherited VM 110’s static management IP. Before reconnecting it, I edited the Netplan configuration `/etc/netplan/50-cloud-init.yaml` file from the Proxmox console and assigned `192.168.2.34/24` to `ens18` after checking that the address was free. This let both VMs use the management network without an IP conflict. I left `ens18` without a default gateway and kept `ens19` on DHCP for the uplink.

![Opening the Netplan configuration](./screenshots/16-Editing-ens18-ip-1.png)

![Setting the clone's static management IP](./screenshots/17-Editing-ens18-ip-2.png)

I ran `sudo netplan generate` to check that Netplan could generate the network configuration, then used `sudo netplan try` to apply it with a rollback if I didn’t confirm it. After rebooting, I checked that `ens18` still had the new address.

![Checking the management IP after reboot](./screenshots/18-netplan-ip-check.png)

Next, I reconnected `net0`, the VM’s adapter attached to `vmbr0`, in the Proxmox web interface. Inside Ubuntu, I checked that the route to my Fedora laptop used `ens18` with `192.168.2.34` as the source address. I also checked that UFW allowed inbound SSH only on `ens18` and only from the management subnet.

![Reconnecting the management adapter in Proxmox](./screenshots/19-net0-activation.png)

![Checking the management route and SSH firewall rule](./screenshots/20-net0-check.png)

## 5. Restore SSH key access and check the firewall

On my Fedora laptop, I generated a dedicated Ed25519 SSH key pair for VM 111. Using a separate key lets me replace or revoke access to this VM without changing the key I use for VM 110. I protected the private key with a passphrase I kept in my password manager.

```bash
$ ssh-keygen -t ed25519 -a 100 -C "osTicket Server" -f ~/.ssh/id_ed25519_osticket
Generating public/private ed25519 key pair.
Enter passphrase for "~/.ssh/id_ed25519_osticket" (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in ~/.ssh/id_ed25519_osticket
Your public key has been saved in ~/.ssh/id_ed25519_osticket.pub
The key fingerprint is:
SHA256:0jiWRKxT2Vui3/dI7lxtP8sk5ve8DLy+yZj4CBPdn3U osTicket Server
The key's randomart image is:
+--[ED25519 256]--+
|     ..o         |
|     .+ o .      |
|     o.. +       |
|    o..+o .      |
|     .*oSo .   .E|
|     . oo . = o..|
|       o   + X..o|
|        o o.O.X=.|
|         o.=+Bo=O|
+----[SHA256]-----+
```

I used `ssh-copy-id` to add the public key to my account on `osticket`. The first attempt failed because password authentication was disabled and the new key wasn’t authorized yet. After temporarily enabling password authentication, I retried the command. It prompted for my Ubuntu account password and reported that one key was added.

```bash
$ ssh-copy-id -i ~/.ssh/id_ed25519_osticket.pub sofiane@192.168.2.34
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "~/.ssh/id_ed25519_osticket.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
sofiane@192.168.2.34's password: 

Number of key(s) added: 1

Now try logging into the machine, with: "ssh -i ~/.ssh/id_ed25519_osticket 'sofiane@192.168.2.34'"
and check to make sure that only the key(s) you wanted were added.
```

I added an `osTicket` entry to `~/.ssh/config` on Fedora so I could connect without typing the IP address, username, and key path each time.

```ssh/config
Host osTicket
    HostName 192.168.2.34
    User sofiane
    IdentityFile ~/.ssh/id_ed25519_osticket
```

I ran `ssh osTicket` and confirmed that I could log in with the dedicated key. The passphrase prompt unlocked the private key on Fedora; it wasn’t asking for my Ubuntu account password.

```bash
sofiane@osticket:~$ ssh osTicket 
Enter passphrase for key '~/.ssh/id_ed25519_osticket': 
Welcome to Ubuntu 24.04.5 LTS (GNU/Linux 6.8.0-155-generic x86_64)
.
.
.
Last login: Sun Dec  6 11:46:20 2026 from 192.168.2.10
```

On the VM, I ran `sudo sshd -T` to check the effective SSH server settings. The output showed that direct root login was disabled and that password authentication was still enabled from the key setup. Once I had confirmed that the dedicated key worked, I set `PasswordAuthentication` back to `no`.

- Before:

```bash
sofiane@osticket:~$ sudo sshd -T | grep -Ei 'passwordauth|permitroot'
[sudo] password for sofiane: 
permitrootlogin no
passwordauthentication yes
```

- After:

```bash
sofiane@osticket:~$ sudo sshd -T | grep -Ei 'passwordauth|permitroot'
[sudo] password for sofiane: 
permitrootlogin no
passwordauthentication no
```

## 6. Recorded checks and current scope

I recorded the clone’s final network and firewall state before moving on to the osTicket installation.

- `hostnamectl --static` returned `osticket`, confirming the configured hostname.
- `ip -br -4 addr` showed the static management address `192.168.2.34/24` on `ens18` and the current DHCP address on `ens19`.
- `ip -4 route get` showed that traffic to my Fedora laptop would use `ens18`, while traffic to `1.1.1.1` would use `ens19` through `192.168.4.1`. These commands checked route selection, not whether either destination responded.
- `ufw status verbose` showed that UFW was active, denied incoming traffic by default, and allowed SSH only on `ens18` from `192.168.2.0/24`.

>```bash
>hostnamectl --static
>ip -br -4 addr
>ip -4 route get <management-peer-ip>
>ip -4 route get 1.1.1.1
>sudo ufw status verbose
>```

```bash
sofiane@osticket:~$ hostnamectl --static 
osticket

sofiane@osticket:~$ ip -br -4 addr
lo               UNKNOWN        127.0.0.1/8 
ens18            UP             192.168.2.34/24 
ens19            UP             192.168.4.67/22 metric 100 
sofiane@osticket:~$ ip -4 route get 192.168.2.10
192.168.2.10 dev ens18 src 192.168.2.34 uid 1000 
    cache 

sofiane@osticket:~$ ip -4 route get 1.1.1.1
1.1.1.1 via 192.168.4.1 dev ens19 src 192.168.4.67 uid 1000 
    cache 

sofiane@osticket:~$ sudo ufw status verbose 
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp on ens18            ALLOW IN    192.168.2.0/24
```

As security is not an assumption; it must be verified. I also tested that SSH wasn’t reachable over the VM’s uplink. From Fedora over Wi-Fi, I tried connecting to the VM’s `ens19` address. The connection timed out, but that alone didn’t tell me why. 

```bash
$ ssh -4 -o ConnectTimeout=5 sofiane@192.168.4.67
ssh: connect to host 192.168.4.67 port 22: Connection timed out
```

On `osticket`, the UFW log showed a TCP connection attempt from my laptop to port 22 being blocked on `ens19`. That confirmed the firewall blocked this attempt, while SSH over the management network worked.

```bash
Dec 12 09:51:46 osticket kernel: [UFW BLOCK] IN=ens19 OUT= MAC=bc:24:11:28:5d:7b:1e:e6:b2:8a:42:e4:08:00 SRC=192.168.4.74 DST=192.168.4.67 LEN=60 TOS=0x18 PREC=0xA0 TTL=64 ID=26448 DF PROTO=TCP SPT=33762 DPT=22 WINDOW=64240 RES=0x00 SYN URGP=0 
```

## What broke and what I learned

### What broke and how I fixed it

#### SSH configuration check reported a missing runtime directory

- **Problem:** The first time I ran `sudo sshd -t`, it returned `Missing privilege separation directory: /run/sshd`.

- **Cause:** OpenSSH's temporary runtime directory was absent when I ran the check manually. The error did not indicate a problem with the newly generated host keys.

- **Fix:** I created the directory with `root` ownership and `0755` permissions, then reran the check without starting the SSH service:

```bash
sudo install -d -o root -g root -m 0755 /run/sshd
sudo /usr/sbin/sshd -t && echo "SSH configuration check passed"
```

The second check passed. That confirmed `sshd` could load its local configuration and host keys. It didn’t test whether I could connect or log in from Fedora.

![Creating the SSH runtime directory and rerunning validation](./screenshots/14-creating-the-runtime-directory.png)

#### Permission denied when installing the SSH public key

- **Problem:** My first `ssh-copy-id` attempt ended with `Permission denied (publickey)`.

>```bash
>$ ssh-copy-id -i ~/.ssh/id_ed25519_osticket.pub sofiane@192.168.2.34
>/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "~/.ssh/>id_ed25519_osticket.pub"
>The authenticity of host '192.168.2.34 (192.168.2.34)' can't be established.
>ED25519 key fingerprint is: SHA256:48GxTnrOBOBr0dGV7Scw4+Snhk87mlLyR2d8jE3KGPY
>This key is not known by any other names.
>Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
>/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any >that are already installed
>/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now >it is to install the new keys
>sofiane@192.168.2.34: Permission denied (publickey). 
>```

On the first connection, Fedora showed me VM 111’s `ED25519` host-key fingerprint. After I verified this fingerprint by comparing it with the server's one printed on the VM Proxmox console, I accepted the prompt, SSH saved the server’s public host key in `~/.ssh/known_hosts`. User authentication then failed with Permission denied (publickey), so my Fedora login key was not installed on the VM during that attempt.

- **Cause:** The clone inherited `/etc/ssh/sshd_config.d/01-hardening.conf` from VM 110, which disabled password authentication. The new Fedora key hadn’t been added yet, so `ssh-copy-id` couldn’t log in to install it.

![Inherited SSH hardening settings](./screenshots/21-ssh-hardening-file.png)

- **Fix:** I temporarily set `PasswordAuthentication` to `yes` and reloaded the SSH service. On the next attempt, `ssh-copy-id` accepted my account password and added the public key.

![Temporarily enabling password authentication](./screenshots/22-edit-ssh-hardening-file.png)

![Reloading the SSH service](./screenshots/23-reload-ssh.png)

I tested a login with the dedicated key before setting `PasswordAuthentication` back to `no`.

### What I learned

- **A full clone still needs its own identity.** Proxmox copied the VM, but Ubuntu still had the source hostname, machine ID, SSH host keys, and static management IP. Keeping the NICs disconnected let me change and check those settings without putting two VMs with the same IP on the network.
- **SSH uses two different kinds of keys.** The VM’s host key lets Fedora verify which server it reached. My dedicated Fedora key lets the server verify who is logging in.
- **`ssh-copy-id` needs a way to log in before it can add a key.** Since I had Proxmox console access, another option would have been to add the public key to `~/.ssh/authorized_keys` from the console without temporarily enabling password authentication.
- **A timeout isn’t proof that a firewall worked.** The UFW rule showed what I intended to allow. The log entry on `ens19` showed what actually happened to my test connection.