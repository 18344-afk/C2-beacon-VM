# C2 Beacon Simulator

A lightweight Command and Control (C2) beaconing simulator developed in Python. This project demonstrates the fundamental concepts of C2 communications, specifically HTTP-based heartbeats and jitter implementation.

##  Overview

This project consists of two main components:
1. **Server (Listener):** A Flask application that listens for incoming connections and logs client data.
2. **Agent (Beacon):** A client script that simulates a compromised endpoint by periodically checking in with the server.

### Key Features
* **HTTP Communication:** Uses standard HTTP POST requests for beaconing to blended in with web traffic.
* **Jitter:** Implements randomized sleep intervals (30-60 seconds) to evade static time-based detection.
* **Basic Telemetry:** The agent exfiltrates basic system information (Hostname, User, OS).
* **Logging:** The server provides console logs of all incoming beacons with timestamps and source IPs.

##  Prerequisites

* **Python 3.x**
* **Flask** (Server dependency)
* **Requests** (Agent dependency)

Install the required libraries:

```bash
pip install flask requests
```
#  Usage Guide
1. **Configure the Agent:**
Open agent.py and modify the SERVER_IP variable to point to the machine running the server.

```bash
SERVER_IP = "192.168.1.X"  # Replace "KALI_IP_HERE" with your server's IP address
```
2. **Start the Server:**
Run the Flask server to start listening for beacons. By default, it runs on port 5000.

```bash
python server.py
```
3. **Run the Agent:**
Execute the agent script on the target (or simulated) machine.

```bash
python agent.py
```

# How it Works
### Initialization: The agent script starts and gathers socket.gethostname(), getpass.getuser(), and platform.system().

### Beacon: 
It sends this data as a JSON object via a POST request to *http://<SERVER_IP>:5000/beacon.*

### Response: 
The server logs the request details (Time, IP, Data) and returns a 200 OK status.

### Jitter: 
The agent sleeps for a random integer between 30 and 60 seconds before repeating the cycle.

# ⚠️ Disclaimer
This project is created for educational and testing purposes only. It is intended to help security researchers and developers understand C2 mechanics and improve defense mechanisms. Do not use this code on systems you do not own or have explicit permission to test.
