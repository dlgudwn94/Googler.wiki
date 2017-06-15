## [Server]
<br/>
int IsOpen()<br/>
-파일이 열려있는지 확인합니다.<br/>
-리턴값 0:닫힘, 1:열림<br/>
<br/>
int RecvPacket()<br/>
-버퍼에 저장되어있는 패킷의 meta데이터를 확인 한 후 그에 맞는 작업을 합니다.<br/>
-디렉토리 생성, 파일 열기, 파일 내용 작성, md5값 비교, 파일 닫기<br/>
-리턴값 0:정상, 2:파일open안됨 3:잘못된meta데이터<br/>
<br/>
int FileClose()<br/>
-목적지 파일을 닫습니다.<br/>
-리턴값 0:정상<br/>
<br/>
int FIleSize()<br/>
-리턴값: 현제 전송받고 있는 파일의 전체 사이즈(byte)<br/>
<br/>
## [Client]<br/>
<br/>
void FilterOption()<br/>
-전송파일중에서 특정 확장자를 필터링하는 옵션파일을 설정하는 메소드입니다. cin과 cout이 사용되었습니다.<br/>
<br/>
int SetFile()<br/>
-private getData()메소드를 호출해서 mFileName 멤버변수에 파일 이름을 넣고 속성을 리턴합니다.<br/>
-리턴값 0:디렉토리, 1:파일없음 2:파일<br/>
<br/>
int FileStreamOpen()<br/>
-mFileName파일을 열고 버퍼에 파일 이름 패킷을 세팅합니다.<br/>
-리턴값 0:정상, -1:파일 열기 실패<br/>
<br/>
int FileStreamClose()<br/>
-파일을 close합니다.<br/>
<br/>
int ReadyToPacket()<br/>
-버퍼에 파일 내용 패킷을 세팅합니다.<br/>
-리턴값 0:파일 끝 1:파일내용 남아있음<br/>
-0이 리턴될 때는 버퍼에 md5값 패킷이 세팅됩니다.<br/>
<br/>
int ReadyToFolderPacket()<br/>
-버퍼에 폴더 이름 패킷을 세팅합니다.<br/>
<br/>
void getMd5()<br/>
-현제 열려 있는 파일의 md5 값을 구하여 md5_hash멤버변수에 저장합니다.<br/>
<br/>
bool isComplete()<br/>
-전송 완료여부를 리턴합니다.<br/>
-리턴값 false:전송중, true:전송완료<br/>
<br/>
int isRet(string *ip, string *name)<br/>
-이어서 전송할 파일이 있는지 확인합니다.<br/>
-리턴값 0:없음, 1:있음<br/>
-1이 리턴될 때, 인자로 넘기는 ip와 name 변수에 목적지 정보가 들어갑니다.<br/>
<br/>
void closeData()<br/>
-이어받기 정보 파일을 닫습니다.<br/>
<br/>
void setData();<br/>
-이어받기 정보 파일에 현제 파일 전송정보를 작성합니다. <br/>
<br/>
void endData();<br/>
-이어받기 정보 파일에 끝을 기록합니다.<br/>
<br/>
int FileSize();<br/>
-리턴값: 현제 전송중인 파일의 크기(byte)<br/>