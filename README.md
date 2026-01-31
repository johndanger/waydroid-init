# Waydroid Init

A collection of scripts for setting up and managing Waydroid on MangosteenOS.

## Overview

This repository provides a comprehensive set of tools for installing, configuring, and managing Waydroid (Android in a container) with an emphasis on ease of use and proper system integration.

## Scripts

### 🚀 `setup-waydroid`
The main setup script that handles the complete Waydroid installation and configuration process.

**Features:**
- Interactive setup with beautiful UI using `gum`
- System requirements verification
- Kernel module installation and configuration
- Waydroid package installation
- System service configuration
- Optional Google Play Services (GAPPS) installation
- Network and container setup
- Advanced features installation

**Usage:**
```bash
./setup-waydroid
```

### 🎯 `install-waydroid-extras`
Installs advanced Waydroid features and enhancements.

**Features:**
- Google Play Services integration
- Performance optimizations
- Additional Android features
- Custom configurations

**Usage:**
```bash
./install-waydroid-extras
```

### 🔍 `verify-waydroid-setup`
Comprehensive verification tool that checks your Waydroid installation.

**Features:**
- Package installation verification
- System configuration checks
- Kernel module status
- Service configuration validation
- Runtime environment verification
- Detailed error reporting and recommendations

**Usage:**
```bash
./verify-waydroid-setup
```

## Requirements

- Linux distribution with systemd
- Wayland display server (recommended)
- Root/sudo access for system configuration
- Git (for cloning the repository)
- `gum` for interactive features (automatically checked)

### Kernel Requirements
- `binder_linux` module
- `ashmem_linux` module
- `veth` module
- `bridge` module

## Installation

### For MangosteenOS Users

MangosteenOS includes just recipes that automatically pull from this repository:

```bash
# Complete Waydroid setup
just setup-waydroid

# Install advanced features
just install-waydroid-extras

# Verify installation
just verify-waydroid-setup

# Check status
just waydroid-status

# Toggle auto-start on boot
just toggle-waydroid-autostart

# Get device ID for Google Play certification
just waydroid-device-id
```

### For Other Linux Distributions

1. Clone the repository:
```bash
git clone https://github.com/johndanger/waydroid-init.git
cd waydroid-init
```

2. Run the setup script:
```bash
./setup-waydroid
```

3. Verify the installation:
```bash
./verify-waydroid-setup
```

## Post-Installation

After successful installation, you can:

1. **Start Waydroid:**
   ```bash
   waydroid show-full-ui
   ```

2. **Enable auto-start (optional):**
   ```bash
   sudo systemctl enable waydroid-container
   ```

3. **Install Google Play Store** (if you chose GAPPS during setup):
   - Get your device ID: `just waydroid-device-id` (MangosteenOS) or check the verification script output
   - Register at: https://www.google.com/android/uncertified
   - Wait a few minutes and restart Waydroid

## System Integration

The scripts automatically configure:

- **Kernel modules:** Loads required Android container modules
- **Network settings:** Configures IP forwarding and networking
- **System services:** Sets up waydroid-container service
- **User namespaces:** Enables unprivileged container support
- **SELinux/AppArmor:** Proper security context configuration

## Troubleshooting

### Common Issues

1. **Waydroid won't start:**
   - Run `./verify-waydroid-setup` to check configuration
   - Ensure you're running on Wayland
   - Check if waydroid-container service is running: `sudo systemctl status waydroid-container`

2. **Google Play Services not working:**
   - Ensure you installed with GAPPS support
   - Register your device ID at Google's certification page
   - Wait 10-15 minutes after registration
   - Restart waydroid session: `waydroid session stop`

3. **Performance issues:**
   - Run `./install-waydroid-extras` for optimizations
   - Consider enabling waydroid-container auto-start
   - Check available RAM and CPU resources

4. **Network connectivity issues:**
   - Verify IP forwarding is enabled: `cat /proc/sys/net/ipv4/ip_forward`
   - Check firewall settings
   - Restart waydroid-container service

### Getting Help

1. Run the verification script for detailed diagnostics:
   ```bash
   ./verify-waydroid-setup
   ```

2. Check system logs:
   ```bash
   journalctl -u waydroid-container
   sudo waydroid log
   ```

3. For MangosteenOS users, check status:
   ```bash
   just waydroid-status
   ```

## Configuration Files

The scripts manage these system files:

- `/usr/lib/sysctl.d/waydroid.conf` - Kernel parameters
- `/usr/lib/modules-load.d/waydroid.conf` - Kernel modules
- `/usr/lib/systemd/user/waydroid-session.service` - User service
- System package installations via package manager

## Contributing

Contributions are welcome! Please:

1. Test your changes on a clean system
2. Update documentation as needed
3. Follow the existing code style
4. Ensure scripts remain interactive and user-friendly

## License

This project is open source. Please check the main MangosteenOS repository for license information.

## Related Projects

- [Waydroid](https://waydro.id/) - The core Waydroid project
- [MangosteenOS](https://github.com/johndanger/mangosteenOS) - The main MangosteenOS repository

## Acknowledgments

- Waydroid development team for the excellent Android containerization
- MangosteenOS community for testing and feedback
- `gum` developers for the beautiful terminal UI framework

---

**Note:** These scripts are designed primarily for MangosteenOS but should work on most modern Linux distributions with systemd and Wayland support.
