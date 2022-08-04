# Diverchain is a simple peer-to-peer tasklist server.

---------------------------------

The basic architecture consists of a group of servers fully or partially connected to each other and forming up the graph.

Stack:

> Rust & Cargo

Features:

### v0.1.0 
> * Be able to read the configuration file and connect to the other server in the config.
> * Be able to broadcast a single piece of "text" string to the whole network.

### v0.1.2
> * Support the following command set:
> > * `REGISTER <client_id>` - Register a particular client_id to map to a certain TcpStream for later use(e.g. direct msg).
> > * `BROADCAST <msg>` - Broadcast the message <msg> to every client.
> > * `RENAME <old_client_id> <new_client_id>` - Rename the old_client_id to new_client_id.
> > * `SEND <client_id> <msg>` - Send a direct message to a single client.
> > * `KICK <client_id>` - Disconnect a particular client.
> > * `LIST` - List all clients connecting to the server.

### v0.1.4
> * Support the following task command set:
> > * `TASKLIST` - List all tasks store in the server(in-memory list for now).
> > * `TASKADD <task> <duedate>? <detail>?` - Add the task, return task unique id.
> > * `TASKDEL <task_id>`

### v0.2.0
> * Support the following server command set to form server cluster:
> > * `RELAY <server_id> <original_cmd>` — Relay the original command and envelop it with the passing server_id.
> > * `SERVERREG <server_id> <passcode>` - Register the server to the target node. This command should get reject if the current server_id exists or passcode incorrect.
> > * `SERVERLIST` - List the whole networks serverlist(nodes) TBD how it works.


### v0.3.0
> * Be able to take in HTTP requests from HTTP Client in the form of REST API.
> > * `GET /tasks` - List all the tasks in JSON Format and return via HTTP Protocol
> > * `POST /tasks` - Create a task using JSON Request body
> > * `PUT /tasks/<id>` - Destructive update(replacement) the task with id using JSON Request body
> > * `PATCH /tasks/<id>` - Partial update the task with id using JSON Request body
> > * `DELETE /tasks/<id>` - Delete a particular task with id

### v0.4.0
> * Introducing cryptographic module.
> > * Implement hash function that provide sha256
> > * Implement RSA keypair generation
> > * Implement Signing & Verification of key

### v0.4.1
> * Add RELAY to task commands

### v0.5.0
> * Integrate to divertask fronend
> > * Update data structure to reflect the structure of the frontend
> > * Add Comments system: `GET, POST, PUT, PATCH, DELETE /tasks/<task_id>/comments`
> > * Add Voting path: `POST /tasks/<task_id>/vote/`
> > * Add Vote withdrawing: `POST /tasks/<task_id>/unvote/`

## v0.5.1
> * Test add/edit/delete task from the frontend

## v.0.6
Make the data persistent. We need to save data onto the database somehow.
> > * Spin up docker container for Postgres database
> > * Create a data table to store tasks
> > * Create a function to save data from Task's Hashmap into DB
> > * Create a function to load data from DB back to Hashmap


## Architecture 

### v0.4 - Crypto intro
![image](https://user-images.githubusercontent.com/29791540/178176065-2f053b97-f26a-4302-88e8-0a50f88c530d.png)


### v0.2 - Simultaneously handle clients & servers
![v0.2](https://user-images.githubusercontent.com/29791540/173214766-1734b40d-0ba1-46a9-9db7-fe0f120c181b.jpg)


### v0.1 - Simple Sync Server
![v0.1](https://user-images.githubusercontent.com/29791540/173214459-806c20b5-3465-454e-8cc2-6a2f4599b574.jpg)




