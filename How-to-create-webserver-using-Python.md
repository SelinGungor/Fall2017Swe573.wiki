# Client-Server
A Web server is a software  that uses HTTP to serve the files to clients. A client-server application consists of a client program that consumes services provided by a server program.

![](https://raw.githubusercontent.com/SelinGungor/Fall2017Swe573/master/images/Client-Server_Model2_tire.png)

# Create client-server using Python

We are going to use sockets which are the endpoints of a bidirectional communications channel.

## Creating a socket:
socket.socket(socket_family, socket_type)

When you create a socket, you have to specify its address family, and then you can only use addresses of that type with the socket. 

socket family: AF_INET is an address family that is used to designate the type of addresses that your socket can communicate with.

socket type: SOCK_STREAM means that it is a TCP socket.

## Server Socket Methods
s.bind() binds the address hostname, port number.

## Client Socket Methods
s.connect() connecting to a web server

## General Socket Methods
s.recv() receiving TCP message  
s.send() sending TCP message  
s.close() closing socket  
