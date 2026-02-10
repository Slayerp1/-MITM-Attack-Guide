# 🧪 Prerequisites & Lab Setup

Complete guide to setting up a safe, legal environment for practicing MITM attacks.

---

## Table of Contents
- [Hardware Requirements](#hardware-requirements)
- [Software Requirements](#software-requirements)
- [Network Lab Setup](#network-lab-setup)
- [Virtual Lab Environment](#virtual-lab-environment)
- [Cloud Lab Setup](#cloud-lab-setup)
- [Legal Considerations](#legal-considerations)

---

## Hardware Requirements

### Minimum Requirements
- **Attacker Machine**: 
  - 2 CPU cores
  - 4GB RAM
  - 20GB storage
  - Network interface card (wired/wireless)

- **Target Machines**:
  - 1-2 VMs or physical machines
  - Basic computing capability
  - Network connectivity

### Recommended Setup
- **Attacker Machine**: 
  - 4+ CPU cores
  - 8GB+ RAM
  - 50GB+ SSD storage
  - Multiple network interfaces (for advanced scenarios)

- **Network Equipment**:
  - Managed switch (for VLAN/port isolation)
  - Separate router/gateway
  - Wireless access point (for rogue AP testing)

### Network Adapter Requirements
```bash
# Check network interfaces
ip link show

# Verify wireless capabilities
iwconfig

# Check for monitor mode support (for wireless attacks)
iw list | grep -A 10 "Supported interface modes"
```

---

## Software Requirements

### Operating Systems

#### Attacker Machine Options
1. **Kali Linux** (Recommended)
   - Pre-installed tools
   - Regular security updates
   - Large community support
   - Download: https://www.kali.org/downloads/

2. **Parrot Security OS**
   - Lightweight alternative
   - Privacy-focused
   - Download: https://www.parrotsec.org/

3. **Ubuntu/Debian**
   - Manual tool installation
   - Stable base system
   - More control over setup

#### Target Machines
- Windows 10/11
- Ubuntu Desktop
- macOS (for diverse testing)

### Essential Tools Installation

#### Kali Linux (Pre-installed)
```bash
# Verify installations
which ettercap arpspoof bettercap sslstrip mitmproxy

# Update tools
sudo apt update && sudo apt upgrade -y
```

#### Ubuntu/Debian
```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install dependencies
sudo apt install -y build-essential git python3 python3-pip

# Install core tools
sudo apt install -y \
    ettercap-text-only \
    ettercap-graphical \
    dsniff \
    wireshark \
    tcpdump \
    nmap \
    net-tools \
    iptables

# Install Python tools
pip3 install scapy mitmproxy

# Install Bettercap
sudo apt install golang git build-essential libpcap-dev
go install github.com/bettercap/bettercap@latest
sudo cp ~/go/bin/bettercap /usr/local/bin/
```

#### macOS
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install tools
brew install ettercap dsniff nmap wireshark mitmproxy
brew install bettercap

# Install Python tools
pip3 install scapy
```

### Verification Script
```bash
#!/bin/bash
# verify_setup.sh - Verify tool installation

echo "Checking MITM tools installation..."

tools=(
    "ettercap:ettercap -v"
    "arpspoof:arpspoof 2>&1"
    "dnsspoof:dnsspoof 2>&1"
    "sslstrip:sslstrip -h"
    "bettercap:bettercap -version"
    "mitmproxy:mitmproxy --version"
    "tcpdump:tcpdump --version"
    "wireshark:wireshark --version"
    "nmap:nmap --version"
)

for tool in "${tools[@]}"; do
    IFS=':' read -r name command <<< "$tool"
    if eval "$command" &>/dev/null; then
        echo "✓ $name: installed"
    else
        echo "✗ $name: NOT installed"
    fi
done
```

---

## Network Lab Setup

### Option 1: Physical Isolated Network

#### Equipment Needed
- 1 router/switch (isolated from internet)
- 3+ computers/devices
- Ethernet cables

#### Setup Steps
```
Network Topology:

    [Router/Gateway]
          |
    [Network Switch]
     /     |     \
[Attacker] [Victim1] [Victim2]
```

**Configuration:**

1. **Router Setup**
```bash
# Assign static IP to router
IP: 192.168.100.1
Subnet: 255.255.255.0
DHCP Range: 192.168.100.100-200
```

2. **Attacker Machine**
```bash
# Set static IP
sudo ip addr add 192.168.100.50/24 dev eth0
sudo ip route add default via 192.168.100.1

# Verify connectivity
ping 192.168.100.1
```

3. **Target Machines**
```bash
# Use DHCP or static IPs in range
# Example static IP:
IP: 192.168.100.101
Gateway: 192.168.100.1
DNS: 8.8.8.8
```

### Option 2: Virtual Isolated Network

#### Create Virtual Switch (Linux)
```bash
# Create bridge
sudo ip link add br0 type bridge
sudo ip link set br0 up
sudo ip addr add 192.168.100.1/24 dev br0

# Enable NAT (optional)
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i br0 -o eth0 -j ACCEPT
```

### Option 3: Wireless Lab

#### Rogue AP Setup
```bash
# hostapd.conf
interface=wlan0
driver=nl80211
ssid=TestLab_WiFi
hw_mode=g
channel=6
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=TestPassword123
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP

# Start hostapd
sudo hostapd hostapd.conf

# Configure DHCP (dnsmasq.conf)
interface=wlan0
dhcp-range=192.168.100.50,192.168.100.150,255.255.255.0,12h

# Start dnsmasq
sudo dnsmasq -C dnsmasq.conf
```

---

## Virtual Lab Environment

### VirtualBox Setup

#### Download & Install
```bash
# Ubuntu/Debian
sudo apt install virtualbox virtualbox-ext-pack

# Or download from: https://www.virtualbox.org/
```

#### Create Lab Network
```
1. VirtualBox → File → Host Network Manager
2. Create new network:
   - Name: vboxnet0
   - IPv4: 192.168.100.1
   - Mask: 255.255.255.0
   - DHCP: Enabled (192.168.100.100-200)
```

#### VM Configuration
```
Attacker VM:
- OS: Kali Linux
- RAM: 4GB
- Network: Host-Only Adapter (vboxnet0)
- Additional: NAT adapter (for internet)

Target VMs:
- OS: Windows 10, Ubuntu
- RAM: 2GB each
- Network: Host-Only Adapter (vboxnet0)
```

#### Network Topology
```
┌─────────────────────┐
│   Host Machine      │
│   (192.168.100.1)   │
└─────────┬───────────┘
          │ vboxnet0
     ┌────┴────┬────────┬─────────┐
     │         │        │         │
┌────▼───┐ ┌──▼────┐ ┌─▼─────┐ ┌─▼──────┐
│Attacker│ │Victim1│ │Victim2│ │ Server │
│  Kali  │ │Windows│ │ Ubuntu│ │  Web   │
│ .100.50│ │.100.101│ │.100.102│ │.100.10 │
└────────┘ └───────┘ └───────┘ └────────┘
```

### VMware Workstation Setup

#### Create Custom Network
```
1. Edit → Virtual Network Editor
2. Add Network → VMnet2 (Host-only)
3. Configure:
   - Subnet IP: 192.168.100.0
   - Subnet Mask: 255.255.255.0
   - DHCP: Enable
```

#### VM Network Configuration
```
All VMs → Settings → Network Adapter → Custom (VMnet2)
```

### Vagrant Automated Setup

#### Vagrantfile
```ruby
# Vagrantfile for MITM Lab

Vagrant.configure("2") do |config|
  # Attacker VM
  config.vm.define "attacker" do |attacker|
    attacker.vm.box = "kalilinux/rolling"
    attacker.vm.hostname = "attacker"
    attacker.vm.network "private_network", ip: "192.168.100.50"
    attacker.vm.provider "virtualbox" do |vb|
      vb.memory = "4096"
      vb.cpus = 2
    end
  end

  # Victim 1 - Windows
  config.vm.define "victim1" do |victim|
    victim.vm.box = "Microsoft/EdgeOnWindows10"
    victim.vm.hostname = "victim1"
    victim.vm.network "private_network", ip: "192.168.100.101"
    victim.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
    end
  end

  # Victim 2 - Linux
  config.vm.define "victim2" do |victim|
    victim.vm.box = "ubuntu/focal64"
    victim.vm.hostname = "victim2"
    victim.vm.network "private_network", ip: "192.168.100.102"
    victim.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
    end
  end

  # Web Server
  config.vm.define "webserver" do |web|
    web.vm.box = "ubuntu/focal64"
    web.vm.hostname = "webserver"
    web.vm.network "private_network", ip: "192.168.100.10"
    web.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y apache2 php
      echo "<?php phpinfo(); ?>" > /var/www/html/index.php
    SHELL
  end
end
```

#### Deploy Lab
```bash
# Create directory
mkdir mitm-lab && cd mitm-lab

# Save Vagrantfile
# (copy content above)

# Start all VMs
vagrant up

# SSH into attacker
vagrant ssh attacker

# Destroy lab when done
vagrant destroy -f
```

---

## Cloud Lab Setup

### AWS Setup

#### Create VPC Lab
```bash
# Install AWS CLI
sudo apt install awscli
aws configure

# Create VPC
aws ec2 create-vpc --cidr-block 192.168.100.0/24

# Create subnet
aws ec2 create-subnet --vpc-id vpc-xxxxx --cidr-block 192.168.100.0/24

# Launch instances
aws ec2 run-instances \
    --image-id ami-xxxxx \
    --instance-type t2.micro \
    --key-name mykey \
    --subnet-id subnet-xxxxx
```

### Azure Setup

#### Create Resource Group
```bash
# Install Azure CLI
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash

# Login
az login

# Create resource group
az group create --name mitm-lab --location eastus

# Create virtual network
az network vnet create \
    --resource-group mitm-lab \
    --name lab-vnet \
    --address-prefix 192.168.100.0/24
```

### GCP Setup

#### Create Lab Network
```bash
# Install gcloud
curl https://sdk.cloud.google.com | bash

# Initialize
gcloud init

# Create network
gcloud compute networks create mitm-lab \
    --subnet-mode=custom

# Create subnet
gcloud compute networks subnets create lab-subnet \
    --network=mitm-lab \
    --range=192.168.100.0/24
```

---

## Legal Considerations

### Before Starting

#### Authorization Requirements
```
✓ Written permission from network owner
✓ Clear scope definition (IP ranges, systems)
✓ Rules of engagement document
✓ Incident response plan
✓ Data handling procedures
```

#### Authorization Template
```
PENETRATION TESTING AUTHORIZATION

I, [Network Owner Name], authorize [Your Name] to conduct 
security testing including Man-in-the-Middle attack simulations 
on the following systems:

Network Range: 192.168.100.0/24
Testing Period: [Start Date] to [End Date]
Authorized Techniques:
- ARP spoofing
- DNS spoofing
- SSL stripping
- Traffic interception

Restrictions:
- No denial of service
- No data exfiltration
- No modification of production systems
- Testing limited to specified hours

Signature: _________________ Date: __________
```

### Safe Practice Environments

#### Authorized Platforms
```
✅ HackTheBox - https://www.hackthebox.com/
✅ TryHackMe - https://tryhackme.com/
✅ PentesterLab - https://pentesterlab.com/
✅ Offensive Security Labs - https://www.offensive-security.com/
✅ Your own isolated networks
✅ Corporate labs with written authorization
```

#### Prohibited Environments
```
❌ Public Wi-Fi networks
❌ Corporate networks without authorization
❌ Educational institutions without permission
❌ ISP networks
❌ Any production environment without approval
```

---

## Lab Safety Checklist

### Before Starting
- [ ] Lab is completely isolated from production
- [ ] All participants have been informed
- [ ] Written authorization obtained
- [ ] Backup configurations saved
- [ ] Incident response plan ready
- [ ] Data retention policy defined
- [ ] Rollback procedures documented

### During Testing
- [ ] Monitor for unintended impacts
- [ ] Document all actions
- [ ] Stay within authorized scope
- [ ] Communicate with stakeholders
- [ ] Handle data securely

### After Testing
- [ ] Restore all systems to normal
- [ ] Delete captured sensitive data
- [ ] Document findings
- [ ] Provide recommendations
- [ ] Archive logs securely

---

## Quick Lab Validation

### Test Lab Connectivity
```bash
#!/bin/bash
# test_lab.sh - Validate lab setup

echo "[*] Testing lab network connectivity..."

GATEWAY="192.168.100.1"
TARGETS=("192.168.100.101" "192.168.100.102")

# Test gateway
if ping -c 1 $GATEWAY &>/dev/null; then
    echo "✓ Gateway reachable: $GATEWAY"
else
    echo "✗ Gateway unreachable: $GATEWAY"
    exit 1
fi

# Test targets
for target in "${TARGETS[@]}"; do
    if ping -c 1 $target &>/dev/null; then
        echo "✓ Target reachable: $target"
    else
        echo "✗ Target unreachable: $target"
    fi
done

# Test DNS
if nslookup google.com &>/dev/null; then
    echo "✓ DNS resolution working"
else
    echo "✗ DNS resolution failed"
fi

echo "[*] Lab validation complete"
```

---

[← Back to Main](./README.md) | [Next: Attack Types →](./MITM-Attack-Types.md)
