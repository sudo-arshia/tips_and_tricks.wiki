# Examples For Awk Command In Text Processing

In the previous post, we talked about the `sed` command and saw many examples of using it in text processing. We also discussed its limitations. Sometimes, you need something more powerful that gives you greater control over data processing. This is where the `awk` command comes in.

The `awk` command, or specifically GNU `awk`, provides a scripting language for text processing. With `awk`, you can do the following:

- Define variables.
- Use string and arithmetic operators.
- Utilize control flow and loops.
- Generate formatted reports.

In fact, you can process log files containing millions of lines to produce readable reports that are beneficial to you.

## Awk Options

The `awk` command is used in the following format:

```
$ awk options program file
```

`awk` can take the following options:

- `-F fs`: To specify a file separator.
- `-f file`: To specify a file that contains the `awk` script.
- `-v var=value`: To declare a variable.

In the following sections, we will see how to process files and print results using `awk`.

## Read AWK Scripts

To define an `awk` script, use braces surrounded by single quotation marks like this:

```
$ awk '{print "Welcome to the awk command tutorial"}'
```

If you type anything, it will return the same welcome string that we provided. To terminate the program, press `Ctrl+D`. Don't panic; the best is yet to come.

## Using Variables

With `awk`, you can process text files. `awk` assigns some variables for each data field found:

- `$0` for the whole line.
- `$1` for the first field.
- `$2` for the second field.
- `$n` for the nth field.

By default, the whitespace character (space or tab) is the default separator between fields in `awk`. Check out this example to see how `awk` processes it:

```
$ awk '{print $1}' myfile
```

The above example prints the first word of each line. Sometimes, the separator in some files is not space or tab but something else. You can specify it using the `-F` option:

```
$ awk -F: '{print $1}' /etc/passwd
```

This command prints the first field in the `passwd` file. We use the colon as a separator because the `passwd` file uses it.

## Using Multiple Commands

To run multiple commands, separate them with a semicolon like this:

```
$ echo "Hello Tom" | awk '{$2="Adam"; print $0}'
```

The first command makes the second field (`$2`) equal to "Adam". The second command prints the entire line.

## Reading the Script From a File

You can type your `awk` script in a file and specify that file using the `-f` option.

Suppose our file contains this script:

```
{print $1 " home at " $6}
```

We can run `awk` as follows:

```
$ awk -F: -f testfile /etc/passwd
```

Here we print the username and their home path from `/etc/passwd`, and we specify the separator with `-F` as a colon.

You can structure your `awk` script file like this:

```
{
    text = $1 " home at " $6
    print text  
}
```

Then run it as:

```
$ awk -F: -f testfile /etc/passwd
```

## Awk Preprocessing

If you want to perform some preprocessing before executing the main `awk` program, you can use the `BEGIN` block. The commands in the `BEGIN` block are executed before processing the input file.

Here's an example:

```bash
$ awk 'BEGIN {print "Processing started"} {print $0} END {print "Processing finished"}' myfile
```

In this example, the `BEGIN` block prints "Processing started" before processing the file, the main block `print $0` prints each line of the file, and the `END` block prints "Processing finished" after processing the file.

## Awk Conditionals

You can use conditionals in `awk` to perform different actions based on specific conditions. The general syntax is:

```bash
if (condition) {
    # Actions to perform if the condition is true
} else {
    # Actions to perform if the condition is false
}
```

Here's an example that prints whether a number is even or odd:

```bash
$ echo "2 5 8 3 6" | awk '{if ($1 % 2 == 0) print $1 " is even"; else print $1 " is odd"}'
```

In this example, the `if` statement checks if the number in the first field (`$1`) is divisible by 2. If it is, it prints that the number is even; otherwise, it prints that the number is odd.

## Awk Loops

You can use loops in `awk` to repeat a set of actions multiple times. `awk` supports `while`, `do-while`, and `for` loops.

Here's an example of using a `for` loop to print numbers from 1 to 5:

```bash
$ awk 'BEGIN {for (i = 1; i <= 5; i++) print i}' /dev/null
```

In this example, the `for` loop initializes the variable `i` to 1, executes the loop as long as `i` is less than or equal to 5, increments `i` by 1 after each iteration, and prints the value of `i`.

## Awk Functions

`awk` provides various built-in functions that you can use to perform specific tasks. Some common functions include `length()`, `tolower()`, `toupper()`, `substr()`, `match()`, `split()`, `sprintf()`, and `getline()`.

Here's an example that uses the `length()` function to print the length of each line:

```bash
$ awk '{print "Length of line " NR " is " length($0)}' myfile
```

In this example, `NR` represents the current line number, and `length($0)` returns the length of each line (`$0` represents the whole line).

## Awk Regular Expressions

Regular expressions are powerful patterns that allow you to match and manipulate text. `awk` supports regular expressions for pattern matching and string manipulation.

Here's an example that prints lines containing the word "hello":

```bash
$ awk '/hello/ {print}' myfile
```

In this example, the pattern `/hello/` matches any line that contains the word "hello," and `print` prints the matched lines.

## Awk Arrays

`awk` supports arrays, which are useful for storing and manipulating data. Arrays in `awk` are associative arrays, meaning you can use string or numeric values as indices.

Here's an example that counts the occurrences of each word in a file:

```bash
$ awk '{for (i = 1; i <= NF; i++) count[$i]++} END {for

 (word in count) print word, count[word]}' myfile
```

In this example, the `for` loop iterates over each field (`NF` represents the number of fields), and the `count[$i]++` statement increments the count of each word (`$i`) in the `count` array. Finally, the `END` block prints each word and its count.

These are just a few examples of what you can do with `awk`. It is a powerful text processing tool with many features and capabilities. Feel free to explore the `awk` documentation or ask specific questions if you need further assistance.