# Professional Ubuntu Development Setup

A robust, idempotent shell script to automate the configuration of a professional development environment on Ubuntu. Designed for high-signal output, hardware awareness, and seamless maintenance.

## Key Features

- **🚀 Modern Toolchain:** Installs a curated set of high-performance CLI tools (`uv`, `podman`, `gh`, `jq`, `yq`, `bat`, etc.).
- **🔧 Hardware-Aware:** Dynamically detects NVIDIA GPUs to install drivers and enable Early KMS (loading modules into `initramfs`).
- **⚡ Boot Optimization:** Configures GRUB for 1920x1080 resolution and removes boot delays (0s timeout).
- **🖥️ Desktop Polish:** Configures GNOME for peak productivity (Dock, Dark Mode, Performance profiles, and Desktop Icons).
- **🛡️ Privacy & Maintenance:** Disables automated error reporting to Canonical and automates system package cleanup.
- **🐚 Shell Customization:** Enhances the Bash prompt with real-time Git branch integration.
- **📊 Professional UX:** Provides a clean terminal experience with color-coded logging and a readable final status dashboard.

## Quick Start

The fastest way to get started is to execute the script directly:

```bash
# Using curl
curl -sSL https://donaldhester.com/ubuntu/setup.sh | bash

# Or using wget
wget -qO- https://donaldhester.com/ubuntu/setup.sh | bash
```

Alternatively, you can clone the repository and run it locally:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/drhester7/ubuntu_setup.git
   cd ubuntu_setup
   ```

2. **Execute the setup:**
   ```bash
   chmod +x setup.sh
   ./setup.sh          # or ./setup.sh --verbose (-v) for live command output
   ```

3. **Finalize changes:**
   ```bash
   source ~/.bashrc
   ```

## Included Tools

### Core CLI Toolchain
*   **Version Control:** `git`, GitHub CLI (`gh`), `gitleaks` (secrets scanning)
*   **Python:** `uv` (Extremely fast installer/manager)
*   **Containers:** `podman`, `podman-compose`, `podman-docker` (Docker CLI alias)
*   **Runtime:** `nvm` (Node Version Manager) with latest LTS Node.js
*   **AI:** Antigravity CLI (`agy`)
*   **Modern Utilities:** `jq`, `yq`, `bat`, `tldr`, `tree`, `htop`, `nano`, `watch`, `just`
*   **Networking/Security:** `nmap`, `iftop`

### DevOps & IaC
*   **Infrastructure:** `tofu` (OpenTofu), `ansible`
*   **Configuration/Docs:** `sops`, `terraform-docs`

### Cloud & Kubernetes
*   **Google Cloud:** `gcloud` CLI
*   **Kubernetes:** `kubectl`, `k9s`, `kubectx`, `kubens`
*   **AWS:** `aws` CLI v2
*   **Azure:** `az` CLI

### GUI Applications (Auto-detected)
*   **Visual Studio Code:** Professional code editor.
*   **Google Chrome:** Web browser (amd64 only).

### Hardware Support
*   **NVIDIA:** Automatic installation of Server Drivers and Container Toolkit if hardware is detected.

## System Configuration

### Desktop Preferences (GNOME)
*   **Dock:** Positioned at the bottom, panel mode disabled, intellihide enabled, and icon size set to 32px.
*   **Desktop Icons (DING):** Size set to small, new icons placed at top-left, and the Home folder is hidden.
*   **Display:** Preferred Dark Mode, disabled fractional scaling experimental features, and screen blanks after 15 minutes of inactivity.
*   **Power:** Automatically switched to the `balanced` profile (when `powerprofilesctl` is available).
*   **Aesthetics:** Sets the dark-mode desktop background to `/usr/share/backgrounds/ezspain-Ubuntu_Coffee_Mug_Dark.png` if present.

### System & Privacy
*   **Privacy:** Disables `apport` and `whoopsie` services, and turns off GNOME technical problem reporting.
*   **Cleanup:** Performs `apt upgrade`, `autoremove`, and `autoclean` to maintain a lean system.

## Testing

### Unit Tests
Run the mocked APT/VS Code repository unit tests:
```bash
./tests/test_vscode_apt.sh
```

### Containerized Testing (Podman/Docker)
A `Dockerfile` is provided to test `setup.sh` in a clean Ubuntu 26.04 environment (GUI apps, GNOME settings, GRUB, and NVIDIA steps are automatically skipped when headless/containerized):

```bash
podman build -t ubuntu-dev-env .
podman run -it ubuntu-dev-env
```

## Troubleshooting & Logs

- **Logs & Verbose Output:** Every run writes a timestamped log to `/tmp/ubuntu_setup_YYYYMMDD_HHMMSS.log`. Pass `-v` or `--verbose` to stream command output to the terminal. On non-zero exit (other than `Ctrl+C`), the script automatically prints the full log.
- **Final Summary Dashboard:** At completion, `setup.sh` categorizes every step into **Installed/Configured**, **Skipped (Installed)**, **Skipped (Incompatible)** (e.g., GUI/GRUB/NVIDIA in a container), or **Failed**.
- **GNOME / D-Bus Warnings:** Running over SSH or without an active desktop session skips `gsettings` changes cleanly; re-run inside a local desktop terminal to apply GNOME preferences.

## Documentation

Additional reference notes are maintained at [`drhester7/obsidian-vault`](https://github.com/drhester7/obsidian-vault/tree/main/docs/ubuntu_setup).

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
