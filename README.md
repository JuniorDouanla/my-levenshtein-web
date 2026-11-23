# Welcome to My Levenshtein Web
***

## Task
this project is to implement a simplified version of the Levenshtein algorithm. The function must compare two strings of identical length character by character, count the number of differences between them, and return `-1` if the strings do not have the exact same size.

## Description
To solve this problem, the `my_levenshtein` function first checks whether the lengths of the two input strings match. If they are equal, it iterates simultaneously through both strings from index `0` to the end, incrementing a difference counter every time two characters at the same position do not match.

## Installation
This project is written in standard JavaScript and does not require any external dependencies or third-party packages. Simply clone the repository onto your local machine to access the source file.

## Usage
TODO - How does it work?
You can import or include the `my_levenshtein` function in your script and call it by passing two string arguments:

```javascript
my_levenshtein("GGACTGA", "GGACTGA"); // returns 0
my_levenshtein("ACCAGGG", "ACTATGG"); // returns 2
my_levenshtein("GGACGGATTCTG", "AGG"); // returns -1
```

### The Core Team


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
