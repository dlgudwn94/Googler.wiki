## [Server]
<br/>
void Network::ConnectTCP()<br/>
 - WSA, socket create, addresss init, bind, Listen<br/>
bool Network::AcceptTCP()<br/>
 - accept(1 client - 1 accept), client data (socket address) init<br/>
 - Accept success : true, fail : false<br/>
int Network::RecvToClientTCP(char* buf, int size)<br/>
 - TCP를 사용해 클라이언트에게 buf에 있는 데이터 size만큼 받음<br/>
 - 전송 성공 : 1, 실패 0<br/><br/>
void Network::ConnectUDP()<br/>
 - WSA, socket create, addresss init, bind<br/>
int Network::RecvToClientUDP(char* buf, int bufLen)<br/>
 - UDP를 사용해 클라이언트에게 buf에 있는 데이터 bufLen만큼 받음<br/>
 - 받은 데이터 크기 리턴<br/>

## [Client]
<br/>
void Network::ConnectTCP()<br/>
 - WSA, socket create, addresss init, bind, Listen<br/>
int Network::SendToDstTCP(char* buf, int bufLen)<br/>
 - TCP를 사용해 서버에게 buf에 있는 데이터 bufLen만큼 전송<br/>
 - 전송한 데이터 크기 리턴<br/><br/>
void Network::ConnectUDP()<br/>
 - WSA, socket create, addresss init, bind<br/>
int Network::SendToDstUDP(char* buf, int bufLen)<br/>
 - UDP를 사용해 서버에게 buf에 있는 데이터 bufLen만큼 전송<br/>
 - 전송한 데이터 크기 리턴<br/>