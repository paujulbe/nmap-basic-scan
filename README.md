# Basic Nmap Scan

Simple Nmap scanning project developed for cybersecurity learning purposes.

## Description

This project demonstrates the use of Nmap to perform basic network reconnaissance and identify open TCP ports on a target host.

The objective is to understand how port scanning works, how services are exposed on a network, and how to interpret Nmap scan results.

## Tool Used

- Nmap 7.99

## Target

The scan was performed against:

```text
scanme.nmap.org
```

This is an official Nmap testing server intended for educational purposes.

## Scan Performed

Run the following command:

```bash
nmap scanme.nmap.org
```

## Results

| Port | Service |
|--------|---------|
| 22 | SSH |
| 80 | HTTP |
| 9929 | nping-echo |
| 31337 | Elite |

## Project Structure

```text
nmap-basic-scan/
│
├── README.md
├── scans/
│   └── scanme_nmap_basic.txt
└── screenshots/
```

## Screenshot

![Basic Scan](screenshots/basic-scan.png)

## Learning Objectives

This project was created as part of my cybersecurity learning journey to better understand:

- Network reconnaissance
- TCP port scanning
- Service discovery
- Nmap usage
- Interpretation of scan results

## Disclaimer

This scan was performed exclusively against the official Nmap testing server (scanme.nmap.org) following Nmap's usage guidelines.

## Author

Pau Julbe

GitHub: https://github.com/paujulbe