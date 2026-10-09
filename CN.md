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

- IP vs IP address - ip is a protocol that defines how packets are addressed and routed between networks. ipv4 and v6 are versions; whereas ip address is an address assigned to a network interface/device for communication using IP

- TTL(time to live) is a field in ip packet that prevents packets from being forwarded forever; despite the name, ttl is essentially a hop counter(not a timer). when a router fwds a packet, ttl is decremented by 1 by each router and is discarded when reaches 0; this prevents a packet caught in a routing loop from circulating indefinitely

- ARP(address resoln protocol) maps ipv4 to a mac address so data can reach the correct device on a local network; ARP isn't used to find the MAC address of a remote Internet server. If the destination is outside the local network, the sender typically resolves the local router/default gateway's MAC address instead

- SSH(secure shell) - n/w protocol to securely connect and ctrl another computer over a n/w typically using tcp(thus eg of how app layer uses lower layer); primarily an application layer protocol; often used for controllg and managing servers remotely; connection is established based on public key authentication

# TCP vs UDP

- are transport layer protocols resp for moving data b/w apps over n/w; 

1) tcp - connection oriented and reliable; b4 sending data, first establishes conncn; ensures reliable and ordered delivery; doesnt preserve app-lvl msg and is a byte stream

- TCP error handling - each tcp segment contains a checksum which is cross checked by the receiver, if value dont match then data corrupt; uses sequence nos and acknowledgement to track data sent/arrived/missing/duplicate/unordered

- TCP flow control - uses receive window mechanism to adjust data sending based on receiver's capacity thereby protectg the receiver

- TCP congestion control - uses congestion window to adjust data transmission to prevent packet loss or delays

2) udp - no conncn established; no guaranteed delivery; no order; lesser protocol overhead and thus suitable for lower latency apps; isnt inherently faster than tcp as actual performance dpd on network and application

# TCP 3-way handshake and connection termination

- Why tcp? gives applications a reliable, ordered, byte-stream connection over an unreliable IP network

- 3 way handshake:

 client sends a tcp segment with random sequence no flag set(x); server(upon receivg) responds with its own syn(y) and an ack(x+1); client acknowledges and sends back ack(y+1) to server thus conncn established; why 3 msg? both sides need to establish and confirm bidirectional communication; in case segment sent by either side is not met by an ack from other side, the segment is retransmitted after a timeout(issues - can have never give up waiting for a packet / fail immdtly when n/w is slow)

 why not send app data in handshake? we can(in some cases); have mechanisms like tcp fast open -> allows data to be sent when certain cndtns met

 - connection reuse - using an already-established TCP connection for multiple data exchanges (like multiple HTTP requests) instead of tearing it down and performing a new three-way handshake every time

 - Termination is a 4 segment exchange since tcp is full duplex - client sends FIN segment(even tho sends it), servers returns ack and later sends its own fin and client returns its own ack; 4 bcoz suppose sv still has data to send after receivg client's fin so it ack first then fin(however this not a law and ack+fin can be sent if no data to send by sv); FIN = graceful shutdown whereas RST = abrupt reset; rst is shared whenever a device needs to abruptly terminate or reject a connection due to an error, invalid state, or unexpected packet. common scenarios - idle timeouts, sv/app crash, packet attempts to connect to sv port which is closed/not listening

 - Time_wait - after actively closing the conncn, client enters time_wait(not always client, it dpds on endpt that performs active close) & doesnt immdtly close conncn bcoz - final ack sent by client might get lost and thus might receive another fin segment by sv, old delayed packets from previous conncn still floating in n/w and could interfere with the new conncn

 - syn are about bytes and not packets; thus if client sends 100 bytes and syn starts at 1000 then next expected syn is 1100 as bytes occupy 1000-1099

Tradeoffs - reliability is paid with handshake latency, protocol overhead, connection state, retransmission latency, head-of-line blocking(performance bottleneck in computer networking and distributed systems where a line or queue of data packets or requests is held up because the very first item in the queue is delayed, lost, or blocked. eg. packet 2 missing but 4,5 received and thus need to w8 for 2), kernel/network resources, connection teardown/TIME_WAIT behavior

# HTTP methods, status codes, HTTP vs. HTTPS

- http - req-res protocol resp for establishg rules and formats for how client and sv communicate; defines specific actions that client can tell to sv to perform <- these are called methods; methods like head(like get but w/o res body typically used for metadata), options(used to ask about operations supported by sv w/o initiatg any resource retrieval), put is idempotent unlike post, delete is also idempotent(even though the res we get after 1 delete is 404 but idptcy is more about the intended effect on sv state)

    1xx → Informational
    2xx → Success
    3xx → Redirection
    4xx → Client-side error
    5xx → Server-side error

- http headers - key-value pairs shared b/w client and sv acting as metadata carrying contextual info about commn. eg. date, res headers(content-type), state mgt using cookies thus bridging gap in http's stateless nature and security/authorizn, payload headers(content-length)

- HTTPS = http + TLS(historically it was ssl); provides - confidentiality(eavesdroppg), integrity(attacker cant modify msg), authentication()