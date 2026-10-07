# OSI Model

- conceptual framework to describe how data is transmitted across a network using a structured seven-layer architecture; each layer refer to a set of responsibilities and protocols that solve one part of the communication problem

- What layers achieve? separation of concerns(dev writing app doesnt care about radio freq or copper wires, just hands data to next layer), modular idpdce(can change one layer without breaking other. eg. with evoln to 5g only physical and dll changed, rest remained identical), universal sdzn & interopblt; isolated troubleshooting(can test layer by layer)

- why layers? If you had to write a single piece of software that simultaneously designed a physical fiber-optic cable, routed a packet across the globe, ensured no data was lost, and rendered a webpage in a browser, it would be impossible to build, fix, or update

1) application layer - provides network functionality used by applications; protocols define the semantics of the communication; Without application-layer protocols, two programs wouldn't have a standardized way to understand each other. http acts as a common protocol

2) presentation layer - concerned with how application data is represented; since n/w ultimately carries bytes, presentation layer conceptually handles transformations such as: encoding, serialization, compression, encryption/decryption, data format conversion; imp bcoz diff systems need a common representn

3) session layer - responsible for managing a logical communication session between applications; can also define synchronizn points in long exchanges

4) transport - provides process/service level communication between applications running on hosts; protocols include tcp, udp; responsibilities include: port addressing(ip identifies host whereas port identifies service/process endpoint), reliability and retransmission of lost data due to tcp, tcp's seq no help in reconstructg correct byte stream on receiver end; data broken down into segments

5) network - responsible for logical addressing(assigning unique addresses(eg. IP)), routing(selecting path for communication), forwarding(actually taking the incoming packet and sending to destination); encapsulates segments into packets by adding source and destination ip addresses; routers used here

6) dll - responsible for reliable node-to-node data transfer; n/w layer gives the destination ip and commncn is made possible by one to one hops locally by dll; thus commncn b/w india and us isnt some magical leap across oceaans, rather it is a massive chain of tiny, local hand-offs(also involved undersea cables); packets further packaged into frames using MAC addresses(MAC address is a permanent hardware identifier for a device's network card thus unique to each device); swtich used here

7) physical - responsible for the actual transmission of raw bits/signals over a physical medium(electrical signal/light pulse/radio transmission)

OSI is a reference model for study purposes while TCP/IP is the one that actually powers the internet

    OSI                         TCP/IP

    Application ────────┐
    Presentation ───────┼──→ Application
    Session ────────────┘

    Transport ─────────────→ Transport

    Network ───────────────→ Internet

    Data Link ──────────┐
    Physical ───────────┴──→ Network Access / Link

- IP vs IP address - ip is a protocol that defines how packets are addressed and routed between networks; ipv4 and v6 are versions; whereas ip address is an address assigned to a network interface/device for communication using IP

- TTL(time to live) is a field in ip packet that prevents packets from being forwarded forever; despite the name, ttl is essentially a hop counter(not a timer). when a router fwds a packet, ttl is decremented by 1 by each router and is discarded when reaches 0; this prevents a packet caught in a routing loop from circulating indefinitely

- ARP(address resoln protocol) maps ipv4 to a mac address so data can reach the correct device on a local network; ARP isn't used to find the MAC address of a remote Internet server. If the destination is outside the local network, the sender typically resolves the local router/default gateway's MAC address instead

- SSH - ?

# TCP vs UDP

- are transport layer protocols resp for moving data b/w apps over n/w; 

1) tcp - connection oriented and reliable; b4 sending data, first establishes conncn; ensures reliable and ordered delivery; 

- TCP error handling - each tcp segment contains a checksum which is cross checked by the receiver, if value dont match then data corrupt; uses sequence nos and acknowledgement to track data sent/arrived/missing/duplicate/unordered

- TCP flow control - uses receive window mechanism to adjust data sending based on receiver's capacity thereby protectg the receiver

- TCP congestion control - uses congestion window to adjust data transmission to prevent packet loss or delays

2) udp - no conncn established; no guaranteed delivery; no order; lesser protocol overhead and thus suitable for lower latency apps; isnt inherently faster than tcp as actual performance dpd on network and application

