# 🔓 SSL Strip

A **Python 3** network interception utility that strips HTTPS from HTTP responses—downgrading eligible connections to plain HTTP so traffic can be inspected during authorized MitM testing.

## ⚙️ How It Works

1. **📡 ARP Spoofing:** Redirects the target's traffic through your machine so you sit in the path.

2. **📥 NFQUEUE Interception:** Captures HTTP responses via `NFQUEUE`.

3. **✂️ Link & Header Downgrade:** Rewrites `https://` links to `http://` and removes `Strict-Transport-Security` (HSTS) headers.

4. **🌐 Plaintext Requests:** Prompts the target browser to request HTTP instead of HTTPS.

5. **🕵️ Traffic Visibility:** Allows your packet sniffer to observe the resulting traffic.

## 🛠️ Requirements

* **🐍 Python:** Python 3

* **🐧 Operating System:** Linux with `iptables` and `NFQUEUE` support

* **🔐 Permissions:** Root / `sudo` privileges

* **📦 Dependencies:** Install required packages from `requirements.txt`

```
pip install -r requirements.txt

```

## 🔧 Setup

Enable IP forwarding:

```
echo 1 > /proc/sys/net/ipv4/ip_forward

```

Configure `iptables` rules:

```
iptables -I FORWARD -j NFQUEUE --queue-num 0
iptables -t nat -A PREROUTING -p tcp --dport 80 -j REDIRECT --to-port 8080

```

ARP spoof the target (using your ARP spoof utility):

```
sudo python3 arp_spoof.py -t <target_ip> -g <gateway_ip>

```

## 🚀 Usage

Run SSL Strip with `sudo`:

```
sudo python3 ssl_strip.py

```

| Flag | Option | Description | 
| ----- | ----- | ----- | 
| 🔢 `-q` | `--queue` | `NFQUEUE` number to bind to (default: `0`) | 

## 🧹 Cleanup

Flush `iptables` rules when finished:

```
iptables --flush
iptables -t nat --flush

```

## 📝 Notes

* ⚠️ **Root Required:** Must be executed with `sudo` / root privileges.

* 🖥️ **Linux Only:** Relies on Linux `iptables` and `NFQUEUE`.

* 🛡️ **HSTS Preloading Limits:** Does not bypass domains on HSTS preload lists (such as Google or Facebook); most effective on legacy or misconfigured targets.

* 🔒 **Authorized Testing Only:** Use strictly in lab environments or on networks where you have explicit written permission.