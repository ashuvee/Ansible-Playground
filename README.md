# Ansible Docker Playground

A local, isolated, and realistic Ansible environment for learning and experimentation.

This project uses Docker to create a simple, self-contained Ansible lab. It consists of one Ansible control node and two target nodes, all running on a private network. It's the perfect way to learn and test Ansible playbooks without needing cloud resources or affecting your host machine.

## Features

- **Realistic:** Simulates a real-world setup with a control node and multiple targets.
- **Isolated:** All containers run on a private Docker network, so you can't accidentally run a playbook against your local machine.
- **Secure by Default:** Uses SSH key-based authentication, just like in production.
- **Live Editing:** The `ansible` directory is mounted directly into the control node, so you can edit playbooks on your host and run them instantly in the container.
- **Easy to Reset:** A single command (`docker compose down`) tears everything down, allowing you to start fresh at any time.

## Prerequisites

Before you begin, ensure you have the following installed:

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/) (v2 or later)

### EC2 Installation (Ubuntu)

If you are running this on a fresh Ubuntu EC2 instance, you will need to install Docker and Docker Compose first.

1.  **Update packages and install dependencies:**
    ```bash
    sudo apt-get update
    sudo apt-get install -y ca-certificates curl gnupg
    ```

2.  **Add Docker's official GPG key:**
    ```bash
    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    sudo chmod a+r /etc/apt/keyrings/docker.gpg
    ```

3.  **Set up the Docker repository:**
    ```bash
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```

4.  **Install Docker Engine and Compose:**
    ```bash
    sudo apt-get update
    sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
    ```

5.  **Add your user to the `docker` group** to run Docker commands without `sudo`. **You will need to log out and log back in for this change to take effect.**
    ```bash
    sudo usermod -aG docker $(whoami)
    ```

## Getting Started

### 1. Generate SSH Keys

Before starting the environment, you need to generate an SSH key pair. This key will be used by Ansible to securely connect to the target containers.

From the root of the project, run the following command:

```bash
ssh-keygen -t rsa -b 2048 -f ansible/keys/ansible_key -N ""
```

This will create `ansible_key` (the private key) and `ansible_key.pub` (the public key) inside the `ansible/keys` directory. These files are ignored by Git.

### 2. Start the Environment

Build the Docker images and start the containers in detached mode:

```bash
docker compose up -d --build
```

This will:
- Build the images for the `ansible-control` node and the `web` target nodes.
- Create a private network for the containers to communicate on.
- Start all three containers in the background.

### 3. Enter the Ansible Control Node

Access the shell of the `ansible-control` container:

```bash
docker compose exec ansible-control bash
```

You are now inside the container where Ansible is installed and configured.

### 4. Run the Verification Playbook

From within the `ansible-control` container, run the included `ping` playbook to verify connectivity to the target nodes:

```bash
ansible-playbook -i inventory playbooks/ping.yml
```

You should see a `SUCCESS` message for both `172.20.0.11` and `172.20.0.12`.

## How It Works

- **`docker-compose.yml`:** This file orchestrates the entire environment. It defines the three services (`ansible-control`, `web1`, `web2`) and the private network (`ansible-net`) that they communicate on.
- **`Dockerfile.ansible`:** This builds the control node. It starts with a base Ubuntu image and installs Ansible and an SSH client.
- **`Dockerfile.target`:** This builds the target nodes (`web1`, `web2`). It also starts with Ubuntu, but installs an SSH server and Python (which is required by Ansible on managed nodes). It's also configured to trust the SSH key from our control node.
- **`ansible/` directory:** This directory contains all the Ansible-related files:
    - **`inventory`:** This file lists the IP addresses of our target nodes.
    - **`ansible.cfg`:** The main Ansible configuration file.
    - **`playbooks/`:** Your Ansible playbooks go here.
    - **`keys/`:** Contains the SSH key pair used for authentication.

## Experiment and Explore

You can now write your own playbooks in the `ansible/playbooks` directory on your host machine. Because this directory is mounted as a volume, your changes will be reflected immediately inside the `ansible-control` container.

## Cleaning Up

When you're done, you can stop and remove all the containers and the network with a single command:

```bash
docker compose down
```
