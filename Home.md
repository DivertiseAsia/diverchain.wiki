# Diverchain is a simple peer-to-peer tasklist server.

---------------------------------

The basic architecture consists of a group of servers fully or partially connected to each other and forming up the graph.

Stack:

> Rust & Cargo

Features:

### v0.1 
> * Be able to read the configuration file and connect to the other server in the config.
> * Be able to broadcast a single piece of "text" string to the whole network.

### v0.2
> * Be able to take in HTTP requests from HTTP Client in the form of REST API.

## Architecture 

### v0.1 - Simple Sync Server
![v0.1](https://user-images.githubusercontent.com/29791540/173214459-806c20b5-3465-454e-8cc2-6a2f4599b574.jpg)

### v0.2 - Simultaneously handle clients & servers
![v0.2](https://user-images.githubusercontent.com/29791540/173214766-1734b40d-0ba1-46a9-9db7-fe0f120c181b.jpg)

