Welcome to the Honeypot-Deployment-and-Monitoring-Project wiki!
# Honeypot Deployment and Monitoring Project

This project aims to deploy and monitor a honeypot using DigitalOcean as the cloud provider. The honeypot system is powered by T-Pot 24.04.0, which includes several integrated tools such as Attack Map, Kibana, and Suricata.

## Table of Contents

- [Introduction](#introduction)
- [Project Setup](#project-setup)
  - [Prerequisites](#prerequisites)
  - [DigitalOcean Setup](#digitalocean-setup)
  - [T-Pot Installation](#t-pot-installation)
- [Monitoring Tools](#monitoring-tools)
  - [Attack Map](#attack-map)
  - [Kibana](#kibana)
  - [Suricata](#suricata)
- [Usage](#usage)
- [Maintenance](#maintenance)
- [Contributing](#contributing)
- [License](#license)

## Introduction

The Honeypot Deployment and Monitoring Project is designed to detect and analyze malicious activities by attracting attackers to a decoy system. By deploying a honeypot in a cloud environment, we can monitor and log unauthorized attempts to access the system, providing valuable insights into attack vectors and techniques.

## Project Setup

### Prerequisites

Before starting, ensure you have the following:

- A DigitalOcean account
- Basic knowledge of Linux command line
- SSH client for accessing your DigitalOcean droplet

### DigitalOcean Setup

1. **Create a Droplet:**
   - Log in to your DigitalOcean account.
   - Create a new droplet and choose Ubuntu 24.04 (or a compatible version).
   - Select the droplet size based on your requirements (e.g., 8GB RAM, 2 AMD CPUs, 100 GB NVMe SSDs).
   - Choose a data center region close to your location.
   - Add your SSH key for secure access or your password.
   - Create the droplet.

2. **Access the Droplet:**
   - Use your SSH client to connect to the droplet:
     ```sh
     ssh root@your_droplet_ip
     ```

### T-Pot Installation

1. **Update and Upgrade:**
   - Update the package lists and upgrade the system:
     ```sh
     apt update && apt upgrade -y
     ```

2. **Install T-Pot:**
   - Follow the [official T-Pot installation guide](https://github.com/telekom-security/tpotce) to install T-Pot 24.04.0.
   - Clone the T-Pot repository:
     ```sh
     git clone https://github.com/telekom-security/tpotce
     cd tpotce/iso/installer/
     ```
   - Run the installer script:
     ```sh
     ./install.sh --type=auto --conf=./tpot.conf
     ```

3. **Reboot the System:**
   - After installation, reboot the droplet to apply changes:
     ```sh
     reboot
     ```

## Monitoring Tools

### Attack Map

Attack Map provides a visual representation of incoming attacks in real-time. It displays the geographic locations of attack sources and targeted services. This tool helps in understanding the global distribution of attackers and the nature of their attacks.

### Kibana

Kibana is an open-source data visualization and exploration tool used for log and time-series analytics. It allows you to create visualizations and dashboards for the data collected by the honeypot. With Kibana, you can analyze attack patterns, trends, and anomalies.

### Suricata

Suricata is a high-performance network IDS, IPS, and network security monitoring engine. It provides real-time intrusion detection by analyzing network traffic. Suricata logs suspicious activities, which can be further examined using Kibana.

## Usage

1. **Access the Web Interface:**
   - Open your web browser and navigate to `https://your_droplet_ip:64297`.
   - Log in using the default credentials provided during T-Pot installation.

2. **Explore Attack Map:**
   - Go to the Attack Map section to view real-time attack data and geographic distribution.

3. **Analyze Data with Kibana:**
   - Open the Kibana dashboard to create visualizations and analyze logs collected by Suricata and other T-Pot components.

4. **Monitor Suricata Alerts:**
   - Check the Suricata alerts for any suspicious activities and detailed intrusion data.

## Maintenance

- **Regular Updates:**
  - Keep your system and T-Pot components updated to ensure security and performance.
  - Update the droplet packages:
    ```sh
    apt update && apt upgrade -y
    ```

- **Backup Data:**
  - Regularly back up your data and configurations to prevent data loss.

- **Monitor Resource Usage:**
  - Keep an eye on resource usage (CPU, RAM, Disk) to ensure the droplet is not overloaded.

## Contributing

We welcome contributions to enhance this project. Feel free to submit issues and pull requests on the [GitHub repository](https://github.com/yourusername/honeypot-deployment-monitoring).

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/viponpoint/honeypot-deployment-monitoring/blob/main/LICENSE) file for details.

---

Thank you for using the Honeypot Deployment and Monitoring Project Wiki. For any further assistance, please refer to the [official documentation](https://github.com/telekom-security/tpotce/wiki) or contact the project maintainers.

Dr. David O. Olotu