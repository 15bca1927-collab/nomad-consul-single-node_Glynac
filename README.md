# HashiCorp Nomad & Consul: Single-Node Infrastructure Setup

A single-node Linux setup running **HashiCorp Nomad** (acting as both server and client) integrated with **HashiCorp Consul** (service discovery and health checking) as native `systemd` services on Fedora.

## Architecture & Services

| Component | Role | Port | Config File | Data Directory |
| :--- | :--- | :--- | :--- | :--- |
| **Consul** (`v2.1.1`) | Single-node server agent (`bootstrap_expect = 1`) | `8500` (HTTP/UI) | `config/consul.hcl` | `/opt/consul` |
| **Nomad** (`v2.1.1`) | Single-node server + client (`bootstrap_expect = 1`) | `4646` (HTTP/UI) | `config/nomad.hcl` | `/opt/nomad` |

## Key Design Decisions

* **Native `systemd` Services Instead of `-dev` Mode:** Running Nomad and Consul natively with persistent HCL configs and data directories (`/opt/nomad`, `/opt/consul`) keeps memory/CPU overhead minimal on a single machine and mirrors real operational configuration.
* **Single-Node Raft Bootstrap (`bootstrap_expect = 1`):** Both Consul and Nomad servers are configured with `bootstrap_expect = 1` so each elects itself leader immediately without waiting for a 3-node quorum.
* **Localhost Advertise + `0.0.0.0` Bind:** Services bind on `0.0.0.0` for UI access (`4646` and `8500`) while advertising `127.0.0.1` for internal RPC/Serf communication.
* **Automatic Service Discovery Integration:** Nomad's `consul {}` block points to `127.0.0.1:8500` with `auto_advertise = true`, automatically registering `nomad` and `nomad-client` in Consul's service catalog.

## Setup Commands Run

### 1. Install Nomad & Consul (Fedora)
```bash
sudo dnf install -y dnf-plugins-core
sudo dnf config-manager addrepo --from-repofile=[https://rpm.releases.hashicorp.com/fedora/hashicorp.repo](https://rpm.releases.hashicorp.com/fedora/hashicorp.repo)
sudo dnf install -y nomad consul
```

### 2. Configure & Start Consul
```bash
sudo mkdir -p /opt/consul /etc/consul.d
sudo cp config/consul.hcl /etc/consul.d/consul.hcl
sudo chown -R consul:consul /opt/consul /etc/consul.d
sudo chmod 640 /etc/consul.d/consul.hcl
sudo consul validate /etc/consul.d/consul.hcl
sudo systemctl enable --now consul
```

### 3. Configure & Start Nomad
```bash
sudo mkdir -p /opt/nomad /etc/nomad.d
sudo cp config/nomad.hcl /etc/nomad.d/nomad.hcl
sudo chmod 640 /etc/nomad.d/nomad.hcl
sudo systemctl enable --now nomad
```

## Verification

### 1. CLI Verification (Server, Client & Consul Integration)
```bash
consul members
nomad server members
nomad node status
consul catalog services
```
![CLI Verification](screenshots/01-cli-verification.png)
*Caption: Consul server (`fedora`) alive, Nomad server (`fedora.global`) alive and elected leader, Nomad client (`fedora`) eligible and ready, and Consul catalog listing `consul`, `nomad`, and `nomad-client`.*

### 2. Nomad Web UI (Port `4646`)
![Nomad UI](screenshots/02-nomad-ui.png)
*Caption: Nomad Web UI accessible at `http://localhost:4646` showing the single-node client in `ready` state.*

### 3. Consul Web UI (Port `8500`)
![Consul UI](screenshots/03-consul-ui.png)
*Caption: Consul Web UI accessible at `http://localhost:8500` showing `consul`, `nomad`, and `nomad-client` registered and passing health checks.*
