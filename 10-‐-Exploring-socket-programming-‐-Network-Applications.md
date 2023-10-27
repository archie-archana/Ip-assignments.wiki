## TASK 1 : Socket program for the communication between single chttps://github.com/archie-archana/Ip-assignments/wiki/_newlient and single sever without in any encryption(one way)## 

server.py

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

server_socket.close()

`client.py
import socket

# Create a socket object
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Define the server address and port to connect to
server_address = ('127.0.0.1', 12343)

# Connect to the server
client_socket.connect(server_address)

# Get user input for the message
while True:
  message = input("Enter your message: ")
  # Send the user-entered message to the server
  client_socket.send(message.encode('utf-8'))
  if message == 'exit':
     break
# Close the client socket
client_socket.close()`


Output:

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/d3adb08a-4106-40b0-ab7c-d0d9778fa13c)

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/6b165767-209a-495b-8f4d-8948c6039520)


![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/6ba3c393-c4d0-484a-a9bc-dc471b3cc1b1)




#  Socket program to implement to way communication between the client and sever with encryption

### client1

import socket
import threading
import rsa
# Define the server host and port

HOST = '10.0.2.15'  
# Change this to the server's address

PORT = 12345

def receive_messages(client_socket):

    while True:

        try:
            message = client_socket.recv(1024)
            with open("private.pem", "rb") as f:
                private_key = rsa.PrivateKey.load_pkcs1(f.read())
            plain_text = rsa.decrypt(message, private_key)
            if plain_text =='exit':
                break
            print("\n")
            print(f"Received: {plain_text.decode()}")
        except ConnectionResetError:
            print("Disconnected from the server.")
            break

# Create a socket for the client
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Connect to the server
client_socket.connect((HOST, PORT))

# Start a thread to receive and display messages

receive_thread = threading.Thread(target=receive_messages, args=(client_socket,))

receive_thread.start()

# Send messages to the server
while True:
    with open("public.pem", "rb") as f:
        public_key = rsa.PublicKey.load_pkcs1(f.read())
    message = input("Enter the message to send : ")
    msg = message
    if message == 'exit':
        break
    else:
        message = rsa.encrypt(message.encode(),public_key)
        client_socket.send(message)
   

### Server
import socket
import threading
import rsa

# generating the public key and the private key

public_key, private_key = rsa.newkeys(1024)

with open("public.pem", "wb") as f:
    f.write(public_key.save_pkcs1("PEM"))

with open("private.pem", "wb") as f:
    f.write(private_key.save_pkcs1("PEM"))

# Define the server host and port
HOST = '0.0.0.0'  # Use '0.0.0.0' to accept connections from any IP address
PORT = 12345

# Create a socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to the host and port
server_socket.bind((HOST, PORT))

# Listen for incoming connections
server_socket.listen(2)  # Allow up to 2 clients to connect

# List to hold client connections
client_connections = []

def handle_client(client_socket):
    while True:
        try:
            message = client_socket.recv(1024)
            with open("private.pem", "rb") as f:
                private_key = rsa.PrivateKey.load_pkcs1(f.read())
            plain_text = rsa.decrypt(message, private_key)
            plain_text = plain_text.decode('utf-8')
            if plain_text=='exit':
                    break
            if not message:
                break

            # Broadcast the message to all connected clients
            for connection in client_connections:
                if connection != client_socket:
                    with open("public.pem", "rb") as f:
                        public_key = rsa.PublicKey.load_pkcs1(f.read())
                    plain_text = rsa.encrypt(plain_text.encode(),public_key)
                    connection.send(plain_text)
        except ConnectionResetError:
            break

    # Remove the disconnected client from the list
    client_connections.remove(client_socket)
    client_socket.close()

while True:
    print("Server is listening for incoming connections...")
    client_socket, client_address = server_socket.accept()
    print(f"Accepted connection from {client_address}")
    client_connections.append(client_socket)

    # Create a new thread to handle the client
    client_thread = threading.Thread(target=handle_client, args=(client_socket,))
    client_thread.start()

### client 2

import socket
import threading
import rsa
# Define the server host and port
HOST = '10.0.2.15'  # Change this to the server's address
PORT = 12345

def receive_messages(client_socket):
    while True:

        try:
            message = client_socket.recv(1024)
            with open("private.pem", "rb") as f:
                private_key = rsa.PrivateKey.load_pkcs1(f.read())
            plain_text = rsa.decrypt(message, private_key)
            if plain_text =='exit':
                break
            print("\n")
            print(f"Received: {plain_text.decode()}")
        except ConnectionResetError:
            print("Disconnected from the server.")
            break

# Create a socket for the client
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Connect to the server
client_socket.connect((HOST, PORT))

# Start a thread to receive and display messages
receive_thread = threading.Thread(target=receive_messages, args=(client_socket,))
receive_thread.start()

# Send messages to the server
while True:
    with open("public.pem", "rb") as f:
        public_key = rsa.PublicKey.load_pkcs1(f.read())
    message = input("Enter the message to send : ")
    msg = message
    if message == 'exit':
        break
    else:
        message = rsa.encrypt(message.encode(),public_key)
        client_socket.send(message)
   

### Output

### Server

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/8c622ba8-c998-48f0-ba15-97636e3d5ae6)

### Client1

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/4f6d730e-a751-45ea-9ec0-dbedb1057467)


### Client2

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/8fba4ed6-2d08-4d6d-9413-753108df30dd)


![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/8b3335bb-32ef-47b4-91dd-cf91fb7797b2)


![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/bcd5f0a5-ecf8-4d0f-9c12-07862ed84829)


CIA Triad

Confidentiality makes sure that only authorized personnel are given access or permission to modify data

  -  As the server accepts only limited number of connection and client will connect only to given ip address known sever.no one can tamper the meassage as the server only displays the message and doesnt alter it. 

Integrity helps maintain the trustworthiness of data by having it in the correct state and immune to any improper modifications

             -  We are encrypting the data using RSA algorithm.The original length of packet was 128(in my screenshot) after encrypting the data length was 256 bytes. All messages are encrypted by client and decrypted and printed by server.

Availability means that the authorized users should be able to access data whenever required
       
Ports :

![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/03efae73-83cb-49b4-a4f7-e62ec03bf1fb)

Promiscuous
![image](https://github.com/archie-archana/Ip-assignments/assets/140914702/4d1daf51-36b3-44d1-91a8-3cddeb721680)

By analyzing the captured file, first few packets shows TCP handshake and connection establishment between clients and server.
and next packets where the data packets encrypted using RSA of each size 256 bytes.and last packets denotes closing of connection the TCP RST packet denotes that it will neither receive nor accept more data.
