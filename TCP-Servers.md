**T**ransmission **C**ontrol **P**rotocol (TCP) is a connection-oriented protocol, which means a connection is established and maintained until the application programs at each end have finished exchanging messages.

Data is broken into packets:   
![](https://tr1.cbsistatic.com/hub/i/2015/06/03/596ecee7-0987-11e5-940f-14feb5cc3d2a/r00220010702mul01_02.gif)

TCP is all about reliability - packets sent with TCP are tracked so no data is lost or corrupted in transit. Packets are assigned a number and ordered accordingly. Data integrity is checked by having the recipient send a response back (checksum) to the sender. If the sender doesn't get a correct response, it can resend the packets until the recipient receives them correctly.