
# 📁 File Fusion

### Peer-to-Peer Group Based File Sharing System (BitTorrent Inspired)

File Fusion is a **Peer-to-Peer (P2P) file sharing system** inspired by the BitTorrent protocol.
It allows users to **share, upload, and download files within groups** using a distributed architecture where peers exchange file pieces directly.

The system uses a **Tracker–Client architecture**, where the tracker maintains metadata about file availability and peer information.

---

# 🚀 Features

* 👤 User account creation and login
* 👥 Group-based file sharing
* 📤 Upload files to a group
* 📥 Download files from multiple peers
* 🔄 Parallel piece downloading
* 🔐 File integrity verification using **SHA1**
* 📂 List available files in groups
* 📊 Track download status
* ❌ Stop sharing files
* 🔁 Automatic re-sharing of previously shared files on login

---

# 🏗 System Architecture

The system consists of two main components:

### 1️⃣ Tracker

* Maintains metadata about:

  * Users
  * Groups
  * Files shared by users
* Provides peer information to clients for downloading files.

### 2️⃣ Clients (Peers)

* Share files with other peers
* Download files from multiple peers simultaneously
* Communicate with the tracker for metadata and coordination.

---

# ⚙️ Requirements

### Software Requirements

* **G++ Compiler**

Install using:

```bash
sudo apt-get install g++
```

* **OpenSSL Library**

Install using:

```bash
sudo apt-get install openssl
```

### Platform

* Linux (Ubuntu recommended)

---

# 📦 Installation

Clone the repository and build the project:

```bash
cd client
make

cd ../tracker
make

cd ..
```

---

# ▶️ Running the System

## 1️⃣ Start the Tracker

```bash
cd tracker
./tracker <TRACKER_INFO_FILE> <TRACKER_NUMBER>
```

Example:

```bash
./tracker tracker_info.txt 1
```

### Tracker Info File Example

```
127.0.0.1
5000
127.0.0.1
6000
```

To stop the tracker:

```
quit
```

---

# 👤 Running the Client

```bash
cd client
./client <IP:PORT> <TRACKER_INFO_FILE>
```

Example:

```bash
./client 127.0.0.1:18000 tracker_info.txt
```

---

# 💻 Client Commands

### User Management

Create account

```
create_user <user_id> <password>
```

Login

```
login <user_id> <password>
```

Logout

```
logout
```

---

### Group Management

Create group

```
create_group <group_id>
```

Join group

```
join_group <group_id>
```

Leave group

```
leave_group <group_id>
```

List groups

```
list_groups
```

List pending join requests

```
list_requests <group_id>
```

Accept join request (Admin)

```
accept_request <group_id> <user_id>
```

---

### File Sharing

Upload file

```
upload_file <file_path> <group_id>
```

List files in group

```
list_files <group_id>
```

Download file

```
download_file <group_id> <file_name> <destination_path>
```

Stop sharing a file

```
stop_share <group_id> <file_name>
```

Show downloads

```
show_downloads
```

---

# 🔄 How the System Works

1. User registers and logs in using the client.
2. Tracker maintains information about users and shared files.
3. Users create or join groups for file sharing.
4. When a user uploads a file:

   * File metadata
   * SHA1 hash
   * Piece-wise hash
     are stored by the tracker.
5. When another user downloads a file:

   * Tracker returns the list of peers who have the file.
   * Client downloads different pieces from different peers simultaneously.
6. File integrity is verified using **SHA1 hashing**.
7. Downloaded files automatically become **available for sharing** with other peers.

---

# 📥 Piece Selection Algorithm

The system uses a **Random Piece Selection Algorithm**:

* Random piece is selected
* Random peer with that piece is chosen
* File pieces are downloaded in parallel

This improves download efficiency and load balancing.

---

# ⚠️ Assumptions

* Only **one tracker** is implemented and must always be online.
* Users can log in from different IP addresses.
* Upload/download history is **not persistent across sessions**.
* SHA1 integrity checking may not work perfectly for **binary files**.
* File paths must be **absolute paths**.

---

# 🎯 Learning Outcomes

This project demonstrates:

* Peer-to-peer network architecture
* Distributed file sharing systems
* Socket programming in C++
* Concurrent file transfer
* File integrity verification
* Tracker-based metadata management

