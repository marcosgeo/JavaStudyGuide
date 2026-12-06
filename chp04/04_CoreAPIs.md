# Chapter 4 -  Core APIs
  - handling date, time, text numeric and boolean values
  - working with Arrays and Collections

In the context of an application programming interface (API), an interface refer to 
a group of classes or Java interface definitions giving us access to functionality.

In this chapter, we learn about many core data structures in Java, along with the most 
common APIs to access them. For example, `String` and `StringBuilder`, along with their 
associated APIs, are used to create and manipulate text data. Then we cover arrays.
Finally, we explore math and date/time APIs.


[Creating and Manipulating Strings](#creating-and-manipulating-strings)

[Formatting Values](#formatting-values)

[Using the StringBuilder Class](#using-the-stringbuilder-class)

[Understanding Arrays](#understanding-arrays)

[Calculating with Math APIs](#math-apis)

[Working with Dates](#working-with-dates-and-times)


## Creating and Manipulating Strings

The `String` class is such a fundamental class that we'd be hard-pressed to write 
code without it. After all, we can't even write a `main()` method without using the 
`String` class. A _string_ is basically a sequence of characters; here's an example:
```
String name = "Fluffy";
```

As we learned in Chapter 1, "Building Blocks", this is an example of a reference 
type. We also learned that reference types are created using the `new` keyword. Why 
the above string doesn't use the `new` keyword? In Java, these two snippets both 
create a `String`:
```
String name = "Fluffy";
String name = new String("Fluffy");
```

Both give us a reference variable named `name` pointing to the `String` object 
"Fluffy". The are subtly  different, as we see later in this chapter. For now, 
we just need to remember that the `String` class is special and doesn't need to 
be instantiated with `new`.

Further, text block are another way of creating a `String`. To review, this text 
bloc is the same as the previous variables:
```
String name = """
    Fluffy"""
```

Since a `String` is a sequence of character, it won't be a surprise to know that 
it implements the interface `CharSequence`. This interface is a general way of 
representing several classes, including `String` and `StringBuilder`. We will learn 
more about interface on Chapter 7, "Beyond Classes".

In this section, we look at concatenation, common methods, and method chaining.

[back to top](#chapter-4----core-apis)

### Concatenating

In [Chapter 2, "Operators"](../chp02/02_Operators.md), we learned to add numbers. 
1 + 2 is clearly 3. But what is "1" + "2"? It is "12" because Java combines the 
two `String` objects. Placing on `String` before the other `String` and combining 
them is called string _concatenation_. With concatenation the (+) operator can be 
use in two ways within the same line of code. There aren't a lot of rules to know 
for this, but we have to know them well:
1. If both operands are numeric, `+` means numeric addition.
2. If either operand is a `String`, `+` means concatenation.
3. The expression is evaluated left to right.

Now let's look at some examples:
```
System.out.println(1 + 1);              // 3
System.out.println("a" + "b");          // ab
System.out.println("a" + "b" + 3);      // ab3
System.out.println(1 + 2 + "c");        // 3c
System.out.println("c" + 1 + 2);        // c12
System.out.println("c" + null);         // cnull
```

The first example uses the first rule. Both operands are number, so we use normal 
addition. The second example is simple string concatenation, described in the second 
rule. The quotes for the `String` are only used in code; they don't get output.

The third example combines the second and third rules. Since we start on the left, 
Java figures out what "a" + "b" evaluates to, "ab". Then Java looks at the remaining 
expression of "ab" + 3. the second rule tell us to concatenate since on of the operands 
is a `String`.

In the forth example, we start with the third rule, which tells us to consider 1 + 2. 
Both operands are numeric, so the first rule tells us the answer is 3. Then we have 
3 + "c", which uses the second rule to give us "3c".

The fifth example shows the importance of the third rule. First we have "c" + 1, 
which uses the second rule to give us "c1". Then we have "c1" + 2, which uses the 
second rule again to give us "c12".

Finally, the last example show how `null` is represented as a string when concatenated 
or printed, givin us "cnull".

There is one more thing to know about concatenation. In this example, we just have 
to remember what `+=` does. Keeping in mind that, s += "2" means the same thing as 
s = s + "2".
```
4: var s = "1";             // s currently holds "1"
5: s += "2";                // s currently holds "12"
6: s += 3;                  // s currently holds "123"
7: System.out.println(s);   // 123
```

On line 5, we are "adding" two strings, which means we concatenate them. Line 6 
tries to trick us by adding a number, but it's just like we wrote s = s + 3. We 
know that a string "plus" anything else means to use concatenation.


### Important String Methods

The `String` class has dozens of methods. Luckily, we need to know only a handful 
of them for or real world daily programming tasks. For all these methods, we need 
to remember that a string is a sequence of characters and Java counts from 0 when 
indexed. Figure 4.1 shows how each character in the string "animals" is indexed.

![indexing for a string](img/indexing_for_string.png)

**Figure 4.1: Indexing for a string**

We also need to know that a `String` is immutable, or unchangeable. This means 
calling a method on a `String` will return a different `String` object rather than 
changing the value of the reference. In this chapter, we use immutable objects. In 
[Chapter 6](../chp06/06_ClassDesign.md), "Class Design", we learn how to create 
immutable objects for ourselves.

Let's look at a number of methods from `String` class. Many of them are straight-
forward, so we won't discuss them at length. We need to know how to use these methods.

**String methods**
- [length](#determining-the-length): returns the number of characters of a string.
- [charAt](#getting-a-single-character): returns the character at specific position.
- [indexOf](#finding-an-index): returns the index of a string or character.
- [substring](#getting-a-substring): returns parts of a string.
- [toLowerCase](#adjusting-case): returns a new string with all characters in lower case.
- [toUpperCase](#adjusting-case): returns a new string with all characters in upper case.
- [equals](#checking-for-equality): checks whether two String objects are equals.
- [equalsIgnoreCase](#checking-for-equality): checks whether two String objects are 
    equals ignoring case.
- [startsWith](#searching-for-substrings): checks if a string starts with a provided value.
- [endsWith](#searching-for-substrings): checks if a string ends with a provided value.
- [contains](#searching-for-substrings): looks for matches of a value anywhere in a string.
- [replace](#replacing-values): does a simple search and replace on the string.
- [trim](#removing-whitespace): removes whitespace from the beginning and the end of string.
- [strip](#removing-whitespace): same as `trim` but supports Unicode.
- [stripLeading](#removing-whitespace): removes whitespace from the beginning.
- [stripTrailing](#removing-whitespace): removes whitespace from the end.
- [indent](#working-with-indentation): add the same number of blank space to the 
    beginning of each line.
- [stripIndent](#working-with-indentation): removes all leading incidental whitespace.
- [translateEscapes](#translating-escapes): takes literal chars, `\\t`, and transform 
    into escaped string, `\t`.
- [isEmpty](#checking-for-empty-or-blank-strings): check if a string is zero length.
- [isBlank](#checking-for-empty-or-blank-strings): check if a string contains only whitespace 
    characters.




#### Determining the Length

The method `length()` return the number of characters in the `String`. The method 
signature is as follows:
```
public int length()
```

The following code shows how to use `length()`:
```
var name = "animals";
System.out.println(name.length());    // 7
```

Wait. Is outputs 7? The count didn't start from 0? The difference is that zero 
counting happens only when we are using indexes or positions within a list. When 
determining the total size or length, Java uses normal counting again.

[String methods](#important-string-methods)


#### Getting a Single Character

The method `charAt()` let's query the string to find out what character is at a 
specific index or position. The method signature is as follows:
```
public char charAt(int index)
```

The following code shows how to use `charAt()`:
```
var name = "animals";
System.out.println(name.charAt(0));     // a
System.out.println(name.charAt(6));     // s
System.out.println(name.charAt(7));     // exception
```

Since indexes start counting with 0, `charAt(0)` returns the "first" character in 
the sequence. Similarly, `charAt(6)` returns the "seventh" character in the sequence. 
However, `charAt(7)` is a problem. It asks for the "eighth" character in the sequence, 
but there are only seven characters present. When something goes wrong that Java doesn't 
know how to  deal  with,  it  throws  an  exception, as shown here. 
```
java.lang.StringIndexOutOfBoundsException: String index out of range: 7
```

We will learn about exceptions in [Chapter 11](../chp11/11_ExceptionsAndLocalization.md), 
"Exceptions and Localization".

[String methods](#important-string-methods)


#### Finding an Index

The method `indexOf()` looks at the characters in the string and finds the first 
index that matches the desired value. The `indexOf` method can work with an individual 
character or a whole `String` as input. It can also start from a request position. 
Remember that a `char` can be passed to an `int` parameter type. Normally we will 
only see a `char` passed to the parameters named `ch`. The method signatures are 
as follows.
```
public int indexOf(int ch)

public int indexOf(int ch, in fromIndex)
public int indexOf(String str)
public int indexOf(String str, int fromIndex)
```

The following code shows us how to use `indexOf()`:
```
var name = "animals";
System.out.println(name.indexOf('a'));        // 0
System.out.println(name.indexOf("al"));       // 4
System.out.println(name.indexOf('a', 4));     // 4
System.out.println(name.indexOf("al", 5));    // -1
```

Since indexes begin with 0, the first 'a' matches at that position. The second 
statement looks for a more specific string, so it matches later. The third statement 
says java shouldn't even look at the characters until it gets to index 4. The final 
statement doesn't  find anything because it starts looking after the matched occurred. 
Unlike `charAt()`, the `indexOf()` method doesn't throw an exception if it can't find 
a match, instead it returns -1. Because indexes start with 0, the caller knows that 
-1 couldn't be a valid index. This makes it a common value for a method to signify 
to the caller that no match is found.

[String methods](#important-string-methods)


#### Getting a Substring

The method `substring()` also looks for character in a string. It returns parts of 
the string. The first parameter is the index to start with for the returned string. As 
usual, this is a zero-based index. The is an optional second parameter, which is the 
end index we want to stop at.

Notice that we said "stop at" rather than "include". This means the `endIndex` parameter 
is allowed to be one past the end of the of the sequence if we want to stop at the end 
of the sequence. That would be redundant, though, since we could omit the second parameter 
entirely in that case. In our own code, we want to avoid this redundancy. The method 
signature are as follows:
```
public String substring(int beginIndex)
public String substring(int beginIndex, int endIndex)
```

The following code shows how to use `substring()`:
```
var name = "animals";
System.out.println(name.substring(3));                    // mals
System.out.println(name.substring(name.indexOf('m')));    // mals
System.out.println(name.substring(3, 4));                 // m
System.out.println(name.substring(3, 7));                 // mals
```

The `substring()` method a trickiest method. The first example says to take the 
characters starting with index 3 through the end, which gives us "mals". The second 
example does the same  thing , but it call `indexOf()` to get the index rather than 
hard-coding it. This is a common practice when coding because we may not know the 
index in advance.

The third example say to take the characters starting with index 3 until, but not 
including, the character at index 4. This is a complicated   way of saying we want a 
`String` with on character: the one at index 3. This results in "m". The final example 
says to take the characters starting with index 3 until  we get  to  index  7.  Since 
index 7 is the same as the end of string, it is equivalent to the first example.

Another examples:
```
System.out.println(name.substring(3, 3));     // empty string
System.out.println(name.substring(3, 2));     // exception
System.out.println(name.substring(3, 8));     // exception
```

The first example in this set print an empty string. The request is for the characters 
starting with index 3 until we get to index 3. Since we start and end with the same index, 
there are no character in between. The second example in this set throws an exception 
because the indexes can't be backward. Java knows perfectly well that it will never get 
to index 2 if it starts with index 3. The third example says to continue until the eighth 
character. There is no eighth position, so Java throws an exception.

[String methods](#important-string-methods)


#### Adjusting Case

These methods act exactly as the sound. They make it easy to convert data. The method 
signatures are as follows:
```
public String toLowerCase()
public String toUpperCase()
```

The following code shows how to use these methods:
```
var name = "animals";
System.out.println(name.toUpperCase());     // ANIMALS
System.out.println("Abc123".toLowerCase()); // abc123
```

These method dow what the say. Te `toUpperCase()` method converts any lowercase 
characters to uppercase in the returned string. The `toLowerCase()` method converts 
any uppercase characters to lowercase in the returned string. These methods leave 
alone any characters other than letters. Also, remembering that strings are immutable, 
the original string stays the same.

[String methods](#important-string-methods)


#### Checking for Equality

The `equals()` method checks whether two `String` objects contain exactly the same 
characters in the same order. The `equalsIgnoreCase()` method checks whether two String 
objects contain the same characters, with the exception that it ignores the character's 
case. The method signatures are as follows:
```
public boolean equals(Object obj)
public boolean equalsIgnoreCase(String str)
```

Notice that `equals()` takes an `Object` rather than a `String` as parameter. This 
is because the method is the same for all objects. If we pass in something that isn't 
a `String`, it will just return `false`. By contrast, the `equalsIgnoreCase()` method 
only applies to `String` objects, so it can take the more specific type as the param.

In Java, `String` values are case-sensitive. That means "abc" and "ABC" are considered 
different values. With that in mind, the following code shows how to use these methods:
```
System.out.println("abc".equals("ABC"));            // false
System.out.println("ABC".equals("ABC"));            // true
System.out.println("Abc".equalsIgnoreCase("aBC"));  // true
```

This examples should be fairly intuitive. In the first example, the values aren't 
exactly the same. In the second, they are exactly the same. In the third, they differ 
by some cases, but it is okay because we called the method that ignores differences 
in case.

---
**Overriding _toString()_, _equals()_, and _hashCode()_**

Knowing how to properly override `toString()`, `equals(Object)`, and `hashCode()` is 
important for a Java developer. 
* _toString()_: this method is called when we try to print an object or concatenate 
    the object with a String. It is commonly overridden with a version that prints
    a unique description of the instance using its instance fields.
* _equals(Object)_: this method is used to compare objects, with the default 
    implementation just using the (==) operator. We should override the `equals(Object)` 
    method any time we want to conveniently compare elements for equality, especially if 
    this requires checking numerous fields.
* _hashCode()_: any time we override `equals(Object)`, we must override `hashCode()` 
    to be consistent. This means that for any two objects, if `a.equals(b)` is `true`, 
    then `a.hashCode() == b.hashCode()` must also be `true`. If the are not consistent, 
    this could lead to invalid data and side effects in hash-based collections such 
    as `HashMap` and `HashSet`.

All of these methods provide a default implementation in `Object`, but if we want 
to make intelligent use of them, we should override them.

---

[String methods](#important-string-methods)


#### Searching for Substrings

Often we need to search a larger string to determine if a substring is contained 
within it. The `startsWith()` and `endsWith()` methods look at whether the provided 
value matches part of the `String`. The `contains()` method isn't as particular; it 
looks for matches anywhere in the `String`. The methods signatures are as follows:
```
public boolean startsWith(String prefix)
public boolean endsWith(String suffix)
public boolean contains(CharSequence charSeq)
```

The following code shows how to use these methods:
```
System.out.println("abc".startsWith("a"));        // true
System.out.println("abc".startsWith("A"));        // false

System.out.println("abc".endsWith("c"));          // true
System.out.println("abc".endsWith("a"));          // false

System.out.println("abc".contains("b"));          // true
System.out.println("abc".contains("B"));          // false
```

Again, nothing surprising here. Java is doing a case-sensitive check on the values 
provided. Note that the `contains()` method is a convenience method so we don't have 
to write `str.indexOf(otherString) != -1`.

[String methods](#important-string-methods)


#### Replacing Values

The `replace()` method dos a simple search and replace on the string. There's a version 
that takes `char` parameters as well as a version that takes `CharSequence` parameters. 
The method signatures are as follows:
```
public String replace(char oldChar, char newChar)
public String replace(CharSequence target CharSequence replacement)
```

The following code shows how to use these methods:
```
System.out.println("abcabc".replace('a', 'A'));       // AbcAbc
System.out.println("abcabc".replace("ab", "AB"));       // ABcABc
```

The first example uses the first method signature, passing in `char` parameters. The 
second example uses the second method signature, passing in `String` parameters.

[String methods](#important-string-methods)


#### Removing Whitespace

These methods removes black space from the beginning and/or end of a `String`. The 
`strip()`  and  `trim()`  methods remove whitespace from the beginning and end of a 
`String`. The `strip()` method does everything that `trim()` does, but it supports 
Unicode.

Additionally, the `stripLeading()` method removes whitespace from the beginning of 
the `String` and leaves it at the end. The `stripTrailing()` method does the opposite. 
Ite removes whitespace from the end of the `String` and leaves at the beginning. The 
methods signatures are as follows:
```
public String strip()
public String stripLeading()
public String stripTrailing()
public String trim()
```

The following code shows how to use these methods:
```
System.out.println("abc".strip());                    // abc
System.out.println("\t a b c\n".strip())              // a b c

String text = " abc\t ";
System.out.println(text.trim().length());             // 3
System.out.println(text.strip().length());            // 3
System.out.println(text.stripLeading());              // 5
System.out.println(text.stripTrailing());             // 4
```

First, remembering that `\t` is a single character. The backslash escapes the `t` 
to represent a tab. The first example prints the original string because there are 
no whitespace characters at the beginning or end. The second example gets rid of the 
leading tab, subsequent spaces, and the trailing newline. I leaves the spaces that 
are in the middle of the string.

The remaining examples just print the number of characters remaining. We can see 
that `trim()` and `strip()` leave the same three characters "abc" because the remove 
both the leading and trailing whitespace. `strip()` is preferable over `trim()` since 
it removes blank characters (\n, \t, ' ') when  this characters  are in Unicode. For 
example, `char ch = '\u2000'`, is a Unicode whitespace stored in the `ch` variable.

The `stripLeading()` method only removes 
the on whitespace character at the beginning of the `String`. It leaves the tab and 
whitespace at the end. The `stripTrailing()` method removes these two characters at 
the end but leaves the character a the beginning of the `String`.

[String methods](#important-string-methods)


#### Working with Indentation

Now that Java supports text blocks, it is helpful to have methods that del with 
indentation. Both of these are a little ricky, so read carefully.
```
public String indent(int numberSpaces)
public String stripIndent()
```

The `indent()` method adds the same number of blank spaces to the beginning of each 
line if we pass a positive number. I we pass a negative number, it tries to remove that 
number of whitespace characters from the beginning of the line. If we pass zero, the 
indentation will no change. Whe use with negative number and the whitespaces are less 
than the number, Java will remove all that i can find.

This seams straightforward, however, `indent()` also normalizes whitespace characters. 
What does normalizing whitespace mean? First, a line break is added to the end of the 
string if not already there. Second, any line breaks are converted to the `\n` format. 
Regardless of whether the operating systems uses `\r\n`, Windows, or `\n`, Unix, Java 
will standardize on `\n` for us.

the `stripIndent()` method is useful when a `String` was built with concatenation 
rather than using a text block. It gets rid of all incidental whitespace. This means 
that all non-blank lines are shifted left so the same number of whitespace characters 
are removed from each line and the first character that remains in not blank. Like 
`indent()`, `\r\n` is turned into `\n`. However, the `stripIndent()` method does not 
add a trailing line break if it is missing.

Well, thats a lot of rules. Table 4.1 provides a reference to make them easier to 
remember.

**Table 4.1: Rules for _indent()_ and _stripIndent()_**

![rules indent strip-indent](../chp04/img/rules_indent_stripindent.png)


The following code show how to use these methods.
```
10: var block = """
11:     a
12:     b
13:     c""";
14:
15: var concat = " a\n"
16:     + "  b\n"
17:     + " c";
18:
19: System.out.println(block.length());                   // 6
20: System.out.println(concat.length());                  // 9
21: System.out.println(block.indent(1).length());         // 10
22: System.out.println(concat.indent(-1).length());       // 7
23: System.out.println(concat.indent(-4).length());       // 6
24: System.out.println(concat.stripIndent().length());    // 6
```

Lines 10 to 17 crate similar string  using a text block and a regular `String`, 
respectively. We say "similar" because `concat` has a whitespace character at the 
beginning of each line while `block` does not.

Line 19 counts the six characters in `block`, which are the three letters, the blank 
space before `b`, and the `\n` after `a` and `b`.

Line 20 counts the nine characters in `concat`, which are the three letters, one blank 
space before `a`, two bank spaces before `b`, one blank space before `c`, and the `\n` 
after `a` and `b`. Count them up yourself. If we don't understand which characters are 
counted, it will only get more confusing.

On line 21, we ask Java to add a single blank space to each of the three lines in 
`block`. However, the output says we added 4 characters rather than 3 since the length 
went from 6 to 10. This mysterious addition character is thanks to the line termination 
normalization. Since the text block doesn't have a line break at the end, `indent()` 
adds one.

On line 22, we remove on whitespace character from each of the three lines of `concat`. 
This gives a length of seven. We started with nine, got rid of three characters, and 
added a trailing normalized new line.

On line 23, we ask java to remove four whitespace from the same three lines. Since 
there are not four whitespace characters, Java does it best. The single space is removed 
before `a` and `c`. Both spaces are removed before `b`. The length of six should make 
sense here; we removed one more character here than on line 22.

Finally, line 24 uses the `stripIndent()` method. All of the lines have at least one 
white space character. Since they do not all have two whitespace characters, the method 
only gets rid of one character per line. Since no new line is added by `stripIndent()`, 
the length is six, which is three less than the original nine.

[String methods](#important-string-methods)


#### Translating Escapes

When we escape characters, we use a single backslash. For example, `\t` is a tab. If 
we don't want this behavior, we add another backslash to escape the backslash, so `\\t` 
is the literal string `\t`. The `translateEscapes()` method takes these literals and 
turns them in the equivalent escaped characters. The method signature is as follow:
```
public String translateEscapes()
```

The following code shows how to use these methods:
```
var str = "1\\t2";
System.out.println(str);                      // 1\t2
System.out.println(str.translateEscapes());   // 1    2
```

The first line prints the literal string `\t` because the backslash is escaped. The 
second line prints an actual tab since we translated the escape. This method can be 
used for escape sequences such as `\t` (tab), `\n` (new line), `\s` (space), `"` (
double quote), and `\'` (single quote).

[String methods](#important-string-methods)


#### Checking for Empty or Blank Strings

Java provides convenience methods for whether a `String` has a length of zero or 
contains only whitespace characters. The method signatures are as follows:
```
public boolean isEmpty()
public boolean isBlank()
```

The following code shows how to use these methods:
```
System.out.println(" ".isEmpty());    // false
System.out.println("".isEmpty());     // true
System.out.println(" ".isBlank());    // true
System.out.println("".isBlank());     // true
```

The first line prints `false` because the `String` is not empty, it has a blank 
space in in. The second line prints `true` because, this time, there are no characters 
in the `String`. The final two lines print `true` because there are no character other 
than whitespace present.

[String methods](#important-string-methods)


### Formatting Values

There are methods to format `String values using formatting flags. Two of the 
methods take the format string as a parameter, and the other uses an instance for 
that value. One method takes a `Locale`, which will see on 
[Chapter 11](../chp11/11_ExceptionsAndLocalization.md).

The method parameters are used to construct a formatted `String` in a single 
method call, rather than via a lot of format and concatenation operations. They 
return a reference to the instance they are called on so that operations can be 
chained together. The method signatures are as follows:
```
public static String format(String format, Object args...)
public static String format(Locale loc, String format, Object args...)
public String formatted(Object args...)
```

The following code shows how to use these methods:
```
var name = "Kate";
var orderId = 5;

// all print: Hello Kate, order 5 is ready
System.out.println("Hello " + name + ", order " + orderId + " is ready");
System.out.println(String.format("Hello %s, order %d is ready", name, orderId));
System.out.println("Hello %s, order %d is ready".formatted(name, orderId));
```

In the `format()` and `formatted()` operations, the parameters are inserted and 
formatted via symbols in the order that they are provided in the vararg. Table 4.2 
list the one we should know.

**Table 4.2: Common formatting symbols

![common formatting symbols](./img/string_common_formatting_symbols.png)


The following example use all four symbols from Table 4.2:
```
var name = "James";
var score = 90.25;
var total = 100;
System.out.println("%s:%n  Score: %f out of %d".formatted(name, score, total));
```

This prints the following:
```
James:
  Score: 90.250000 out of 100
```

Mixing data types may cause exceptions at runtime. For example, the following 
throws an exception because a floating-point number is used when an integer value 
is expected:
```
var str = "Food: %d tons".formatted(2.0);   // IllegalFormatConversionException
```

---
**Using _format()_ with Flags**

Besides supporting symbols, Java also supports option flags between the % and 
the symbol  character.  In the previous example,  the floating-point number was 
printed as 90.250000. By default, `%f` displays exactly six digits past the decimal. 
If we want to display only on digit after the decimal, we can use `%.1f` instead of 
`%f`. The `format()` method relies on rounding rather than truncating when shortening 
numbers. For example, 90.250000 will be displayed as 90.3 when passed to `format()` 
with `%.1f`.

The `format()` method also supports two additional features. We can specify the 
total length of output by using a number before the decimal symbol. By default, the 
method will fill the empty space with black spaces. We can also fill the empty space 
with zeros by placing a single zero before the decimal symbol. The following examples 
use brackets, [], to show the start/end of the formatted value:

```
var pi = 3.14159265359;
System.out.format("[%f]", pi);          // [3.141593]
System.out.format("[12.8f]", pi);       // [  3.14159265]   (12 characters, two blank at beginning)
System.out.format("[%012f]", pi);       // [00003.141593]
System.out.format("[%12.2f]", pi);      // [        3.14]
System.out.format("[%.3f]", pi);        // [3.142]
```

The `format()` method support a lot of other symbols and flags. We do not memorize 
all of them, we have documentation for this. We just need to remember of the basics. 

---

[back to top](#chapter-4----core-apis)


### Method Chaining

It is common to call multiple methods as show here:
```
var start = "AniMal  ";
var trimmed = start.trim();                 // "AniMal"
var lowercase = trimmed.toLowerCase();      // "animal"
var result = lowercase.replace('a', 'A');   // "AnimAl"
System.out.println(result);      // AnimAl
```

This is just a series of `String` methods. Each time one is called, the returned 
value is put in a new variable. There are four `String`values along the way, and 
"AniMal" is output.

However, this is a lot of temporary variables and could be avoided. There is a 
technique called _method chaining_. Here's an example:
```
String result = "AniMal  ".trim().toLowerCase().replace('a', 'A');
System.out.println(result);
```

This code is equivalent to the previous example. It also creates four `String` 
objects and outputs "AnimAl". To read code that uses method chaining, we start 
ate the left and evaluate the first method. Then call the next method on the 
returned value of the first method. Keep going until we get to the semicolon.

What the result of this code is?
```
5: String a = "abc";
6: String b = a.toUpperCase();
7: b = b.replace("B", "2").replace("C", "3");
8: System.out.println("a=" + a);
9: System.out.println("b=" + b);
```

On line 5, we set `a` to point to "abc" and never pointed `a` to anything else. 
Since  none ot the code on lines 6 and 7 changes `a`, the value remains "abc".

However, `b` has some changes. Line 6 has `b` pointing to "ABC", which is straight-
forward. On line 7, we have method chaining. First, `"ABC".replace("B", "2")` is 
called. This returns "A2C". Next, `"ABC".replace("C", "3")` is called. This returns 
"A23". Finally, `b` changes to point to this returned `String`. When line 9 
executes, `b` is "A23".

[back to top](#chapter-4----core-apis)


## Using the _StringBuilder_ Class

A mall program can create a lof o `String` object very quickly. For example, how 
many object this piece of code creates?
```
10: String alpha = "";
11: for (char current = 'a'; current <= 'z', current++) {
12:   alpha += current;
13: }
14: System.out.println(alpha);
```

The empty `String` on line 10 is instantiated, and then line 12 appends an "a". 
However, because the `String` object is immutable, a new `String` object is assigned 
to `alpha`, and the "" object becomes eligible for garbage collection. The next 
time through the loop, `alpha`is assigned a a new `String` object, "ab", and the "a" 
object becomes eligible for garbage collection. The next iteration assigns alpha to 
"abc", and the "ab" object becomes eligible for garbage collection, and son.

This sequence of of events continues, and after 26 iterations through the loop, 
_a total of 27 object are instantiated_, most of which are immediately eligible 
for garbage collection.

This is very inefficient. Luckily, Java has a solution. the `StringBuilder` class 
creates a `String` without storing all those interim `String` values. Unlike the 
`String` class, `StringBuilder` is not immutable.

```
15: StringBuilder alpha = new StringBuilder();
16: for (char current = 'a'; current <= 'z'; current++) {
17:   alpha.append(current);
18: }
19: System.out.println(alpha);
```

On line 15, a new `StringBuilder` object is instantiated. The call to `append()` 
on line 17 adds a character to the `StringBuilder` object each time through the  
for loop, appending the value of `current` to the end of `alpha`. This code reuses 
the same `StringBuilder` without creating an interim `String`each time.

In old code, we might see references to `StringBuffer`. It works the same way, 
except it supports threads, which will see on [Chapter 11](../chp13/13_Concurrency.md), 
"Concurrency". `StringBuffer` performs slower that `StringBuilder` so, when defining 
a variable of type `String` that will change, the first choice should be `StringBuilder`.


### Mutability and Chaining

From the previous example, we saw that `StringBuilder` is not immutable. In fact, 
we gave it 27 different values in the example (a blank plus adding each letter in 
the alphabet). Chaining makes this even more interesting. When we chained `String` 
method call, the result was a new `String` with the answer. Chaining `StringBuilder` 
methods doesn't work this way. Instead, the `StringBuilder`changes its own state 
and returns a reference to itself. Let's look at an example to make this clearer:
```
4: StringBuilder sb = new StringBuilder("start");
5: sb.append(" + middle");                          // sb = "start + middle"
6: StringBuilder same = sb.append(" + end");        // sb = "start + middle + end";
```

Line 5 adds text to the end of `sb`. It also returns a reference to `sb`, which 
is ignored. Line 6 also adds  text  to the  end of `sb` and returns a reference to 
`sb`. This time the reference is stored in `same`. This means `sb` and `same` point 
to the same object and would print out the same value.

The code is not always easy to read, having only one method per line. What this 
example prints?
``` 
4: StringBuilder a = new StringBuilder("abc");
5: StringBuilder b = a.append("de");
6: b = b.append("f").append("g");
7: System.out.println("a=" + a);
8: System.out.println("b=" + b);
```

Did you say both print "abcdefg"? Good. There's only one `StringBuilder` object 
here. We know that because `new StringBuilder()` is called only once. On line 5, 
there are two variables referring to that object, which has value of "abcde". On 
line 6, those two variables are still referring to the same object, which now has 
a value of "abcdefg". Incidentally, the assignment back to `b` on line 6, does 
absolutely nothing. `b` is already pointing to that `StringBuilder`.


### Creating a _StringBuilder_

There are three way to construct a `StringBuilder`:
```
StringBuilder sb1 = new StringBuilder();
StringBuilder sb2 = new StringBuilder("animal");
StringBuilder sb3 = new StringBuilder(10);
```

The first says to create a `StringBuilder` containing an empty sequence of characters 
and assign `sb1` to point to it. The second says to create a `StringBuilder` containing 
a specific value and assign `sb2` to point to it. The first two examples tell Java to 
manage the implementation details. The final example tell Java that we have some idea 
of hwo big the eventual value will be and would like the `StringBuilder to reserve a 
certain capacity, or number of slots, for characters.


### Important _StringBuilder_ Methods

As with String, we aren't going to cover every single method in the StringBuilder class. 
These are the ones most common used.

[append](#appending-values): includes a string to the end of StringBuilder.

[insert](#inserting-data): adds characters to the StringBuilder at the requested index.

[delete](#deleting-contents): removes characters from the sequence of characters.

[deleteCharAt](#deleting-contents): removes one character at a specific position.

[replace](#replacing-portions): replace characters of the sequence of characters.

[reverse](#reversing): reverses the character of the string builder.



#### Using Common Methods

These four methods work exactly the same as in the `String` class. Be sure you 
can identify the output of the example:
```
var sb = new StringBuilder("animals");
String sub = sb.substring(sb.indexOf("a"), sb.indexOf("al"));
int lne = sb.length();
char ch = sb.charAt(6);
System.out.println(sub + " " + len + " " + ch);
```

The correct answer is: `anim 7 s`. The `indexOf()` method calls return 0 and 4, 
respectively. The `substring()` method return the `String` starting with index 
o and ending right before index 4, with the values stored in `sub`.

The `length()` method returns 7 because it is the number of character in the 
`StringBuilder` rather than an index. Finally, `charAt()` return the character 
at index 6. Here, we do start with 0 because we are referring to indexes.

Notice that `substring()` returns a `String` rather than a `StringBuilder`. That 
is why `sb` is not changed. The `substring()` method is really just a method that 
inquires about the state of the `StringBuilder`. 


#### Appending Values

The `append()` method is by far the most frequently used method in `StringBuilder()`. 
In fact, it is so frequently used that we jus started using it without comment. Luckily, 
this method does just what it sound like: id adds the parameter to the `StringBuilder` 
and return a reference to the current `StringBuilder`. One of the method signatures 
is as follows:
```
public StringBuilder append(String str)
```
There are more than 10 method signatures that look similar but take different data 
types as parameters, such as `int`, `char`, etc. All those methods are provided, so 
we can code like this:

```
var sb = new StringBuilder().append(1).append('c');
sb.append("-").append(true);
System.out.println(sb);                 // 1c-true
```

Many chaining here. The `append()` method is called directly after the constructor. 
By having all these method signatures, we can just call `append()` without having to 
convert our parameter to a `String` first.

[StringBuilder methods](#important-stringbuilder-methods)


#### Inserting Data

The `insert()` method adds character to the `StringBuilder` at the requested index 
and returns a reference to the current `StringBuilder`. Just like `append()`, there 
are lots of method signatures for different types. Here's one:
```
public StringBuilder insert(int offset, String str)
```

The `offset` ist the index where we want ot insert the requested parameter

```
3:var sb = new StringBuilder("animals");
4:sb.insert(7, "-");        // sb = animals-
5:sb.insert(0, "-");        // sb = -animals-
6:sb.insert(5, "-");        // sb = -ani-mals-
7:System.out.println(sb);
```

Line 4 says to insert a dash at index 7, which happens to be the end of the end of 
the sequence of characters. Line 5 says to insert a dash at index 0, which happens 
to be the very beginning. Finally, lin3 6 says to insert a dash right before index 4. 
As we add and remove characters, their indexes change, so we need to be careful to 
not lose what characters is been change.

[StringBuilder methods](#important-stringbuilder-methods)


#### Deleting contents

The `delete()` removes character from the sequence and return a reference to the 
current `StringBuilder`. The `deleteCharAt()` method is convenient when we want to 
delete only one character. The method signatures are as follows:
```
public StringBuilder delete(int startIndex, int endIndex)
public StringBuilder deleteCharAt(int index)
```

The following code shows how to use these methods:
```
var sb = new StringBuilder("abcdef");
sb.delete(1,3);                         // sb = adef
sb.deleteCharAt(5)                      // exception
```

First,  we  delete  the  character  starting  with  index 1 and ending right before 
index 3. This gives us "adef". Next, we ask Java to delete the character at position 5. 
However, the remaining value is only four character long, so it throws a exception 
of type `StringOutOfBoundsException`.

The `delete()`  method  is more flexible  than  some others when it comes to array 
indexes. If we specify a second parameter that is past the end of the `StringBuilder`, 
java will just assume we meant the end. So this code is legal:
```
var sb = new StringBuilder("abcdef");
sb.delete(1, 100);                      // sb = a
```

[StringBuilder methods](#important-stringbuilder-methods)


#### Replacing portions

The `replace()` method works differently of `StringBuilder` than it did for 
`String`. The method signature is as follows:
```
public StringBuilder replace(int startIndex, int endIndex, String newString)
```

The following code shows how to use this method:
```
var builder = new StringBuilder("pigeon dirty");
builder.replace(3, 6, "sty");
System.out.println(builder);                        // pigsty dirty
```

First, Java deletes the characters starting with index 3 and ending right before 
index 6. This gives us "pig dirt". Then Java inserts the value "sty" in that position.

In this example, the number of characters removed and inserted are the same. However, 
there is no reason they hat to be. 
```
var builder = new StringBuilder("pigeon dirty");
builder.replace(3, 5, "star");
System.out.println(builder);                        // pigstar dirty
```

What do you think this does?
```
var sb = new StringBuilder("pigeon dirty");
sb.replace(3, 100, "");
System.out.println(sb);                     // pig
```

The method if first doing a logical delete and then adding the new string. The 
`replace()` method allows specifying a second parameter that is past the end of 
the `StringBuilder`. That means only the first three character remain.

[StringBuilder methods](#important-stringbuilder-methods)


#### Reversing

After all that, it's time for a nice, easy method. The `reverse()` method does 
just whe it sounds like: it reverses the character in the sequence and returns a 
reference to the current `StringBuilder`. The method signature is as follows:
```
public StringBuilder reverse()
```

The following code shows how to use this method:
```
var sb = new StringBuilder("ABC");
sb.reverse()
System.out.println(sb);
```

As expected, this prints "CBA". This method isn't that interesting, maybe the 
Java creators include it just for fun. But it help us to think in write down the 
value rather than relying on memory for indexes.

[StringBuilder methods](#important-stringbuilder-methods)

---
**Working with _toString()_**

The `Object` class contains a `toString()`  method  that  many  classes  provide 
custom implementations of. The `StringBuilder` class is one of these. The following 
code shows how to use this method:
```
StringBuilder sb = new StringBuilder("ABC");
String s = sb.toString();
```

Often `StringBuilder` is used internally for performance purposes, but the end 
result need to be a `String`. For example, maybe it need to be passed to another 
method that is expecting a `String`.

---

[back to top](#chapter-4----core-apis)


## Understanding Equality

In [Chapter 2](../chp02/02_Operators.md), we learned how to use `==` to compare 
numbers and that object references refer to the same object. In this section, we 
look at what it means for two object be equivalent ot the same. We also look at 
the impact of the `String pool on equality.


### Comparing _equals()_ and _==_

Consider the following code that uses `==` with objects:
```
var one = new StringBuilder();
var two = new StringBuilder();
var three = one.append("a");
System.out.println(one == two);        // false
System.out.println(one == three);      // true
```

Since this example isn't dealing with primitives, we know to look for whether the 
references are referring to the same object. The `one` and `two` variables are both 
completely separate `StringBuilder` objects, giving us two objects. Therefore, the 
first statement gives us `false`. The `three` variable is more interesting. Since 
`StringBuilder` methods like to return teh current reference, this means `one` and 
`three` both point to the same object, and the second print statement gives us 
`true`.


We saw earlier that `equals()` uses logical equality rather than object equality 
for `String` objects:
```
var x = "Hello World";
var z = " Hello World".trim();
System.out.println(x.equals(z));    // true
System.out.println( x == z);        // false
```

This works because the authors of the `String` class implemented a standard method 
called  `equals()`  to check the  values inside the  `String` rather than the string 
reference itself. If a class doesn't have an `equals()` method, Java determines whether 
the reference point to the same object, which is exactly what `==` does.

In case you are wondering, the authors of `StringBuilder` did not implement `equals()`. 
If we call `equals()` on two `StringBuilder` instances, it will check reference equality. 
We can call `toString()` on `StringBuilder` to get a `String` to check for equality.

Finally, can you guess why the code doesn't compile?
```
var name = "a";
var sb = new StringBuilder("a");
System.out.println(name == sb);         // does not compile
```

Since `==` checks for _object reference_ to define whether is equals. The compiler 
is smart enough to know that two references can't possibly point to the same object 
when they are completely different types.


### The String Pool

Since strings are everywhere in Java, the use up a lot of memory. In some 
production applications, they can use a large amount of memory in the entire 
program. Java realizes that many strings repeat in the program and solves this 
issue by reusing common ones. The _string pool_, also known as the "intern pool", 
is a location in the Java Virtual Machine (JVM) that collects all these strings.

The  string pool  contains  literal  values  and  constants  that appear in our 
programs. For example, "name" is a literal and therefore goes int the string pool. 
The `myObject.toString()` method returns a string but not a literal, so it does 
not go into the string pool.

Let's now visit the more complex and confusing scenario, String equality, made 
so in part because of the way the JVM reuses String literals.
```
var a = "Hello World";
var b = "Hello World";
System.out.println(a == b);     true
```

Since a `String` is immutable and literals are pooled, the JVM created only one 
literal in memory. The `a` and `b` variables both point to the same location in 
memory; therefore, the statement outputs `true`. It gets even trickier. Consider 
this code:
```
var x = "Hello World";
var z = " Hello World".trim()
System.out.println(x == z);         // false
```

In this example, we don't have two of the same `String` literal. Although `x` and 
`z` happen to evaluate to the same string, one is computed at runtime. Since it 
isn't the same at compile-time, a new `String` object is created. Let's try another 
one. What do you think is output here?
```
var singleString = "hello world";
var concat = "hello ";
concat += "world";
System.out.println(singleString == concat);
```

This prints `false`. Calling `+=` is just like calling a method and results in 
a new `String`. We can even force the issue by creating a new `String`:
```
var x = "Hello World";
var y = new String("Hello World");
System.out.println(x == y);         // false
```

The former says to use the string pool normally. The second says, "No, JVM, I 
really don't want you to use the string pool. Create a new object for me even 
though is less efficient".

We can do the opposite and tell Java to use the string pool. The `intern()` 
method will use an object in the string pool if one is present.
```
public String intern()
```

If the literal is not yet in the string pool, Java will add it at this time.
```
var name = "Hello World";
var name2 = new String("Hello World").intern();
System.out.println(name == name2);                  // true
```

First we tell Java to use the string pool normally for `name`. Then, for `name2`, 
we tell Java to create a new object using the constructor but to intern it and 
use the string pool anyway. Since both variable point to the same reference in 
the string pool, we can use the `==` operator.

Let's try another one. What do you thing this prints out?
```
15: var first = "rat" + 1;
16: var second = "r" + "a" + "t" + "1";
17: var third = "r" + "a" + "t" + new String("1");
18: System.out.println(first == second); f
19: System.out.println(first == second.intern()); t
20: System.out.println(first == third); f
21: System.out.println(first == third.intern()); t
```

On line 15, we have a compile-time constant that automatically gets placed in 
the pool as "rat1". On line 16, we have a more complicated expression that is 
also a compile-time constant. Therefore, first and second share teh same string 
pool reference. This makes lines 18 and 19 prints `true`.

On line 17, we have a `String` constructor. This means we no longer have a 
compile-time constant, and third does not point to a reference in the string pool. 
Therefore, line 20 prints `false`. On line 21, the `intern()` call looks in the 
string pool. Java notices that `first` points to the same `String` and prints true.

When we write programs, we wouldn't want to create a `String` of a `String` or 
use the `intern()` method. This is just about the internals of Java.

[back to top](#chapter-4----core-apis)


## Understanding Arrays

Up to now, we've been referring to the `String` and `StringBuilder` classes as a 
"sequence of characters". This is true. They are implemented using an _array_ of 
characters. An array is an area of memory on the heap with space for a designed 
number of elements. A `String` is implemented as an array with some methods that 
we might want to use when dealing with characters specifically. A `StringBuilder` 
is implemented as an array where the array object is replaced with a new, bigger 
array object when it runs out of space to store all the characters. A big difference 
is that an array can be of any other Java type. If we didn't want to use a `String` 
for some reason, we could use an array of `char` primitives directly.
```
char[] letters;
```

This wouldn't be very convenient because we'd lose all the special properties 
`String` gives us, such as writing "Java". Keep in mind that `letters` is a reference 
variable and not a primitive. The `char` type is a primitive. But `char`is what goes 
into the array and not the type of the array itself. The array itself if of type 
`char[]`. We can mentally read the brackets ([]) as "array".

In other words, an array is an ordered list. It can contain duplicates. In this 
section, we look at creating an array of primitives and objects, sorting, searching, 
_varargs_, and multidimensional arrays.


### Creating an Array of Primitives

The most common way to create an array is show in Figure 4.3. It specifies the type 
of the array (int) and the size (3). The brackets tell us this is an array.

![array basic structure](./img/array_basic_structure.png)

**Figure 4.3: The basic structure of an array**

When we use this form to instantiate an array, all elements are set to the default 
value for that type. As we saw in [Chapter 1](../chp01/01_BuildingBlocks.md), the 
default value of an `int` is 0. Since number is a reference variable, it points to 
the array object as shown in Figure 4.4. As we can see, the default value for all 
the elements is 0. Also, the indexes start with 0 and count up, just as the did 
for `String`.

![array empty](./img/array_empty.png)

**Figure 4.4: An empty array**

Another way to create an array is to specify the elements it should start out with:
```
int[] moreNumbers = new int[] {42, 55, 99};
```

In this example, we also create an `int` array of size 3. This time, we specify the 
initial values of those three elements of using the defaults. Figure 4.5 shows what 
this array could be represented.

![array initialized](./img/array_initialized.png)

**Figure 4.5: An initialized array**

Java recognized that this expression is redundant. Since we are specifying the type 
of the array on the left side of the equal sign, Java already knows the type. And since 
we are specifying the initial values, it already knows the size. As a shortcut, Java 
let's write this:
```
int[] moreNumbers = {42, 55, 99};
```

This approach is called an _anonymous array_. It is anonymous because we don't specify 
the type and size.

Finally, we can type the `[]` before or after the name and adding spaces is 
optional. So, all five these statements are valid and do the exact same thing.
```
int[] numAnimals;
int [] numAnimals2;
int []numAnimals3;
int numAnimals4[];
int numAnimals5 [];
```

The most common is the first one, but we can find the others in or daily life as 
a developer, so we need to get comfortable with all of them.

---
** Multiple "Array" in Declarations**

There are some strange ways of creating an array and we could find them in our 
life.

```
int[] ids, types;       // two variables, both array of ints
int ids[], types;       // two variables, the first an array of int, the other an int
```

What was did here is move the brackets, but it changes the behavior. On the second 
line we get one variable ot type `int[]` and one variable ot type `int`. We do not 
have write code this way, but we could face things like this.

---


### Creating an Array with Reference Variables

We can choose any Java type to be the type of the array. This includes classes we 
create. Let's take a look at a built-in type with `String`:
```
String[] bugs = {"cricket", "beetle", "ladybug"};
String[] alias = bugs;
System.out.println(bugs.equals(alias));         // true
System.out.println(bugs.toString());            // [Ljava.lang.String;@168fe8d1
```

We call `equals()` because an array is an object. It returns `true` because of 
reference equality. The `equal()` method on array does not look at the elements 
of the array. 

The second print statement is even more interesting. What on earth is that output?
The `[L` means it is an array; `java.lang.String` is the reference type; and `168fe8d1` 
is the hash code that identifies the array. Each time we run this code we get a 
different hash code. 

A nice way to print an array is to use `Arrays.toString(bugs)` since this prints: 
`[cricket, beetle, ladybug]`.


Consider this:
```
String[] bugs = {"cricket", "beetle", "ladybug"};
```

Arrays does not allocate space for the Strings objects, it allocates space for a 
reference to where the objects are really stored. For example, in this code:
```
public class Names {
  String names[2];
}
```

It is an array because it has brackets. It is an array of type `String` since that 
is the type mentioned in the declaration. It has two elements because the length is 2. 
Each of those two slots currently is `null` but has the potential to point to a 
`String` object.

Remember casting from the previous chapter when we wanted to force a bigger type 
into a smaller type? We can do that with arrays too:
```
3: String[] strings = {"stringValue"}
4: Object[] objects = strings;
5: String[] againString = (string[]) objects;
6: againString[0] = new StringBuilder();         // does not compile
7: objects[0] = new StringBuilder();             // be careful here
```

Line 3 creates an array of type `String`. Line 4 doesn't require a cast because 
`Object` is a broader type than `String`. On line 5, a cast is needed because we 
are moving to a more specify type. Line 6 doesn't compile becaus a `String[]` only 
allows `String` objects, and `StringBuilder` type is different than `String`.

Line 7 is where this gets interesting. From the point of view of the compiler, this 
is just fine. A `StringBuilder` object can clearly go in an `Object[]`. The problem 
is that we don't actually have an `Object[]`. We have a `String[]` referred to from 
an `Object[]` variable. At runtime, the code throws an `ArrayStoreException`. We 
don't need to memorize the exception name, but we need to know that the code will 
throw an exception.


### Using an Array

Now that we knw how to create an array, let's try accessing one:
```
String[] mammals = {"monkey", "chimp", "donkey"};
System.out.println(mammals.length);                 // 3
System.out.println(mammals[0]);                     // monkey
System.out.println(mammals[1]);                     // chimp
System.out.println(mammals[2]);                     // donkey
```

Line 4 declares and initializes the array. Line 5 tells us how many elements the 
array can hold. The rest of the code print the array. Notice that elements are indexed 
starting with 0. This should be familiar from `String` and `StringBuilder`, which also 
start count with 0. Those classes also counted length as the number of elements. Note 
that there are no parentheses after `length` since it is a property, not a method. 


#### Sorting

Java makes it easy to sort an array by providing a sort method, or rather, a bunch 
of sort  methods.  Just  like  `StringBuilder`  allowed us to pass almost anything to 
_append()_, we can pass almost any array to `Arrays.sort()`.

`Arrays` requires an import. To use it, we must have either of the following two 
statements in our code:
```
import java.util.*;         // import whole package including Arrays
import java.util.Arrays;    // import just arrays
```

We can also use it directly into the code, without importing, calling `java.util.Arrays` 
every time it is used. In this book, when the import is omitted, assume that the import 
declaration was made.
```
int[] numbers = {6, 9, 1}
Arrays.sort(numbers);
for (int i = 0; i < numbers.length; i++)
  System.out.print(numbers[i] + " ");
```

The result is `1  6  9`, as we expect it to be. Note that we looped through the 
output to print the values in the array. Just printing the array variable directly 
wound give the annoying hash of `[I@3cb9a3f7`. Alternatively, we could have printed 
`Array.toString(numbers)` instead of using the loop. That would have output `[1, 6, 9]`.

Trying again with `String` types:
```
String[] string = {"10", "9", "100"};
Arrays.sort(strings);
for (String s : strings)
  System.out.print(s + "  ");
```

This time the result might no be what we expect. This code outputs:`10  100  9`. The 
problem is that `String sorts in alphabetic order, an 1 sort before 9. In 
[Chapter 9](../chp09/09_CollectionsAndGenerics.md), "Collections and Generics", we will 
learn how to create custom sort orders using something called _comparator_.

Notice that in this example we are using the _enhanced for_. Since we are not using 
the index, we don't need the traditional for loop.


#### Searching

Java also provides a convenient way to search, but only if the array is already 
sorted. Table 4.3 cover the rules for binary search.

**Table 4.3: Binary search rules**

![binary search rules](./img/arrays_search.png)


Let's try these rules with an example:
```
3: int[] numbers = {2, 4, 6, 8};                           // sorted array
4: System.out.println(Arrays.binarySearch(numbers, 2));    // 0
5: System.out.println(Arrays.binarySearch(numbers, 4));    // 1
6: System.out.println(Arrays.binarySearch(numbers, 1));    // -1
7: System.out.println(Arrays.binarySearch(numbers, 3));    // -2
8: System.out.println(Arrays.binarySearch(numbers, 9));    // -5
```

Since in line 3 we have a sorted array, we could apply the rules. Line 4 searches 
for the index of 2. The answer is index 0. Line 5 searches for the index of 4, which 
is 1.

Line 6 searches for the index of 1. Although 1 isn't  in the list, the search can 
determine that it should be inserted at element 0 to preserve the sorted order. Since 
0 already means something for array indexes, Java need  to  subtract 1 to give us the 
answer of -1. Line 7 is similar. Although 3 isn't  in  the  list,  it would need to be 
inserted at element 1 to  preserve  the sorted order.  We  negate  and  subtract 1 for 
consistency, getting `-1 - 1`, which results -2. Finally, line 8 want to tell us that 
9 should be inserted at index 4. We again negate and subtract 1, getting `-4 -1`, 
which results -5.

Another example, this time with unpredictable results:
```
5: int[] numbers = new int[] {3, 2, 1};
6: System.out.println(Arrays.binarySearch(numbers, 2));
7: System.out.println(Arrays.binarySearch(numbers, 3));
```

Note that on line 5, the array isn't sorted. This means the output will not be 
defined. When testing this example, line 6 correctly gave 1 as the output. However, 
line 7 gave the wrong answer, -3. Why? A binary search splits the array into two 
equal pieces, that why binary, and try to determines which half the target is in. 
It repeats this process until only one element is left.


#### Comparing

Java also provides methods to compare two array to determine which is "smaller". 
First we cover the `compare()` method, and then we go on to `mismatch()`. These 
methods are overloaded to take a variety of parameters.

**Using _compare()_**

There are a bunch of rules we need to know before calling `compare()`. Luckily, 
these are the same rules we need to know in [Chapter 9](../chp09/09_CollectionsAndGenerics.md) 
when writing a Comparator.

The `compare()` method returns one of the three possible results:
 - a *negative* number means the first array is *smaller* than the second.
 - a *zero* means the arrays are *equal*.
 - a *positive* number means the first array is *larger* than the second.

First we need to kno what the return value means, we do not need to know the exact 
return values, but we will need to know the rules above. An example:

```
System.out.println(Arrays.compare(new int[] {1}, new int[] {2}));  // -1
```

This code prints a negative number. It should be pretty intuitive that 1 is 
smaller than 2, making the first array smaller.

Now that we know how to comparer a single value, let's look at how to compare 
array of different lengths:
 - If both arrays are the same length and have the same values in each spot in 
    the same order, return zero.
 - If all the elements are the same, but **the second array** has extra elements 
    at the end, return a negative number.
 - If all the elements are the same, but **the first array** has extra elements 
    at the end, return a positive number.
 - If the first element that differs is smaller in **the first array**, return a 
    negative number
 - If the first element that differs is larger in **the first array**, return a 
    positive number

Finally, what does smaller mean? Here are some rules of what **smaller** means:
 - `null` is smaller than any other value.
 - For numbers, normal numeric order applies.
 - For strings, one is smaller if it is a prefix of another.
 - For strings/characters, number are smaller than letters.
 - For strings/characters, uppercase is smaller than lowercase.

Table 4.4 Shows examples os these rules in action.

**Table: 4.4: Arrays.compare() examples**

![arrays compare examples](./img/arrays_compare.png)


Finally, this code does not compile because the types are different. when 
comparing two arrays they *must be the same type* to be comparable.
```
System.out.println(Arrays.compare(
  new int[] {1}, new char[] {'a'}));  // does not compile
```

**Using _mismatch()_**

Now that we are familiar with `compare()`, it is time to learn about `mismatch()`. 
If the arrays are equal, `mismatch()` returns -1. Otherwise it returns the first index 
where the two arrays differ. What is the output of these print statements?
```
System.out.println(
  Arrays.mismatch(new int[] {1}, new int[] {1}));  

System.out.println(
  Arrays.mismatch( new String[] {"a"}, new String[] {"A"}));
  
System.out.println(
  Arrays.mismatch(new int[] {1, 2}, new int[] {1}));
```

In the first example, the array are the same, so the result is -1. In the second 
example, the entries at element 0 are not equal, so the result is 0. In the third 
example, the entries ate element 0 are equal, so we keep looking. The element at 
index 1 is not equal. Or, more specifically, on array has an element at index 1, 
and the other does not. Therefore, the result is 1.

Table 4.5 shows the different return types for the methods `equals()`,  `compare()`, 
and `mismatch()`.

**Table 4.5: Equality vs comparison vs mismatch**

[arrays equality comparison](./img/arrays_equality_comparison.png)


#### Using Methods with Varargs

When we are creating an array, it looks like what we've seen thus far. When one is 
passed to our method, there is another way it can look. Here are three examples with 
a `main()` method:
```
public static void main(String[] args)
public static void main(String args[])
public static void main(String... args)  // varargs
```

The third example uses a syntax called _varargs_ (variable arguments), which we 
see in [Chapter 1](../chp01/01_BuildingBlocks.md). We will learn to to call a method 
using varargs in [Chapter 5](../chp05/05_Methods.md), "Methods". For now, all we need 
to know is that we can use a variable defined using varargs as if ti were a normal 
array. For example, `args.length` and `args[0]` are legal in the examples above.


### Multidimensional Arrays

Arrays are object, and of course, array components can be objects. It doesn't take 
much time, rubbing those two facts together, to wonder whether arrays can hold other 
arrays, and of course, they can.


#### Creating a Multidimensional Array

Multiple array separators are all it takes to declare arrays with multiple dimensions. 
We can locate them with the type or variable name in the declaration, just as before.
```
int[][] vars1;              // 2D array
int vars2 [][];             // 2D array
int[] vars3[];              // 2D array
int[] vars4[], space[][];   // a 2D and a 3D array
```

The first two examples are nothing surprising and declare a two-dimensional (2D) 
array. The third example also declares a 2D array. There's no good reason to use this 
style other than to confuse readers with your code. The  final  example  declares two 
arrays on the same line. Adding up the brackets, we see that the `vars4` is a 2D array 
and `space` is a 3D array. Again, there's no reason to use this style.

We can specify the size of our multidimensional array in the declaration, if we like:
```
String[][] rectangle = new String[3][2];
```

The result of this statement is an array `rectangle` with three elements, each of 
which refers to an array of two elements. We can think of the addressable range as 
[0][0] through [2][1], but don't think of it as a structure of addresses like [0, 0] 
or [2, 1].

Now suppose we set one of these values:
```
rectangle[0][1] = "set";
```

We can visualize the result as shown in Figure 4.7. This array is sparsely populated 
becaus i has a lot of null values. We can see that `rectangle` still points to an array 
of three elements and that we have three arrays of two elements. We can also follow the 
trail from reference to the one value pointing to a `String`. We start at index 0 in 
the top array. Then we go to index 1 in the next array.

![sparsely populated array](./img/arrays_multidimensiona.png)

**Figure 4.7: A sparsely populated multidimensional array**

While that array happens to be rectangular in shape, an array doesn't need to be. 
Consider this one:

```
int[][] differentSizes = {{1, 4}, {3}, {9, 8, 7}};
```
```
```

We still start with an array of three elements. However, this time the elements 
in the next level are all different sizes. On is of length 2, the next length 1, 
and the last length 3. This time the array is of primitives, so they are show in 
the second row (blue rect) of the array and Figure 4.8 shows it.

![arrays asymmetric multidimensional](./img/arrays_asymetric_multidimensional.png)

**Figure 4.8: An asymmetric multidimensional array**

Another way to create an asymmetric array is to initialize just an array's first 
dimension and define that size of each array component in a separate statement:
```
int[][] args = new int[4][]
args[0] = new int[5];
args[1] = new int[3];
```

This technique reveal what we really get with Java: arrays of arrays that, 
properly managed, offer a multidimensional effect.

**Using a Multidimensional Array**

The most common operation on a multidimensional array is to loop through it. This 
example prints a 2D array:
```
var twoD = new int[3][2];
for (int i = 0; i < twoD.length; i++){
    for (int j = 0; j < twoD[i].length; j++)
        System.out.print(twoD[i][j] + ", ");  // print elements
    System.out.println();  // new row
}
```

We have two loops here. The first uses index `i` and goes through the first sub-
array for `twoD`. The second uses a different loop variable, `j`. It is important 
that these be different variables names so the loops don't get mixed up. The inner 
loop look at how many elements are in the second-level array. The inner loop prints 
the element and leave a space for readability. When the inner loop completes, the 
outer loop goes to a new line and repeats the process for the next element.

With an enhanced for loop, is much more easy:
``` 
for (int[] inner : twoD) {
    for (int num : inner)
        System.out.print(num + ", ");
    System.out.println();
}
```
Not fewer lines, but less complex and more readable.

[back to top](#chapter-4----core-apis)


## Math APIs

In should come as no surprise that computers are good at computing numbers. Java 
comes with a powerful Math class with many methods to make ou life easier. We just 
cover a few common ones here that are most used im simple programs. When doing your 
onw projects, look at the Math Javadoc to see what other methods can help you.


### Simple Operations

This operations are very simple, so they goes as a bunch: `min()`, `max()`, `round()`, 
`ceil()`, `floor()`, and `pow()`. The examples tell by themselves.


```
Math.max(3, 7);         // 7
Math.min(3.7, 2.1);     // 2.1
Math.round(4.500);      // 5
Math.round(4.499);      // 4
Math.ceil(3.14);        // 4
Math.floor(3.94);       // 3
Math.pow(5, 2);         // 25.0  note: this method cast the entries do double
```

### Generating Random Numbers

The `random()` method returns a value greater than or equal to 0 and less than 1. 
The method signature is as follows:
```
public static double random()
```

The following shows how to use this method

```
double num = Math.random();     // generates a number between 0 and 1

int between0and100inclusive = (int)(Math.random() * 100) + 1;
```

The first line `num` is a number that we don know the result in advance, the only 
thing we know is that it is greater or equal to 0 and less than 1. It can't be 1.0 
since 1.0 isn't less than 1.

The second line shows how to generate a number between 1 and 100 (inclusive) using 
the method.We multiply the result by 100 to obtain a number scaled to the range that 
we want.So, 0.8763851 goes to 87.63851, than we add 1. We do this because when cast 
to `int` 99.9856 becomes 99, since our range is _inclusive_, we need to add 1.

[back to top](#chapter-4----core-apis)


## Working with Dates and Times

Java provides a number of APIs for working with dates and times. There's also an old 
`java.util.Date` class, but is is not on the exam.

To work with the modern date and time classes, we need to import it.
```
import java.time.*;
```

---
**Day vs. Date**

In American English, the word _date_ is used to represent two different concepts. 
Sometimes, it is the month/day/year combination when something happened, such as 
January 1, 2000. Sometimes, is is the day of the month, such as "Today's date is the 
6th.".

That's, the words _day_ and _date_ are often used as synonyms. Be alert on the exam.

---


### Creating Dates and Times

In the real world, we usually tal about dates and time zones as if the other person 
is located near us. For example, if someone talk to us, "I'll call you at 11:00 on 
Tuesday morning", we assume tha 11:00 means the same thing to both of us. But if one 
person live in a city with a different time zone, we need to be more specif, and add 
a time zone.

When working with dates and times, the first thing to do is to decide how much 
information we need. Java gives us four choices:

- `LocalDate` contains just a date -- no time and time zone
- `LocalTime` contains just a time -- no date and time zone
- `LocalDateTime` contains both date and time but no time zone
- `ZonedDateTime` contains a date, time and time zone.

We obtain data and time instances using static methods:
```
import java.time.*;
System.out.println(LocalDate.now());        // 2026-03-31
System.out.println(LocalTime.now());        // 17:18:23.745
System.out.println(LocalDateTime.now());    // 2026-03-31T17:18:23756
System.out.println(ZonedDateTime.now());    // 2026-03-31T17:18:235-03:00[America/Sao_Paulo]
```

As we can see, each of the four classes has a static method called `now()`, which 
gives the current date and time. Of course,  the output depend on the date/time when 
we run the command and where we live.

The key is the type of information in the output. The first line contains only a 
date and no time. The second contains only a time and no date. The time displays 
hours, minutes, seconds and fractional seconds. The third contains both, date and 
time. The output uses T to separate the date and time when converting `LocalDateTime` 
to a `String`. Finally, the fourth adds the time zone offset and time zone.

From the GMT or UTC perspective, when a place if 5 hours ahead, +05:00, to get the 
time in UTC, we subtract the time indicate in the zone. So, when in a place, east of 
GMT is 17:00h, in GMT is 12:00. From the same perspective, when a place, west of GMT, 
is 3 hours behind, -03:00, when in this place is 08:30, in GMT is 11:30. So, when 
east, we subtract the time zone to get GMT. When west, we add the time zone. 

First, lets' try to figure out how far apart in time two cities are. To approach 
the problem like this, first we subtract the time zone from the time. This gives us 
the GMT equivalent to each time:
```
2026-06-20T16:50+05:30[Asia/Kolkata]       // GTM 2022-06-20 11:20
2026-06-20T15:50-05:00[US/Eastern]         // GMT 2026-06-20 20:50
```

Remembering that we add when subtracting a negative number. After converting to GMT, 
we can see that the U.S. Eastern time is 11 and a half hours behind the Kolkota time.

When creating a time, we can choose how detailed we want to be. We can specify just 
the hout and minute, or we can include the number of seconds. We can even include 
nanoseconds if we want to be very precise.

Creating from values:
```
import java.time.*;

var date1 = LocalDate.of(2026, 12, 31);   // 2026-12-31
var date2 = LocalDate.of(2026, Month.JUNE, 30);   // 2026-06-30

var time1 = LocalTime.of(6, 15);            // 05:15:00
var time2 = LocalTime.of(6, 15, 30);        // 05:15:30
var time3 = LocalTime.of(6, 15, 30, 200);   // 06:15:30.000000200
var time4 = LocalTime.of(5, 15, 30, 500 * 1000 * 1000)    // 06:15:30.5

var localDateTime1 = LocalDateTime.of(2026, 1, 30, 15, 17, 45); // 2026-01-30T15:17:45
var localDateTime2 = LocalDateTime.of(date1, time1); // using previous created objects
```

In the first example we create a `LocalDate`, it is simple data with year, month and 
day. We use different notation to get a  date.  In the second we create a `LocalTime`, 
that is, just time without time zone and, again, we use with different precisions. One 
important  thing  here  is  that,  after  seconds, the value represent _nanoseconds_ or 
1/1.000.000 sec,  so  if  want  500 millisecond, we need to multiply 500 by 1.000.000. 
Finally, in the third group of examples, we combine a date and time using the class 
`LocalDateTime`.

In order to create a `ZonedDateTime`, we first need to get the desired time zone:
```
var zone = ZoneId.of("America/Sao_Paulo");
var timeZoned = ZonedDateTime.of(2026, 06, 01, 17, 12, 18, 0, zone);
var timeZoned2 = ZonedDateTime.of(date1, time1, zone);
var timeZoned3 = ZonedDateTime.of(localDateTime1, zone);
```

We start by getting the time zone object. The we use on of three approaches to 
create the `ZonedDateTime`. The first passes all of the fields individually. We 
don't recommend this approach, there are too many numbers, and it is hard to read. 
A better approach is to pass a `LocalDate` object and a `LocalTime` object or a 
`LocalDateTime` object, as  we saw in the second and third examples.

Although there are other ways of creating a `ZonedDateTime`, we only to need to know 
this three signatures for the exam:
```
public static ZonedDateTime of(
  int year, int month, int day, 
  int hour, int min, int sec, int nanos, 
  ZonedId zone)

public static ZonedDateTime of(
  LocalDate date, LocalTime time, ZoneId zone)

public static ZonedDateTime of(
  LocalDateTime dateTime, ZoneId zone)
```

Notice that there isn't an option to pass in the `Month` enum. Also, we did not 
use a constructor in any of the examples. The date and time classes have private 
constructors along with static methods that return instances. This is known as the 
_factory pattern_. The exam creator may throw something like this:
```
var d = new LocalDate();
```
This does not compile, is just a trap. Java does not allow to construct a date or 
time object directly from those classes.

[back to top](#chapter-4----core-apis)


### Manipulating Dates and Times

Adding dates is easy. The date and time classes are immutable, so we need to assign 
the results to a reference variable.
```
var date = LocalDate.of(2026, 1, 28);
System.out.println(date);   // 2026-01-28
date = date.plusDays(2);
System.out.println(date);   // 2026-01-30
date = date.plusWeeks(1);
System.out.println(date);    // 2026-02-06
...

date = date.minusMonths(10);  // 2025-04-06
date = date.minusYears(20);  // 2005-04-06

var time = LocalTime.of(13, 28);
System.out.println(time);   // 13:28
time = time.plusSeconds(15);
System.out.println(time);   // 13:28:15
```

The examples tell by themselves.

It is common for date and time methods to be chained. For example, without the 
print statements, the previous examples could be written as follows:
```
var date = LocalDate.of(2024, Month.JANUARY, 20);
var time = LocalTime.of(5, 15);
var dateTime = LocalDateTime.of(date, time)
    .minusDays(1)
    .minusHours(10)
    .minusSeconds(30);
```

When we have a lot of manipulation to make, this chaining comes in handy. What 
do you thin the code below prints?
```
var date = LocalDate.of(2024, Month.JANUARY, 20);
date.plusDays(10);
System.out.println(date);
```

It prints "January 20, 2024". Adding 10 day was useless because the program ignores 
the result. Whenever we see immutable types, we have to pay attention to make sure 
that we get the returned value.

In the Table 4.6 we can see all the arithmetic methods that the four classes have.

**Table 4.6: Arithmetic methods in  LocalDate, LocalTime, LocalDateTime and ZonedDateTime**

![arithmetic methods](./img/datetime_arithmetic_methods.png)


### Working with Periods

Now we know enough to do something fun with dates. Out zoo performs animal enrichment 
activities to give the animals something enjoyable to do. The head zookeeper has decided 
to switch the toys every month. This system will continue for three months to see how 
it works out.
```
public static void main(String[] args) {
  var start = LocalDate.of(2024, Month.JANUARY, 1);
  var end = LocalDate.of(2024, Month.MARCH, 30);
  performAnimalEnrichment(start, end);
}

private static void performAnimalEnrichment(LocalDate start, LocalDate end) {
  var upTo = start;
  while (upTo.isBefore(end)) {
    System.out.println("give new toy: " + upTo);
    upTo = upTo.plusMonths(1);                     // add a month
  }
}
```

This code works fine. It adds a month to the date until it hits the end date. The 
problem is that this method can't be reused. Out zookeeper wants to try different 
schedules to see which works best. Luckily, Java has a `Period` class that we can 
pass in. This code does the same thing as the previous example:
```
public static main(String... args) {
  var start = LocalDate(2024, 1, 1);
  var end = LocalDate(2024, 3, 30);
  var period = Period.ofMonths(1);      // create a period
  performAnimalEnrichment(start, end, period);
}

private static void performAnimalEnrichment(
    LocalDate start, LocalDate end, Period period) {    // using the generic period
  var upTo = start;
  while (upTo.isBefore(end)) {
    System.out.println("give a new toy: " + upTo);
    upTo = upTo.plus(period);                       // adds the period
  }
}
```

The method can add an arbitrary period of time that is passed in. This allows us to 
reuse the same method for different periods of time as our zookeeper changes their mind.

There are five ways to create a `Period` class:
```
var annually = Period.ofYears(1);   // every 1 year
var quarterly = Period.ofMonths(3);  // every 3 months
var weekly = Period.ofWeeks(1);
var everyThreeDays = Period.ofDays(3);
var everyYearAndWeek = Period.of(1, 0, 7);

System.out.println(Period.of(2, 3, 10));   // P2Y3M10D
```

There's one catch. We cannot chain methods when creating a `Period`. The following 
code looks like it is equivalent to the `everyYearAndAWeek` example, but it's not. 
One last method is used because the `Period.of` methods are static methods.
```
var wrong = Period.ofYears(1).ofWeeks(1);  // every week
```
This trick code is like writing the following:
```
var wrong = Period.ofYears(1);
wrong = Period.ofWeeks(1);
```

This is clearly not what we intended. That's why the `of()` method allows us to 
pass in the number of years, months, and days. They are all included in the same 
period, We will get a compiler warning about this. Compiler warnings tells us that 
something is wrong or suspicious without failing compilation.

The `of()` method takes only years, months and days. The ability to use another 
factory method to pass weeks is merely a convenience, As we might imagine, the 
actual period is stored in terms of years, months and days. When we print out the 
value, Java displays any non-zero parts using the format shown in Figure 4.9.

![datetime period format](./img/datetime_period_format.png)

**Figure 4.9: Period format**

As we can see, the `P` always starts ou the `String` to show it is a period measure. 
Then come the number of years, number of months, and number os days. If any of these 
are zero, they are omitted. Can you figure out what this output?
```
System.out.println(Period.ofMonths(3));
```

The output is "P3M". Remembering that Java omits any measures that are zero.

```
jshell> public static void main(String[] args) {
   ...>   var start = LocalDate.of(2026, 1, 1);
   ...>   var end = LocalDate.of(2026, 3, 30);
   ...>   var period = Period.ofMonths(1);  // create a period
   ...>   performAnimalEnrichment(start, end, period);
   ...> }
|  created method main(String[]), however, it cannot be invoked until method 
    performAnimalEnrichment(java.time.LocalDate,java.time.LocalDate) is declared

jshell> private static void performAnimalEnrichment(
   ...>     LocalDate start, LocalDate end, Period period) {  // uses generic period
   ...>   var upTo = start;
   ...>   while (upTo.isBefore(end)) { // check if still before end
   ...>     System.out.println("give new toy: " + upTo);
   ...>     upTo = upTo.plus(period);  // add a period
   ...>   }
   ...> }
|  created method performAnimalEnrichment(LocalDate,LocalDate)

jshell> main(new String[]{});
give new toy: 2026-01-01
give new toy: 2026-02-01
give new toy: 2026-03-01

```

The last thing to know about `Period`is what objects it can be used with. Let's 
look at some code:
```
3: var date = LocalDate.of(2024, 1, 20);
4: var time = LocalTime.of(6. 15);
5: var dateTime = LocalDateTime.of(date, time);
6: var period = Period.ofMonths(1);
7: System.out.println(date.plus(period));        // 2024-02-20
8: System.out.println(dateTime.plus(period));    // 2024-02-20T06:15
9: System.out.println(time.plus(period));        Exception
```

Lines 7 and 8 works as expected. They add a month to January 20, 2024, giving us 
February 20, 2024. The first has only the date, and the second has both the date 
and time.

Line 9 attempts to add a month to an object that has only a time. This won't work. 
Java throws an `UnsupportedTemporalTypeException` and complains that we attempted 
to use an unsupported unit: Months.

As we can see, we have to pay attention  to  the  type  of date and time objects 
every place we see them. `Periods` can only be added or subtracted to `LocalDate`, 
`LocalDateTime`,  and  `ZonedDateTime`.  That is,  periods cannot  be use with 
`LocalTime` objects.


### Working with Durations

`Duration` is intended for work with *smaller* units of time, specially, less 
than a day. For `Duration`, we can specify the number of days, hours, minutes, 
seconds, or nanoseconds. Although we can pass 365 days to make a year, we 
shouldn't.

Conveniently, `Duration` works roughly the same way as Period, except it is used 
with objects that have time. `Duration` is output beginning with PT, which we can 
think of as a period of time. A `Duration` is store in hours, minutes and seconds. 
The number of second includes fractional seconds.

```
var daily = Duration.ofDays(1);   // PT24H
var hourly = Duration.ofHours(1);  // PT1H
var everyMinute = Duration.ofMinutes(1);  // PT1M
var everyTenSec = Duration.ofSeconds(10);  // PT10S
var everyMilli = Duration.ofMillis(1);  // PT0.001S
var everyNano = Duration.ofNanos(1);  // PT0.000000001S   0.000_000_001S
```

Duration doesn't have a factory method that takes multiple units like Period does. If 
we want something to happen ever hour and a half, we need to specify 90 minutes.

Duration includes another more generic factory method. It takes a number and a 
`TemporalUnit`. The idea is something like "5 seconds". However, `TemporalUnit` is an 
interface and ate the moment, there is only one implementation named `ChronoUnit`.

Using `ChronoUnit` the previous example can be rewritten like this:
```
var daily = Duration.of(1, ChronoUnit.DAYS);
var hourly = Duration.of(1, ChronoUnit.HOURS);
...
```

ChronoUnit also includes some convenient units such as `ChronoUnit.HALF_DAYS` to 
represent 12 hours.

---
**ChronoUnit for Differences**

ChronoUnit is a great way to determine how far apart two Temporal values are. 
Temporal includes LocalDate, LocalTime, and so on. ChronoUnit is in the 
java.time.temporal package. 

```
import java.time.temporal.*

var one = LocalTime.of(5, 15);
var two = LocalTime.of(6, 30);
var data = LocalDate.of(2016, 1, 20);

System.out.println(ChronoUnit.HOURS.between(one, two));  // 1   (truncate, instead of round) 
System.out.println(ChronoUnit.MINUTES.between(one, two));  // 75
System.out.println(ChronoUnit.MINUTES.between(one, date));  // DateTimeException
```

The first print statement shows that between truncates rather than rounds. The 
second shows how easy it is to count in different units. Just change the `ChronoUnit` 
type. The last reminds us that Java will throw an exception if we mix up what can be 
done on date vs. time objects.

Alternatively, we can truncate any object with a time element. For example:
```
LocalTime time = LocalTime.of(3, 12, 45);
System.out.println(time);                                   // 03:12:45
LocalTime truncated = time.truncatedTo(ChronoUnit.MINUTES);
System.out.println(truncated);                              // 03:12
```

This example zeroes out any fields smaller than minutes. In our case, it gets 
rid of the seconds. 

---


Using a `Duration` works the same way as using a `Period`. Examples:
```
jshell> var date = LocalDate.of(2026, 1, 20);
date ==> 2026-01-20

jshell> var time = LocalTime.of(6, 15);
time ==> 06:15

jshell> var dateTime = LocalDateTime.of(date, time);
dateTime ==> 2026-01-20T06:15

jshell> var duration = Duration.ofHours(23);
duration ==> PT23H

jshell> System.out.println(time.plus(duration));
05:15

jshell> System.out.println(dateTime.plus(duration));
2026-01-21T05:15
```

Note that when we add an amount of time to a time and the result exceeds 24H, it 
simply wraps around, like a clock. In the other hand, if the object has an unit of 
that time that support the new value, it increases it.


### Period vs Duration

We have to remember that `Period` and `Duration` are not equivalent. This example 
shows a `Period` and a `Duration` of the same length:

```
var date = LocalDate.of(2026, 5, 25);
var period = Period.ofDays(1);
var days = Duration.ofDays(1);

System.out.println(date.plus(period));   // 2026-05.26
System.out.println(date.plus(days));  Unsupported unit: Seconds
```

Since we are working with a `LocalDate`, we are required to use `Period`. `Duration` 
has time units in it, even if we don't se them. and the are meant only for objects 
with time. Table 4.7 shows which objects can use `Period` and `Duration`

**Table 4.7: Where to use Period and Duration**

![where to use period and duration](./img/datetime_period_duration_usage.png)


### Working with Instants

The `Instant` class represent a specific moment in time in the GMT time zone. 
Suppose that we want to run a timer:
```
var now = Instant.now();
// do something time consuming
var later = Instant.now();

var duration = Duration.between(now, later);
System.out.println(duration.toMillis());  // return number milliseconds
```

In our cse, the "something time consuming" was just over a second, and the program 
printed out 1025.

We can convert a ZonedDateTime to an Instant:
```
jshell> var date = LocalDate.of(2026, 5, 25);
date ==> 2026-05-25

jshell> var time = LocalTime.of(11, 55, 00);
time ==> 11:55

jshell> var zone = ZoneId.of("America/Sao_Paulo");
zone ==> America/Sao_Paulo

jshell> var zonedDateTime = ZonedDateTime.of(date, time, zone);
zonedDateTime ==> 2026-05-25T11:55-03:00[America/Sao_Paulo]

jshell> var instant = zonedDateTime.toInstant();
instant ==> 2026-05-25T14:55:00Z

jshell> System.out.println(zonedDateTime);
2026-05-25T11:55-03:00[America/Sao_Paulo]

jshell> System.out.println(instant);
2026-05-25T14:55:00Z
```

We cannot convert a `LocalDateTime` to an `Instant` because an `Instant` represent 
a _point in time_ and a `LocalDateTime` does not contain a time zone, so it is not 
universally recognized around the world as the same moment in time.


### Daylight Saving Time

Some countries  observe _daylight saving time_.  This  is  where the clocks are 
adjusted by an hour twice a year to  make  better use of the  sunlight.  Not all 
countries participate, and those that  do, use  different weekends and times for 
the change. On the exam, only U.S. daylight saving time is  worked.  The act of 
moving the clock forward or back occurs at 2:00 a.m., which falls very early 
Sunday morning.

Figure 4.10 shows what happens with the clocks.  When we change  our  clocks  in 
March, time spring forward from 1:59 a.m. to 3:00 a.m.. when we change our clocks 
in November, time falls back, and we experience the hour from 1:00 a.m. to 1:59 
a.m. twice.

![how daylight saving time works](./img/datetime_how_daylight_savings_works.png)

**Figure 4.10: How daylight saving time works**

For example, on March 13, 2022, we move out clock forward an hour and jump from 
2:00 a.m. to 3:00 a.m.. This means that there is no 2:30 a.m. that day. If we 
wanted to know the time an hour later than 1:30, it would be 3:30.

```
var date = LocalDate.of(2022, Month.MARCH, 13);
var time = LocalTime.of(1, 30);
var zone = ZoneId.of("US/Eastern");
var dateTime = ZonedDateTime.of(date, time, zone);
System.out.println(dateTime);                       // 2022-03-13T01:30-05:00[US/Eastern]
System.out.println(dateTime.getHour());             // 1
System.out.println(dateTime.getOffset());           // -05:00

dateTime = dateTime.plusHour(1);
System.out.println(dateTime);                       // 2022-03-13T03:30-04:00[US/Eastern]
System.out.println(dateTime.getHour());             // 3
System.out.println(dateTime.getOffset());           // -04:00
```

We have to note that two things change in this example. The time jumps from 1:30 
to 3:30. The UTC offset also changes. In GMT time, since US is west of GMT, it is 
behind the time of GMT by -5 hours, so we add the time zone and goes form 1:30 
to 6:30 GMT. After we add 1 hour for DST, the time goes to 3:30 in US/Eastern and 
now the offset of time zone is -4. So, to get the time in GMT we add 4 hours and 
we get 7:30. So, in GMT we go from 6:30 to 7:30, meaning we really advance 1 hour.

Similarly, in November, an hour after the initial 1:30 a.m. is also 1:30 a.m. 
because at 2:00 a.m. we repeat the hour 1.
```
var date = LocalDate.of(2022, Month.NOVEMBER, 6);
var time = LocalTime.of(1, 30);
var zone = ZoneId.of("US/Eastern");
var dateTime = ZonedDateTime.of(date, time, zone);
System.out.println(dateTime);                       // 2022-11-06T01:30-04:00[US/Eastern]

dateTime = dateTime.plusHour(1);
System.out.println(dateTime);                       // 2022-11-06T01:30-05:00[US/Eastern]

dateTime = dateTime.plusHours(1);
System.out.println(dateTime);                       // 2022-11-06T02:30-05:00[US/Eastern]
```

We went from 5:30 GMT to 6:30 GMT and than to 7:30 GMT.

Finally, trying to create a time that doesn't exist, just rolls forward:
```
var date = LocalDate.of(2022, 3, 13);
var time = LocalTime.of(2, 30);
var zone = ZoneId.of("US/Eastern");
var dateTime = ZonedDateTime.of(date, time, zone);
System.out.println(dateTime);                       // 2022-03-13T03:30-04:00[US/Eastern]
```

**Java knows when the time zones changes for day light save time**, so it suppress 
the hour that do not exist in the day of change, in March. In the other way around, 
it adds the extra hour when the day light savings ends in November. 

So, if we try to create a `ZonedDateTime` at 2:30 in March, on the day of change, the 
time will go automatically to 3:30. In the contrary, if we create a ZonedDateTime 
at 1:30 in November, in the day of change, this time will be consider *the first* 
1:30, if we add an hour, we will still at 1:30. This occurs because in the day of 
change in November, the period between 1:00 and 1:59 occurs twice. In march, the 
period between 2:00 and 2:59 is suppressed.

[back to top](#chapter-4----core-apis)


## Summary

In this chapter we learned that a `String` is an immutable sequence of characters. 
Calling the constructor explicitly is optional. The concatenation operator (+) creates 
a new `String` with the content of the first `String` followed by the content of the 
second `String`. If either operand involved in the `+` expression is a `String`, 
concatenation is used; otherwise, addition is used. `String` literals are stored in 
the string pool.. The `String` class has many methods.


By contrast, a `StringBuilder` is a mutable sequence of characters. Most of the 
methods return a reference to the current object to allow method chaining. The 
`StringBuilder` class has many methods.

Calling `==` on `String` objects will check whether they point to the same object 
in the pool. Calling `==` on `StringBuilder` references will check whether they are 
pointing to the same `StringBuilder` object. Calling `equals()` on `String` objects 
will check whether the sequence of character is the same. Calling `equals()` on 
`StringBuilder` objects will check whether they are pointing to the same object 
rather than looking at the values inside.

An array is a fixed-size area of memory on the heap that has space for primitives 
or pointer to objects. We specify the size when creating it. For example, `int[] a` 
`= new int[6];`. Indexes begin with 00, and elements are referred to using a `[0]`. 
The `Arrays.sort()` method sorts an array. `Arrays.binarySearch()` searches a sorted 
array and returns the index of a match. If no match is found, it negates the position 
where the element would need to be inserted and subtracts 1. `Arrays.compare()` and 
`Arrays.mismatch()` check whether two arrays are equivalent. Methods that are passed 
varargs (...) can be used as if a normal array was passed in. In a multidimensional 
array, the second-level arrays an beyond can be different sizes.

The `Math` class provides a number of static methods for performing mathematical 
operations. For example, we can get minimums or maximums. We can round or even 
generate random numbers. Some methods work on any numeric primitive, and others 
only work on double.

A `LocalDate` contains jus a date, o `LocalTime` contains just a time, and a 
`LocalDateTime` contains both a date and time. All three have private constructors 
are are created using `LocalDate.now()` or `LocalDate.of()` (or the equivalent for 
each class). Date and times can be manipulated using _plusX_ or _minusX_ methods, 
where X could be _Day_, _Week_, _Month_, or _Year_. The `Period` class represents 
a number of days, months, or years to add to or subtract from a `LocalDate` or 
`LocalDateTime`. A `Duration` class represents an amount of time that can be added 
or subtract from `LocalTime` class. Both, Period and Duration, can be used with 
`LocalDateTime` and `ZonedDateTime` classes. 

