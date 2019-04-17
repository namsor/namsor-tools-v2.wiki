Welcome to the namsor-tools-v2 wiki!

# understanding classification output
Each classifier will output a SCORE, which is based on the relative probability between the predicted value and the second best alternative. 

# classifiers : gender, origin, diaspora, US 'race'/ethnicity 
## gender 

### inferring gender from names, with no geographic context
If you append gender to a simple list of first and last names (ex. John|Smith), without any geographic context, the software will try to detect automatically the geographic context from the last name. 

Input :
```
John W.|Smith
Mary|Smith
Elena|Rossi
Robert|Durieux
```
Output :
```
#uid|firstName|lastName|likelyGender|likelyGenderScore|genderScale|rowId
uid2|Elena|Rossi|female|6.053053604522956|1.0|0
uid3|Robert|Durieux|male|7.339173503361962|-1.0|1
uid0|John W.|Smith|male|8.436845363426315|-1.0|2
uid1|Mary|Smith|female|4.349891771969253|1.0|3
```

