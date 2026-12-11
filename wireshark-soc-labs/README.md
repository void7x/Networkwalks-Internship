# Wireshark Network Traffic Analysis Labs

A set of six guided network traffic investigations completed during my NetworkWalks cybersecurity internship. The labs covered packet inspection and stream reconstruction across TCP, HTTP, FTP, SIP, and RTP.

## What I tried to do

I worked through six guided investigations to read packet captures, follow network conversations, and identify traffic that needed security review.

## What went wrong

The captures included HTTP form data visible in plaintext and repeated FTP authentication attempts. These findings needed to be understood from the packet flow and related traffic, not from a single packet in isolation.

## What I did

- Inspected packets and protocol fields in Wireshark.
- Used display filters to narrow down traffic.
- Reconstructed network streams.
- Reviewed TCP, HTTP, FTP, SIP, and RTP traffic.
- Recorded the investigation findings and assessment results.

## What I found

The six lab scores were:

| Investigation | Score |
|---|---:|
| Identify the Attacker's IP | 90/100 |
| Follow TCP Stream | 80/100 |
| Follow TCP Stream - Part 2 | 100/100 |
| HTTP Plain-Text Credential Exposure | 100/100 |
| FTP Brute-Force Detection | 100/100 |
| VoIP Call Replay and Analysis | 90/100 |
| **Total** | **560/600 (93.3%)** |

The work included identifying plaintext HTTP form data and repeated FTP authentication attempts.

## What I would do next

I would repeat the same investigation steps on new packet captures from an authorised lab. I would keep the filters, packet evidence, and written findings together for each case.

## Tools and protocols

Wireshark, TCP, HTTP, FTP, SIP, RTP.

## Scope

These were guided training labs. They were not production incident-response cases and did not involve testing a live organisation's network.
