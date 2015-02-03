# Mass data import via file upload 
Extends: [[UC1]]

## Upload a csv-file and parse it as dictionary data
1. User chooses a file to upload  
2. System parses the file (get lexemes, wordforms, translations and various terms)
3. System validates the result
4. User ties parsed terms to those already in the dictionary
5. System saves parsed dictionary data

## Alternative scenarios:  
### A. Parsed term isn't present in the dictionary
### B. Parse result contains invalid data

## Acceptance criteria:
