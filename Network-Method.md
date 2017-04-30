## [Server]
<br/>
ConnectTCP - WSA, socket create, addresss init, bind, Listen<br/>
AcceptTCP - accept(1 client - 1 accept), client data (socket address) init<br/>
RecvToClientTCP - return packet size, if( return 0 => end transfer ), recv data in buffer<br/>
<br/>
## [Client]
<br/>
ConnectTCP - WSA, socket create, connect<br/>
SendToDstTCP(buffer lengh) - send packet size 'buffer lengh'<br/>
<br/>