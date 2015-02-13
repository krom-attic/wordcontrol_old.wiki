# Delete a word
Extends: [[UC1]]

## Delete a wordform
1. User selects a wordform to delete
2. System marks wordform as deleted https://github.com/kromkrom/wordcontrol/issues/9

## Alternative scenarios
### A. Deleted wordform is the last of a lexeme
After 1:  
1. System marks the lexeme as deleted (=> 2.)

### B. Lexeme to be deleted has some relations
Instead of A1:
1. System interrupts the deletion (=> END)

[[UC1_D Tests]]
