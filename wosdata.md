We tried to ways to collect the data from WoS
# Data 1
We used the following search query and got the following results: 
```
"Urban health" 5508 
"Urbanism for health" – no 
"Urban planning for health promotion*" – no 
"Health-saving environment*" – 4 
"Barrier-free environment*" – 85 
((("Public health") OR ("Mental health") OR ("Medical prevention*")) AND (("Urban health") OR ("Urbanism for health") OR ("Urban planning for health promotion*") OR ("Health-saving environment*") OR ("Barrier-free environment*"))) – 1920 
```
![image](https://user-images.githubusercontent.com/40298662/184673495-28ad9574-1fa1-4ed0-9b9a-8fc21bd567f0.png)

"Public health" OR "Mental health" OR "Medical prevention*" were used jointly with the words for Urban healts as they are too broad. However, the result of 1920 papers showed that they are included to the sample of 5508 papers on "Urban health".      
The final list of descriptions is 5597 papers.     

Made the file with all descriptions using: 
```
setwd("O:/ANR HSE/ANR Projects/Sociodigger/Здоровые города/WoSfiles/urbanHealth")
files <- dir()
files
if (is.element(el = "CompleteUrbanHealth.txt", set = files) == TRUE) file.remove("CompleteUrbanHealth.txt")
for (i in 1:length(files)){
  tmp <- readLines(files[i])
  cat(tmp, file = "CompleteUrbanHealth.txt", sep = "\n", append = TRUE)
}
```
The final complete file is `CompleteUrbanHealth.txt`. 

# Data 2
We searched for the "Journal of Urban Health" in all fields and got 2179 papers. In the sorting (on the left in WoS) we checked that there is one paper from another journal, and 4 are from the same journal titled differently: 
![image](https://user-images.githubusercontent.com/40298662/184673261-4dd71eb9-e72e-4f6a-9524-00256646ae35.png)

Made the file with all descriptions using:  
```
setwd("O:/ANR HSE/ANR Projects/Sociodigger/Здоровые города/WoSfiles/JoUH")
files <- dir()
files
if (is.element(el = "CompleteJoUH.txt", set = files) == TRUE) file.remove("CompleteJoUH.txt")
for (i in 1:length(files)){
  tmp <- readLines(files[i])
  cat(tmp, file = "CompleteJoUH.txt", sep = "\n", append = TRUE)
}
```
The final complete file is `CompleteJoUH.txt`.  