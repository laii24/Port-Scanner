# 🔎 Simple TCP Port Scanner

A Python command-line tool that scans a target host for open TCP ports within a user-defined range. Built for educational purposes and ethical use only.

## Features
- Accepts target IP address and port range from the user
- Uses TCP socket connections with a configurable timeout for efficient scanning
- Includes error handling for invalid hosts and network interruptions
- Designed to be run against localhost (`127.0.0.1`) for safe learning

## Why This Matters
Port scanning is a fundamental network reconnaissance technique used by security professionals to audit exposed services. Understanding how it works is essential for both defence and ethical hacking.

## Technologies Used
- Python 3
- `socket` for TCP connections
- `sys`, `datetime` for system interaction and logging

## How to Run
1. Clone the repository:

git clone https://github.com/laii24/python-port-scanner.git
cd python-port-scanner
text

2. Run the script:

python scanner.py
text

3. Enter target IP (e.g., `127.0.0.1`) and a port range (e.g., `20` to `100`) when prompted.

## Example Output

Scanning target: 127.0.0.1
Port 22: OPEN
Port 80: OPEN
Scan completed.
text
