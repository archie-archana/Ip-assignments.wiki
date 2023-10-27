## TASK 1 : Socket program for the communication between single client and single sever without in any encryption(one way)## 

`server.py

import socket

# Create a socket object
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define the server address and port
server_address = ('127.0.0.1', 12343)

# Bind the socket to the server address and port
server_socket.bind(server_address)

# Listen for incoming connections (max 1 connection in this example)
server_socket.listen(1)

print("Server is waiting for a connection...")

# Accept a client connection
client_socket, client_address = server_socket.accept()

print("Client connected from:", client_address)

# Receive data from the client and display it
while True:
    data = client_socket.recv(1024)
    if not data:
        break
    print("Received from client:", data.decode('utf-8'))

# Close the client and server sockets
client_socket.close()
server_socket.close()`