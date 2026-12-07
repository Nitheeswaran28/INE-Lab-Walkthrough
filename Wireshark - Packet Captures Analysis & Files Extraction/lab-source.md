# Lab source notes

Condensed from the pasted solution.

- Open `HTTP - Basic Authentication.pcap` from the Kali Desktop's `PCAPs` folder.
- Inspect frame 4 for timestamp, addressing, protocol, length, and ports. Use the `http` display filter.
- Follow the TCP stream for frame 83 to inspect the unencrypted HTTP request, response headers, and HTML.
- In **File → Export Objects → HTTP**, save the object listed for frame 43 to the Desktop. The supplied solution reports that the file was extracted successfully.
