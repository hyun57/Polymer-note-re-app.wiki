2013040888 임승현


## 1. Introdution
note를 쓰고 저장할 수 있습니다.

Frontend : Polymer<BR>
Backend : express<BR>
DB : Sqlite3<BR>

평소 눈이 피곤한 이용자들을 위해 안정감있는 숲에서 볼 수 있는 색상으로 바꾸었습니다.
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/logo.jpg)
## 2. function

* **save** 
* **노트의 날짜 기록** 
* **노트의 검색 기능** 
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/main.png)

* 모든 기능이 왼쪽 사이드바에 있는 것을 iBM Toolbar를 이용하여 
메인 메모기능은 좌측에 메모기능을 도와주는 추가기능들은 우측에 일자로 표시되게 하였음
* 주요기능과 부가기능이 구분되어 인터페이스 이용을 쉽게함
***

## 노트를 든든하게 만드는 추가기능
영감도 주고 노트앱을 쓸 때 있으면 좋을 꺼같은 기능들

### 1. 스티커 메모
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/main.png)
우측 하단
각종 기능 소개에 앞서 기능들을 이용해 생각한 정보를 노트앱에 저장할 때까지 임시로 써놓을 수 있는 메모
my-app 에 iframe처럼 포멧은 두고 내용만 바뀌고 있으므로 my-app에 스티커 메모를 태그로 넣어 놓았습니다.
text area 태그 이기 때문에 쓰는 만큼 스크롤바가 생기며 늘어나고 아래 크기 조절 칸으로 크기도 조절할 수 있습니다.

### 2.  날씨
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/main.png)

좌측 하단에 상시 위치
한 주의 날씨를 한눈에 확인 가능
웹컴포넌트 사이트의 Paper-weather을 이용하였음

### 3. Home 버튼
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/main.png)

웹, 앱 어플을 사용하는 사용자 입장을 생각하여 Home 버튼이 있으면 프로그램이 어떤 안정감을 가진다고 생각하였음
현재 대부분 로고를 누르거나 Home 버튼을 만들어 사용자가 쓸 수 있게 해놓았음
현재 홈은 memories 창이기 때문에 Home을 누르면 해당 링크로 가짐
로고도 누르면 Home의 기능을 가지게 해두었음

### 4. 달력
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/calender.png)

모든 계획과 현재의 일정관리에 근간이 되는 달력
paper 시리즈 중 하나로 몇번의 클릭으로 모든 날짜를 확인할 수 있다.
교수님도 노트어플에 사용할 정도로 매우 유용하게 때문에 가장 깔끔한 paper-date-picker 로 기능을 추가하였음


### 5.음악
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/musicplay.png)

노트를 사용하는 이유 중 하나가 어떤 아이디어나 영감을 그때그때 적어놓기 위해서이기 때문에
그 영감을 도와줄 수 있는 음악 파트를 만들어보았음
기분을 푸는 용도로 쓸 수도 있다.
현재 sample 음악으로 아이유의 선배님들 커버 모음집을 넣어 두었고
새로운 음악을 넣고 싶다면 뮤직 폴더에 음악을 추가하고 소스파일에 음악을 import하여 사용할 수 있다.
사용 방법은 왼쪽 실행버튼을 클릭하여 재생할 수 있고 어떤 부분을 클릭하는 것으로 원하는 노래부분을 들을 수 있다.


### 6. 네이버에 검색기능
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/naver.png)

input search 컴포넌트로 실제 네이버에 검색하는 것처럼 검색창에 내용을 적고 버튼을 누르면 네이버 검색창으로 이동한다.
+ 네이버 로고를 누르면 네이버창으로 가진다.
파파고 번역 기능을 사용하려고 했지만 기업의 프로그램을 따오는데 어려움이 있어 네이버 검색기능만 구현하였다.


### 7. 타임
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/time.png)

각종 유용한 기능중에 하나로 시간을 재는 타이머 기능이 있다.
메모를 쓰다가 갑자기 생각나 라면을 끓일 때, 각종 요리를 할 때 아주 유용
flip-clock 컴포넌트를 사용하였고 세개의 버튼으로 조절가능


### 8. 현재시간표시

노트를 도와주는 타이머 기능을 도와주는 툴로
타이머를 맞추기전 시간을 바로 확인 할 수 있다.
전자시계 컴포넌트로 보기 쉽게 만들었다.
digital-clock 컴포넌트를 사용

### 9. Goal checker
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/dream.png)

꿈이 있고 바라는 부분이 있는 사람들이 메모앱의 주요 사용자이므로 목표치를 확인할 수 있는 부분을 마련함
현재 실제 임승현의 꿈인 데이터공학 관련 루트를 담은 사진을 올려두었으며
사용자가 간단한 소스파일로 바꿀 수 있음


### 10. 지도 기능
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/world.png)
![main](https://github.com/hyun57/Polymer-note-re-app/blob/master/images/worldload.png)

실제 구글지도 컴포넌트로 단순히 지도를 확인하는 것을 넘어 거리뷰 이용 가능
몇 번의 클릭으로 이용가능하고 해외여행 계획을 짤 때나 나라에 대한 정보가 필요할 때 유용


===========================================================================================================

노트앱을 만들면서 어려움이 많았습니다.
기획서는 허상같은 것이었고 기존에 디버깅이나 오류를 알기 쉬운 언어만 했던 것을 깨달았습니다.
틀려도 어떤부분이 틀린지, 어떤 표현이 틀린지 알기가 힘들더라구요.
새로운걸 해보니 오기가 생겨서 만든 작품이 코드를 누르면 나오는 제 코드입니다.
아직 구현 못한 Health나 할일관리, 설정을 바꿀 수 있는 setting 등은 제가 다시 완성해볼 생각입니다.
### eletron
eletron 파일도 올리려니까 exe파일 용량 에러가 뜹니다.
GIthub 말고 다른 방식으로 eletron파일 제출해야 될꺼같습니다.

//제가 원래 하던 repo가 있었는데 음악파일이랑 사진파일 큰 파일을 올리다가 에러가 떴습니다.
에러가 뜬 것까지는 괜찮았던 것 같은데 파일을 몇번 커밋하면서 커밋이 엉켜서 푸쉬가 안됬습니다.
또 푸쉬가 안되서 force push를 썼더니 전에 올려놓은게 날아가고 고치고고치고 고치다가 제 멘탈도 같이 에러가났습니다.

remote: error: GH001: Large files detected.
remote: error: Trace: 2c9ac208183c163d81a40237079316
이 에러가 뜨면서 파일을 지워도 푸쉬되는 파일의 갯수는 계속 안줄어들었습니다.
파일을 다 지우고 푸쉬해도 갯수가 그대로더라고요

계속 에러뜨면서 푸쉬가 안되서 조교님께 말씀드리고 새로 레포를 팠습니다. 바로 이 repo입니다. 
전에 기록 보시려면 제 repo중에 polymer note app repo에 있습니다.



