# Mass data import via file upload 
Extends: [[UC1]]

## Upload a csv-file and parse it as dictionary data
1 User uploads a file  
2 System parses the file (get lexemes, wordforms, translations and various terms) and validates the result  
3 System displays initial parsing result  
4 User ties parsed terms to those already in the dictionary  
5 System saves parsed dictionary data  

## Alternative scenarios:  
### A. Parsed term isn't present in the dictionary
### B. Parse result contains invalid data
Instead of 3.  
System displays a list of errors, detected in file (=> END)  

[[UC1_J Tests]]