# sap_automation

Automation scripts to install SAP and SAP HANA components on Linux hosts.

## Overview

This repository contains scripts to automate parts of an SAP and HANA installation. Use these scripts to prepare the system and run an unattended or semi-automated installer that expects the vendor installer files to be present on disk.

## Prerequisites

Before running the installer script, ensure the following:

1. Place the HANA and SAP installers and the SAPCAR file in a single directory on the target host. Example:

   /hana/shared/installers

   The installer script expects all vendor media and the SAPCAR archive/tool to be accessible from one path.

2. Clone this repository to the host where you will run the script:

   git clone https://github.com/sawandrew93/sap_automation.git
   cd sap_automation

3. Run the installer script:

   Make the script executable and run it as root (or with sudo):

   chmod +x install_v1.1_fqdn.sh
   sudo ./install_v1.1_fqdn.sh

   Or invoke with bash:

   sudo bash install_v1.1_fqdn.sh

Other requirements and recommendations:

- Root or sudo access: The installer performs privileged operations and must be run by root or via sudo.
- Supported OS: The scripts target Linux distributions used for SAP (e.g., SUSE Linux Enterprise Server, RHEL/CentOS). Verify compatibility with your SAP/HANA product version.
- Hostname and networking: The system should have a properly configured FQDN (fully qualified domain name) and network connectivity to any required repositories or license servers.
- System resources: Ensure the host meets SAP/HANA sizing and resource requirements for CPU, memory, disk, and I/O as specified by SAP for your planned deployment.
- Required utilities: bash, coreutils, tar, gzip, and other common GNU utilities. If SAPCAR is supplied as a binary archive, ensure it is executable (chmod +x SAPCAR) or available in your PATH.
- Time synchronization (recommended): Configure NTP/chrony to keep system time in sync.

## Usage

1. Confirm your installers are in the directory referenced by the script (edit the script or set variables if needed).
2. Run the script as shown above.
3. Follow on-screen prompts (if any) and consult the script output for progress.

Example:

```bash
# place media in /hana/shared/installers
sudo mkdir -p /hana/shared/installers
sudo cp /path/to/your/HANA_*.zip /hana/shared/installers/
sudo cp /path/to/SAP_*.SAR /hana/shared/installers/
sudo cp /path/to/SAPCAR /hana/shared/installers/

# clone and run
git clone https://github.com/sawandrew93/sap_automation.git
cd sap_automation
chmod +x install_v1.1_fqdn.sh
sudo ./install_v1.1_fqdn.sh
```

## Logs & Troubleshooting

- Check the script output for errors.
- Vendor-specific installers (HANA, SAP) generate their own logs; consult those logs if the automated step fails.
- Ensure SAPCAR is the correct version and is executable.

## Repository structure

- install_v1.1_fqdn.sh - Main installer script (run this)
- other scripts and helpers - supplementary automation

## Contributing

If you want to improve these scripts, fork the repository, make changes, and submit a pull request. When proposing changes to installation flows, include test details and target OS/version information.

## License

See the LICENSE file in this repository (if present) or contact the repository owner for licensing details.

## Contact

For questions, open an issue in this repository or contact the repository owner.
