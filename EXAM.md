#### Q1. Which `awk` command would calculate the sum of the values in the fifth column of a tab-separated file, and also print the total count of lines where the value in the fifth column is greater than 5?

- [ ] `awk 'BEGIN {FS="\t"} {sum+=$5; if($5>5) lineCount++} END {print sum, lineCount}' file.tsv`
- [ ] `awk '{for(i=1; i<=NF; i++) if($5>5) lineCount++; sum+=$5} END {print sum, lineCount}' file.tsv`
- [x] `awk -F"\t" '{if($5>5) lineCount++; sum+=$5} END {print sum, lineCount}' file.tsv`
- [ ] `awk '{sum+=$5; if($5>5) print lineCount++} END {print sum, lineCount}' file.tsv`

#### Q2. What would the following script's output be if executed with the argument "Hello"?

```bash
#!/bin/bash
name=$1
if [[ "$name" == "Hello" ]]; then
    echo "Greetings, friend!"
elif [[ -z "$name" ]]; then
    echo "You didn't say anything."
else
    echo "Hello, $name"
fi
```

- [ ] "Hello, Hello"
- [x] "Greetings, friend!"
- [ ] "You didn't say anything."
- [ ] The script will fail to execute.

#### Q3. How would you recursively change the permissions of all directories to 755 and files to 644 in the current directory, except for directories named "confidential" and files named "secret.txt"?

- [ ] `chmod -R 755 . && chmod -R 644 . && chmod 700 $(find . -name "confidential") && chmod 600 $(find . -name "secret.txt")`
- [x] `find . -type d -not -name "confidential" -exec chmod 755 {} \; && find . -type f -not -name "secret.txt" -exec chmod 644 {} \;`
- [ ] `chmod 755 $(find . -type d -not -name "confidential") && chmod 644 $(find . -type f -not -name "secret.txt")`
- [ ] `find . -type d -name "confidential" -exec chmod 755 {} \; && find . -type f -name "secret.txt" -exec chmod 644 {} \;`

#### Q4. How could you correct the error in this script?

```bash
#!/bin/bash
file="/path/to/file.txt"
if [ -e $file ]
then
    echo "File exists"
else
    echo "File does not exist"
fi
```

- [ ] Replace the `if [ -e $file ]` line with `if [ -f $file ]`
- [ ] Add the `-z` flag in the `if` condition to check for a zero-length string
- [x] Enclose `$file` in double quotes in the `if` condition: `if [ -e "$file" ]`
- [ ] Replace `if [ -e $file ]` with `if [[ $file ]]`

#### Q5. Consider the following line of a Bash script:

```bash
str="The quick brown fox jumped over the lazy dog"
```

How would you use Bash string manipulation to extract "brown fox jumped over"?

- [ ] `echo "${str:10:21}"`
- [x] `echo "${str:10:20}"`
- [ ] `echo "${str:9:20}"`
- [ ] `echo "${str:10:19}"`