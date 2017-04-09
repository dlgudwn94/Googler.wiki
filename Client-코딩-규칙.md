# 낙타체 사용

## 낙타체란?
### 변수명 등을 적을 때의 관례입니다.<br>
fileName라든지 servIP와 같이 변수명 첫 글자를 소문자로 적고 그 뒤에 붙는 단어부터는 첫 글자를 대문자로 적는 것을 의미합니다.<br>
가독성을 높이기 위해서 사용합니다.<br>
글자 중간의 대문자들이 낙타의 등 모양처럼 울룩불룩하게 튀어나온다고 해서 낙타체라고 부릅니다. ㅋㅋ 재밌죠?<br>
<pre>  ㄴ 하하하 저엉말 재밌네요 부장님 하하</pre>

# 들여쓰기와 중괄호 위치
들여쓰기는 Tab(일반적으로 공백 4칸)으로 사용을 하고<br>
중괄호 위치는 개행 후 사용합니다.<br>
````
    if(Kimjinyoung==handsome)
    {

        printf("IS 회장님\n");
    }
````

# 헤더와 코드

사용성을 고려해 헤더에 들어가야 할 것은 다음과 같다.
1. 클래스 선언
2. 맴버변수와 함수, 그에 따른 스코프컨트롤
3. include 되는 헤더
4. define된 값

이를 헤더의 중복선언을 방지하기 위해 다음과 같은 헤더가드에 포함해 코딩한다.

ex)
````
#ifndef __TESTHEADER__
#define __TESTHEADER__

#include "otherHeader.h"
#define SIZE (20)

class TestClass {
private:
    int variable;
public:
    void TestMethod();
};

#endif // ~__TESTHEADER__
````

코드파일에는 만든 헤더를 include 하고 선언된 메소드를 구현한다.

````
   ㄴ 갓다 써라 이러고 파일 하나에 막 우겨넣고 이런거 ㄴㄴ해
````
