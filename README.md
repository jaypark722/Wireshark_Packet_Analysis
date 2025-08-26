# Network Forensics and Packet Analysis Report

---

### **Overview**

This report details the findings from a series of network traffic analyses. The `pcap` files used for this analysis were obtained from the "The-Network-Forensics-Challenge" GitHub repository by ZachC.

---

### **Analysis of `set2.pcap`**

**Objective:** Extract pictures and files from the traffic.

**Methodology:**
1.  The `pcap` file was loaded into Wireshark. An initial inspection of the `Info` column revealed `TCP` and `FTP-DATA` packets, indicating the use of the File Transfer Protocol (FTP).
2.  A display filter was applied (`ftp or ftp-data`) to isolate the relevant traffic. Packets with the `FTP Data: ... (STOR ...)` signature were identified, confirming file uploads were taking place.
3.  The Wireshark feature `File > Export Objects > FTP...` was used to extract the embedded files.

**Findings:**
* The capture file contained multiple FTP file transfers.
* The `STOR` command was used to upload files to the server.
* The following images were successfully extracted:
    * `x66oyPJx.jpg`
    * `xcfgNGy3.jpg`
    * `b5j6898D.jpg`
* The extracted files were validated as readable JPEG images.

**Conclusion:**
The files were successfully identified and extracted from the FTP data stream. The analysis confirms that FTP, a cleartext protocol, is highly susceptible to data extraction and is not suitable for transferring confidential files.

---

### **Analysis of `set3.pcap`**

**Objective:** Reconstruct a media file from the traffic.

**Methodology:**
1.  The `pcap` file was loaded into Wireshark. An initial check for common media protocols like HTTP or FTP was performed and found to be unsuccessful.
2.  A long TCP stream was identified and followed using `Follow > TCP Stream`.
3.  The raw data from the TCP stream was exported to a file named `video.mov`.
4.  The `hexdump` command was used in the terminal to inspect the file's header (magic number). The command `hexdump -C video.mov | head -n 1` revealed the signature `ftypqt`.
5.  Based on this signature, the file was correctly identified as a QuickTime (`.mov`) file.
6.  The file was then opened with VLC media player to attempt playback.

**Findings:**
* The `hexdump` command definitively identified the file type as QuickTime (`.mov`).
* VLC media player was unable to play the file, returning the error `moov atom not found`.
* The `moov` atom contains critical metadata for video playback and is typically located at the end of the file. Its absence indicates that the network capture was incomplete and did not capture the entire video stream.

**Conclusion:**
The file type was correctly identified as a `.mov` file. However, it was not possible to fully reconstruct the file due to the incomplete network capture. This highlights the importance of file completeness for successful data reconstruction and playback.

---

### **Analysis of `set4.pcap`**

**Objective:** Find and verify plaintext credentials.

**Methodology:**
1.  The `pcap` file was loaded into Wireshark.
2.  An initial inspection revealed traffic on both TCP port 80 (HTTP, unencrypted) and TCP port 443 (HTTPS, encrypted).
3.  A display filter of `tcp.port == 80` was used to isolate the unencrypted HTTP traffic.
4.  A packet containing an `HTTP/1.1 401 Authorization Required` response was found. The corresponding `GET` request was then located and its TCP stream was followed.
5.  Within the stream, an `Authorization: Basic` header was found, followed by a Base64-encoded string.
6.  The Base64 string was extracted and decoded using the command `echo -n 'YnJvZGdlcnM6VGhleVBsYXllZFdpdGhHcmVhdENoYXJhY3Rlcg==' | base64 -d` in the terminal.

**Findings:**
* The plaintext credentials were found to be: `brodgers:TheyPlayedWithGreatCharacter`.
* These credentials were sent in the `Authorization` header of an unencrypted HTTP `GET` request.
* The credentials were not encrypted but simply Base64-encoded, which is a trivial form of obfuscation and does not provide security.

**Conclusion:**
The analysis successfully demonstrated how credentials sent over an unencrypted protocol like HTTP are vulnerable to interception and can be easily decoded and verified by an attacker. This underscores the critical importance of using HTTPS for all web traffic that involves sensitive data.

---

### **Analysis of `set5.pcap`**

**Objective:** Find and verify plaintext credentials in a larger PCAP file.

**Methodology:**
1.  The `pcap` file was loaded into Wireshark. Due to its large size, a targeted display filter was used.
2.  The filter `http.request.method == POST` was applied to find potential form submissions.
3.  A packet was identified with the URI `...user_id=...&auth_token=...`, which suggested the presence of authentication credentials.
4.  The `auth_token` value was extracted: `VIlWSp1Wqb1GVLooyUmICxHeFCbuN8rCXzegL2flYuUNNF6gy1lPHI%2FQ%3D%3D`.
5.  The URL-encoded string was decoded using the `sed` command, resulting in `VIlWSp1Wqb1GVLooyUmICxHeFCbuN8rCXzegL2flYuUNNF6gy1lPHI/Q==`.
6.  An attempt was made to decode the resulting Base64 string using the `base64 -d` command.

**Findings:**
* The Base64 string was found to contain invalid input, indicating that the token is not a simple Base64-encoded plaintext password.
* The token is likely an encrypted or hashed session token used for API authentication rather than a user's password.

**Conclusion:**
While the credentials' location was correctly identified, it was concluded that the `auth_token` is a session token and is not a plaintext password. The inability to decode it highlights the difference between simple obfuscation (Base64) and true encryption. This is an example of an application using a more secure authentication method, as the captured token cannot be used to directly reveal a user's password.