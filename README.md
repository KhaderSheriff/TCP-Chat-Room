# TCP Chat Room

A real-time multithreaded chat application developed using Python socket programming and TCP protocol. The application follows a client-server architecture, enabling multiple users to communicate concurrently with support for admin-based moderation features such as user kick and ban operations.

## Features

* Real-time client-server communication
* Concurrent multi-client handling using threading
* TCP socket-based networking
* Admin authentication system
* User moderation commands (`/kick`, `/ban`)
* Broadcast messaging functionality

## Tech Stack

* Python
* Socket Programming
* Threading
* TCP/IP Networking

## Project Structure

```text id="ev7p7r"
TCP-Chat-Room/
│
├── server.py
├── client.py
├── banned.txt
└── README.md
```

## Getting Started

### Clone the Repository

```bash id="sp2dk9"
git clone https://github.com/your-username/TCP-Chat-Room.git
cd TCP-Chat-Room
```

### Run the Server

```bash id="ztzg6y"
python server.py
```

### Run the Client

```bash id="nvihvs"
python client.py
```

Run multiple client instances to test real-time communication between users.

## Admin Credentials

```text id="n0mew0"
Username: admin
Password: adminuser
```

## Admin Commands

```text id="dts2n8"
/kick <username>
/ban <username>
```

## Learning Outcomes

* Understanding TCP socket communication
* Implementing multithreaded applications
* Managing concurrent client connections
* Building real-time networking applications
* Handling command-based server operations

## Future Enhancements

* GUI-based chat interface
* End-to-end encryption
* Private messaging system
* Persistent chat history using databases
* File transfer support

## Author

Khader Sheriff
