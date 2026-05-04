# Laravel Livewire Remote Code Execution (RCE) - CVE-2025-54068 / APP_KEY Leakage PoC

## Overview
This repository contains Proof of Concept (PoC) scripts for exploiting an RCE vulnerability in Laravel applications using Livewire. 
The exploit takes advantage of a leaked or predictable `APP_KEY`, which allows attackers to forge cryptographic signatures and manipulate Livewire components, leading to arbitrary code execution.

**⚠️ Disclaimer**: This code is provided for educational and authorized testing purposes only. Do not use this against systems you do not own or have explicit permission to test.

## Requirements
- Python 3.x
- `requests` library

```bash
pip install requests
```

## Affected Versions
- **Livewire v3**: `3.0.0-beta.1` through `3.6.3` (Exploitable via CVE-2025-54068 or APP_KEY leakage)
- **General Laravel Applications**: Any version with a compromised or leaked `APP_KEY`.

## Setup & Configuration
Before running the scripts, you must configure them with your target's details and your attacker infrastructure.

Edit the following variables in the Python scripts (`rce.py`, `send_exploit.py`, etc.):
- `APP_KEY`: The base64-encoded Laravel APP_KEY of the target application.
- `TARGET`: The URL of the target application.
- `REVERSE_IP`: The IP address of your listener for reverse shells.
- `REVERSE_PORT`: The port number of your listener.

## Usage

### 1. Interactive RCE Shell
Provides an interactive pseudo-shell for executing commands on the target.

```bash
python3 "rce (2).py"
# or
python3 33.py
```
*To execute a single command:*
```bash
python3 "rce (2).py" "cat /etc/passwd"
```

### 2. Single Command / Reverse Shell Payload Execution
This script (`1.py`) sends a specific command or reverse shell payload to the target via the Livewire component update mechanism.

**Start a listener on your machine (if using a reverse shell payload):**
```bash
nc -lvnp 4444
```

**Run the script:**
```bash
python3 1.py
```

## Vulnerability Details
The vulnerability stems from the way Laravel handles object serialization, combined with Livewire's component state management. When an `APP_KEY` is compromised, an attacker can:
1.  **Forge State**: Construct malicious Livewire component states containing arbitrary data and method calls.
2.  **Sign Payload**: Cryptographically sign the malicious state using the leaked `APP_KEY` (often using tools like `laravel-crypto-killer`).
3.  **Execute Code**: Send the signed payload to the `/livewire/update` endpoint. The server decrypts/deserializes the payload and executes the embedded instructions, resulting in Remote Code Execution.

## Mitigation
- **Rotate `APP_KEY` Immediately**: If your `APP_KEY` has been compromised (e.g., exposed in public repositories, debug pages, or error logs), generate a new one using `php artisan key:generate` and update your `.env` file. Note that this will invalidate existing sessions and encrypted data.
- **Update Dependencies**: Ensure you are running the latest patched versions of Laravel and Livewire (Livewire **v3.6.4+**).
- **Disable Debug Mode**: Ensure `APP_DEBUG=false` in your production environment to prevent the leakage of sensitive information like the `APP_KEY` via error pages (e.g., Ignition).

## Credits
- **Security Research**: This PoC is based on research published by [hackerone.co](https://hackerone.com/lu3ky-13?type=user) regarding Laravel `APP_KEY` exploitation.
- **Developer**: [lu3ky-13] - Security Researcher.


