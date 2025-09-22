
# Guide to Install AIV on Debian

Follow the steps below to install AIV on a Debian-based Operating System.

## Prerequisites
Ensure you have `sudo` or root privileges to execute the commands below.

---

## Steps to Install AIV

### 1. Add the GPG Key for the AIV Repository
Download and store the GPG key for the AIV repository:
```bash
wget https://nexus.test.mydocubank.com/repository/cdn/files/aiv-keyring.gpg -O /usr/share/keyrings/aiv-keyring.gpg
```

### 2. Add the AIV Repository to `sources.list.d`
Add the AIV repository to your system's list of package sources:
```bash
echo "deb [signed-by=/usr/share/keyrings/aiv-keyring.gpg] https://nexus.test.mydocubank.com/repository/debian/ stable main" | sudo tee /etc/apt/sources.list.d/aiv.list
```

### 3. Install the AIV Package
Refresh the package list and install AIV:
```bash
sudo apt update
sudo apt-get install aiv
```

