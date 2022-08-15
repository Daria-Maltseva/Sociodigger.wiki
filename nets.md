# Networks from Data 1 
We used WoS2Pajek to create set of networks out of `CompleteUrbanHealth.txt` file. The result: 
```
number of works      =  149742
number of authors    =  79859
number of journals   =  12868
number of keywords   =  8254
number of records    =  5597
number of duplicates =  7
clean WoS data  : clean.WoS
works + titles  : titles.csv

*** FILES:
year of publication partition: C:/Users/User/Desktop/UH\Year.clu
described / cited only partition: C:/Users/User/Desktop/UH\DC.clu
number of pages vector: C:/Users/User/Desktop/UH\NP.vec
citation network: C:/Users/User/Desktop/UH\Cite.net
works X journals network: C:/Users/User/Desktop/UH\WJ.net
works X keywords network: C:/Users/User/Desktop/UH\WK.net
works X authors  network: C:/Users/User/Desktop/UH\WA.net
finished: Tue Aug 16 00:57:53 2022
time used:  0:08:23.017000
***
```

# Networks from Data 2 
We used WoS2Pajek to create set of networks out of `CompleteJoUH.txt` file (from where 1 description was removed (JOURNAL OF THE AMERICAN PHARMACISTS ASSOCIATION). The result: 
```
number of works      =  56303
number of authors    =  30917
number of journals   =  4993
number of keywords   =  4429
number of records    =  2178
number of duplicates =  1
clean WoS data  : clean.WoS
works + titles  : titles.csv

*** FILES:
year of publication partition: C:/Users/User/Desktop/UH\Year.clu
described / cited only partition: C:/Users/User/Desktop/UH\DC.clu
number of pages vector: C:/Users/User/Desktop/UH\NP.vec
citation network: C:/Users/User/Desktop/UH\Cite.net
works X journals network: C:/Users/User/Desktop/UH\WJ.net
works X keywords network: C:/Users/User/Desktop/UH\WK.net
works X authors  network: C:/Users/User/Desktop/UH\WA.net
finished: Tue Aug 16 00:39:56 2022
time used:  0:03:00.160000
***
```