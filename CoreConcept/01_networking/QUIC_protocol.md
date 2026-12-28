# QUIC

QUIC is a secure transport layer network protocol, originally designed by Google and standardised by the IETF in 2021 (RFC 9000). It makes web traffic faster and more secure.

> **Name:** Google first expanded it as "Quick UDP Internet Connections". In the official standard, QUIC is just a name, not an acronym.

- **Base Protocol:** Runs on top of UDP instead of TCP.
- **Fast Setup:** Combines connection and encryption handshakes into a single step to reduce delay.
- **Better Streams:** Handles multiple data streams independently, so a lost packet on one stream does not slow down the others.
- **Modern Use:** Powers the modern HTTP/3 web standard.
