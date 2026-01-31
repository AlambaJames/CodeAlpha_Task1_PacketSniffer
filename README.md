# CodeAlpha_Task1_PacketSniffer
Cybersecurity Project


This project is a basic packet sniffer written in Python that captures and analyzes network traffic at a low level. It uses raw sockets on Linux systems to intercept Ethernet frames and decode IPv4 packets, including ICMP, TCP, and UDP traffic. The purpose of this project is educational: to understand how data is transmitted across networks and how common network protocols are structured and processed.

Packet sniffing is the process of capturing network packets as they travel between devices on a network. Every network communication is broken into packets containing headers and payload data. By sniffing packets, it becomes possible to inspect protocol information such as IP addresses, ports, flags, and packet contents. This program does not perform any attacks or password capturing and should only be used on networks you own or have permission to analyze.

The program works by first creating a raw socket that listens to all incoming and outgoing Ethernet traffic. Each captured packet is unpacked to extract Ethernet frame information such as source and destination MAC addresses and the protocol type. When an IPv4 packet is detected, the script further analyzes the IP header to determine the version, header length, time-to-live (TTL), protocol, and source and destination IP addresses.

Depending on the protocol identified in the IP header, the program processes the packet accordingly. ICMP packets are unpacked to show type, code, and checksum values. TCP packets are analyzed to extract source and destination ports, sequence and acknowledgement numbers, and TCP control flags such as SYN, ACK, and FIN. UDP packets are unpacked to display port numbers and packet length. Any remaining payload data is formatted into readable hexadecimal output.

To run the program, a Linux operating system and Python 3 are required. Because raw sockets require elevated privileges, the script must be executed as root. After cloning the repository, the program can be started using the command sudo python3 sniffer.py, and packet information will be displayed in the terminal in real time.

Through building this project, I gained hands-on experience with raw sockets, Ethernet frames, IPv4 packet structure, and transport-layer protocols such as TCP, UDP, and ICMP. I also learned how to handle binary data using Python’s struct module and developed a deeper understanding of how network communication works at a low level. This project strengthened my practical networking knowledge and reinforced core concepts used in cybersecurity and network analysis.
