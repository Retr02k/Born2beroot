*This project has been created as part of the 42 curriculum by psilva-p.*

# Description

Born2beroot is a system administration and virtualization project whose goal is to set up a secure Linux server inside a virtual machine.  
The project focuses on understanding operating system fundamentals, user and permission management, security policies, and service configuration while following strict rules.

The final result is a minimal, stable, and secure server environment configured according to the project requirements, without any graphical interface.

## Project Requirements

The server must be configured according to the following rules:

- No graphical interface is allowed, as only minimal services are required in a server environment.
- The operating system must be the latest stable version of either **Debian** or **Rocky Linux**.
- At least two encrypted partitions must be created using **LVM (Logical Volume Manager)**.
- An **SSH service** must run on port **4242**, and root login via SSH must be disabled.
- **Uncomplicated Firewall (UFW)** must be installed and enabled, allowing only port 4242.
- Disk size is arbitrary but must be sufficient for proper operation without unnecessary usage.
- The firewall must be active at virtual machine startup.
- The hostname must be the intra login followed by `42` (e.g. `psilva-p42`).
- A strong password policy must be enforced:
  - Passwords expire every 30 days.
  - A minimum of 2 days is required before a password can be changed.
  - Users receive a warning 7 days before password expiration.
  - Passwords must be at least 10 characters long and contain at least one uppercase letter, one lowercase letter, and one number.
  - Passwords must not contain more than 3 consecutive identical characters.
  - Passwords must not contain the username.
  - Passwords must not reuse more than 7 characters from the previous password.
- The **sudo** configuration must follow strict rules:
  - Authentication attempts are limited to 3 retries.
  - A custom error message is displayed on incorrect password usage.
  - All sudo commands (input and output) must be logged in `/var/log/sudo/`.
  - TTY mode must be enabled.
  - The PATH available to sudo commands must be restricted.
- A monitoring script must be displayed on all terminals at startup and every 10 minutes, showing:
  - OS architecture and kernel version
  - Number of physical and virtual processors
  - RAM usage and percentage
  - Disk usage and percentage
  - CPU load percentage
  - Date and time of the last reboot
  - LVM status
  - Number of active connections
  - Number of logged-in users
  - IPv4 address and MAC address
  - Number of commands executed using sudo

# Instructions

This project runs inside a virtual machine without a graphical interface.

- Virtualization software: **VirtualBox**
- Operating system: **Debian (latest stable version)**
- The virtual machine must be started through VirtualBox.
- Login is performed using a non-root user created during installation.
- SSH access is available on port **4242**.
- Root login via SSH is disabled by design.
- Firewall rules and security policies are automatically applied at startup.
- All interactions with the system are performed through the terminal or SSH.

These instructions allow an evaluator or reviewer to boot the machine and verify the project requirements.

# Project Description and Technical Choices

## Operating System Choice

I chose **Debian** as the operating system due to its strong reputation for stability and security. Debian undergoes rigorous testing before releases, making it particularly suitable for server environments. It also offers extensive documentation and a large community, which is valuable for learning system administration fundamentals.

### Debian vs Rocky Linux

| Feature            | Debian                              | Rocky Linux                          |
|--------------------|-------------------------------------|--------------------------------------|
| Target audience    | Community-driven                    | Enterprise-focused                   |
| Package manager    | apt                                 | dnf                                  |
| Stability          | Very high, long testing cycle       | Very high, RHEL-compatible           |
| Security model     | AppArmor (default)                  | SELinux (default)                    |
| Typical use case   | Servers, desktops, learning         | Production servers                   |
| Learning curve     | Moderate                            | Steeper                              |

## AppArmor vs SELinux

Both AppArmor and SELinux are Mandatory Access Control (MAC) systems that restrict program capabilities to improve system security.

| Feature                | AppArmor                           | SELinux                              |
|------------------------|------------------------------------|--------------------------------------|
| Type                   | Mandatory Access Control (MAC)     | Mandatory Access Control (MAC)       |
| Configuration style    | Profile-based                      | Policy-based                         |
| Ease of use            | Easier                             | More complex                         |
| Default OS support     | Debian / Ubuntu                    | Rocky / RHEL                         |
| Granularity            | Moderate                           | Very fine-grained                    |
| Learning purpose       | Beginner-friendly                  | Enterprise-grade security            |

For this project, **AppArmor** was chosen as it integrates natively with Debian and provides an effective balance between security and manageability.

## UFW vs firewalld

| Feature            | UFW                                | firewalld                            |
|--------------------|------------------------------------|--------------------------------------|
| Complexity         | Simple                             | More advanced                        |
| Backend            | iptables / nftables                | nftables                             |
| Default on         | Debian-based systems               | Red Hat-based systems                |
| Configuration      | Static rules                       | Dynamic zones                        |
| Learning curve     | Low                                | Higher                               |

UFW was selected due to its simplicity and seamless integration with Debian.

## VirtualBox vs UTM

| Feature                | VirtualBox                         | UTM                                  |
|------------------------|------------------------------------|--------------------------------------|
| Host platforms         | Windows, macOS, Linux              | macOS                                |
| Apple Silicon support  | Limited / slower                   | Optimized                            |
| Feature set            | Rich and mature                    | Lightweight                          |
| Ease of use            | Moderate                           | Very easy                            |
| Use at 42              | Widely used                        | Less common                          |

VirtualBox was chosen for its availability, documentation, and compatibility with the project requirements.

## Main Design Choices

- **Partitioning and Encryption**: Disk partitioning was implemented using LVM combined with encryption to protect data at rest and allow flexible volume management.
- **Security Policies**: Strong password rules, restricted sudo access, SSH hardening, and firewall enforcement were implemented to reduce the attack surface and prevent unauthorized access.
- **User Management**: A non-root user was created and assigned appropriate groups, following the principle of least privilege.
- **Services Installed**: Only mandatory services such as SSH and the monitoring script were installed to minimize system exposure.
- **Monitoring Script**: The monitoring script is automatically executed at system startup and every 10 minutes using a scheduled task to continuously report system status.

# Evaluation Notes

- SSH is available on port **4242**.
- Root login via SSH is disabled.
- The firewall is enabled at startup and only allows required traffic.
- Password and sudo policies are strictly enforced.
- The monitoring script updates automatically every 10 minutes.

# What I Learned

This project provided hands-on experience with Linux system administration, security hardening, and virtualization.
I learned how small configuration choices can significantly impact system security, the importance of minimalism in server environments, and how to apply the principle of least privilege in real-world scenarios.

# Resources

## Technical Documentation

- Debian Official Documentation
- Linux manual pages (`man`)
- LVM documentation
- UFW documentation
- AppArmor documentation

These resources were used to understand system configuration, security policies, and service management.

## AI Usage

AI tools were used only to:
- Clarify Linux concepts
- Improve understanding of documentation
- Assist with text formatting and explanations

AI was **not used** to generate configuration files or automate the setup of the project.
