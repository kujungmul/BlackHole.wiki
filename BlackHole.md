Welcome to the BlackHole wiki!

이 위키페이지에서는 BlackHole 알고리즘의 사용 방법에 대해 명시해 두었습니다. 

**Environment Setting**

- 이 소스코드는 Linux(Ubuntu) 64 bit 환경에서 정상 작동합니다. 32비트 환경에서는 제대로 작동하지 않습니다.

**Installation & Running**

- 가장 먼저, 에서 해당 소스코드를 다운로드 받습니다.
  * wget https://github.com/kujungmul/BlackHole/archive/master.zip

- 다운로드 받은 폴더의 압축을 해제하고 폴더를 이동합니다. 
  * unzip master.zip
  * cd BlackHole-master/Debug

- make 연산을 수행하여 Compile 을 수행한다. make 연산을 수행하면 _BlackHole_ 실행파일이 생성되어진다. 
  * make

- 해당 폴더에서, 아래와 같은 명령어를 통해 알고리즘을 수행합니다.
  * ./BlackHole $ $ $ $

**File & Directory Structure**
- Debug : including make file
- Data : football, synthetic network data
- src : source code and header file

If you have any question, please send me a mail (kujungmul@gmail.com)