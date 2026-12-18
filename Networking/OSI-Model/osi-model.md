
# Network Fundamentals

## 1. What is a Network?

Group of devices (laptop, mobile, server) using a specific medium (cable, router, switch) to deliver a specific service (share file, browsing).

---

## 2. OSI Model

It consists of 7 layers that show us how data are transferred over a network:

1. Application
2. Presentation
3. Session
4. Transport
5. Network
6. Data Link
7. Physical

---

## 3. Application Layer

**Protocols:** HTTP, FTP

In this layer, we define which protocol we will use based on what you want to do.

Examples:

- Browsing → HTTP/S (Hyper Text Transfer Protocol/Secure).
- Sharing files with your friend → FTP (File Transfer Protocol).

---

## 4. Presentation Layer

**What happens in this layer?**

1. Data Translation.
2. Data Formatting.
3. Data (De/Compression) → To reduce data size and increase transmission speed.
4. Data (De/Encryption) → For security.

---

## 5. Session Layer

**What happens in this layer?**

1. Session Establishment → To start the session.
2. Session Management → To keep connection alive.
3. Session Termination → To end connection.

---

## 6. Transport Layer

**What happens in this layer?**

1. **Data Segmenting** → We divide the data into smaller parts called segments.
2. **Data Sequencing** → Give every segment a number till we can collect them again with the same sequence.
3. **Port Addressing (Transport Layer)**

Both Source Port and Destination Port can use port numbers from `0–65535`. There is no fixed rule that Source Port must be `0–1023` and Destination Port must be `1024–65,535`.

### Transport Protocols

In this layer, we actually use two main protocols for transfer like (TCP, UDP).

**TCP**

TCP is reliable and slow, and we use this in applications like HTTP and FTP.

**UDP**

UDP is unreliable (connectionless) and fast, and we use this in applications like video calls and online games.

### Why is TCP Reliable?

The Three-Way Handshake is used to establish a connection, not to guarantee reliable data delivery.

TCP Reliability depends on:

- Sequence Numbers
- Acknowledgments (ACK)
- Retransmission
- Checksum

### How TCP Works?

**1. Session Establishment**

- SYN + Source Port that it comes from + Destination Port that it will send on + Window Size that means how much it will send in every request → From user.
- SYN + ACK → Server acknowledges what the user sent.
- ACK → From user.

**2. Session Management**

What happens here:

1. **Error Detection & Correction**

   TCP uses Checksum to detect corrupted data and Retransmission to resend lost or corrupted data. It doesn't directly repair corrupted data.

2. **Flow Control / Window Size**

**3. Session Termination**

Four-Way Handshake:

1. FIN → From user.
2. ACK → From server.
3. FIN → From server.
4. ACK → From user.

---

## 7. Network Layer

Network Layer is used for end-to-end delivery of packets in different networks.

**What happens in this layer?**

1. We add a new header to the segment (Source IP and Destination IP).
2. Segment ain't anymore segment and becomes packet.
3. There are routing protocols to build routing tables to choose the best way to the destination (BGP, OSPF).

---

## 8. Data Link Layer

Data Link Layer is used for hop-to-hop delivery in the same network.

**What happens in this layer?**

1. We add a new header to the packet (Source MAC and Destination MAC).
2. Packet ain't anymore packet and becomes frames.
3. There is ARP protocol, and we use it to know the MAC for an IP address.
4. There is also a MAC Table; we use it to choose the best way to the next device in the network.

---

## 9. Physical Layer

Data is transferred into electrical signals in a cable.
