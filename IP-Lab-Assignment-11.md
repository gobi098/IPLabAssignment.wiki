

## 1.Normal Chat without Encryption using Python code
### server.py
import time

import socket

print("\nWelcome to Chat Room\n")

print("Initialising....\n")

time.sleep(1)

s = socket.socket()

host = socket.gethostname()

ip = socket.gethostbyname(host)

port = 1209

s.bind((host, port))

print(host, "(", ip, ")\n")

name = input("Enter your name: ")

s.listen(1)

print("\nWaiting for incoming connections...\n")

conn, addr = s.accept()

print("Received connection from", addr[0], "(", addr[1], ")\n")

conn.send(name.encode())

s_name = conn.recv(1024).decode()

print(s_name, "has connected to the chat room\nEnter [e] to exit chat room\n")

while True:
  
message = input("Me: ")

if message == "[e]":

message = "Left chat room!"

conn.send(message.encode())

print("\n")

break

conn.send(message.encode())

message = conn.recv(1024).decode()

print(s_name, ":", message)

#Close the connection when the chat is exited

conn.close()

s.close()

***


### client.py
import time

import socket

print("\nWelcome to Chat Room\n")

print("Initialising....\n")

time.sleep(1)

s = socket.socket()

shost = socket.gethostname()

ip = socket.gethostbyname(shost)

print(shost, "(", ip, ")\n")

host = input("Enter server address: ")

name = input("\nEnter your name: ")

port = 1209

print("\nTrying to connect to", host, "(", port, ")\n")

time.sleep(1)

try:

s.connect((host, port))

except socket.error as e:

print(str(e))

s.exit()

print("Connected...\n")

s.send(name.encode())

s_name = s.recv(1024).decode()

print(s_name, "has joined the chat room\nEnter [e] to exit chat room\n")

while True:
    
message = s.recv(1024).decode()

print(s_name, ":", message)
    
message = input("Me: ")

s.send(message.encode())
    
if message == "[e]":

print("\n")

break

#Close the socket when the chat is exited

s.close()


***


## Screenshot Reference:

### Server Side
![Screenshot 2023-10-24 075456](https://github.com/gobi098/IPLabAssignment/assets/43345588/95f786e1-986a-4691-af5d-9ca34941cc76)

### Client Side
![Screenshot 2023-10-24 075509](https://github.com/gobi098/IPLabAssignment/assets/43345588/d9d76358-4d48-4c10-9c01-aa33b5cfda4c)


***


## Capture the Wireshark Packet

### Server To Client

![Screenshot 2023-10-24 085110](https://github.com/gobi098/IPLabAssignment/assets/43345588/c3e40abf-8527-4884-8f9d-d422fd10d84f)

### Client To Server

![image](https://github.com/gobi098/IPLabAssignment/assets/43345588/b222b565-54b3-49e2-9f49-39e0d334ffc1)


***

## Now We are going to implement communication Between Client 1 and Client 2 using 1 server  with RSA Encryption.

## server.py

import socket

import threading

import rsa

#generating the public key and the private key

public_key, private_key = rsa.newkeys(1024)

with open("public.pem", "wb") as f:

f.write(public_key.save_pkcs1("PEM"))

with open("private.pem", "wb") as f:

f.write(private_key.save_pkcs1("PEM"))

#Define the server host and port

HOST = '0.0.0.0'  # Use '0.0.0.0' to accept connections from any IP address

PORT = 12345

#Create a socket

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

#Bind the socket to the host and port

server_socket.bind((HOST, PORT))

#Listen for incoming connections

server_socket.listen(2)  # Allow up to 2 clients to connect


#List to hold client connections

client_connections = []

def handle_client(client_socket):

while True:

try:

message = client_socket.recv(1024)

with open("private.pem", "rb") as f:

private_key = rsa.PrivateKey.load_pkcs1(f.read())

plain_text = rsa.decrypt(message, private_key)

plain_text = plain_text.decode()

if plain_text=="exit":                                                                                                                                                                               

break                                                                                                                                                                                        

if not message:                                                                                                                                                                                      

break                                                                                                                                                                                            
                                                                                                                                                                                                                 #Broadcast the message to all connected clients                                                                                                                                                     

for connection in client_connections:                                                                                                                                                                

if connection != client_socket:                                                                                                                                                                  
                    
with open("public.pem", "rb") as f:                                                                                                                                                          
                        
public_key = rsa.PublicKey.load_pkcs1(f.read())                                                                                                                                          
                    
plain_text = rsa.encrypt(plain_text.encode(),public_key)                                                                                                                                     
                    
connection.send(plain_text)                                                                                                                                                                  
        
except ConnectionResetError:                                                                                                                                                                             
            
break                                                                                                                                                                                                
                                                                                                                                                                                                                     
#Remove the disconnected client from the list                                                                                                                                                               
    
client_connections.remove(client_socket)
    
client_socket.close()

while True:
    
print("Server is listening for incoming connections...")
    
client_socket, client_address = server_socket.accept()
    
print(f"Accepted connection from {client_address}")
    
client_connections.append(client_socket)
    
#Create a new thread to handle the client
    
client_thread = threading.Thread(target=handle_client, args=(client_socket,))
    
client_thread.start()

## client1.py

#client 1

import socket

import threading

import rsa

#Define the server host and port

HOST = '10.0.2.5'  # Change this to the server's address

PORT = 12345

def receive_messages(client_socket):
    
while True:
        
try:
            
message = client_socket.recv(1024)
            
with open("private.pem", "rb") as f:
                
private_key = rsa.PrivateKey.load_pkcs1(f.read())
            
plain_text = rsa.decrypt(message, private_key)
            
print("\n")
            
print(f"Received: {plain_text.decode()}")
        
except ConnectionResetError:
            
print("Disconnected from the server.")
            
break

#Create a socket for the client

client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

#Connect to the server

client_socket.connect((HOST, PORT))

#Start a thread to receive and display messages

receive_thread = threading.Thread(target=receive_messages, args=(client_socket,))

receive_thread.start()

#Send messages to the server
while True:
    
with open("public.pem", "rb") as f:
        
public_key = rsa.PublicKey.load_pkcs1(f.read())
    
message = input("Enter the message to send : ")
    
msg = message
    
if message == 'exit':
        
break
    
else:
        
message = rsa.encrypt(message.encode(),public_key)
        
print("Encrypted Message:", message)
        
client_socket.send(message)

## client2.py
#client 2

import socket

import threading

import rsa
#Define the server host and port

HOST = '10.0.2.5'  # Change this to the server's address

PORT = 12345

def receive_messages(client_socket):
    
while True:

try:
            
message = client_socket.recv(1024)
            
with open("private.pem", "rb") as f:
                
private_key = rsa.PrivateKey.load_pkcs1(f.read())
            
plain_text = rsa.decrypt(message, private_key)
            
print("\n")
            
print(f"Received: {plain_text.decode()}")
        
except ConnectionResetError:
            
print("Disconnected from the server.")
            
break

#Create a socket for the client

client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

#Connect to the server

client_socket.connect((HOST, PORT))

#Start a thread to receive and display messages

receive_thread = threading.Thread(target=receive_messages, args=(client_socket,))

receive_thread.start()

#Send messages to the server
while True:
   
with open("public.pem", "rb") as f:
        
public_key = rsa.PublicKey.load_pkcs1(f.read())
    
message = input("Enter the message to send : ")
    
msg = message
    
if message == 'exit':
        
break
    
else:
        
message = rsa.encrypt(message.encode(),public_key)
        
print("Encrypted Message:", message)
        
client_socket.send(message)

## Screenshot Reference
![Screenshot 2023-10-26 220113](https://github.com/gobi098/IPLabAssignment/assets/43345588/6deacfbb-81e4-401a-8577-2a0e20a8dbd1)


![Screenshot 2023-10-26 220126](https://github.com/gobi098/IPLabAssignment/assets/43345588/351b1ef0-1fae-4be8-b96f-e464bcd903c5)


![Screenshot 2023-10-26 220134](https://github.com/gobi098/IPLabAssignment/assets/43345588/eb61db89-2858-4b18-a505-a48af9403410)


![Screenshot 2023-10-26 220145](https://github.com/gobi098/IPLabAssignment/assets/43345588/e5bc31ab-d3b0-4d30-be12-600f7a88dadb)


## Packet captured by the Wireshark 

![Screenshot 2023-10-26 220421](https://github.com/gobi098/IPLabAssignment/assets/43345588/56489d8b-b275-4796-a9fc-b25e56a16a65)

![Screenshot 2023-10-26 220537](https://github.com/gobi098/IPLabAssignment/assets/43345588/04a35a4d-3295-413e-bb70-0e6463230cd9)

As like the first one we can't directly see the message because messages are sent through a encrypted medium, so that only encrypted messages are visible.




 