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

• Download speed
• Upload speed
• Ping

Example output:

```
Download: 94.23 Mbps
Upload: 18.44 Mbps
Ping: 12 ms
```

---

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

Only files the user has permission to remove will be deleted.
