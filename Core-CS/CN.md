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

- http - req-res protocol resp for establishg rules and formats for how client and sv communicate; defines specific actions that client can tell to sv to perform <- these are called methods; methods like head(like get but w/o res body typically used for metadata), options(used to ask about operations supported by sv w/o initiatg any resource retrieval), put is idempotent unlike post, delete is also idempotent(even though the res we get after 1 delete is 404 but idptcy is more about the intended effect on sv state); in http specifications, a method is defined as safe if it is read-only and does not alter the state of the server; 

1) GET: retrieve data; can have query parameters(eg. GET /products?category=electronics&limit=10), performed in js using built in URLSearchParams(param).toString() object; responses can be cached. eg. store inside a map() (though cache clears if page refreshes. is ram dependent), native cache api(window.caches) which persists across reloads
- localStorage(holds around 5-10mb dpdg on browser; data never expires automatically unless cleared by code or user; the storage is shared across all tabs and windows; data persists even when page is refreshed) 
- sessionStorage(holds around 5mb; data deleted when tab/window closed; storage is isolated to a single browser tab(opening same site in a new tab cr8s a new session); data persists even when page refreshed); both these storages are client-side-only; both are vulnerable to xss since the storage mechanisms are accessible via js using window.localStorage and window.sessionStorage on the global window obj; localStorage has broader attack surface as compared to sessionStorage; browser caching is private to one user on one device whereas redis is a shared, server-side cache that protects the backend and speeds up responses for everyone

2) POST: submits data to sv commonly to cr8 new resource; data is generally sent in req body. other options include query params(append key-value pairs directly to the end of the URL after a question mark, such as POST /orders?notify=true), path params(embed dynamic values directly into the URL route itself, such as POST /users/452/activate), etc

3) PUT: completely modifies/replaces an existg resource at the target url; unlike patch(which modifies specific fields), put expects the entire updated object specifications. omitting fields in put may cause sv to overwrite such values with null/default values; unlike post(where we send data to a collection(/orders) and let server generate the resource), put requires client to supply full, exact path (eg. PUT /orders/ord_42); put cr8s a new resource when no representation currently exists at the target url(however such uncertain operations are subjected to api semantics and other server rules); idempotent; usually doesnt trigger auto-increment counters since requires client to already know the resource's exact uri(thus endpts be designed such that idempotency is maintained); 

4) PATCH: applies partial modificn; request payload contains only the instructions or fields that need to change, leaving the rest of the resource untouched; this saves bandwidth; idempotency not guaranteed(eg. setting {"status": "active"} is idempotent but {"count": "+1"}(relative mutations) is not); not generally cacheable unless explicit freshness headers are included; sv must explicitly advertise formats(1. json merge patch: simple json, struggles with null(deletes the field if sees null); 2. json patch(uses an array of operations. solves null ambiguity at cost of implementn complexity)) accepted via accept-patch header

5) DELETE: instructs sv to remove specified resource typically identified by a uri; idempotent; not cacheable; preferred to pass resource identifiers in url path or query params(some sv or proxies may reject it); many ways are used in industry for deletion: eg. soft delete marks a record as deleted (usually via a deleted_at timestamp or is_deleted flag) while keeping it in the database, whereas hard delete permanently removes the record from the database

    ┌─────────────┬────────────────────────┬─────────────────────────────┐
    │ Status code │ Meaning                │ Common usage                │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 200         │ OK                     │ GET, PUT, PATCH             │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 201         │ Created                │ POST                        │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 202         │ Accepted               │ Asynchronous POST/DELETE    │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 204         │ No Content             │ DELETE, PUT, PATCH          │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 301         │ Moved Permanently      │ Permanent redirect          │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 304         │ Not Modified           │ GET caching                 │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 400         │ Bad Request            │ Invalid request             │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 401         │ Unauthorized           │ Authentication failure      │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 403         │ Forbidden              │ Authorization failure       │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 404         │ Not Found              │ Resource not found          │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 405         │ Method Not Allowed     │ Unsupported HTTP method     │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 409         │ Conflict               │ Duplicate or conflicting data │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 415         │ Unsupported Media Type │ Invalid content type        │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 422         │ Unprocessable Content  │ Validation errors           │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 429         │ Too Many Requests      │ Rate limiting               │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 500         │ Internal Server Error  │ Backend exception           │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 502         │ Bad Gateway            │ Upstream server error       │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 503         │ Service Unavailable    │ Server unavailable          │
    ├─────────────┼────────────────────────┼─────────────────────────────┤
    │ 504         │ Gateway Timeout        │ Upstream timeout            │
    └─────────────┴────────────────────────┴─────────────────────────────┘

- but in endpoints, i usually send a json which is more descriptive than the codes? the codes and json serve diff purpose but also complement each other; json includes why did a certain thing happened and what should the client know; the codes on other hand are standardized across apps and used by browsers, proxies, etc; in production lvl, an api communicates with an entire ecosyst of tools and infra. many of these tools use codes to make operational decisions automatically, without understanding the app's json response. eg of such tools include: load balancers(perodically sends get /health to sv. if receive 500, that sv is marked unhealthy), kubernetes, monitoring tools which help understand how app is behaving. eg. prometheus, api gateways(use codes for api policies)

- CORS Safelisted methods are: GET, HEAD, POST; standard html form elements support only GET and POST; other methods have to be triggered via js by fetch() or api clients;

- Freshness headers: are http cache headers sent by sv to tell browsers and cdn how long a stored resource can be reused before it is considered outdated; once outdated file becomes stale and the cache must check back with the server; key headers include cache-control which defines rules and lifespan;

    1xx → Informational
    2xx → Success
    3xx → Redirection
    4xx → Client-side error
    5xx → Server-side error

# http headers -
 key-value pairs shared b/w client and sv acting as metadata carrying contextual info about commn. eg. date, res headers(content-type), state mgt using cookies thus bridging gap in http's stateless nature and security/authorizn, payload headers(content-length)

headers can be categorized into:

1) general: applicable to overall http msg; eg. connection, date, cache control
2) req: sent by client to sv; eg. host, authorizn, user-agent, accept, origin
3) response: sent by sv to client; eg. server, set-cookie, location, access-control-allow-origin
4) representational: describe content being transferred; eg. content-type/length/encoding/language

- **content-type**: specifies format of req/res body; common types are application/json, text/html, text/plain, application/xml, multipart/form-data,etc; it is diff from accept in that accept specifies the format one expects to receive whereas content-type specifies the format one is sending

- **authorization**: used to send authenticn credentials to the sv; this is where jwt is generally sent

- **cache-control**: controls caching behavior using directives; directives include max-age=3600, no-cache(response can be stored but must be revalidated with the origin sv on every request to verify whether up-to-date), no-store(response should not be stored); public(allows a response to be stored by any cache (including shared CDNs and proxies)), private(restricts storage of response strictly to the end user's local browser cache), must-revalidate(allows cache to serve the asset freely until its max-age expires)

- etag(entity tag): HTTP response header that acts as a unique version identifier(preferably a hashed value) for a specific resource at a URL; purpose: cache validation(received by client along with payload, later client checks for updates of the resource by transmitting the etag. if returned etag is same, no updates and thus client reuses cached copy of resource), prevents concurrent ops(when concurrent put/patch performed with a etag header, server's etag is matched b4 updating. if the etag dont match, it rejects the update instead of silently overwriting the other person's work); issues: round trip of etag takes nearly as long as simply downloading the fresh data, 

- **cookie and set-cookie**: imp attributes: httpOnly(browsers keep the cookie out of js apis like document.cookie thus scripts running in browser not able to access cookie and its content), secure(ensures the cookie is only sent over encrypted HTTPS connections), sameSite(controls cross site cookie delivery; strict: cookie will be sent only if req originates from the same site/first party. generally used by financial services, crypto, lax: allow most cross-domain cookie-sharing if these originate from a top-level GET request <- is a navigation request using the HTTP GET method that changes the main URL displayed in the browser's address bar. attackers cannot silently trigger authenticated background requests or cross-site POST actions with lax cookie), none: allows browser to send cookies on cross-site requests(modern browsers reject SameSite=None cookies unless Secure is also set). use cases include embedded third party widgets or iframes, cross domain api that rely on cookie credentials(eg. job tracker wherein client communctd with vercel and render). however none brings the risk of csrf thus must be paired with anti csrf tokens; domain and path attributes together define the scope(which URLs the browser is allowed to send that cookie back to on future requests) of the cookie; domain: specifies which hosts(servers) can receive cookie. when domain is omitted, cookie is restricted strictly to the exact host that set it. when domain is specified, cookie becomes available to that domain + all of its subdomains. server cannot set a cookie for an unrelated external domain (e.g., example.com cannot set a cookie for google.com). a main domain cannot set a cookie specifically for a single subdomain though a subdomain can set a cookie for its parent domain; path: specifies which URL directory path must exist in the requested URL for the cookie to be sent. if a cookie has Path=/docs, /docs, /docs/, /docs getting-started, /docs/api/v1 matches. setting path=/ allows site-wide access of the cookie. when path omitted, it defaults to directory path that created cookie. both these reduce unnecessary traffic but dont secure the cookie and the cookie can be accessed from cross site unless httpOnly tags set;

- **content-length**: indicates the exact size of the message/payload body in bytes sent to the recipient; excludes headers size; if the body is compressed(via Content-Encoding: gzip or br), the length reflects the compressed byte size transmitted and not the og file; the length cannot be arbitrarily pre-defined—it is automatically calculated and set by whichever side is sending the HTTP message body; browsers block client side js from manually modifying the content length

- **accept**: primarily sent by client to sv to tell the server which data formats (MIME types) it can understand and prefers to receive in the response; if omitted, accepts any format; can set a weighted list -> Accept: text/html, application/xml;q=0.9, */*;q=0.8 (prefers HTML first, falls back to XML, and accepts anything else as a last resort)
 
- **user-agent**: identifies the client making request; standard structure is Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36 where Mozilla/5.0(historical token kept by virtually all modern browsers to ensure backward compatibility with older websites), Windows NT 10.0; Win64; x64(operating system and system architecture), AppleWebKit/537.36 (KHTML, like Gecko)(underlying rendering engine used to draw the webpage), Chrome/120.0.0.0 Safari/537.36(specific browser name and version number. safari reflects historical compatibility tag so sites built around Safari/WebKit rules still serve standard pages); used for automatically offering .dmg file to mac and .exe to windows, distinguish humans from crawlers, analytics

- **location**: are returned under 2 circumstances- for redirections(3xx) or to provide information about the location of a newly created resource(2xx)

- **origin**: identifies origin(protocol+host+port) of the request

| Header            | Purpose |
| :---              | :--- |
| **Content-Type**  | Format of the message body |
| **Accept**        | Response formats the client can accept |
| **Authorization** | Credentials for authentication |
| **Cache-Control** | Caching rules |
| **Cookie**        | Cookies sent by the client |
| **Set-Cookie**    | Instructs the client to store a cookie |
| **User-Agent**    | Identifies the client software |
| **Origin**        | Origin of a browser request; relevant to CORS |
| **Location**      | Resource location or redirect target, depending on status |

- caching in http - stores a res so that client can reuse it. eg. Cache-Control: max-age=3600(valid for 3600sec)

- HTTP is stateless — how do login sessions work? it uses: 
1) cookies - small piece of data that a server sends to your browser which saves it & sends back with every future req to that server thus actg as storage and delivery envelope on the client side; can use flags like httponly, secure; can hold session key,token,etc

2) sessions - record stored on sv that tracks user's active login state; created as a unique random id as soon as we login typically delivered in a cookie; on every click, client sends cookie to sv which looks up session id to verify; thus high security as sv can instantly revoke session; sessions data is stored in a separate sessions db and permanent personal preferences are mapped to a permanent user id

3) tokens - cryptographically signed string of data that contains the identity and permissions of a specific user; received by user upon login; acts as an id card which help make backend less expensive by making the sv only verify the token with each req instead of checking credentials in the db to authenticate the user; tradeoffs include: unlike session id, cant be confiscated once handed. if user changes pass from a diff device or admin bans the a/c, token is still valid until hits expiration time; thus short-lived tokens are used with short lifes OR
- Refresh tokens - modern tech; upon auth, sv gives access(short-lived) and refresh(long-lived) tokens; when access token expires, app sends refresh token to sv's token endpoint; sv checks it and hands new access token and thus user stays logged in without needing to login again; tradeoffs - in xss, can steal refresh token and maintain access for months, implementatn complext(token rotn, race conditn, token blacklisting thus adding overhead to db infra)

- jwt: token used to securely transmit information between two parties; typically consists of header, payload and signature(all 3 separated by dots); when a sv generates jwt, it signs it using a secret key. since jwt payloads are base64URL encoded, they can be decoded and read by anyone however changing the payload invalidates the original signature which upon verification by sv gets rejected; thus jwt is based on the concept of digital signature(cryptographic method that proves who sent a digital message or document and confirms the content hasn't been changed since it was signed); server creates signature using approaches like symmetric signing(same secret key used for signing and verifying), asymmetric signing(RSA, etc wherein private key signs the jwt and public key is used for verification purpose. use cases involve when multiple services need to verify tokens without having access to the signing secret); however digital signature alone isnt enough to fully trust jwt. valid sign only proves authenticity. other parameters like issuer(anyone who knows the secret key can also generate valid tokens), expiration, etc must be verified; since jwt isnt encrypted, must avoid confidential data. can use JWE (JSON Web Encryption) if confidentiality is a requirement; thus JWT is trustworthy because its digital signature makes tampering detectable

- https covered in cns

# DNS resolution process

- dns translates human readable domain names into ip addresses used to connect to servers thus acting like a phonebook of internet

- starts with client checking browser cache -> os checks its own dns cache and local host files -> send req to a recursive dns resolver(server that acts as a middleman between a user's device and the global Domain Name System (DNS) infrastructure); resolver checks its own cache -> resolver queries root nameserver. they read domain's extnsn(.com,etc) and direct resolver to appropriate registry -> resolver contact tld dns server which manages all domains with that xtnsn and points twd specific authoritative dns server(eg. godaddy) which stores actual ip addresses -> resolver returns ip 

# IP Addressing, subnetting and NAT

- IP address - logical address assigned to a network interface; it helps identify where packets should be delivered across networks;
ipv4 = 2^32 possible addresses, ipv6 = 2^128

• Class A: 0.0.0.0 to 127.255.255.255 (Network/Host: 8/24 bits)
• Class B: 128.0.0.0 to 191.255.255.255 (Network/Host: 16/16 bits)
• Class C: 192.0.0.0 to 223.255.255.255 (Network/Host: 24/8 bits)
• Class D: 224.0.0.0 to 239.255.255.255 (Reserved for multicasting)
• Class E: 240.0.0.0 to 255.255.255.255 (Reserved for experimental/research use)


• Class A Private: 10.0.0.0 to 10.255.255.255 (10.0.0.0/8)
• Class B Private: 172.16.0.0 to 172.31.255.255 (172.16.0.0/12)
• Class C Private: 192.168.0.0 to 192.168.255.255 (192.168.0.0/16)

- two device can have same ip considering they're on different n/w

• Static IP Address: A permanent address manually assigned to a device, commonly used for servers or network printers
• Dynamic IP Address: A temporary address automatically assigned by a network router or ISP that changes periodically

- IP address has two main parts — the network portion (which identifies the network) and the host portion (which identifies a specific device)

- subnetting - practice of dividing a large IP network into smaller, logical sub-networks (or subnets) to improve performance, enhance security, and use IP addresses more efficiently; subnetting "borrows" bits from the host portion and converts them into network bits to create smaller sub-networks; subnet mask (or CIDR notation like /24) acts as a guide to tell routers which part of the IP address is the network and which part belongs to the host; devices within the same subnet can talk to each other directly, while communication between different subnets requires a router

- CIDR (Classless Inter-Domain Routing) notation - compact way of writing an IP address and its associated subnet mask using a slash and a number (for example, 192.168.1.0/24)

- N/w address translation(NAT) - method used by a router or firewall to rewrite the IP addresses on data packets as they travel between a private local network and the public internet; working: device on pvt n/w sends req to load a web page -> router intercepts the data packets, swaps pvt ip with router's pub ip and stores this mapping in a nat table -> sv responds and packet arrives with router's pub ip which looks into nat table and matches the session to correct pvt ip and port and forwards to device; since ip/port was modified, checksum is also recalculated by router so device assured that packet not corrupted; conserves ipv4's scarce addresses; hides pvt ip thus enhancing pvc and security

# Load Balancer

- distributes incoming requests across multiple servers so that no single server becomes a bottleneck; improves scalablt, availablt, fault tolerance; common algo include round robin(best when sv have similar capacity and req have similar costs), weighted RR(useful when servers have different CPU, memory, or processing capacity); 

- periodically checks whether a server is healthy, often through a dedicated endpoint such as /health; help prevent a failed server from continuing to receive traffic

# CDN

- geographically distributed network of servers that delivers content(static and dynamic) to users from a location close to them; when user visits a site, cdn uses dns to automatically send the req to closest edge server(local proxy servers placed globally in Points of Presence (PoPs) that store cached copies of your content) instead of far origin server; if edge sv not have a copy(cache), fetches from origin sv, caches it and returns; eg. cloudflare, amazon cloudfront, akamai; limitations - cached content may be stale, personalized or sensitive responses need careful cache-control policies

- dynamic data include changes per user, time or action(eg. shopping cart, feed, dashboard)