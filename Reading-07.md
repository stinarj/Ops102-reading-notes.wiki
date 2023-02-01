# Reading Assignment: Class 07
## Readings: SSH Protocol - Secure Remote Login and File Transfer <br><br>
**What is the Secure Shell (SSH) Protocol?**<br>
SSH is a way to securely login to to one computer from another remotely.  It has means for authentication and will protect communications security and the integrity of those communications with encryption.<br>

 **What are the typical uses of the SSH protocol?**<br>
Typically used for organizational networks the protocol allows secure access for end users and automatic processes.  THis includes file transfers, remote commands and the overall management of network infrastructure and system elements.<br> 

**How does the SSH protocol work?**<br> 
This protocol follows the client-server model.  A connection starts with the SSH client connecting to the SSH server.  The process is driven by the SSH client and uses public key cryptography to verify the servers identity.  Once the setup is complete the SSH protocol relies on symmetric encryption and hashtagging algorithms to create privacy and ensure data integrity between the two.<br>

**How is the data kept safe when transmitted between the SSH client and server?**<br>
After the connection between the client and the server is set up all data transferred between the two is encrypted.  Parameters for the encryption is negotiated during the set up phase, which includes agreement on an encryption algorithm.  These meet industry standards for strong encryption, like the Advanced Encryption Standard  (AES).  <br> 

**What is SFTP?**<br>
SSH File Transfer Protocol (SFTP) is a widely used secure file transfer protocol.  It is executed over SSH.<br>

## What is RDP? And how to use it<br><br>
**What is Windows Remote Desktop Connection?**<br>
Windows Remote Desktop (RDP) connection allows the user to connect to a windows device locally or over the internet and use the software installed on that device and access its files.<br> 

**What is RDP?**<br>
RDP stands for remote desktop protocol.<br>

**What is the RDP port number?**<br>
3389

### *Things I want to know more about*
- Public key cryptography
- Symmetric encryption
- Hashing algorithms
- Security precautions for allowing remote desktop connections over the internet

### Sources
 1. [SSH Protocol - Secure Remote Login and File Transfer](https://www.ssh.com/academy/ssh/protocol)
 2.  [What is RDP? And how to use it](https://www.comparitech.com/net-admin/what-is-rdp/)