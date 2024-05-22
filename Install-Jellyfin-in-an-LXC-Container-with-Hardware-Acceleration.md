## Create an LXC Container

- OS = Ubuntu 22.04
- 2 CPUs
- 2048mb RAM
- **Uncheck** <span style="text-decoration: underline;">Unprivileged container</span>
- **Activate** <span style="text-decoration: underline;">SMB/CIFS</span> in the options of the container

### Prepare the Proxmox Host

<span style="text-decoration: underline;">**On the Proxmox host, run these commands:**</span>

1. ```bash
    apt install vainfo
    ```
2. Check if GPU drivers are installed with: ```bash
    vainfo
    ```
3. On the NAB5 (Intel iGPU), install the GPU drivers with: ```bash
    apt install software-properties-common -y
    add-apt-repository -y non-free
    apt install intel-media-va-driver-non-free -y
    ```
4. Edit the configuration file for that container: ```
    nano /etc/pve/lxc/[ID].conf
    ```
5. Add these lines to the bottom of the config file: ```
    lxc.cgroup2.devices.allow: c 226:0 rwm
    lxc.cgroup2.devices.allow: c 226:128 rwm
    lxc.cgroup2.devices.allow: c 128:0 rwm
    lxc.mount.entry: /dev/dri/renderD128 dev/dri/renderD128 none bind,optional,create=file
    lxc.hook.pre-start: sh -c "chown 0:108 /dev/dri/renderD128"
    ```
6. Grant the permissions: ```bash
    chmod 777 /dev/dri/renderD128
    ```

### Prepare the Container

1. ```bash
    apt update && apt full-upgrade
    ```
2. Install VAINFO to check if the drivers are properly installed: ```bash
    apt install vainfo -y
    ```
3. Check the drivers: ```bash
    vainfo
    ```

### Install Jellyfin

1. ```bash
    apt install curl -y
    ```
2. ```bash
    curl https://repo.jellyfin.org/install-debuntu.sh | bash
    ```

#### Configuring a CIFS share

1. Install needed tools: ```bash
    apt install cifs-utils
    ```
2. Create a folder to mount the shares: ```bash
    mkdir /mnt/media
    ```
3. Edit the fstab file, to mount the share at boot: ```bash
    nano /etc/fstab
    ```
4. Add these line to the end of the file to mount my actual Synology share: ```bash
    //10.0.0.55/NAS_Share /mnt/share cifs echo_interval=30,vers=3.0,credentials=/etc/credentials,file_mode=0755,dir_mode=0755 0 0
    ```
5. Create the /etc/credentials file: ```bash
    nano /etc/credentials
    ```
6. The file should look like this:


<details id="bkmrk-%2Fetc%2Fcredentials-use"><summary>/etc/credentials</summary>

username=kai  
password=Amph85kuchen!

</details>7\. Mount the share:

```bash
mount -a
```

#### Configure the Jellyfin application

1. Visit http://\[IP\]:8096/

##### Configure Hardware Acceleration for Jellyfin

1. Select the avatar at the top right corner
2. Click **Dashboard** (at Administration)
3. Click **Playback**
4. Change Hardware Acceleration to **Intel QuickSync**
5. Click **Save**