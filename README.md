- mmWave Beam-Scanning Measurement System

This project implements a beamsteering-based mmWave bistatic setup for beam-scanning measurements using a synchronized Tx/Rx system.
The system integrates TMYTEK BBox & UDBox hardware, USRP SDRs, and the TLKCore API for beam control.
Synchronization is achieved via an external autclock (PPS + reference clock).

- System Overview

Architecture: Bistatic mmWave setup (separate Tx and Rx),
Control Interface: TLKCore Library (tlkcore_lib.hpp),
Synchronization: External autclock (PPS + 10 MHz reference),
Measurement: Beam-scanning across multiple Tx/Rx angles,
Data Capture: USRP-based IQ sampling stored as binary files

- Key Features

Joint Tx/Rx beam control via set_theta(),
Synchronized beam-scanning operation,
Continuous Tx thread (tx_worker()) for real-time transmission,
Live Rx capture and data logging,
All parameters are configurable via command-line options

- Timing Characteristics

The most time-consuming operation during scanning is beam switching:
Each set_theta() call: 4.599 ms,
For scan step (Tx + Rx) beam change: 2 × 4.599 ms = 9.198 ms,
(Current setup uses Ethernet control; switching via SPI is expected to be faster.)

-  Dependencies

UHD (USRP Hardware Driver),
Boost C++ Libraries,
TMYTEK TLKCore SDK
