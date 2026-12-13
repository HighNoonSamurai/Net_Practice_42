*This activity has been created as part of the 42 curriculum by YOUR_42_LOGIN.*

# NetPractice

## Description

NetPractice is a practical networking exercise from the 42 curriculum. The goal is to configure small simulated networks so that devices can communicate correctly.

Across the ten training levels, you work with network diagrams and adjust configuration fields to satisfy the objectives shown by the training interface. The activity introduces the fundamentals of computer networking, including IP addressing, subnet masks, routers, and default gateways.

This repository contains exported configuration files for the levels that have been completed.

## Learning Objectives

The activity is intended to help develop an understanding of:

- TCP/IP addressing and IPv4 addresses.
- Subnet masks and how they define network boundaries.
- Default gateways and communication between different networks.
- Routers and switches and their roles in network communication.
- Network paths, routing tables, and interface configuration.
- The OSI model and the layers involved in network communication.

## Repository Structure

The exported configuration files must be placed at the repository root:

```text
Net_Practice/
├── README.md
├── level1.json
├── level2.json
├── level3.json
├── ...
└── level10.json
```

Each JSON file contains the exported configuration for its corresponding level.

> **Current repository status:** This repository currently includes `level1.json` through `level9.json`. Add `level10.json` after completing and exporting the tenth level to meet the project's submission requirement.

## Instructions

### 1. Start the training interface

Download and extract the NetPractice training files provided by the activity. From the extracted directory, run:

```bash
./run.sh
```

The script starts the local web server and opens the training interface in your browser.

If `run.sh` does not work, start a local server manually from the directory containing the training interface files:

```bash
python3 -m http.server 49242
```

Then open:

```text
http://localhost:49242
```

### 2. Complete and verify each level

1. Enter your 42 login in the training interface.
2. Select the training mode and open a level.
3. Adjust the available network configuration fields to meet the displayed objectives.
4. Use **Check again** to test the configuration.
5. Review the interface logs when a configuration is incorrect. They can help identify issues such as invalid IP addresses, missing gateways, or routing problems.
6. Once the level is complete, use **Get my config** to export its configuration.

### 3. Export and organize the configurations

Export one JSON configuration file for each of the ten levels. Keep the filenames clear and consistent:

```text
level1.json
level2.json
...
level10.json
```

Place all ten exported files at the root of this Git repository, alongside this README.

## Submission Requirements

- Submit the work through your Git repository.
- Include **10 exported JSON configuration files**, one for each level.
- Place all 10 files at the **repository root** (not inside a subdirectory).
- Make sure the files are the configurations exported from the training interface using **Get my config**.
- Verify the filenames and confirm that all required levels are present before submission.

During the defense, be prepared to solve three randomly selected levels from levels 6 to 10 within the allotted time. The project guide states that external tools are not allowed during the review; a simple calculator such as `bc` is tolerated.

## Resources

### Networking topics to study

- TCP/IP and IPv4 addressing.
- Subnet masks and network ranges.
- Default gateways.
- Routers, switches, and network interfaces.
- Routing tables and packet forwarding.
- OSI layers and the role of each layer in network communication.

Useful references:

- [MDN: An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [Cloudflare Learning Center: What is an IP address?](https://www.cloudflare.com/learning/network-layer/what-is-an-ip-address/)
- [Cloudflare Learning Center: What is a subnet?](https://www.cloudflare.com/learning/network-layer/what-is-a-subnet/)
- [Cisco: What Is a Network?](https://www.cisco.com/site/us/en/learn/topics/networking/what-is-a-computer-network.html)

### AI Usage

AI assistance was used to help organize and improve this repository documentation and to clarify networking terminology. Any AI-generated explanations or suggestions should be checked against the training material and tested in the NetPractice interface. The submitted configurations should be understood and explainable by the student.

Peer discussion and review are also valuable for checking reasoning and identifying misunderstandings.

## Notes

This repository is a learning record for the NetPractice activity. The JSON files are exported configurations; they are not a replacement for understanding how the network works.
