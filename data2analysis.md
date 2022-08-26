[[Tasks2|tasks2]]     
All following `csv` files for titles are saved in `Excel `format!

# Citation 
Info on network `Cite.net`
```
Number of vertices (n): 56303
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 76113              0
----------------------------------------------------------
Number of loops                           2              0
Number of multiple lines                334              0
----------------------------------------------------------
```
We removed loops and set all arc weights to 1:
```
Network - transform - remove loops
... multiple lines - single line
```
The resulting network
```
Number of vertices (n): 56303
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 75777              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
```

## Indegree
```
1. Input Degree of N3 (56303)
==============================================================================
Dimension: 56303
The lowest value:                         0.0000
The highest value:                       74.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1565                     74.0000   [No title captured]
         2       670                     58.0000   HECKATHO_D(1997)44:174
         3      1185                     54.0000   SAMPSON_R(1997)277:918
         4      2161                     53.0000   RADLOFF_L(1977)1:385
         5       596                     48.0000   WILLIAMS_D(2001)116:404
         6      1573                     36.0000   ISRAEL_B(1998)19:173
         7      1704                     33.0000   WATTERS_J(1989)36:416
         8      3995                     32.0000   HOLMBERG_S(1996)86:642
         9       253                     31.0000   [ANONYMO(2016):
        10      6004                     31.0000   HECKATHO_D(2002)49:11
        11       365                     27.0000   [ANONYMO(2015):
        12      2548                     27.0000   MASSEY_D(1993):
        13       471                     26.0000   [ANONYMO(2010):
        14      2543                     26.0000   LINK_B(1995)35:80
        15     10081                     26.0000   ROUX_A(2001)91:1783
        16      4987                     26.0000   ROUX_A(2010)1186:125
        17       470                     25.0000   [ANONYMO(0):[NO_TITLE_CAPTURED]
        18      1824                     25.0000   JARLAIS_D(1996)348:987
        19      3113                     25.0000   ROSS_C(2001)42:258
        20       364                     24.0000   [ANONYMO(2017):
```
We have to remove ANON works: 
```
Create partition - Vertex labbels matching regular expression - ANONYMO
```
Partition 
```
1. Vertex Labels Matching Regular Expression "ANONYMO" in N3 (56303)
==============================================================================
Dimension: 56303
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     56005   99.4707     56005   99.4707 SAYNISCH_M(2000)77:513
         1       298    0.5293     56303  100.0000 [ANONYMO_(1999)76:285
 ----------------------------------------------------------------
       Sum     56303  100.0000
```
Remove: 
```
Operations - Network + Partition [0]
```
No title captured
```
Create partition - Vertex labbels matching regular expression - 
```
Result 
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     56004   99.9982     56004   99.9982 SAYNISCH_M(2000)77:513
         1         1    0.0018     56005  100.0000 [No title captured]
 ----------------------------------------------------------------
       Sum     56005  100.0000
```
Remove: 
```
Operations - Network + Partition [0]
```
Number of nodes = 56004. Saved as `CiteSimple.net`   

Degree  
```
Network - Create vector - Centrality Degree - Input
```   
+ 50 Indegree:
```
2. Input Degree of N5 (56004)
==============================================================================
Dimension: 56004
The lowest value:                         0.0000
The highest value:                       58.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       650                     58.0000   HECKATHO_D(1997)44:174
         2      1161                     54.0000   SAMPSON_R(1997)277:918
         3      2125                     53.0000   RADLOFF_L(1977)1:385
         4       576                     48.0000   WILLIAMS_D(2001)116:404
         5      1545                     36.0000   ISRAEL_B(1998)19:173
         6      1675                     33.0000   WATTERS_J(1989)36:416
         7      3946                     32.0000   HOLMBERG_S(1996)86:642
         8      5936                     31.0000   HECKATHO_D(2002)49:11
         9      2507                     27.0000   MASSEY_D(1993):
        10      2502                     26.0000   LINK_B(1995)35:80
        11     10001                     26.0000   ROUX_A(2001)91:1783
        12      4924                     26.0000   ROUX_A(2010)1186:125
        13      1795                     25.0000   JARLAIS_D(1996)348:987
        14      3066                     25.0000   ROSS_C(2001)42:258
        15      1250                     24.0000   ADIMORA_A(2005)191:S115
        16      1226                     23.0000   STRATHDE_S(1997)11:F59
        17       563                     23.0000   WORLD_H(2010):
        18      5932                     22.0000   WILSON_W(1987)SECOND:
        19      1388                     22.0000   GARFEIN_R(1996)86:655
        20       653                     22.0000   MAGNANI_R(2005)19:S67
        21      1288                     22.0000   KRAL_A(2001)357:1397
        22      2189                     22.0000   RHODES_T(2005)61:1026
        23       690                     21.0000   GORDON-L_P(2006)117:417
        24       899                     20.0000   FRANK_L(2005)28:117
        25      1798                     20.0000   NORMAND_J(1995):
        26      3318                     20.0000   LAVEIST_T(2000)51:613
        27      5941                     20.0000   SALGANIK_M(2004)34:193
        28       707                     20.0000   MACINTYR_S(2002)55:125
        29      2745                     20.0000   KRIEGER_J(2002)92:758
        30       633                     20.0000   U_S(2010):
        31      1045                     20.0000   KRIEGER_N(2002)156:471
        32       927                     19.0000   DARKE_S(1996)91:1765
        33      6845                     19.0000   GALEA_S(2005)60:1017
        34      2224                     19.0000   BINSWANG_I(2007)356:157
        35      4106                     19.0000   ROUX_A(2001)345:99
        36       918                     18.0000   *US DEP HHS(2000):
        37      3177                     18.0000   MORLAND_K(2002)22:23
        38      5757                     18.0000   GALEA_S(2005)26:341
        39      2825                     18.0000   VALLEROY_L(2000)284:198
        40       694                     18.0000   HUMPEL_N(2002)22:188
        41      4942                     18.0000   VLAHOV_D(2007)84:I16
        42      2438                     18.0000   SAMPSON_R(1999)105:603
        43      2263                     18.0000   CATANIA_J(2001)91:907
        44      2175                     18.0000   LATKIN_C(2003)44:34
        45     16264                     17.0000   KAWACHI_I(2003):0001
        46       912                     17.0000   SAELENS_B(2003)25:80
        47      3624                     17.0000   GALEA_S(2002)346:982
        48      2951                     17.0000   STALL_R(2003)93:939
        49     10003                     17.0000   SAMPSON_R(2002)28:443
        50      9824                     17.0000   KAWACHI_I(1997)87:1491
```
I decieded not to extract it as a network (as I did for the previous dataset), and simply looked for the descriptions of these nodes in the 'titles.xlxs' file using VLOOP function. The data are in file `J_titlesIndegree.xlxs`. We will have to collect the needed data manually. 

## Citation network analysis 
### Boundary 
'DC.clu'
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     54126   96.1334     54126   96.1334         8
         1      2177    3.8666     56303  100.0000         1
 ----------------------------------------------------------------
       Sum     56303  100.0000
```
We need to remove info on the nodes that we removed above (ANON, no title) from these partition as well. 
Choose `DC.clu` as 1st partition and Partition for ANON as 2nd 
```
Partitions - Extract Subpartition (Second from first) [0]
```
The same for the Partition of No title captured.     
The result `DC_clean.clu`
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     53844   96.1431     53844   96.1431 BRINKLEY_L(2013)1:1
         1      *2160    3.8569     56004  100.0000 SAYNISCH_M(2000)77:513
 ----------------------------------------------------------------
       Sum     56004  100.0000
```

Indegree partition: 
```
 ----------------------------------------------------------------
         0      1336    2.3855      1336    2.3855 SAYNISCH_M(2000)77:513
         1     45299   80.8853     46635   83.2708 BRINKLEY_L(2013)1:1
         2      5472    9.7707     52107*   93.0416* MEISTERL_L(2006):
         3      1761    3.1444     53868   96.1860 KAEBLE_D(2018):
         4       824    1.4713     54692   97.6573 LOMAS_J(2000)19:236
```
We would like to take all hits (5590 nodes) and all works which were cited more then 2 times (3 times and more). 
```
Indegree Partition - Binarize Partition - [3-*]
```
Result: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     52107   93.0416     52107   93.0416 SAYNISCH_M(2000)77:513
         1      *3897    6.9584     56004  100.0000 KAEBLE_D(2018):
 ----------------------------------------------------------------
       Sum     56004  100.0000
```
We choose:
```
Partition DC_clean
Partition Indegree 
Partitions - Max
```
The intersection between two partitions is 213 works:
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     50160   89.5650     50160   89.5650 BRINKLEY_L(2013)1:1
         1      *5844   10.4350     56004  100.0000 SAYNISCH_M(2000)77:513
 ----------------------------------------------------------------
       Sum     56004  100.0000
```
Extract Boundary network 
```
Operations - Network + Partition
Extract Subnetwork
```
'CiteB.net' = 5844 nodes 

### SPC weights on network
Search for strong components [>=2], found 6 components: 
![image](https://user-images.githubusercontent.com/40298662/185550786-3173083d-341a-40ca-ac59-a577973504b2.png)
They are from the same volumes.  
Saved as 'CiteStrongComp'    

Come back to the CiteB - Preprint transformation.   
```
8. Preprint Transformation of N6 (5858)
==============================================================================
Number of vertices (n): 5858
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 19520              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
```
Search path count
```
Acyclic networks - Create weighted network + Vector - Traversal weights - Search Path Count (SPC)
```
'CiteSPC.net'

### Main path and Key Routes 
```
Main Paths - Global Search - Standart 
```
'CiteMainPath.net' = 24 nodes 
to Draw: Macro - Play - LAYERS2 (located in C:\Users\d_mal\AppData\Local\Pajek)     
![image](https://user-images.githubusercontent.com/40298662/185551716-fca20b6a-6c11-4cb7-96f6-a3e5b4f346d1.png)
Save network as `CiteMP.net`  
Extract titles from the `titles.xlxs` file 
```
setwd("C:/Users/d_mal/YandexDisk-dmaltseva@hse.ru/ANR-Lab General/PROJECTS/Sociodigger/Urban Health/Analysis/UrbanHealth_JoUH")
getwd()
description <- function(netFile,csvFile,T){
  f <- function(L){
    s <- unlist(strsplit(L,"[[:space:]]+"))
    if(s[1]=="") t <- s[3] else t <- s[2]
    t <- substr(t,2,nchar(t)-1)
    if(substr(t,1,1)=="=") t <- substr(t,2,nchar(t))
    return(t)
  }
  net <- file(netFile,"r")
  L <- readLines(net,n=1)       
  n <- as.integer(unlist(strsplit(L,"[[:space:]]+"))[2])
  S <- readLines(net,n=n);  close(net)
  N <- gsub("&#39;","'",unlist(lapply(S,f)))
  nn <- length(N); tit <- character(nn); aut <- character(nn); jrn <- character(nn);
  cod <- character(nn); wos <- integer(nn); yer <- integer(nn)
  for(k in 1:nn){j <- which(T$name==N[k]); 
  tit[k] <- ifelse(length(j)==0,NA,T$title[j])
  aut[k] <- ifelse(length(j)==0,NA,T$author[j])
  wos[k] <- ifelse(length(j)==0,NA,T$WoSline[j])
  jrn[k] <- ifelse(length(j)==0,NA,T$journal[j])
  cod[k] <- ifelse(length(j)==0,NA,T$code[j])
  yer[k] <- ifelse(length(j)==0,NA,T$year[j])
  #    cat(k,yer[k],tit[k],'\n'); flush.console()
  if(is.na(yer[k])){
    l <- regexpr("(",N[k],fixed=TRUE)[1]+1
    r <- regexpr(")",N[k],fixed=TRUE)[1]-1
    yer[k] <- as.integer(substr(N[k],l,r))
  }
  }
  D <- data.frame(name=as.character(N),WoSline=wos,author=as.character(aut),
                  title=as.character(tit),journal=as.character(jrn),year=yer,code=as.character(cod))
  write.csv2(D,file=csvFile,fileEncoding="UTF-8",row.names=FALSE,quote=FALSE)
  return(D)
}
T <- read.csv('titles.csv',sep=";",colClasses="character")
T$code <- 1
d <- description(netFile = 'CiteMP.net', csvFile = 'J_titlesCiteMP.csv', T = T)
```  
Extract titles - 'J_titlesMP.xls'      

Key Routes:
```
Main Paths - Global Search - Key Routes [1-10] = 151 nodes 
```
'CiteKeyRoutes1-10'     
![image](https://user-images.githubusercontent.com/40298662/185552716-703c4a43-103a-4b9f-8cb2-015d8e1640f6.png)
Got titles in `J_titlesCiteKR.csv`  

### Islands 
[2-100]
```
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      5144   87.8115      5144   87.8115 SAYNISCH_M(2000)77:513
         1       100    1.7071      5244   89.5186 FRIEDMAN_S(2004)81:377
         2        33    0.5633      5277   90.0819 THOMAS_J(2008)85:90
         3        26    0.4438      5303   90.5258 FORATI_A(2021)98:551
         4        23    0.3926      5326   90.9184 SUMINSKI_R(2006)83:434
         5        21    0.3585      5347   91.2769 KHAN_M(2008)85:100
         6        15    0.2561      5362   91.5329 WEBSTER_D(2014)91:293
         7        13    0.2219      5375   91.7549 GORBACH_P(2009)86:S63
         8        13    0.2219      5388   91.9768 MCLEARN_K(2004)81:206
         9        11    0.1878      5399   92.1646 MUI_Y(2017)94:75
        10        11    0.1878      5410   92.3523 LAVEIST_T(2008)85:11
        11        10    0.1707      5420   92.5230 FINDLEY_S(2011)88:S85
        12         8    0.1366      5428   92.6596 ALTICE_F(2003)80:416
        13         7    0.1195      5435   92.7791 YANG_T(2011)88:945
        14         6    0.1024      5441   92.8815 FRICK_K(2004)81:106
        15         6    0.1024      5447   92.9840 GARVIN_E(2013)90:412
        16         6    0.1024      5453   93.0864 FONTANET_A(1998)12:1851
        17         6    0.1024      5459   93.1888 CAMPBELL_D(2007)84:I109
        18         6    0.1024      5465   93.2912 PALEPU_A(1999)76:409
        19         6    0.1024      5471   93.3936 CELENTAN_D(2005)82:610
        20         6    0.1024      5477   93.4961 TAN_E(2006)83:954
```
Main Island 1 - 'CiteMainIsland.net'. Titles 'J_CiteMainIsland.xlxs'        
Islands 2 - 20 - 'CiteIslands2-20.net' and 'CiteIslands2-20.clu'     
Got titles `J_CiteIslands2-20.xlxs`    
2 – заключенные и выходцы из мест лишения свободы в контексте заболеваний, передающихся половым путем и рискованного сексуального поведения (среди мужчин, занимающихся сексом с другими мужчинами) – также напоминает основной путь по тематике.    
3 – смертность от передозировки наркотиками       
4 – оценка физической активности в окружающей искусственной и социальной городской среде     
5 – рискованные сексуальные отношения (МСМ), использование наркотиков, заболевания, передающиеся половым путем    
6 – лицензирование продажи и незаконный оборот огнестрельного оружия, убийства в городских округах    
7 – оценка выборки, используемой для изучения труднодоступных групп (целевая выборка, выборка, управляемая респондентом)    
8 – профилактический педиатрический уход за маленькими детьми    
9 – городская пищевая среда и индекс массы тела, ожирение     
10 – расовые различия в состоянии здоровья в городских сообществах    
11 – контроль астмы 	  
12 – распространение гепатита В, ВИЧ у потребителей инъекционных наркотиков, программы вакцинации     
13 – самооценки состояния здоровья, в т.ч. в контексте сегрегации и джентрификации     
14 – модель укрепления здоровья стареющего населения      
15 – городские пространства, озеленение, использование зонирования и точки продажи алкоголя     
16 – профилактика ВИЧ для женщин (маленький)      
17 – здоровье бездомных людей в контексте изменения климата, с использованием мобильных телефонов     
18 – бездомные взрослые городские жители, жилищная нестабильность     
19 – расовые и этнические различия в распространенности и рисках ВИЧ     
20 – здоровое старение в городах, вовлечение пожилых людей в волонтерскую деятельность для укрепления здоровья    
We need to describe the islands 


