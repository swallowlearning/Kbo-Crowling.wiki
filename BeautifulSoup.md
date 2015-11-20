#-*- coding: utf-8 -*-

import urllib
from bs4 import BeautifulSoup

soup = BeautifulSoup(urllib.urlopen(getIdUrl).read())
gameIdData = soup.find_all('span', {'class': "td_btn"})
gameIdDataStr = str(gameIdData)