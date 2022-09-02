[[Tasks|tasks]]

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
2 - Sutton - neonatal acute physiology (don't take)
3 - Asthma    
4 - Domestic violence    
5 - ? Injury (but the island is small, we don't take it)   
6 - Drug users and HIV     
7 - Risks for MSM      
8 - Homiside, guns      
9 - Problem Gambling, Poverty, Homelessness     
10 - Cancer, mammography screening     
11 - Hepatitis B, HIV, prevention       
12 - Older adults    
13 - Injection Drug Users    
14 - Sterile Syringes Sales    
15 - Eviction, drugs       
16 - Uterine Leiomyomata      
17 - Minority, MSM     
18 - Health of homeless people     
19 - Community health    
20 - Urban rats (!)     

## Keywords 
'WK.net' 
```
2-Mode Network
Number of vertices (n): 157996
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                112675              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 33              0
----------------------------------------------------------
```
Multiple lines - Single line 
```
2-Mode Network.
Number of vertices (n): 157996
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                112642              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=149742, Cols=8254
```
### Keywords indegree    
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1    149753                   3806.0000   health
         2    149755                   2763.0000   urban
         3    149821                   1240.0000   risk
         4    149803                   1118.0000   care
         5    149767                   1109.0000   city
         6    149810                    817.0000   use
         7    149935                    726.0000   community
         8    149842                    707.0000   social
         9    149942                    687.0000   hiv
        10    149765                    655.0000   study
        11    149814                    641.0000   environment
        12    149881                    626.0000   disease
        13    150123                    596.0000   population
        14    149816                    595.0000   state
        15    149775                    595.0000   public
        16    150204                    590.0000   woman
        17    149805                    578.0000   prevalence
        18    149798                    566.0000   factor
        19    149987                    563.0000   drug
        20    149871                    559.0000   mortality
        21    150051                    555.0000   behavior
        22    149972                    550.0000   child
        23    149804                    538.0000   neighborhood
        24    149813                    512.0000   disparity
        25    149919                    510.0000   adult
        26    150140                    501.0000   service
        27    149808                    491.0000   unit
        28    150079                    489.0000   new
        29    149766                    486.0000   impact
        30    149809                    454.0000   physical
        31    150094                    424.0000   prevention
        32    149924                    416.0000   american
        33    150013                    414.0000   analysis
        34    149797                    405.0000   infection
        35    149746                    404.0000   intervention
        36    149901                    403.0000   base
        37    150077                    399.0000   york
        38    149826                    392.0000   activity
        39    149860                    378.0000   association
        40    149933                    370.0000   user
        41    149834                    366.0000   policy
        42    149866                    354.0000   quality
        43    150251                    349.0000   program
        44    150197                    347.0000   determinant
        45    149893                    337.0000   area
        46    149925                    332.0000   african
        47    149844                    331.0000   mental
        48    149820                    318.0000   status
        49    150323                    310.0000   access
        50    149749                    306.0000   research
--------------------------------------------------------
Sum (all values):                    112642.000
```
### Keywords co-occurence network 
KK = (WK)T x WK 
```
Two-mode networks - Transpose two-mode 
Choose: Transposed, Original networks
Multiply networks    
``` 
'KK.net'
```
43. Multiplying N42 * N40 [1-Mode] (8254)
==============================================================================
Number of vertices (n): 8254
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         756212              0
Number of lines with value#1         306658              0
----------------------------------------------------------
Total number of lines               1062870              0
----------------------------------------------------------
Number of loops                        8254              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
Remove loops    

### KK net Islands [2-100]
```
Partition - Canonical partition - With decreasing frequences 
```
Table contains a lot of pairs and one island of 100 (in fact, larger) nodes: 
```
         0      8084   97.9404      8084   97.9404 process
         1       100    1.2115      8184   99.1519 intervention
         2         2    0.0242      8186   99.1762 cherkasky
         3         2    0.0242      8188   99.2004 angle
         4         2    0.0242      8190   99.2246 prefrontal
         5         2    0.0242      8192   99.2488 interviewing
         6         2    0.0242      8194   99.2731 staphylococcus
         7         2    0.0242      8196   99.2973 pylori
         8         2    0.0242      8198   99.3215 lanka
         9         2    0.0242      8200   99.3458 jarcho
        10         2    0.0242      8202   99.3700 weighted
```
![image](https://user-images.githubusercontent.com/40298662/185016403-f287de31-f4ca-4cbb-8d62-28b2accab2e7.png)
'KKMainIsland.net'   

### Keywords co-occurence network normalized 

We use fractional approach.  
`WK.net`   
```
2-Mode Network: Rows=149742, Cols=8254
```

Play macro norm2.mcr (first set - 149742) 
Normalized network Transpose 2-mode
Choose:
Transposed Normalized - as 1st     
Normalized - as 2nd Multiply         
`KKnorm.net`   
Removed the words "urban" and "health":
```
Network - Info - Vertex label -> Vertex number [searched for "urban" and "health", got numbers 11, 13]
Network - Transform - Remove - Selected vertcies 
```
Islands approach:
```
Islands - Generate network with islands
Islands - Line weights [2, 100] 
Partition - Canoncial partition - With decreasing frequences
```
Main island 100 nodes     
Draw
For better visualization: 
```
Arcs to edges - Bidirected only - SUM 
Network - Transform - Sort lines - Line values - Ascending
```
In the Draw menu: 
```
Options - Lines - Different Widths
Options - Lines - Grey scale   
```
Save as picture SVG, save file with coordinates. 
![image](https://user-images.githubusercontent.com/40298662/188234584-b205043a-7882-481d-95ff-9bd5de620929.png)

## Keywords for time periods 

Before the start, I needed to make some changes in the file Year_UrbanHealth.clu as Pajek read only 153 lines with years, and then other lines had '0'. I opened the file in TextPad and found out that the problem is with empty spaces in some lines. I put '0' to these lines, and also changed all the lines with some characters (such as 'WORLD') to '0s'. I'm cheking if there are problems with the file by looking at partition (see below) and using the Loop function in the window with clusterings in Pajek (there were 0 after some lines, and I went to that lines in the file). The new file is `Year_UrbanHealth_corr+.clu`. 
Compare: 
```
  Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
        * 0    * 149593   99.9005    149593   99.9005        49
      2003         2    0.0013    149595   99.9018        40
      2004         1    0.0007    149596   99.9025       151
      2005         1    0.0007    149597   99.9032        93
      2007         2    0.0013    149599   99.9045         5
      2008         1    0.0007    149600   99.9052         8
      2009         2    0.0013    149602   99.9065        96
      2010         1    0.0007    149603   99.9072        47
      2011         3    0.0020    149606   99.9092        33
      2012         5    0.0033    149611   99.9125         2
      2013         7    0.0047    149618   99.9172         3
      2014         6    0.0040    149624   99.9212        19
      2015         7    0.0047    149631   99.9259         6
      2016         7    0.0047    149638   99.9305        12
      2017         8    0.0053    149646   99.9359         7
      2018        12    0.0080    149658   99.9439         9
      2019        21    0.0140    149679   99.9579         1
      2020        30    0.0200    149709   99.9780        21
      2021        27    0.0180    149736   99.9960         4
      2022         6    0.0040    149742  100.0000        28
 ----------------------------------------------------------------
       Sum    149742  100.0000
```
And
```
   Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      4221    2.8188      4221    2.8188        49
      1514         1    0.0007      4222    2.8195     28430
      1603         1    0.0007      4223    2.8202    144731
      1604         1    0.0007      4224    2.8209    144730
      1651         1    0.0007      4225    2.8215     54531
      1689         1    0.0007      4226    2.8222     54544
      1712         1    0.0007      4227    2.8229    148435
      1722         1    0.0007      4228    2.8235    112215
      1732         1    0.0007      4229    2.8242     28565
      1765         1    0.0007      4230    2.8249    121258
      1776         1    0.0007      4231    2.8255     56191
      1779         1    0.0007      4232    2.8262     36444
...
```
To split the network into the time periods, we will use the partition of the years of the works. 
We take file with a 2-mode network and year clustering:      
`WK.net`    
`Year_UrbanHealth_corr+.clu`      
For `WK.net`, we make nework simplification first - remove multiple lines and loops (see in the above section).      
Then look info on network:    
```
2-Mode Network.
Number of vertices (n): 157996
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                112642              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=149742, Cols=8254
```
And the number of lines in `Year_UrbanHealth_corr+.clu` is 149742.   
So, we need to add the additional numer of lines to the `Year_UrbanHealth_corr+.clu` file to be able to operate with two files. We need to create Constant partition of the size of the 2nd more (8254) with value = 1:      
```
Partition - Create contstant partition - [8254] - [1]
```
Open     
Year_UrbanHealth_corr+.clu as the 1st partition     
Constant partition as the 2nd partition   
```
Partitions - Fuse partitions
``` 
Our 2nd partition is marked by '2024':
```
56. Fusion of C54 and C55 (157996)
==============================================================================
Dimension: 157996
The lowest value:     0
The highest value: 2024
```
Extract subnetwork according to partition. I choose 1990-2000 and 2024 (as they represent the keywords). 
```
Operations - Network + Partition - Extract - Subnetwork induced by union of selected clusters [1990-2000,2024].    
```
The resulting partition is: 
```
==============================================================================
57. Extracting from C56 vertices determined by C56 [1990-2000,2024] (34773)
==============================================================================
Dimension: 34773
The lowest value:  1990
The highest value: 2024

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
      1990      1262    3.6293      1262    3.6293 JETTE_M(1990)13:555
      1991      1376    3.9571      2638    7.5863 HIRSCHAU_S(1991)21:279
      1992      1624    4.6703      4262   12.2566 TIBBALDS_F(1992):
      1993      1800    5.1764      6062   17.4331 HALL_P(1993)25:275
      1994      1973    5.6739      8035   23.1070 ROEDIGER_D(1994):
      1995      2195    6.3124     10230   29.4194 LINK_B(1995)35:80
      1996      2537    7.2959     12767   36.7153 CERVERO_R(1996)30:361
      1997      2806    8.0695     15573   44.7847 STONE_D(1997):
      1998      3341    9.6080     18914   54.3928 KASLOW_N(1998)66:533
      1999      3477    9.9991     22391   64.3919 JONAS_A(1999):3
      2000      4128   11.8713     26519   76.2632 BARTON_H(2000):
      2024      8254   23.7368     34773  100.0000 process
 ----------------------------------------------------------------
       Sum     34773  100.0000
```
Then we need to make a 2-mode partition:
```
Network - 2-mode networks - Partition into 2 modes
```
The result: 
```
58. 2-Mode partition of N32 (34773)
==============================================================================
Dimension: 34773
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     26519   76.2632     26519   76.2632 BARTON_H(2000):
         2      8254   23.7368     34773  100.0000 process
 ----------------------------------------------------------------
       Sum     34773  100.0000
```
Binarise this partition 
```
Partition - Binarise partition, so that the works will be in cluster [1]
```
The result: 
```
59. Binarized C58 [1] (34773)
==============================================================================
Dimension: 34773
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      8254   23.7368      8254   23.7368 process
         1     26519   76.2632     34773  100.0000 BARTON_H(2000):
 ----------------------------------------------------------------
       Sum     34773  100.0000
```
Input degree partition
```
Network - Create partition - Degree - Input
```
The result: 
```
60. Input Degree Partition of N32 (34773)
==============================================================================
Dimension: 34773
The lowest value:    0
The highest value: 245

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     33170   95.3901     33170   95.3901 BARTON_H(2000):
         1       922    2.6515     34092   98.0416 newborn
         2       249    0.7161     34341   98.7577 process
         3       124    0.3566     34465   99.1143 accessibility
         4        69    0.1984     34534   99.3127 provider
         5        53    0.1524     34587   99.4651 maternal
...
```
Then we take all the works which are included to our reduced dataset (26519 works) and all keywords which has connections to these works (which are not included to cluster 0 in indegree partition). We choose:      
Binarized partition as 1st      
Input degree partition as 2nd     
```
Partitions - Max of 2 partitions
```
The result: 
```
61. Max of C59 and C60 (34773)
==============================================================================
Dimension: 34773
The lowest value:    0
The highest value: 245

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      6651   19.1269      6651   19.1269 neonatal
         1     27441   78.9147     34092   98.0416 BARTON_H(2000):
         2       249    0.7161     34341   98.7577 process
         3       124    0.3566     34465   99.1143 accessibility
         4        69    0.1984     34534   99.3127 provider
         5        53    0.1524     34587   99.4651 maternal
         6        29    0.0834     34616   99.5485 evaluation
         7        27    0.0776     34643   99.6261 participation
         8        22    0.0633     34665   99.6894 challenge
         9        14    0.0403     34679   99.7297 implementation
...
```
Take all exept for cluster 0 - these are the keywords which are not attached to the works published in 1990-2000. 
```
Operations - Network + Partitions - Extract - Subnetwork induced by union of selected clusters [1-*] 
```
The network
```
Info on 2-Mode Network 33. Extracting N32 according to C61 [1-*] (28122)
==============================================================================
2-Mode Network.
Number of vertices (n): 28122
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5378              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=26519, Cols=1603

```
saved as `WK_1990-2000.net`

Then we can look at the indegree (top-20): 
```
12. Input Degree of N33 (28122)
==============================================================================
Dimension: 28122
The lowest value:                         0.0000
The highest value:                      245.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     26530                    245.0000   health
         2     26532                    162.0000   urban
         3     26564                    106.0000   care
         4     26734                     69.0000   new
         5     26540                     65.0000   city
         6     26732                     57.0000   york
         7     26675                     49.0000   child
         8     26578                     48.0000   risk
         9     26574                     47.0000   state
        10     26654                     46.0000   hiv
        11     26611                     44.0000   disease
        12     26769                     37.0000   service
        13     26607                     35.0000   mortality
        14     26794                     33.0000   woman
        15     26559                     33.0000   infection
        16     27226                     31.0000   aid
        17     26586                     31.0000   policy
        18     26547                     31.0000   public
        19     26683                     30.0000   drug
        20     26571                     30.0000   use
```

## Keywords co-occurence networks normalized 
Everything is done in the same way as with the original `WK.net`, for networks:     
`WK_1990-2000.net`      
`WK_2001-2010.net`       
`WK_2011-2020.net`     
`WK_2021-2022.net`    
Network is simplified (remove loops and multiple lines), normalized, transposed, multiplied, loops are again removed. The words "urban" and "health" are removed, Islands approach is used, Main island is extracted (Fruchterman-Reingold layout), arcs to edges (sum), lines sorted. Net files are saved with coordinates. Pictures are saved in SVG.    
`WK_1990-2000.net`: line values are multiplied by 5 for better vizualization  
Pictues in Pajek:       
1      
![image](https://user-images.githubusercontent.com/40298662/188239476-25841cb6-3ac1-44c6-8f15-7cce6314ccd3.png)
2     
![image](https://user-images.githubusercontent.com/40298662/188239446-6d039dd1-a88a-4f7c-a249-85194cbd4343.png)
3       
![image](https://user-images.githubusercontent.com/40298662/188239394-9abeba81-5352-4b66-bb39-943ff0e062a3.png)
4      
![image](https://user-images.githubusercontent.com/40298662/188240359-518d86ba-dfa1-4c22-94b6-e3785c4cd688.png)




