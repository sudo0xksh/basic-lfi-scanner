# 📂 Basic LFI Scanner

Basic LFI Scanner is a Python-based CLI tool that tests a single URL parameter
for Local File Inclusion (LFI) vulnerabilities using common payloads.

It is designed for learning purposes and helps demonstrate how LFI issues
can be detected by observing server responses.

---

## Overview

Local File Inclusion vulnerabilities allow attackers to read sensitive files
from the server by manipulating file path parameters.

This tool sends multiple LFI payloads to a specified parameter
and checks the response for known indicators of file inclusion.

---

## Features

- Tests a single parameter for LFI vulnerabilities
- Uses common Linux and Windows file inclusion payloads
- Establishes a baseline response for comparison
- Detects classic LFI indicators such as `/etc/passwd` and `win.ini`
- Logs confirmed findings to a report file
- Simple and beginner-friendly workflow

---

## How It Works

The scanner first sends a normal request to establish a baseline response length.

For each LFI payload:
- The payload is injected into the specified parameter
- A request is sent to the target URL
- The response is checked for known file content patterns

If sensitive file content is detected, a possible LFI vulnerability is reported
and saved to a report file.

---

## Usage

Run the scanner exactly like this  
python lfi_scanner.py -u <url> -p <parameter>

Example  
python lfi_scanner.py -u https://example.com/page.php -p file

The scanner will test multiple payloads automatically and print results live.

---

## Output

The tool prints:
- Baseline response length
- Payload currently being tested
- Detection messages if LFI is found

Confirmed findings are saved to `lfi_report.txt`.

---

## Requirements

- Python 3.x
- requests library

Install dependencies if needed  
pip install requests

---

## Notes

- This tool checks only for basic LFI patterns
- Payloads are intentionally simple and noisy
- False positives are possible
- Intended strictly for learning and authorized testing

---

## Final Thoughts

Understanding LFI starts with understanding how applications handle file paths.
This tool helps build that understanding step by step.
