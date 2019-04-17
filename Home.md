Welcome to the namsor-tools-v2 wiki!

# gender 

If you append gender to a simple list of first and last names (ex. John|Smith), without any geographic context, the software will try to detect automatically the geographic context from the last name. 

## gender input (no geographic context)
```
John W.|Smith
Mary|Smith
Elena|Rossi
Robert|Durieux
```
## gender output

This is an example for gender output : 
```
#uid|firstName|lastName|likelyGender|likelyGenderScore|genderScale|rowId
uid2|Elena|Rossi|female|6.053053604522956|1.0|0
uid3|Robert|Durieux|male|7.339173503361962|-1.0|1
uid0|John W.|Smith|male|8.436845363426315|-1.0|2
uid1|Mary|Smith|female|4.349891771969253|1.0|3
```

