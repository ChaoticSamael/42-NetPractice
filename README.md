_This project was crated as part of the 42 curriculum by elangari (ChaoticSamael)._
# 42-NetPractice

## Description
This project is a general practical exercise designed as an introduction to the basics of computer networking.
It consists on a series of exercises where you must configure local networks made of devices that communicate with each other and with the internet.

## Instructions
1. First, download the file attached to the project’s page.
2. Then, extract the files into any folder of your choice.
3. In this folder, run the run.sh file. This shell script will launch a web server and
open your preferred web browser to the dedicated page.
4. An interface should open in your web browser.

## Resources

### Important concepts
#### **\~OSI layers\~**
The OSI Model is a conceptual framework used to describe how data is transmitted across a network using a structured seven-layer architecture.

**Layer 1: The Physical Layer ->** Its primary mission is the transmission of raw, unstructured bitstreams over a physical medium from one node to the next. _E.g. Bits, Ethernet Cable, USB_

**Layer 2: The Data Link Layer ->** Serves as the bridge between the physical hardware and the logical network, ensuring reliable node-to-node delivery of data. Its primary goal is to ensure that data transfer is error-free across the physical medium. _E.g. Mac Addresses, Switches_

**Layer 3: The Network Layer ->** Manages data transmission between hosts across different networks by handling logical addressing and path finding. _E.g. IP Addresses, Roures and Switches_

**Layer 4: The Transport Layer ->** Ensures end-to-end delivery of entire messages. It acts as a liaison between the Application layer and the Network layer, making sure data reaches the correct application on the destination host. _E.g. Port numbers, TCP, UDP_

**Layer 5: The Session Layer ->** Acts as the "dialogue manager," controlling the opening, closing, and security of communication channels between two devices. _E.g. RPC, PPTP_

**Layer 6: The Presentation Layer ->** Ensures data is formatted, secured, and compressed so the receiving application can correctly interpret it. _E.g. JPEG, GIF_

**Layer 7: The Application Layer ->** Acts as the interface between the software user and the network. Produces the data to be sent and displays data received from other layers. _E.g. HTTPS, FTP, DNS_

#### **\~TCP\~**
Protocol that allows devices to communicate reliably over a network. It ensures that data reaches the destination correctly and in the right order, even if parts of the network are slow or unreliable.

#### **\~IP addresses\~**
Unique numerical label assigned to each device connected to a computer network that uses the Internet Protocol for communication. Its two main purposes are identifying a device on the network and locating the device to enable communication with other devices over a network like the Internet.

#### **\~Subnet masks\~**
32-bit number that splits an IP Address into a network prefix and a host identifier.

#### **\~Routers\~**
A router is a networking device that forwards data packets between different computer networks. It connects multiple packet-switched networks or subnetworks, managing traffic by directing packets to their intended IP addresses. Routers allow multiple devices to share an Internet connection efficiently.

#### **\~Switches\~**
The Switch is a network device that is used to segment the networks into different subnetworks called subnets or LAN segments. It is responsible for filtering and forwarding the packets between LAN segments based on MAC address. 

#### **\~Default gateways\~**
A default gateway is a route to which information is passed when the device does not know where the destination is present.

### Bibliography
[Auvik](https://www.auvik.com/franklyit/blog/what-is-subnet-mask/)

[Layers of the OSI Model](https://www.geeksforgeeks.org/computer-networks/open-systems-interconnection-model-osi/)

[Introduction to Routers](https://www.geeksforgeeks.org/computer-networks/introduction-of-a-router/)

[What is a Network Switch and How Does it Work?](https://www.geeksforgeeks.org/computer-networks/what-is-a-network-switch-and-how-does-it-work/)
