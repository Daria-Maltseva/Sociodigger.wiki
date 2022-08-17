# Citation 
Infor on network `Cite.net`
```
Number of vertices (n): 149742
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                202648              0
----------------------------------------------------------
Number of loops                           7              0
Number of multiple lines               1128              0
----------------------------------------------------------
```
We removed loops and set all arc weights to 1:
```
Network - transform - remove loops
... multiple lines - single line
```
## Indegree
```
1. Input Degree of N3 (149742)
==============================================================================
Dimension: 149742
The lowest value:                         0.0000
The highest value:                      197.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     32850                    197.0000   [No title captured]
         2      2589                    126.0000   [ANONYMO(2016):
         3      4553                    111.0000   [ANONYMO(2015):
         4      1232                     94.0000   WORLD_H(2010):
         5      7964                     92.0000   SAMPSON_R(1997)277:918
         6      1480                     92.0000   [ANONYMO(2017):
         7      5364                     88.0000   [ANONYMO(2014):
         8      9252                     79.0000   [ANONYMO(2013):
         9      1876                     78.0000   [ANONYMO(2018):
        10       228                     78.0000   [ANONYMO(2019):
        11      6640                     72.0000   [ANONYMO(2010):
        12      6582                     72.0000   GALEA_S(2005)26:341
        13      5674                     71.0000   WILLIAMS_D(2001)116:404
        14       824                     70.0000   RADLOFF_L(1977)1:385
        15      2718                     70.0000   UNITED_N(2014):
        16     26096                     69.0000   [ANONYMO(2011):
        17      1285                     68.0000   WORLD_H(2018):
        18      1627                     66.0000   VLAHOV_D(2007)84:I16
        19      1287                     66.0000   [ANONYMO(2009):
        20       301                     66.0000   RYDIN_Y(2012)379:2079
--------------------------------------------------------
Sum (all values):                    201513.0000
```
We have to remove ANON works: 
```
Create partition - Vertex labbels matching regular expression - ANONYMO
```
Partition 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    148917   99.4491    148917   99.4491 AL-BEITY_F(2019)4:001214
         1       825    0.5509    149742  100.0000 [ANONYMO(2003):
```
[No title captured]
```
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    148916   99.9993    148916   99.9993 AL-BEITY_F(2019)4:001214
         1         1    0.0007    148917  100.0000 [No title captured]
 ----------------------------------------------------------------
       Sum    148917  100.0000
```
Number of nodes = 148916      
+ 50 Indegree:
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1222                     94.0000   WORLD_H(2010):
         2      7902                     92.0000   SAMPSON_R(1997)277:918
         3      6528                     72.0000   GALEA_S(2005)26:341
         4      5624                     71.0000   WILLIAMS_D(2001)116:404
         5       818                     70.0000   RADLOFF_L(1977)1:385
         6      2691                     70.0000   UNITED_N(2014):
         7      1275                     68.0000   WORLD_H(2018):
         8      1613                     66.0000   VLAHOV_D(2007)84:I16
         9       295                     66.0000   RYDIN_Y(2012)379:2079
        10       743                     62.0000   ROUX_A(2010)1186:125
        11     17495                     62.0000   HECKATHO_D(1997)44:174
        12     20506                     58.0000   HARPHAM_T(2009)15:107
        13      2128                     58.0000   ISRAEL_B(1998)19:173
        14      3927                     56.0000   WORLD_H(2016):
        15      5837                     55.0000   WORLD_H(2014):
        16      3331                     53.0000   WORLD_H(2008):
        17     12214                     52.0000   ROUX_A(2001)91:1783
        18      2602                     52.0000   GALEA_S(2005)60:1017
        19      2275                     52.0000   WORLD_H(2015):
        20      2465                     51.0000   MACINTYR_S(2002)55:125
        21      1000                     48.0000   ROSS_C(2001)42:258
        22     11082                     48.0000   WORLD_H(2011):
        23       589                     47.0000   LINK_B(1995)35:80
        24      6037                     44.0000   UNITED_N(2015):
        25        81                     44.0000   WORLD_H(2013):
        26      4192                     44.0000   WORLD_H(2007):
        27     15324                     43.0000   WORLD_H(2012):
        28        82                     40.0000   WORLD_H(2020):
        29       313                     39.0000   WORLD_H(2017):
        30      9606                     39.0000   KRIEGER_J(2002)92:758
        31     16273                     38.0000   WORLD_H(2004):
        32     27410                     38.0000   WATTERS_J(1989)36:416
        33       308                     38.0000   VLAHOV_D(2002)79:S1
        34      4255                     37.0000   MITCHELL_R(2008)372:1655
        35       261                     37.0000   JACOBS_J(1961):
        36      2636                     36.0000   MASSEY_D(1993):
        37      2305                     36.0000   CUMMINS_S(2007)65:1825
        38       282                     36.0000   NORTHRID_M(2003)80:556
        39     13614                     35.0000   MCMICHAE_A(2000)78:1117
        40      5690                     35.0000   ROUX_A(2001)345:99
        41      5689                     35.0000   PICKETT_K(2001)55:111
        42     11574                     34.0000   UNITED_N(2012):
        43     10847                     34.0000   WORLD_H(2005):
        44      5342                     34.0000   EZEH_A(2017)389:547
        45     66308                     34.0000   HOLMBERG_S(1996)86:642
        46     10772                     33.0000   GORDON-L_P(2006)117:417
        47       151                     33.0000   CENTERS_F(2020):
        48     33595                     33.0000   HECKATHO_D(2002)49:11
        49      8114                     32.0000   WORLD_H(2002):
        50     31506                     32.0000   SAMPSON_R(1999)105:603
--------------------------------------------------------
Sum (all values):                    198783.0000
```
To extract network:
```
Partition - Indegree 
Info [1, 30]
Operations - Network + Partition - Extract - Subnetwork by the uinion of selected clusters [30-*]
```
File `CiteTopIndegree.net`      
Then we need to add information for the titles using R script:
```
setwd("O:/ANR HSE/ANR Projects/Sociodigger/Urban Health/Analysis/UrbanHealthSQ")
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
d <- description(netFile = 'CiteTopIndegree.net', csvFile = 'titlesIndegree.csv', T = T)
```
Got the file 'CiteTopIndegree.net'. Searched for the full descriptions, there are only 7. It was not easy to use the file, so I searched in 'titles.txt' file using VLOOP function. We will have to collect the needed data manually. 

## Citation network analysis 
### Boundary 
'DC.clu'
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    144152   96.2669    144152   96.2669         1
         1      5590    3.7331    149742  100.0000        28
 ----------------------------------------------------------------
       Sum    149742  100.0000
```
Indegree partition: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3969    2.6653      3969    2.6653 BERG_M(2022)15:2019391
         1    121548   81.6219    125517   84.2871 AL-BEITY_F(2019)4:001214
         2     14034    9.4241    *139551*  93.7112 MOORE_G(2015)350:h1258
         3      4174    2.8029    143725   96.5141 MINISTER_D(2014):
```
We would like to take all hits (5590 nodes) and all works which were cited more then 2 times. 
```
Indegree Partition - Binarize Partition - [3-*]
```
Result: 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    139551   93.7112    *139551*   93.7112 AL-BEITY_F(2019)4:001214
         1      9365    6.2888    148916  100.0000 ELO_S(2008)62:107
 ----------------------------------------------------------------
       Sum    148916  100.0000
```
We choose:
```
Partition DC 
Partition Indegree 
Partitions - Max
```
It turned out I have pertitions of different size ('DC.clu' is for original network), and I've changed the original partition by 
```
Partitions - Extract Subpartition (Second from first)
```
The result 
```

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    143364   96.2717    143364   96.2717 AL-BEITY_F(2019)4:001214
         1      5552    3.7283    148916  100.0000 BERG_M(2022)15:2019391
 ----------------------------------------------------------------
       Sum    148916  100.0000
```
Now I'm back to the procedures. I found an intersection between two partitions (534 works): 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    134533   90.3415    134533   90.3415 AL-BEITY_F(2019)4:001214
         1     14383    9.6585    148916  100.0000 ELO_S(2008)62:107
 ----------------------------------------------------------------
       Sum    148916  100.0000
```
Extract Boundary network 
```
Operations - Network + Partition
Extract Subnetwork
```
'CiteB.net' = 14383 nodes 

### SPC weights on network
Search for strong components [>=2], found 9 components: 
![image](https://user-images.githubusercontent.com/40298662/185007964-3358d0e5-dc0f-476f-b7b9-3fe91b72e098.png)
They are from the same volumes. Interesting case is Streatfield PK:     
[Malaria mortality in Africa and Asia: evidence from INDEPTH health and demographic surveillance system sites](https://www.tandfonline.com/doi/full/10.3402/gha.v7.25369) 
[Pregnancy-related mortality in Africa and Asia: evidence from INDEPTH Health and Demographic Surveillance System sites](https://www.tandfonline.com/doi/full/10.3402/gha.v7.25368)    
etc. 
Saved as 'CiteStrongComp'    

Preprint transformation 
```
10. Preprint Transformation of N8 (14407)
==============================================================================
Number of vertices (n): 14407
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 50648              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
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
'CiteMainPath.net' = 27 nodes 
![image](https://user-images.githubusercontent.com/40298662/185009358-d918755c-0924-4478-af35-eb7634e2df00.png)
Extract titles - 'titlesMP.xls'      

Key Routes:
```
Main Paths - Global Search - Key Routes [1-10] = 52 nodes 
Main Paths - Global Search - Key Routes [1-30] = 142 nodes
```
'CiteKeyRoutes1-10'     
![image](https://user-images.githubusercontent.com/40298662/185010139-53b1a5e8-3bd4-48df-b1a7-e71b8faea63b.png)     
'CiteKeyRoutes1-20'
![image](https://user-images.githubusercontent.com/40298662/185010471-b20fe94f-1338-44f3-809a-846f52686862.png)
Got titles     

### Islands 
[2-100]
```
         1        99    0.6872     13351   92.6702 CORBURN_J(2014)91:623
         2        14    0.0972     13365   92.7674 BALLARD_J(1991)119:417
         3        12    0.0833     13377   92.8507 DAVIS_A(2008)85:361
         4        12    0.0833     13389   92.9340 GUBA_E(1985):
         5        12    0.0833     13401   93.0173 GOLDBERG_D(1979)9:139
         6        11    0.0764     13412   93.0936 ROWE_C(2016)93:117
         7        11    0.0764     13423   93.1700 CASSELS_S(2020)97:609
         8        10    0.0694     13433   93.2394 CRIFASI_C(2018)95:383
         9         9    0.0625     13442   93.3019 WRIGHT_E(2019):62
        10         8    0.0555     13450   93.3574 ZENK_S(2006)83:195
        11         8    0.0555     13458   93.4129 HUANG_L(2010)87:337
        12         8    0.0555     13466   93.4685 FRANSE_C(2019)75:3689
        13         8    0.0555     13474   93.5240 FRIEDMAN_S(2014)24:304
        14         8    0.0555     13482   93.5795 COMPTON_W(2004)81:661
        15         7    0.0486     13489   93.6281 TOPP_L(2013)90:699
        16         7    0.0486     13496   93.6767 BAIRD_D(2003)188:100
        17         7    0.0486     13503   93.7253 FLENTJE_A(2016)93:997
        18         7    0.0486     13510   93.7739 JAWORSKY_D(2016)93:666
        19         7    0.0486     13517   93.8224 HEMBREE_C(2005)11:147
        20         7    0.0486     13524   93.8710 HIMSWORT_C(2015)51:589
```
'CiteMainIsland.net'    
'CiteIslands2-20.net' and 'CiteIslands2-20.clu'     
Got titles   
2 - Streatfield PK
3 - Asthma 
4 - Domestic violence 
5 - Drug users and HIV 
6 - Risks for MSM 
7 - Homiside, guns 