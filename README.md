# Project 4: Reliable Transport Protocol

Contributor: Andrew Hoang

Date: March 14, 2024

## Description
This project implements a reliable transport protocol, providing ordered, loss-free data delivery over an unreliable network using acknowledgments, retransmissions, and basic congestion control.

## High Level Approach
- The sender (3700send) and receiver (3700recv) work together to provide a reliable datagram service over an unreliable network. The sender reads data from STDIN, constructs packets with appropriate headers (including sequence numbers and checksums), and sends them to the receiver. The receiver processes incoming packets, sends acknowledgments back to the sender, and ensures that the data is printed in the correct order.

## Key Features
- Sequence Numbers and Acknowledgments: To manage the order of packets and confirm their delivery.
- Congestion Control: Implements a basic version of slow start and congestion avoidance to adapt to network conditions.
- Packet Buffering: The receiver buffers out-of-order packets and processes them as soon as possible.
- Retransmission Strategy: Timed retransmissions handle packet loss efficiently.
- Error Detection: Simple checks identify and mitigate packet corruption or mangled data.

## Challenges Faced
- Packet Ordering: Ensuring that packets are processed and acknowledged correctly, especially in the face of network reordering.
- Congestion Control: Tuning the congestion control algorithm to balance between aggressive data transmission and network overloading.
- Network Unreliability: Dealing with packet loss, duplication, reordering, and varying latencies required careful design and thorough testing.

## Testing Overview
- Utilized the network simulator provided in the project description to test the protocol under various network configurations. The simulator acts like an unreliable network environment to validate reliability and efficiency of the transport protocol.
