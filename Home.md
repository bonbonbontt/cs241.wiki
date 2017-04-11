# Review for cs241 quiz5 network
## Short Answer Quesions
### Q1
**********What is a socket?**********
### Q2

**********What is special about listening on port 1000 vs port 2000?**********

* Port 2000 is twice as slow as port 1000 . 
* Port 2000 is twice as fast as port 1000 . 
* **********Port 1000 requires root privileges**********
* Nothing . 

*only processes with super-user (root) access can listen on ports < 1024. 

### Q3
**********Describe one significant difference between IPv4 and IPv6**********
IPv4:
* 95% use
* 32 bits . 
* small header: octets, includes a source and destination address(network number + host number)
IPv6:
* making routing tables simpler . 
* 128 bit address . 

### Q4
When and why would you use ntohs?
### Q5
If a host address is 32 bits which IP scheme am I most likely using? 128 bits?  
Yes . 
### Q6
Which common network protocol is packet based and may not successfully deliver the data?  
UDP . 
### Q7
Which common protocol is stream-based and will resend data if packets are lost?  
TCP . 
### Q8
What is the SYN ACK ACK-SYN handshake?  
aim: establish socket connection .  
A ________send SYN_____>>>B    
A<<<______send ACK-SYN____B    
A ________send ACK_____>>>B    
established~~~ . 
### Q9
Which one of the following is NOT a feature of TCP?  

Packet re-ordering . 
Flow control . 
Packet re-tranmission . 
Simple error detection . 
**Encryption** . 

### Q10
What protocol uses sequence numbers? What is their initial value? And why?
TCP, random
### Q11
What are the minimum network calls are required to build a TCP server? What is their correct order?
### Q12
What are the minimum network calls are required to build a TCP client? What is their correct order?
### Q13
When would you call bind on a TCP client?
### Q14
What is the purpose of socket bind listen accept ?

### Q15
Which of the above calls can block, waiting for a new client to connect?
### Q16
What is DNS? What does it do for you? Which of the CS241 network calls will use it for you?
### Q17
For getaddrinfo, how do you specify a server socket?
### Q18
Why may getaddrinfo generate network packets?
### Q19
Which network call specifies the size of the allowed backlog?
### Q20
Which network call returns a new file descriptor?
### Q21
When are passive sockets used?
### Q22
When is epoll a better choice than select? When is select a better choice than epoll?
### Q23
Will write(fd, data, 5000) always send 5000 bytes of data? When can it fail?

### Q24
How does Network Address Translation (NAT) work?
### Q25
@MCQ Assuming a network has a 20ms Transmit Time between Client and Server, how much time would it take to establish a TCP Connection? 20 ms 40 ms 100 ms 60 ms @ANS 3 Way Handshake @EXP @END
### Q26
What are some of the differences between HTTP 1.0 and HTTP 1.1? How many ms will it take to transmit 3 files from server to client if the network has a 20ms transmit time? How does the time taken differ between HTTP 1.0 and HTTP 1.1?



