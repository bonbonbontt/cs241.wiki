# Review for cs241 quiz5 network
## Short Answer Quesions
### Q1
**********What is a socket?**********
### Q2

**********What is special about listening on port 1000 vs port 2000?**********

Port 2000 is twice as slow as port 1000
Port 2000 is twice as fast as port 1000
**********Port 1000 requires root privileges**********
Nothing

*only processes with super-user (root) access can listen on ports < 1024. 

### Q3
**********Describe one significant difference between IPv4 and IPv6**********
IPv4: * 95% use
* 32 bits
* small header: octets, includes a source and destination address(network number + host number)
IPv6:
* making routing tables simpler 
* 128 bit address

### Q4
When and why would you use ntohs?
### Q5
If a host address is 32 bits which IP scheme am I most likely using? 128 bits?
### Q6
Which common network protocol is packet based and may not successfully deliver the data?
### Q7
Which common protocol is stream-based and will resend data if packets are lost?
### Q8
What is the SYN ACK ACK-SYN handshake?
### Q9
Which one of the following is NOT a feature of TCP?

Packet re-ordering
Flow control
Packet re-tranmission
Simple error detection
Encryption

### Q10
What protocol uses sequence numbers? What is their initial value? And why?
### Q11
What are the minimum network calls are required to build a TCP server? What is their correct order?
### Q11
### Q11
### Q11
### Q11
### Q11

