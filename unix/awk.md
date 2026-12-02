## Gawk
### GAWK can get things sorted pretty quickly 

#### a simple example. comma as delimiter for comma delimited file. print the 11th entry, and select number entries and sort them
```
awk -F',' '{ print $11}' 'mydata.csv' | awk '/^[0-9-]+$/' | sort 
```

#### look for line contains 5677, remove the quote, and print the substring starting from the 6th character, and sort the output.
```
awk '/5677/' my.json  | awk '{ gsub(/"/,""); print $2}' | awk '{ print substr($0,6)}' | sort
```
