# Overview
PyCIP can be view in three type of class object: 
* ENIP managers
* CIP managers 
* CIP convenience objects
  
see CIP_Demo.py for examples how to use PyCIP

## ENIP manager
The `ENIP_Originator` object from `ENIPModule` manages and maintains the ENIP connection.
  
`ENIP_Originator(target_ip=None, target_port=44818)` can be instantiated with a target IP address and port,
if present then it shall start a TCP striaght away otherwise it will wait for the user to use `.register_session` method.

### `.register_session(target_ip=None)`
register session method will register a ENIP session with a target device. if ENIP_Originator was instantiated with a target ip address then that will be used otherwise it will use the one provided.
  
returns True if connection successful else false

### `.unregister_session`
unregisters session, currently does not check if successful. Will also close all TCP/UDP connections open.

### `.list_identity(target_ip='255.255.255.255', target_port=44818, udp=True)`
no session required to perform the method. defaults to broadcast on UDP. returns `list` of responses in the format of CIP Identity Item


