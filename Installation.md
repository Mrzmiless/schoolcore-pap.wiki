### Server Requirements

> These requiremntes are completly optional if you're not going to deploy this service!

| Component | Minimum | Recommended |
| --- | --- | --- |
| CPU | x86_64, 4 cores | x86_64, 6+ cores @ 3.0 GHz or higher |
| RAM | 16 GB | 32 GB+ |
| Storage | 10 GB | 20 GB+ (SSD strongly recommended) |
| GPU | Not required | Only required if using a media encoding module |
| Operating System | Ubuntu Server (tested) | Ubuntu Server (LTS) |

> This guide is currently tested only on Ubuntu Server.

## Preparing the Server

### 1. Prepare the server

Connect to your server via SSH and switch to root:

```bash
sudo su
```

Update and upgrade the system:

```bash
apt update && apt upgrade -y
```

Reboot the server:

```bash
reboot
```

### 2. Install dependencies

After reconnecting to the server, switch to root again and install the required packages:

```bash
sudo su
apt install -y git python3 nodejs npm
```

### 3. Clone the repository

```bash
git clone https://github.com/<your-username>/schoolcore-pap.git
cd schoolcore-pap
```

### 4. Finish setup

*Additional setup instructions will be added as the project evolves.*
