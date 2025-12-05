# go-chat-assignment
assignment 4 
 Overview

This project implements a real-time chat system using Go RPC + Goroutines + Channels + Mutex.
Each client:
Joins the server and receives a unique ID.
Gets notified when a new user joins.
Sends messages that are broadcast to all other clients (no self-echo).
Receives messages in real-time using streaming RPC calls.

 Features
✔ Real-time broadcasting
✔ No message history — fully event-driven
✔ Mutex-protected shared client map
✔ One goroutine per client for receiving
✔ Channels used for message delivery

code: 
https://drive.google.com/file/d/1DTqiti0alRN3hPQFgLZz6dhrT0h9_EAi/view?usp=sharing
