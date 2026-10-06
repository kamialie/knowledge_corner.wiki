Kerberos is a network authentication protocol that uses secret key cryptography
to provide authentication of credentials sent over the network.

Origin is the website that the client is visiting, while Cross Origin is an
address that the Origin asked client to request for some resources (backend,
images, etc). Client makes a preflight request to Cross Origin (OPTIONS on root
path, with origin field set to origin address), and Cross Origin have to
respond with Access-Control-Allow-Origin set to origin and Access-Control-Allow-Methods with a list of allowed methods.

Unicast IP - one server holds one IP address

Anycast IP - all servers hold the same IP address, client is routed to the
nearest one

https://ipaddressguide.com/cidr

Classless Inter-Domain Routing (CIDR) is IP range based on network masks.

# Networking

X.509 (SSL/TLS)

SNI (Server Name Indication) - solves the problem of loading multiple
certificates onto one web server to serve multiple websites. Requires client to
indicate the hostname of the target server in the initial SSL/TLS handshake -
server will find the correct certificate or return the default one.

# Contents

+ [Standards](#standards)
+ [VLAN](#vlan)
+ [Web](#web)
+ [Tools](#tools)
+ [Certification](#certification)
+ [Learning resources](#learning-resources)

# Standards

IEEE - professional association, which amoing other things created many standards for many technologies

+ 802 - LAN technologies
+ 802.3 - Ethernet
+ 802.11 - WiFi

## Cables

UTP cables:
+ straight through - connecting device to a switch (other end reverses logic for transmitting and receiving)
+ crossover - (old way) connecting switch to a switch or device to device

Auto-MDIX detects the cable type, and adapts if needed

Operation modes:
+ full duplex (send and receive at the same time)
+ half duplex (one at a time)

Thus, two types of fiber cabling - single and dual cores.

## Internet models

OSI stack:
+ [Application](https://www.techopedia.com/definition/6006/application-layer)
+ [Presentation](https://www.techopedia.com/definition/8955/presentation-layer)
+ [Session](https://osi-model.com/session-layer/)
+ [Transport](https://www.techopedia.com/definition/9760/transport-layer) - data
is divided into segments or datagrams
+ Network - adding source and destination addresses forms a packet
+ [Data link](https://www.juniper.net/documentation/software/jseries/junos93/jseries-config-guide-basic/data-link-layer-overview.html) - 
logical connection, MAC addresses, Ethernet protocol; frame
+ Physical

TCP/IP (original, RFC 1122):
+ Application
+ Transport
+ Internet (IP protocol)
+ Link

IP protocol is able to send a datagram (packet of data) between 2 network
nodes. However, it doesn't guarantee that:
+ any datagrams will reach the target
+ datagram reaches the target intact
+ pair og datagrams reach the target in the same order

The are covered by upper protocol(s). TCP uses datagrams and handshakes to
construct reliable communication channel to be able to transmit an receive
single characters. It guarantees that stream of data reaches its target, and
that it data is intact at destination.

UDP doesn't use handshakes, which makes it faster, but less reliable.

## IP addressing

IPv4 classes:
+ A - first bit always 1, 3 octets for hosts
+ B - first two bits always 11, 2 octets for hosts
+ C - first three bit always 100, 1 octets for hosts
+ D - special purpose
+ E - special purpose

CIDR (Classless Inter Domain Routing) - using masks to determine host and network parts

VLSM (Variable Length Subnet Mask)

Broadcast address - all host bits are set (last address); special case
255.255.255.255 when host doesn't know it's ip address yet; routers do not
forward broadcast, but they do forward multicast

Network address - all host bits are not set (first address)

RFC 1918 - private addresses
+ 10.0.0.0 /16
+ 172.16.0.0 /20
+ 192.168.0.0 /24

## TCP/UDP

TCP (RFC 793)

3-way handshake initialization:
+ port numbers
+ ISN (initial sequence number) - random for security purposes
+ window size - how many bytes, thus, segments can send before acknowledging

Window size can adapt to network performance - less dropped segments, bigger
window can be set for the next acknowledgement, and vice versa. Receiver could
also set window size to zero to indicate sender that it is overwhelmed,
effectively making a pause.

UDP (RFC 768)

5 tuple (unique info on connection)
+ local ip
+ local port
+ remote ip
+ remote port
+ protocol

## Ethernet

48 bits long MAC address:
+ first 24 - Organization Unique Identifier (OUI) is assigned by IEEE
+ second 24 - vendor assigned

`ffff.ffff.ffff.ffff` - broadcast address

There are many multicast addresses (look up)

Carrier Sense Multiple Access (CSMA)
+ Collision Avoidance (CSMA/CA) - try to determine when network is idle, then
send the packet
+ Collision Detection (CSMA/CD) - when collision is detected, device waits
random amount of time for another attempt

Bridge functions:
+ flooding
+ learning
+ forwarding
+ filtering
+ aging

Switch operation modes (determined by manufacturer):
+ store and forward - get the full frame, then forward
+ cut through - wait enough to get the destination address, then forward
immediately (no error checking performed)
+ fragment free - get and check first 64 bits, if not error, forward everything
immediately

[CAM table](https://networkengineering.stackexchange.com/questions/43736/why-is-the-cam-table-in-a-switch-called-cam-table-and-not-mac-table-even-though)

### VLAN

Layer 2 technology, but other layers communicate with it, like layer 3.
Typically one subnet per VLAN.

Each VLAN has an 12 bit ID (first and last one are reserved).

[VLAN tagging](http://www.firewall.cx/networking-topics/vlan-networks/219-vlan-tagging.html)
is used to split large network into smaller VLANs. Multiple switches are
connected to each other and use just a single physical connection (trunk link) to carry on
VLANs. Ethernet frame adds VLAN tag (id) to the frame to forward it to the
other switch, which strips it out when it gets it.

Native VLAN is simply a VLAN that doesn't add a VLAN tag on the trunk port on
sending end and the one that receives untagged frames on the receiving end.
That's why it is crucial to set the same VLAN as native on both ends.

CDP protocol is used by Cisco switches to learn info about each other (control
traffic). LLDP is vendor neutral protocol for control messages.

Routers also use trunk port to connect multiple VLANs through single
connection. Subinterfaces are used to map each VLAN and configer them
separately (subinterface acts like a normal interface).

## ACL

Access Control List - is a prioritized entry list that is used to permit or
deny traffic. Each entry is called ACE. Default implicit deny all entry at the
end. First matched rule determines the action.

Example of extended ACL:
```
10 permit tcp any any eq 443
20 permit tcp 10.0.0.0 0.0.0.255 any eq 80
30 deny tcp any any eq80
40 deny ip host 10.0.0.1 any
50 permit icmp any any
```

Rule `20` makes use of wildcard mast, which specifies which part of IP address
is irrelevant (can match anything).

Numbered ACLs:
+ 0-99 - IP standard ACL
+ 100 - 199 - IP extended ACL
+ 1300-1999 - IP standard ACL (extended)
+ 2000-2699 - IP extended ACL (extended)

## ARP

Address Resolution Protocol is used to acquire MAC addresses in a LAN. Sender
broadcasts the message that includes the information of which IP address to
match and where to send the respond.

+ Reverse ARP (RARP) - to find IP address matching to a known MAC addres
+ Gratiutous ARP (GARP) - a device informs LAN about IP change or just an IP on
bootup (also prevents IP conflicts)

## DHCP

On initial connection a device sends a broadcast with DCHP `DISCOVER` message
that is received by DHCP server (ports 67/68?). Server responds with `OFFER`
message containing IP address that it had reserved (client can get multiple
offers from multiple servers). Client then sends the `REQUEST` message (chooses
between multiple offers if necessary) and server finally officially allocates
the IP address and responds with `ACKNOWLEDGEMENT` message. This is an example
of dynamic allocation, while static allocation means DHCP server already had a
reserved entry for specific client.

IP address has a lease period (which is included in `OFFER` response), by the
end of which DHCP server will put the address back to available pool. Client
will attempt to renew the lease half way the period.

DHCP can also share extra info through options, like router (3) (default
gateway), DNS server (6), Domain name (15), TFTP server (150).

RFC 2131 - for details

DHCP relay is used when DHCP server is behind a router (broadcast message won't
reach it). In this case configure router's interface to direct DHCP messages
directly to DHCP server on another network segment.

## DNS

Translates human-friendly hostnames to IP addresses. Uses hierarchical naming
structure - `api.example.com` -> `example.com` -> `.com`. Records are read (and
queried) from right to left. RFCs:
+ [Concepts and facilities](https://datatracker.ietf.org/doc/html/rfc1034).
+ [Implementation and specifications](https://www.ietf.org/rfc/rfc1035.txt)

Client sends DNS lookup request to port udp/53. DNS entries are then cached on
client and have a TTL, after which records are discarded. Recursive query is when
non-authoritative DNS server asks next one in chain that takes over the process
and does what's necessary to get the entry and return it to DNS server that
requested the info.

Since domain names are read from right to left, reverse DNS lookup reverses the
IP address, which typically is read from left to right, e.g. `1.2.3.4`, becomes
`4.3.2.1.in-addr.arpa` - each IP section becomes a label, and allow DNS system
to handle it like a regular domain lookup. `.arpa` top level domain is used
specifically for reverse DNS lookups.

```shell
$ dig <domain>
# Remove dig version and global options from output (cleaner)
$ dig +nocmd <domain>
```

[BIND9](https://bind9.readthedocs.io/en/v9.20.20/) - open-source DNS server

`/etc/resolve.conf` contains the location of nameserver that tools like curl
will refer to.

[DNS speed test tool](https://dnsspeedtest.online/).

```shell
# Clear DNS cache
$ sudo systemd-resolve --flush-caches

# Trace system calls during domain lookup
$ strace -f -e trace=network dig +trace +additional +all google.com NS
```

### Domain

Fully Qualified Domain Name (FQDN) is the complete address of an internet host.
Doesn't include TCP/IP information, e.g. http, which would result in Uniform
Resource Locator (URL).

| Name	            | Example	            |
|:-----------------:|:----------------------|
| Root	            | `.`		            |
| Top Level Domain	| `.com.`               |
| Second Level Domain	| `.example.com.`	|
| Sub Domain	    | `.www.example.com.`	|
| FQDN	            | `api.www.example.com.`	|
| Protocol	        | http	|

Types of TLDs:
+ sponsored generic (gTLD) - specialized domains with a sponsor, which
  represents a community of interest (.com, .net, .org)
+ country code (ccTLD) - domain associated with a country or territory (.de,
  .uk), always 2 characters long
+ infrastructure - used for managing internet infra (.arpa)
+ generic restricted (grTLD) - like generic, but with strict rules (.edu for US
  educational institutions, .mil for US military)
+ specialized (sTLD) - domains associated with specific communities (.aero,
  .museum, .post). .test is used only for testing purposes.

+ [Introduction of new gTLD](https://newgtldprogram.icann.org/en).
+ [Public suffix list](https://publicsuffix.org/list/index.html)

Get information about how different domain levels are structured and
communicate with each other (visual representation at [dnszones.dev](https://dnszones.dev/):
```shell
# First line with "Received ... from ..." container resolver's address
$ dig +trace <domain>
```

`Hosted zone` is a container of records that defines how to route traffic to a
domain and its subdomains.
+ public - answers queries on the internet
+ private - available only within internal network

Registrar, e.g. GoDaddy, namecheap, Google Domains.

Registry - organization managing records for a top-level domain, verisign for
`.com` domains.

[DropCatch](https://www.dropcatch.com/) - domain drop catching.

Domain expiration process:
+ 30 day grace period, when owner can still renew it
+ 30 redemption period, when renewal is possible, but expensive
+ 5 day waiting period before being available to the public

EPP protocol is used between Regisrars and Registries to check and create
domain records.

Domain that hasn't been registered yet returns a NX-domain response. In this
case SOA record of the parent zone is returned, which also contains _negative
caching_ value - a suggestion from a nameserver for how long this response
should be remembered.

Domain transfer - changing Registrar or owner of the domain (Registrant).

### DNS Records

| Type	| Description	|
|:-----:|---------------|
| A		| maps a hostname to IPv4	|
| AAAA	| maps a hostname to IPv6	|
| CNAME	| short for canonical name, alias, maps a hostname to another hostname - A or AAAA record; does not work for root (apex) domain |
| NS	| name servers (IP address) that can respond to DNS queries of hosted zone	|
| C (CNAME, Alias) | another name that points to the A record (thus, same IP) |
| TXT   | originally designed to hold human-readable notes, but now is also used by machines, e.g. a special note can be added to prove domain ownership for tools like 1password   |
| SRV   | facilitates service discovery, points to hostnames and ports of servers providing a specific service |
| PTR   | used for reverse DNS lookups, thus, contains IP addresses that match with domains |
| MX    | short for Mail Exchange, special record that points to mail servers, record are hostname, so resolver would need to request A record for that. This record type also has a priority field, lowest number is highest priority, and will be tried first by the client. Must point to A/AAAA records. If no explicit MX record exists, then A record will be attempted (implicit MX). To protect email traffic there are currently 3 protocols: SPF, DKIM, DMARC.  |
| SOA   | Start of Authority, mandatory, initiates DNS zone with critical information - primary nameserver, administrator contact, etc. NS record should also repeat the value of primary webserver  |

All record types require TTL, except `CNAME`.

```shell
# Append a dot in ambiguous cases, e.g. mx (for Mexico) could be interpreted as
# asking for email records.
$ dig <domain>
# Get nameservers that are responsible for this zone
$ dig <domain> NS
# Get TXT records
$ dig <domain> TXT

# Reverse DNS lookup - find what domain is associated with given IP
$ dig -x <ip>
```

_Glue_ record is a "special" A/AAAA record that specifies IP address for a
nameserver domain name. Glue records specify nameserver locations in the
current zone, but can also be used to do that for child zone(s). Using `@`
symbol instead of domain name in the first column will result in specified IP
address to be return for the apex domain.
```shell
# One way to discover glue records. Pass SOA record of a parent zone. Glue
# record will show in Additional section. @ instructs dig to query specific
# server.
$ dig @<authorative_nameserver> <domain> +additional
```

Zone file is basically a configuration file of a nameserver.

### DNS infrastructure

Authoritative name server will pretend it knows everything about particular entry
and will not ask other servers for info, if there is no answer, while
non-authoritative will.

[Root servers](https://root-servers.org/) (13) are authoritative for root
namespace and have info about DNS servers responsible for top domains (like
.com, .org, etc). The actual physical number of server is more than 13 -
anycast allows multiple physical servers to share same IP address. Same IP
address is assigned to servers in different physical location as well. BGP
protocol routes the request to the nearest one.

_Recursive resolver_ is responsible for asking other servers for information.
PC, laptops, phone are most often configured to use ISPs resolver. Resolver
settings are located at `/etc/resolv.conf`. Previously queried data is also
stored locally as cache to avoid repeated external queries for same requests.
Public recursive resolvers:
+ 8.8.8.8 (Google)
+ 1.1.1.1 (Cloudflare)
+ 9.9.9.9 (quad9)

```shell
# Instruct dig to run query against specific resolver
$ dig @8.8.8.8 google.com
```

Each resolver is preconfigured with 13 IPv4 and 13 IPv6 addresses of root
namespace servers (root hints).

_Nameserver_ holds records of domains and corresponding IP addresses. These
records are located in _zone file_, which follows a specific format. `@` symbol
represent zone's root (apex) domain. First argument of a SOA record specifies
the name of the primary nameserver in the zone; second argument is a email
address as a point of contact - first dot replaces the `@` sign.
```
$TTL 300    ; Default time to live for every record in the zone
@       IN  SOA ns1.example.com. admin.example.com. (
                1           ; Serial number, which increments with each change in the zone file
                604800      ; Refresh rate - how often secondary nameservers will check for updates
                86400       ; Retry interval - how long to wait if refresh request failed
                2419200     ; Expire - when to discard data, if there was no successful refresh
                604800 )    ; Negative Cache TTL - how long to cache non-existent domain or other negative responses
@       IN      NS  ns1.example.com
ns1     IN      A   127.0.0.1 ; Glue record, loopback if nameserver is running on the same machine
@       IN      A   192.1.0.1 ; IP for the root domain
www     CNAME   A   example.com
mail    IN  A   192.0.1.2
```

Every domain should have at least 2 nameservers for redundancy, and each must
maintain exact copy of DNS records. Among multiple nameservers one is designated
as primary, SOA (Start of Authority) record.
```shell
$ dig <domain> SOA
```

Unlike recursive resolver, nameserver is configured not to respond to recursive
requests (resolve entire query) - this is a safety measure that protects
nameserver from overloading.

Record updates are sent to primary nameserver and then further distributed via
replication mechanism, _zone transfer_. Some organizations, like Cloudflare
and Amazon use proprietary mechanisms. Traditional replication mechanisms:
+ AXFR - all data is copied over to secondary server
+ IXFR - secondary server(s) actively check primary server for updates via
  zone's serial number (if number is higher, subsequent request is made). This
  is a pull model.

GeoDNS is a technology that helps to analyze the origin of DNS request and
route to the most appropriate server. Uses DNS protocol's extension, EDNS,
which contains clients subnet information.

```shell
# See how operates DNS resolver
# Check PTR record
dig -x 1.1.1.1
# If unclear, check nameservers
dig -x 1.1.1.1 NS
```

### DNS protocol

DNS was designed to use UDP with 512-byte limit to meet IPv4 576-byte
requirement (every host must be able to handle packets of this size) to avoid
fragmentation. DNS query can fall back to TCP in various cases though:
+ DoT (DNS over TLS), port 653
+ DoH (DNS over HTTPS), port 443
+ in case packet is bigger than UDP packet limit, and client did not let server
  know; it can handle bigger packet through EDNS
+ Zone transfers (replicating data from primary to secondary nameservers)

A _Message_ (defined in RFC1035 section 4.1) has section for both request and
response. Can be transported via UDP, TCP or HTTP - structure stays the same.

RCOD field values:
+ 0 - no error
+ 1 - format error
+ 2 - server error
+ 3 - domain doesn't exist
+ 4 - not implemented (e.g. different query type)

Extended DNS (EDNS) is backwards compatible extension to the standard protocol,
allowing client/server go beyond 512 packet size limit, and not fall back to
TCP; total size is negotiable, up to 4096. It uses the _Additional_ section of
standard DNS packet and repurposes some of the initial fields. dig's
`ADDITIONAL: 1` statement in the header indicates EDNS support. EDNS enables
DNSSEC, client subnet information for CDN optimizations.

DNS Security Extensions is a mechanism to ensure authenticity and integrity of
the DNS data by adding cryptographic signatures to existing records. DoT and
DoH is about encrypting DNS traffic between client and resolver (traffic
between resolver and nameservers may still be unecrypted).

## Routing and traffic forwarding

Routing Information Protocol (RIP); RIPv1 for classful IPs, RIPv2 for classless

Longest Prefix Match (LPM) - in case when two subnets (thus, routes) fit the
address router chooses the most specific (longest subnet mask)

Administrative Distance (AD) - any source of routing information (static, OSPF,
RIP, etc) has its AD value, which acts as priority value (lower the value,
higher the priority); highest priority value goes to routing table

Dynamic routing protocols:
+ distance vector (BGP, EIGRP, RIP) - collect info on routes and hops nearby,
get distance (how far) and vector (which direction)
+ link state (OSPF, IS-IS) - collect info about all routes and hops, build a
full map of a network, maintain a database of a full network

Passive interface does not send updates on a particular interface. Best practice
is to set it as default on all interfaces and turn off on desired interfaces.

Authentication can be added through the use of keychains, which will be used to
validate incoming updates.

Split horizon - propogate the received route everywhere, except the interface it
was received from.

Convergence - recalculating paths when there is a change in the network

## NAT

Dynamic NAT - NAT device has a pool of available IPs and assignes one
dynamicaly, when there is a connection coming from inside network (configured
beforehand as ACL list).

Port Address Translation (PAT) rewrites port numbers layer-4 header.

With simple NAT translation all ports of the original host are exposed to the
outside world. When defining translation with port (PAT) only specified port
is translated.

Port overloading (masquerading, many-to-one NAT) - each connection opened by
inside device get unique port number, thus, many hosts can share one public
IP.

`$whois` is a standardized protocol that provides information about domains:
+ registrar
+ registration dates
+ expiration dates
+ contact details

`$whois` is gradually being replaced by `$rdap` (Registration Data Access
Protocol), which provides more structured responses - JSON format with
standardized response codes, which is built on HTTP.
```shell
$ whois google.com
$ curl https://rdap.verisign.com/com/v1/domain/google.com
```

## NTP

Network Time Protocol (UDP/123)

NTP servers are organized into layers (stratums): stratum 0 is specializes
hardware (atomic clocks), stratum 1 is the first level of NTP servers, stratum
2 is the next and so on. Closer to 0 more accurate the time is.

There are freely available NTP servers on the internet (pool.ntp.org).

## Syslog

Severity levels:
0. Emergency - system unusable
1. Alert - action must be taken immediately
2. Critical - critical conditions
3. Error - error conditions
4. Warning - warning conditions
5. Notice - normal but significant conditions
6. Informational - informational messages
7. Debug - debug-level messages


## SNMP

Simple Network Management Protocol

2 management option (can use mixture of both):
+ regular polling of all devices by management server (UDP/161)
+ SNMP traps - devices themselves send worth reporting event (UDP/162)

Management Information Base (MIB) is a hierarchy of information that describes
the components of the device to manage. Can download one for specific device to
add it to SNMP server.

Object Identifier (OID) - is the end point of MIB, which represents particular
metric. Can be represented as a number, where each part represents the MIB
hierarchy.

[Community strings](https://www.sciencedirect.com/topics/computer-science/community-string)
- plain text used to identify group of devices, works pretty much like a
password - management server can access data on devices only with a correct
community string, which is supplied along with a SNMP request. "Private
community string generally allows read-write access on the target device.

SNMP versions:
+ v1 - original
+ v2c - adds 64-bit counters (was 32 in v1)
+ v3 - adds encryption and authentication

Best practices:
+ use v3
+ if have to use v2, change default community strings
+ lock down IP that accepts SNMP requests (that is management server)
+ disable write access

## STP

Spanning Tree Protocol operates at layer 2 (which doesn't have built-in loop
prevention) and strategically disables the connection that creates a loop.

Bridge Protocol Data Unit (BPDU)
+ configuration BPDU - is sent out by root switch to learn about all switches
around
+ [] - add later

In Spanning Tree topology one switch is designated as root. It sends out
configuration BPDUs (with bridge ID) and all switches are then able to start
making decision.  The closer to the root port is called root, other way -
designated. Disabled port based on STP is called blocked. Blocking is done only
on one end (higher bridge ID) and is based on the link's cost (based on speed).
Each link has it's cost, thus, the biggest total till root must be blocked.

Port come up process:
+ blocking (20s) - everything except BPDU, port is blocking state
+ Listening (15s) - processes incoming BPDUs to learn about network, port
becomes root, designated or back to blocking
+ Learning (15s) - learns MAC addresses and builds MAC address table
+ Forwarding - regular traffic can go through

Flavours:
+ Classic STP (802.1D)
+ Per-VLAN ST: PVST/PVST+ (Cisco)
+ Rapid ST: RSTP (802.1W)
+ Rapid Per-VLAN ST: RPVST+ (Cisco)
+ Multiple ST: MST (802.1S)

# Web

CORS (Cross-Origin Resource Sharing). Origin is defined by combination of a
scheme (protocol, e.g. http or https), host (domain, subdomain is also a
different domain) and port; if any part differs, that means that the origin is
different. To avoid cross origin attacks web browsers block different origin
requests by default, unless specific headers are provided by the server,
`Access-Control-Allow-Origin`, `Access-Control-Allow-Methods`,
`Access-Control-Allow-Headers`. [More info](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS).

# Security

## TLS

Asymmetric encryption involves 2 keys: public and private. Public key is used
to encrypt data, private one to decrypt it. Thus, share public key, but keep
private key secure.

Web communication flow::
1. Client accesses a server
2. Server sends a public key with signed certificate that confirms its identity
3. Client generates a key and encrypts it with server's public key
4. Server decrypts client's key with its own private key
5. Communication continues with client's key (symmetric encryption)

TLS certificate includes identity information that client can use to verify the
server. Usually, this is the _Subject_ field, which sets CN (Common Name).
Current best practice is to specify a Subject Alternative Name (SAN), where
multiple names can be specified, instead of CN, which only includes one. Thus,
SAN certificate can cover more than one domain.

Certificate Authority is used to validate certificates. It signs a certificate,
thus, proving its validity. Web certificates are sign by CA organizations like
Symantec, DigiCert, GlobalSign, etc. In order to obtain a signed certificate a
CSR (Certificate Signing Request) must be generated and sent to CA. Users
(e.g. browsers) can verify certificates using public keys of CA, as certificates
are signed by private pair (public/private CA certificate are usually referred
to as root certificates). Public keys of CAs are pre-installed on clients. When
deploying a private CA (for internal use in organization), public key should be
distributed among users, so they can verify certificates signed by this CA. A
server may also request a signed certificate from a user, which should be signed
by trusted CA, to verify its identity.

PKI (Public Key Infrastructure) is the infrastructure that includes clients,
servers, CAs, and the process around creating and using digital certificates.

+ Create TLS certificate and key
    ```shell
    # nodes arguments means the key will not be encrypted with a passphrase
    $ openssl req -nodes -new -x509 -keyout tls.key -out tls.crt -subj="/CN=example.cm"
    ```
+ Create _modern_ TLS certificate with SAN
    ```
    # cert.conf
    [req]
    distinguished_name = req_distinguished_name
    x509_extensions = v3_req
    prompt = no

    [req_distinguished_name]
    CN = myapp.example.com

    [v3_req]
    keyUsage = keyEncipherment, dataEncipherment
    extendedKeyUsage = serverAuth
    subjectAltName = @alt_names

    [alt_names]
    DNS.1 = myapp.example.com
    ```
    ```shell
    $ openssl req -nodes -newkey -x509 -days 365 -rsa:2048 -keyout tls.key -out tls.crt -config cert.config -extensions v3_req
    ```
+ Create CSR
    ```shell
    $ openssl req -new -key example.key -out example.csr -subj "/C=US.../CN=example.com"
    ```
+ Test certificate
    ```shell
    $ openssl s_client -connect <host> -servername <host> < /dev/null
    ```

# Tools

`ifconfig.co`, `ifconfig.me` return IP address of the calling host.

```shell
# List listening TCP and UDP ports; sudo if pid doesn't show
ss -tulp or lsof -i :<port>
```

## netstat

```shell
# List connections owned by processes, protocol used and connection status
$ netstat -ano

# List open (listening) ports
$ netstat -tulp

# Reference for ports used by services
$ cat /etc/services
```

## netcat

Swiss knife for anything TCP or UDP related!

```shell
# Simple HTTP server on port 8000
$ printf 'HTTP/1.1 200 OK\r\nContent-Type: text/plain\r\nContent-Length: 5\r\n\r\nHello' | nc -l 8000
```

## route

## traceroute

`-n` saves time by disabling nameserver address-to-name lookup

## curl

To imitate host value (proper DNS)  pass it as a header:
```shell
$ curl http://$IP:$PORT/<path> --header 'Host: <some_host>'
```

Test self-signed certificate without registered DNS record:
```shell
$ curl https://<custom_host>:$PORT/ --resolve <custom_host>:$PORT:$IP --insecure
```

Find out your public IP:
```shell
$ curl ifconfig.io
```

## openssl

Output certificate in human readable form:
```shell
$ openssl <certificate_type> -in <certificate_file> -text -noout
$ openssl x509 -in admin.crt -text -noout
```

PEM format contains raw certificates, starts with `-----BEGIN
CERTIFICATE-----`.

CSR (Certificate Signing Request) can be signed by CA or self-signed (to
create CA):

Create private key, CSR and certificate:
```shell
$ openssl genrsa -out ca.key 2048
# Create certificate signing request with metadata about the client requesting it
$ openssl req -new -key ca.key -out ca.csr -subj /CN=example.com

# Sign CSR (self-signed)
$ openssl x509 -req -in ca.csr -signkey ca.key -out ca.crt -days 360

# Sign other CSRs with CA
$ openssl x509 -req -in foo.csr -CA ca.crt  -CAkey ca.key -CAcreateserial -out foo.crt
```

Change certificate file format:
```shell
# Certificate (.cer) format is likely DER encoded
$ openssl x509 -in foo.cer -inform DER -outform PEM -out foo.pem
```

echo | openssl s_client -showcerts -servername gnupg.org -connect gnupg.org:443 2>/dev/null | openssl x509 -inform pem -noout -text

openssl s_client -showcerts -connect auth.docker.io:443 </dev/null 2>/dev/null \
  | awk '/BEGIN CERTIFICATE/,/END CERTIFICATE/' > ~/intercepting-ca.pem

## iptables

Command line tool to configure netfilter (kernel module), internal packet
filtering system.

_Chain_ is basically a group of rules. Pre-built ones are INPUT, OUTPUT,
FORWARD, which also imply the direction of travel of a packet by their names.

```shell
# List all rules
$ sudo iptables -L -v -n --line-numbers

# Add a rule
$ sudo iptables -A <chain> -d <cidr> -j DROP
$ sudo iptables -I INPUT -p tcp -s 10.0.0.1--dport 80 -j ACCEPT

# Update/specify default action
sudo iptables -P INPUT DROP

# Delete spefic rule by number
$ sudo iptables -D OUTPUT 2

# Flush rules
$ sudo iptables -F # all
$ sudo iptables -F OUTPUT # specific chain

# Persist rules across reboots
sudo iptables-save > /etc/sysconfig/iptables
```

Listen to tcp traffic and generate a summary with unique IPs:
```shell
# Capture traffic to a file
sudo tcpdump -n -i any -w traffic.pcap

# Extract destination IPs
tcpdump -nn -r traffic.pcap | awk '{print $5}' | cut -d. -f1-4 | sort | uniq -c
```

## ufw

Stands for Uncomplicated firewall. Provides a simple frontend interface
to iptables.

```shell
$ ufw status

# Allow all outgoing connections by default
$ ufw default allow outgoing
# Deny all incoming connections by default
$ ufw default deny incoming
# Deny all connections to specific port
$ ufw deny <port>

# Allow incoming connection to 22 to specific IP or IP range
$ ufw allow from <ip> to any port 22 proto tcp
# Allow range of ports
$ ufw allow <start>:<end>/tcp

# Rules defined above take effect only after they are enabled
$ ufw enable

# Delete a rule
$ ufw delete deny <port>
# Delete can also reference a line number returned by ufw status
$ ufw delete deny <line_number>
```

# Certification

+ [CompTIA Network+](https://www.comptia.org/certifications/network)

# Learning resources

+ [Introduction to networking](https://www.youtube.com/watch?v=cNwEVYkx2Kk&list=PLDQaRcbiSnqF5U8ffMgZzS7fq1rHUI3Q8)
+ [Networking series](https://www.practicalnetworking.net/series/)
