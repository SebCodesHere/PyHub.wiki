# PyHub Commands

PyHub provides several utilities that can be accessed through the CLI menu.

Run PyHub with:

```
pyhub
```

Then choose the tool you want.

---

# Web Status Checker

Checks whether a website is reachable and returns its HTTP status code.

Example:

```
Enter website URL: google.com
```

Output example:

```
google.com is online! Status Code: 200
```

---

# Calculator

Evaluates mathematical expressions directly from the CLI.

Example:

```
Enter expression: 5*5+10
```

Output:

```
Result: 35
```

---

# Base64 Encoder / Decoder

Encodes text into Base64 or decodes Base64 back into plain text.

Example:

```
Encode or Decode? (e/d): e
Enter text: hello
```

Output:

```
Encoded: aGVsbG8=
```

---

# Speed Test

Measures your internet connection speed.

Displays:

• Ping
• Download speed
• Upload speed

Includes progress bars for ping, download, and upload so you can see the test progress live.

Example output:
```
Ping:      [█████████████████████████] ✓
Download:  [█████████████████████████] ✓
Upload:    [█████████████████████████] ✓

Ping: 12 ms
Download: 94.23 Mbps
Upload: 18.44 Mbps

---
```
# Local Port Scanner

Scans a host for open or closed ports.

Example:

```
Enter host/IP: 127.0.0.1
Enter port range: 20-100
```

Output:

```
[OPEN] Port 22 - SSH
[CLOSED] Port 23
```

---

# Temp File Nuker

Deletes temporary files from your system's temporary directory.

Example:

```
Cleaning temp files in: /tmp
Deleted files: 12
```

# Ping Tool

Checks latency to a host or IP.

Example:
```
Enter host/IP: google.com
Pinging google.com...
```
Output example:
```
Reply from 172.217.16.206: time=12ms
Reply from 172.217.16.206: time=11ms
Reply from 172.217.16.206: time=13ms
Reply from 172.217.16.206: time=12ms

Ping complete!
Average: 12 ms
```
# Random Number Generaor

Generates x many y long numbers

Example:
```
How many digits should the number have? 6
How many times to print? 3
```
Output example:
```
63819
82941
02749
```
