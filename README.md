## Overview

Project is about a simple virtual network system that lets multiple devices connect and communicate as if on the same LAN

## Key Concepts

### VSwitch (Server):
This simulates a network switch. It keeps a MAC address table and sends Ethernet frames to the correct VPort based on MAC addresses.

### VPort (Client):
This acts like a switch port.

It connects to the local system using a TAP device.

It connects to the VSwitch through a UDP socket.

It relays Ethernet frames between the computer and the VSwitch.

Computer <==[TAP]==> VPort <==[UDP]==> VSwitch <==[UDP]==> Other VPort <==[TAP]==> Other Computer

## Components

vswitch.py – Server code (VSwitch)

vport.c – Client code (VPort)

Build
make

Deployment

Run VSwitch on Server

python3 vswitch.py <SERVER_PORT>

Run VPort on Each Client

sudo ./vport <SERVER_IP> <SERVER_PORT>
sudo ip addr add 10.1.1.101/24 dev tapyuan   # client-1
sudo ip addr add 10.1.1.102/24 dev tapyuan   # client-2
sudo ip link set tapyuan up

## Test Connectivity

ping 10.1.1.102   # from client-1
ping 10.1.1.101   # from client-2

## Result:
Clients show up on the same local network, allowing direct communication over the internet.