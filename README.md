# EXP.NO-2-.-IMPLEMENTATION-OF-DISTANCE-VECTOR-ROUTING-PROTOCOL-RIP-

## AIM: 
 
    To connect computers in multiple networks using Distance Vector Routing Protocol and to verify the connectivity between computers. 

## EQUIPMENTS REQUIRED:

| SNO | NAME                     | QUANTITY |
|-----|---------------------------|----------|
| 1   | Desktop computer          | 4        |
| 2   | Cisco 1800 router         | 2        |
| 3   | USB to serial converter   | 2        |
| 4   | Cisco 2900 switch         | 2        |
| 5   | CAT 6 patch cable         | 10       |
| 6   | Console cable             | 2        |

## IP ASSIGNMENT: 

| NAME | IP ADDRESS     | SUBNET MASK     | NETWORK ID   | CLASS | GATEWAY         |
|------|----------------|------------------|--------------|--------|------------------|
| PC0  | 192.168.0.1    | 255.255.255.0    | 192.168.0.0  | C      | 192.168.0.200    |
| PC1  | 192.168.0.2    | 255.255.255.0    | 192.168.0.0  | C      | 192.168.0.200    |
| PC2  | 192.168.1.1    | 255.255.255.0    | 192.168.1.0  | C      | 192.168.1.200    |
| PC3  | 192.168.1.2    | 255.255.255.0    | 192.168.1.0  | C      | 192.168.1.200    |
| PC4  | 192.168.2.1    | 255.255.255.0    | 192.168.2.0  | C      | 192.168.2.200    |
| PC5  | 192.168.2.2    | 255.255.255.0    | 192.168.2.0  | C      | 192.168.2.200    |
| ROUTER0\F0/0      | 192.168.0.200    | 255.255.255.0    | 192.168.0.0   | C      | |
| ROUTER0\SERIAL2/0 | 192.168.1.200    | 255.255.255.0    | 192.168.1.0   | C      | |
| ROUTER1\F0/0      | 192.168.1.201    | 255.255.255.0    | 192.168.1.0   | C      | |
| ROUTER1\SERIAL2/0 | 192.168.2.200    | 255.255.255.0    | 192.168.2.0   | C      | |

## NETWORK DIAGRAM:

<img width="880" height="497" alt="image" src="https://github.com/user-attachments/assets/055eca65-a9f6-4255-a30c-c09384fcda01" />

## PROCEDURE:

~~~
STEP 1: Open a Packet Tracer Software. 
STEP 2: Drag two 2900 Switches, two Cisco 1800 Routers, four PC 
Terminals from tool barand drop it in work area. 
STEP 3: Connect all the PC Terminals and Routers through Switches as 
shown in the networkdiagram using CAT 6 Patch cables. 
STEP 4: Configure IP address and Gateway in all PC Terminals. 
STEP 5: Configure ROUTER0 and restart ROUTER0. 
STEP 6: Configure ROUTER1 and restart ROUTER1. 
STEP 7: Verify the connectivity between PC Terminals in different 
networks using Pingcommand. 
After This follow the given procedure 
~~~
1. Assign IP Addresses to PCs 
For each PC, go to Desktop > IP Configuration and assign:

~~~
PC0: 192.168.1.2, Subnet Mask: 255.255.255.0, Gateway: 192.168.1.1 
PC1: 192.168.1.3, Subnet Mask: 255.255.255.0, Gateway: 192.168.1.1 
PC2: 192.168.2.2, Subnet Mask: 255.255.255.0, Gateway: 192.168.2.1 
PC3: 192.168.3.2, Subnet Mask: 255.255.255.0, Gateway: 192.168.3.1 
PC4: 192.168.4.2, Subnet Mask: 255.255.255.0, Gateway: 192.168.4.1 
PC5: 192.168.4.3, Subnet Mask: 255.255.255.0, Gateway: 192.168.4.1
~~~
## PROGRAM

### Router0 Configuration Steps 

~~~
Click Router 0 and in CLI TYPE THIS 
Router> enable 
Router# configure terminal 
Router(config)# interface FastEthernet0/0 
Router(config-if)# ip address 192.168.1.1 255.255.255.0 
Router(config-if)# no shutdown 
Router(config-if)# exit 
Router(config)# interface FastEthernet0/1 
Router(config-if)# ip address 192.168.2.1 255.255.255.0 
Router(config-if)# no shutdown 
Router(config-if)# exit 
Router(config)# router rip 
Router(config-router)# version 2 
Router(config-router)# network 192.168.1.0 
Router(config-router)# network 192.168.2.0 
Router(config-router)# exit
~~~

### Router1 Configuration Steps 

~~~
Click Router 1 and in CLI TYPE THIS 
Router> enable 
Router# configure terminal 
Router(config)# interface FastEthernet0/0 
Router(config-if)# ip address 192.168.3.1 255.255.255.0 
Router(config-if)# no shutdown 
Router(config-if)# exit 
Router(config)# interface FastEthernet0/1 
Router(config-if)# ip address 192.168.4.1 255.255.255.0 
Router(config-if)# no shutdown 
Router(config-if)# exit 
Router(config)# router rip 
Router(config-router)# version 2 
Router(config-router)# network 192.168.3.0 
Router(config-router)# network 192.168.4.0 
Router(config-router)# exit
~~~

## Steps to Check the Output: 
~~~
1. Verify RIP Routing Table on Routers 
To check if RIP is working and the routes are learned from the other router, you need to inspect 
the routing table on each router. 
Click Router 0 
In the same CLI window type this 
Router# show ip route 
You should see routes for the networks connected to Router1 (192.168.3.0 and 192.168.4.0) via 
RIP. The output might look something like this: 
12 
R 192.168.3.0 [120/1] via 192.168.2.2, 00:00:00, FastEthernet0/1 
R 192.168.4.0 [120/1] via 192.168.2.2, 00:00:00, FastEthernet0/1 
For Router1, enter the same command: 
Router# show ip route 
You should see routes for the networks connected to Router0 (192.168.1.0 and 192.168.2.0) via 
RIP: 
R 192.168.1.0 [120/1] via 192.168.2.1, 00:00:00, FastEthernet0/0 
R 192.168.2.0 [120/1] via 192.168.2.1, 00:00:00, FastEthernet0/0
~~~
## OUTPUT 
<img width="881" height="603" alt="image" src="https://github.com/user-attachments/assets/71249f5e-8273-4249-8ab1-769392acc1dd" />
<img width="876" height="647" alt="image" src="https://github.com/user-attachments/assets/eae16ad4-af79-405e-9916-69590c75bd4f" />

## RESULT: 
Thus the computers in multiple networks using Distance Vector Routing 
Protocol are connected andthe connectivity between the computers is verified. 
