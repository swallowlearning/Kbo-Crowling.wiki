### 1. 기본 사용방법

`#-*- coding: utf-8 -*- #한글 사용하겠다.`

`import urllib #URL라이브러리 로드`

`from bs4 import BeautifulSoup #아름다운수프 로드`

`soup = BeautifulSoup(urllib.urlopen('긁어올 인터넷주소').read())`

`data = soup.find_all('긁어올HTML태그', {'class': "클래스명"})`

`dataStr = str(data) #문자열로 변환`