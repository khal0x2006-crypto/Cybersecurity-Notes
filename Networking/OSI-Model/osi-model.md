What is network ?
group of device (laptop,mobile,server)
using specific meduim (cable,router,switch)
to deliver a specific service (share file , browsing)

--

what

OSI Model 
it consits of 7 layer that show us how data are transferd over netwrok => (application,presentation,session,transport,network,data link,physical)
 
--

Application Layer
like (http,ftp)
in this layer we define which protocol we well use based on what you want t do 
like you want browsing so well use (HTTP/S => Hyper Text Transfer Protocol/Secure)
like you want share some file with your frined so well use (FTP => File Transfer Protocol)

--

Presentaion Layer 
what happen in this layer :
1-Data Translation
2-Data Formatting
3-Data (de/compression) => To reduce data size and increase transmission speed
4-Data (de/encryption) => for security 

--

Session Layer
what happen in this layer:
1-Session esatblishment => to start the seesion 
2-Session mangment => to keep connection alive
3-Session Termination => to end connection 

--

Transport Layer
what happen in this Layer : 
1-Data segmanting => We divide the data into smaller parts called segments
2-Data Sequncing  => give every segment number till we can collect them again with the same sequnce
3-Data port addressing => give every segment src port from (0-1023) and dst port from (1024-65,535)

in this layer we actually use to main protocols for transfer like (TCP,UDP)

TCP => is relible and slow and  we use this in application HTTP and FTP 
UDP => is unrelible (connectionless) and fast and we  use this in application like video call and online games

Why TCP is relible 
because 
1- session establishment 
SYN + src port that he comes from and dst port that he will send on + window size that means how much he will send in the every request  => from user
SYN + ACK just server Ackenwoledge on what user send  => from server
ACK => from user  

2-session mangement
what happen here :
1-Erorr detection/correction
2-flow control / window size

3- session temination
4 way handshake
FIN => from user
ACK => from server 
FIN => from server
ACK => from user

-- 

Network layer

Network layer is used for end to end delivery of packet in different network

what happen here :
1- we add New header to the segment (src ip and dst ip )
2- segment ain't anymore segment and became packet
3- ther are routing protocol to Build routing table to choose the best way to the dstination (BGP , OSPF )

--

Data linke layer

Data link layer is used fo hop to hop deliver in the same network

what happen here :
we add New header to the packet (src MAC and dst MAC )
2- packet ain't anymore spacket and became frames
3- ther are ARP protocol and we use it to know it is Mac for ip address
4-there are also mac table we use it choose the best way to the next device in the network

--

physical layer

Data transferd into a elctric signals in cable 


