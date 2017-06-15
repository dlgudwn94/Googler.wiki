## [Server]
### private
<br/>
void FileRecvStartUDP()<br/>
 - UDP 파일 받기를 시작함<br/><br/>
void FileRecvStartTCP()<br/>
 - TCP 파일 받기를 시작함<br/><br/>

### public
<br/>
void FileRecvStart()<br/>
 - 스레드 두개가 각각 TCP, UDP 프로토콜로 파일 받기를 시작함<br/>


## [Client]
### private
<br/>
void FileSendStartTCP()<br/>
 - TCP 파일전송을 시작함<br/><br/>
void FileSendStartUDP()<br/>
 - UDP 파일전송을 시작함<br/><br/>

### public
<br/>
void FileSendStart()<br/>
 - 파일 사이즈를 검사해 프로토콜을 결정하고 전송을 시작함<br/>