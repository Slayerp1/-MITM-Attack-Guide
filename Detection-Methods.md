# 🔍 Detection Methods

Comprehensive guide to detecting Man-in-the-Middle attacks using various techniques and tools.

---

## Table of Contents
- [Network-Based Detection](#network-based-detection)
- [Host-Based Detection](#host-based-detection)
- [Application-Level Detection](#application-level-detection)
- [Automated Detection Tools](#automated-detection-tools)
- [Detection Indicators Summary](#detection-indicators-summary)

---

## Network-Based Detection

### Wireshark Detection

#### ARP Spoofing Detection
```
# Filter for duplicate IP mappings
arp.duplicate-address-detected

# Gratuitous ARP packets
arp.isgratuitous

# Multiple MACs for same IP
arp.opcode == 2 && arp.src.proto_ipv4 == GATEWAY_IP

# High ARP traffic volume
arp && frame.time_relative < 1

# Specific suspicious MAC
eth.src == SUSPICIOUS_MAC
```

#### DNS Spoofing Detection
```
# Multiple responses for same query
dns.flags.response == 1 && dns.id == QUERY_ID

# Responses from unexpected source
dns.flags.response == 1 && !(ip.src == 8.8.8.8)

# Low TTL values
dns.resp.ttl < 60

# Responses without requests
dns.flags.response == 1 && !dns.qry.name
```

#### SSL Stripping Detection
```
# HTTPS downgrade to HTTP
(tls.handshake.type == 1) && (http.request)

# HTTP on typically HTTPS sites
http.host == "login.bank.com"

# Certificate errors
ssl.alert_message

# Redirects from HTTPS to HTTP
http.response.code == 301 && http.location contains "http:"
```

### tcpdump Detection

#### ARP Monitoring
```bash
# Capture ARP traffic
sudo tcpdump -i eth0 arp -n

# Watch for gratuitous ARP
sudo tcpdump -i eth0 'arp[6:2] == 2 and arp[18:4] == arp[38:4]'

# Detect ARP storms
sudo tcpdump -i eth0 arp -c 100 | wc -l
```

#### DNS Monitoring
```bash
# Monitor DNS traffic
sudo tcpdump -i eth0 port 53 -n

# Detect multiple responses
sudo tcpdump -i eth0 'port 53' -vv | grep response

# Check for unusual DNS servers
sudo tcpdump -i eth0 'src port 53 and not src host 8.8.8.8'
```

#### SSL/TLS Monitoring
```bash
# Capture HTTPS traffic
sudo tcpdump -i eth0 'tcp port 443' -w https.pcap

# Detect SSL alerts
sudo tcpdump -i eth0 'tcp port 443' -X | grep -i alert

# Monitor certificate exchanges
sudo tcpdump -i eth0 'tcp port 443 and (tcp[((tcp[12:1] & 0xf0) >> 2):1] = 0x16)'
```

### tshark Analysis

#### Automated Detection
```bash
# Find ARP anomalies
tshark -r capture.pcap -Y "arp.duplicate-address-detected" -T fields -e frame.number -e eth.src -e arp.src.proto_ipv4

# Detect DNS spoofing
tshark -r capture.pcap -Y "dns.flags.response == 1" -T fields -e ip.src -e dns.qry.name -e dns.a | sort | uniq -c | awk '$1 > 1'

# Find SSL stripping
tshark -r capture.pcap -Y "http.request.method == POST && http.request.uri contains login"

# Certificate analysis
tshark -r capture.pcap -Y "ssl.handshake.type == 11" -T fields -e x509sat.uTF8String
```

---

## Host-Based Detection

### ARP Cache Monitoring

#### Linux
```bash
# Monitor ARP cache changes
watch -n 1 arp -n

# Automated detection script
#!/bin/bash
while true; do
    current=$(arp -n | sort)
    if [ -f /tmp/arp_previous ]; then
        diff=$(diff /tmp/arp_previous <(echo "$current"))
        if [ ! -z "$diff" ]; then
            echo "[$(date)] ARP cache changed:"
            echo "$diff"
            echo "$diff" | mail -s "ARP Alert" admin@example.com
        fi
    fi
    echo "$current" > /tmp/arp_previous
    sleep 5
done
```

#### Windows
```powershell
# Monitor ARP cache
arp -a

# PowerShell monitoring
$previousArp = @{}
while ($true) {
    $currentArp = @{}
    arp -a | ForEach-Object {
        if ($_ -match '(\d+\.\d+\.\d+\.\d+)\s+([0-9a-f-]+)') {
            $currentArp[$matches[1]] = $matches[2]
        }
    }
    
    foreach ($ip in $currentArp.Keys) {
        if ($previousArp.ContainsKey($ip) -and $previousArp[$ip] -ne $currentArp[$ip]) {
            Write-Host "ARP CHANGE: $ip changed from $($previousArp[$ip]) to $($currentArp[$ip])"
        }
    }
    
    $previousArp = $currentArp.Clone()
    Start-Sleep -Seconds 5
}
```

### DNS Cache Analysis

#### Linux
```bash
# View DNS cache (systemd-resolved)
sudo systemd-resolve --statistics

# Flush and monitor
sudo systemd-resolve --flush-caches
watch -n 1 'sudo systemd-resolve --statistics | grep "Cache"'
```

#### Windows
```powershell
# View DNS cache
ipconfig /displaydns

# Clear DNS cache
ipconfig /flushdns

# Monitor DNS cache
Get-DnsClientCache | Format-Table
```

### SSL/TLS Certificate Validation

#### Check Certificate
```bash
# Verify certificate chain
openssl s_client -connect example.com:443 -showcerts

# Check certificate fingerprint
echo | openssl s_client -connect example.com:443 2>/dev/null | \
    openssl x509 -fingerprint -noout

# Compare with known good fingerprint
EXPECTED="AA:BB:CC:DD..."
CURRENT=$(echo | openssl s_client -connect example.com:443 2>/dev/null | \
          openssl x509 -fingerprint -noout | cut -d'=' -f2)

if [ "$EXPECTED" != "$CURRENT" ]; then
    echo "WARNING: Certificate mismatch!"
fi
```

#### Python Certificate Checker
```python
#!/usr/bin/env python3
import ssl
import socket
import hashlib
from urllib.parse import urlparse

def get_cert_fingerprint(hostname, port=443):
    """Get SSL certificate fingerprint"""
    context = ssl.create_default_context()
    with socket.create_connection((hostname, port)) as sock:
        with context.wrap_socket(sock, server_hostname=hostname) as ssock:
            der_cert = ssock.getpeercert(True)
            fingerprint = hashlib.sha256(der_cert).hexdigest()
            return ':'.join(fingerprint[i:i+2] for i in range(0, len(fingerprint), 2))

def verify_certificate(url, expected_fingerprint):
    """Verify certificate against known fingerprint"""
    hostname = urlparse(url).netloc
    current_fp = get_cert_fingerprint(hostname)
    
    if current_fp.lower() == expected_fingerprint.lower():
        print(f"✓ Certificate verified for {hostname}")
        return True
    else:
        print(f"✗ Certificate mismatch for {hostname}!")
        print(f"Expected: {expected_fingerprint}")
        print(f"Current:  {current_fp}")
        return False

# Usage
expected = "AA:BB:CC:DD:EE:FF..."
verify_certificate("https://example.com", expected)
```

---

## Application-Level Detection

### Browser-Based Detection

#### JavaScript Detection
```javascript
// Detect mixed content
if (location.protocol === 'https:' && 
    document.querySelectorAll('[src^="http:"]').length > 0) {
    console.warn('Mixed content detected - possible MITM');
}

// Check for certificate errors
window.addEventListener('securitypolicyviolation', (e) => {
    console.error('Security policy violation:', e);
    // Alert user or send to monitoring
});

// Verify HTTPS
if (window.location.protocol !== 'https:') {
    console.warn('Insecure connection - expected HTTPS');
}

// Certificate pinning (with Service Worker)
self.addEventListener('fetch', event => {
    if (event.request.url.startsWith('https://')) {
        // Verify certificate here
    }
});
```

#### Browser Extension Detection
```javascript
// Chrome Extension - detect ARP spoofing indicators
chrome.webRequest.onHeadersReceived.addListener(
    function(details) {
        const headers = details.responseHeaders;
        
        // Check for missing security headers
        const hasHSTS = headers.some(h => 
            h.name.toLowerCase() === 'strict-transport-security'
        );
        
        if (!hasHSTS && details.url.includes('https://')) {
            console.warn('Missing HSTS header - possible MITM');
        }
    },
    {urls: ["<all_urls>"]},
    ["responseHeaders"]
);
```

### Application Monitoring

#### Web Server Logs
```bash
# Monitor for suspicious patterns
tail -f /var/log/nginx/access.log | grep -E "(HTTP/1.0|unusual-agent)"

# Detect downgrade attempts
grep "301\|302" /var/log/nginx/access.log | grep -v "https://"

# Check for certificate errors
grep "SSL_ERROR" /var/log/nginx/error.log
```

#### Custom Application Detection
```python
# Flask application with MITM detection
from flask import Flask, request, abort
import hashlib

app = Flask(__name__)

KNOWN_FINGERPRINTS = {
    'cdn.example.com': 'AA:BB:CC:DD...',
    'api.example.com': 'EE:FF:00:11...'
}

@app.before_request
def check_security():
    # Force HTTPS
    if not request.is_secure:
        return abort(403, "HTTPS required")
    
    # Check for suspicious headers
    if 'X-Forwarded-Proto' in request.headers:
        if request.headers['X-Forwarded-Proto'] != 'https':
            app.logger.warning(f"Suspicious X-Forwarded-Proto from {request.remote_addr}")
    
    # Verify client certificate (if using mutual TLS)
    if not request.environ.get('SSL_CLIENT_VERIFY') == 'SUCCESS':
        app.logger.warning(f"Certificate verification failed from {request.remote_addr}")
```

---

## Automated Detection Tools

### 1. arpwatch
```bash
# Install
sudo apt install arpwatch

# Start service
sudo systemctl start arpwatch
sudo systemctl enable arpwatch

# View log
sudo tail -f /var/log/syslog | grep arpwatch

# Configuration
sudo nano /etc/arpwatch/arpwatch.conf
```

### 2. XArp (Windows)
```
Download: https://www.chrismc.de/
Features:
- Real-time ARP monitoring
- MAC address database
- Alert on changes
- Active/passive detection modes
```

### 3. ArpON (ARP handler inspection)
```bash
# Install
sudo apt install arpon

# Run in daemon mode
sudo arpon -d -i eth0

# Static ARP mode (SARPI)
sudo arpon -d -i eth0 -S

# Dynamic ARP inspection (DARPI)
sudo arpon -d -i eth0 -D
```

### 4. Snort IDS Rules
```bash
# /etc/snort/rules/mitm.rules

# Detect ARP spoofing
alert arp any any -> any any (msg:"ARP spoofing detected"; \
    detection_filter:track by_src, count 5, seconds 60; \
    sid:1000001;)

# Detect gratuitous ARP
alert arp any any -> any any (msg:"Gratuitous ARP detected"; \
    arp_opcode:is-at; sameip; sid:1000002;)

# Detect DNS spoofing
alert udp any 53 -> $HOME_NET any (msg:"Multiple DNS responses"; \
    content:"|81 80|"; offset:2; depth:2; \
    detection_filter:track by_dst, count 2, seconds 1; \
    sid:1000003;)
```

### 5. Zeek (Bro) Scripts
```zeek
# detect-mitm.zeek

@load base/frameworks/notice

export {
    redef enum Notice::Type += {
        ARP_Spoof_Detected,
        DNS_Spoof_Detected,
        SSL_Strip_Detected
    };
}

# Detect ARP spoofing
event arp_reply(mac_src: string, mac_dst: string, SPA: addr, SHA: string, TPA: addr, THA: string)
{
    if (Site::is_local_addr(SPA))
    {
        # Check for duplicate IP with different MAC
        if (sha_seen[SPA] && SHA != sha_seen[SPA])
        {
            NOTICE([$note=ARP_Spoof_Detected,
                    $msg=fmt("ARP spoofing: IP %s seen with multiple MACs", SPA),
                    $identifier=cat(SPA)]);
        }
        sha_seen[SPA] = SHA;
    }
}

# Detect DNS anomalies
event dns_A_reply(c: connection, msg: dns_msg, ans: dns_answer, a: addr)
{
    local query = msg$query;
    if (query in dns_responses)
    {
        if (a != dns_responses[query])
        {
            NOTICE([$note=DNS_Spoof_Detected,
                    $msg=fmt("DNS spoofing for %s: got %s, expected %s", 
                            query, a, dns_responses[query]),
                    $conn=c]);
        }
    }
    dns_responses[query] = a;
}
```

### 6. Custom Python Detector
```python
#!/usr/bin/env python3
# mitm_detector.py - Comprehensive MITM detection

from scapy.all import *
import time
from collections import defaultdict

class MITMDetector:
    def __init__(self, interface):
        self.interface = interface
        self.arp_cache = {}
        self.dns_cache = defaultdict(set)
        self.alerts = []
        
    def detect_arp_spoof(self, pkt):
        """Detect ARP spoofing"""
        if ARP in pkt and pkt[ARP].op == 2:  # is-at
            ip = pkt[ARP].psrc
            mac = pkt[ARP].hwsrc
            
            # Check for duplicate IP with different MAC
            if ip in self.arp_cache:
                if self.arp_cache[ip] != mac:
                    alert = f"[ARP SPOOF] IP {ip} changed from {self.arp_cache[ip]} to {mac}"
                    print(alert)
                    self.alerts.append(('ARP', alert, time.time()))
            
            self.arp_cache[ip] = mac
    
    def detect_dns_spoof(self, pkt):
        """Detect DNS spoofing"""
        if DNS in pkt and pkt[DNS].qr == 1:  # Response
            qname = pkt[DNS].qd.qname.decode()
            
            if pkt[DNS].an:
                for i in range(pkt[DNS].ancount):
                    if pkt[DNS].an[i].type == 1:  # A record
                        rdata = pkt[DNS].an[i].rdata
                        
                        # Check for multiple IPs for same domain
                        if qname in self.dns_cache:
                            if rdata not in self.dns_cache[qname]:
                                alert = f"[DNS SPOOF] {qname} resolved to multiple IPs: {self.dns_cache[qname]} and {rdata}"
                                print(alert)
                                self.alerts.append(('DNS', alert, time.time()))
                        
                        self.dns_cache[qname].add(rdata)
    
    def detect_ssl_strip(self, pkt):
        """Detect SSL stripping"""
        if TCP in pkt and pkt[TCP].dport in [80, 443]:
            if Raw in pkt:
                payload = pkt[Raw].load
                
                # Check for credentials over HTTP
                if pkt[TCP].dport == 80:
                    keywords = [b'password', b'passwd', b'login', b'email']
                    if any(kw in payload.lower() for kw in keywords):
                        alert = f"[SSL STRIP] Credentials sent over HTTP from {pkt[IP].src}"
                        print(alert)
                        self.alerts.append(('SSL', alert, time.time()))
    
    def packet_handler(self, pkt):
        """Main packet handler"""
        try:
            self.detect_arp_spoof(pkt)
            self.detect_dns_spoof(pkt)
            self.detect_ssl_strip(pkt)
        except Exception as e:
            pass
    
    def start(self):
        """Start detection"""
        print(f"[*] Starting MITM detection on {self.interface}")
        print("[*] Press Ctrl+C to stop\n")
        
        sniff(iface=self.interface, prn=self.packet_handler, store=0)
    
    def get_alerts(self):
        """Return all alerts"""
        return self.alerts

# Usage
if __name__ == "__main__":
    detector = MITMDetector("eth0")
    try:
        detector.start()
    except KeyboardInterrupt:
        print("\n[*] Stopping detection")
        alerts = detector.get_alerts()
        print(f"\n[*] Total alerts: {len(alerts)}")
```

---

## Detection Indicators Summary

### Critical Indicators (High Confidence)

#### ARP Spoofing
- ✓ **Multiple MACs for gateway IP**
- ✓ **High volume gratuitous ARP (>10/min)**
- ✓ **ARP cache changing frequently**
- ✓ **Duplicate IP-to-MAC mappings**

#### DNS Spoofing
- ✓ **Multiple A records from different sources**
- ✓ **DNS responses from local network**
- ✓ **TTL < 30 seconds**
- ✓ **Unsolicited DNS responses**

#### SSL Stripping
- ✓ **HTTPS → HTTP downgrade**
- ✓ **Missing HSTS headers**
- ✓ **Certificate warnings**
- ✓ **Credentials over HTTP**

### Moderate Indicators (Medium Confidence)

- ⚠ Increased ARP traffic volume
- ⚠ DNS queries from unexpected sources
- ⚠ Mixed content warnings
- ⚠ Unusual network latency
- ⚠ Certificate CN mismatches

### Low Indicators (Further Investigation Needed)

- ◆ Single ARP cache change
- ◆ DNS resolution discrepancies
- ◆ HTTP redirects
- ◆ Performance degradation
- ◆ Packet loss

---

## Automated Alerting

### Email Alerts
```bash
#!/bin/bash
# send_alert.sh

RECIPIENT="security@example.com"
SUBJECT="MITM Attack Detected"
BODY="$1"

echo "$BODY" | mail -s "$SUBJECT" "$RECIPIENT"
```

### Slack Webhook
```python
import requests
import json

def send_slack_alert(message):
    webhook_url = "https://hooks.slack.com/services/YOUR/WEBHOOK/URL"
    
    payload = {
        "text": f":warning: MITM Alert: {message}",
        "username": "Security Bot",
        "icon_emoji": ":lock:"
    }
    
    requests.post(webhook_url, data=json.dumps(payload))
```

### Syslog Integration
```python
import syslog

def log_alert(alert_type, message):
    syslog.syslog(syslog.LOG_ALERT, f"MITM-{alert_type}: {message}")
```

---

[← Back to Tools](./Tools-Frameworks.md) | [Next: Defense & Mitigation →](./Defense-Mitigation.md)
