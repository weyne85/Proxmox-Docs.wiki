## Create a Container

- OS = Ubuntu 22.04 (LXC Container)
- 2 CPUs
- 2048mb RAM
- **keyctl. activated** (under options)

### Prepare the Container

1. Log in
2. Update &amp; Upgrade the Container ```bash
    apt update && apt full-upgrade -y
    ```

### Install Docker

1. ```bash
    apt install ca-certificates curl
    ```
2. ```bash
    sudo install -m 0755 -d /etc/apt/keyrings
    ```
3. ```bash
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
    ```
4. ```bash
    chmod a+r /etc/apt/keyrings/docker.asc
    ```
5. ```bash
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```
6. ```bash
    apt update
    ```
7. ```bash
    apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```

#### Install Portainer

```bash
docker run -d -p 8000:8000 -p 9443:9443 --name portainer --restart=always -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data portainer/portainer-ce:latest
```