### 1. 기본 사용방법

`#-*- coding: utf-8 -*- #한글 사용하겠다.`

`import urllib #URL라이브러리 로드`

`from bs4 import BeautifulSoup #아름다운수프 로드`

`soup = BeautifulSoup(urllib.urlopen('긁어올 인터넷주소').read())`

`data = soup.find_all('긁어올HTML태그', {'class': "클래스명"})`


### 2. 파싱 방법

1) 일단 문자열로 바꿔서 파이썬 문자열 슬라이싱 기능을 사용한다.

`dataStr = str(data) #문자열로 변환`

2) 보통은 replace를 많이 쓴다.
사용법: replace(바뀌게 될 문자열, 바꿀 문자열)

ex) dataStr에 들어있는 <span>이라는 문자열을 ''(공백)으로 치환해라

`dataStr =  dataStr('<span>','')`

3) 파이썬 문자열 컨트롤 방법
[해당 링크 참조](https://wikidocs.net/13)

### 3. 파일 저장 방법

`outFile1 = open('경로/파일명.txt', 'w')`

`outFile1.write(저장할 변수)`

`outFile1.close()`