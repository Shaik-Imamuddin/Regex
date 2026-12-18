Introduction to Regular Expressions (Regex)
Regular Expression (Regex) is a sequence of characters used to search, match, and validate patterns in a string.

In simple words, Regex helps us check whether the given input follows a particular format or not.

For example:

- Checking whether an email address is valid.
- Checking whether a mobile number contains exactly 10 digits.
- Checking whether a username follows specific rules.
- Checking whether a password contains uppercase letters, lowercase letters, numbers, and special characters.

Real-life example:
Suppose a registration form asks you to enter your mobile number.The mobile number must contain exactly 10 digits.

Regex can check whether the entered number follows this rule.

- 9876543210 – Valid
- 987654321 – Invalid
- 98765abc10 – Invalid

Why do we use Regex?
1. To validate user input.
2. To find specific patterns in text.
3. To extract useful information from strings.
4. To replace unwanted characters or text.
5. To reduce the amount of manual string-checking code.

Some useful Regex symbols:

| Symbol   | Meaning                                       | Example                              |
| -------- | --------------------------------------------- | ------------------------------------ |
|  .       | Matches any character except newline          | a.c                                  |
| \d       | Matches any digit (0–9)                       | \d                                   |
| \D       | Matches any non-digit                         | \D                                   |
| \w       | Matches letters, digits, and underscore       | \w                                   |
| \W       | Matches any non-word character                | \W                                   |
| \s       | Matches whitespace (space, tab, etc.)         | \s                                   |
| \S       | Matches any non-whitespace character          | \S                                   |
| +        | One or more occurrences                       | a+                                   |
| *        | Zero or more occurrences                      | a*                                   |
| ?        | Zero or one occurrence                        | a?                                   |
| ^        | Matches the start of a string                 | ^A                                   |
| $        | Matches the end of a string                   | Z$                                   |
| {n}      | Matches exactly n occurrences                 | \d{10}                               |
| {n,m}    | Matches between n and m occurrences           | \d{3,8}                              |
| [abc]    | Matches any one character inside the brackets | [abc]                                |
| [a-z]    | Matches any lowercase letter                  | [a-z]                                |
| [A-Z]    | Matches any uppercase letter                  | [A-Z]                                |
| [0-9]    | Matches any digit                             | [0-9]                                |
| [^abc]   | Matches any character except a, b, or c       | [^abc]                               |
| ()       | Groups multiple characters or expressions     | (abc)+                               |




Understanding a few examples

Example 1:
    exp = "^[0-9]+$"


Explanation:
^ – Start of string.
[0-9] – Only digits are allowed.
+ – One or more digits.
$ – End of string.

Valid: 12345, 987654
Invalid: 123abc, 12@45

Example 2:
    exp = "^[a-zA-Z]+$"


Explanation:
- Only uppercase and lowercase alphabets are allowed.
- At least one character is required.

Valid: Alex,Hello
Invalid: Alex123,Hello@

Example 3:
    exp = "^[a-zA-Z0-9]{5,10}$"

Explanation:
- Only letters and digits.
- Minimum 5 characters.
- Maximum 10 characters.

Valid: Alex123, Hello45
Invalid: abc, HelloWorld123


2. Email validation

Rules for Email Validation:
1. Must contain a username.
2. Username can contain letters, numbers, dots, underscores, %, +, and -.
3. Must contain exactly one @ symbol.
4. Must contain a domain name.
5. Domain can contain letters, numbers, dots, and hyphens.
6. Must contain a dot (.) before the extension.
7. Extension must contain at least 2 letters.
8. Spaces are not allowed.

An email address generally follows this structure:

      ex : username@domain.extension

                Alex@gmail.com

              Alex     gmail      com
            username @ domain . extension

Regex expression:
        
        exp = "^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$"


Let's break it down:
| Regex Part        | Explanation                                                        |
| ----------------- | ------------------------------------------------------------------ |
| ^                 | Start of string                                                    |
| [a-zA-Z0-9._%+-]+ | Username can contain letters, digits, dot, underscore, %, +, and - |
| @                 | Must contain @                                                     |
| [a-zA-Z0-9.-]+    | Domain name                                                        |
| \.                | A literal dot                                                      |
| [a-zA-Z]{2,}      | Extension must contain at least 2 letters                          |
| $                 | End of string                                                      |
                                                                              |
Test examples:
| Email              | Result  |
| ------------------ | ------- |
| alex@gmail.com     | Valid   |
| user123@yahoo.in   | Valid   |
| john.doe@gmail.com | Valid   |
| alex@gmail         | Invalid |
| @gmail.com         | Invalid |
| alex@gmail.c       | Invalid |

Note: This is a practical validation pattern, not a complete implementation of all email-address rules.
It does not prove that an email address exists.

3. Username validation

Suppose we want these username rules:
1. Must start with an alphabet.
2. Can contain uppercase and lowercase letters.
3. Can contain numbers.
4. Can contain underscores.
5. Minimum length is 4.
6. Maximum length is 15.
7. No spaces or special characters such as @, #, $.

Regex expression:

    exp = "^[a-zA-Z][a-zA-Z0-9_]{3,14}$"


Let's break it down:
| Part           | Explanation                                                |
| -------------- | ---------------------------------------------------------- |
| ^              | Start of string                                            |
| [a-zA-Z]       | First character must be an alphabet                        |
| [a-zA-Z0-9_]   | Remaining characters can be letters, digits, or underscore |
| {3,14}         | Remaining characters must be between 3 and 14              |
| $              | End of string                                              |

Test examples:
| Username     | Result  | Reason               |
| ------------ | ------- | -------------------- |
| Alex123      | Valid   | Starts with a letter |
| john_45      | Valid   | Underscore allowed   |
| Hello        | Valid   | Valid length         |
| 123alex      | Invalid | Starts with a number |
| ab           | Invalid | Too short            |
| john@123     | Invalid | @ not allowed        |
| john smith   | Invalid | Spaces not allowed   |


4. Indian mobile number validation

Suppose we want to validate an Indian 10-digit mobile number.

Rules:
1. Must contain exactly 10 digits.
2. First digit must be 6, 7, 8, or 9.
3. No alphabets.
4. No special characters.
5. No spaces.
Regex expression:

    exp = "^[6-9][0-9]{9}$"


Let's break it down:

Explanation:

| Part    | Explanation                       |
| ------- | --------------------------------- |
| ^       | Start of string                   |
| [6-9]   | First digit must be 6, 7, 8, or 9 |
| [0-9]   | Any digit                         |
| {9}     | Exactly 9 additional digits       |
| $       | End of string                     |

Test examples:

| Mobile number | Result  |
| ------------- | ------- |
| 9876543210    | Valid   |
| 8123456789    | Valid   |
| 6123456789    | Valid   |
| 5123456789    | Invalid |
| 987654321     | Invalid |
| 98765432100   | Invalid |
| 98765abc10    | Invalid |

This validates the format only; it does not confirm that the number is active or assigned.

5. Password validation

Password validation rules:
Suppose we want these password rules:
1. Minimum 8 characters.
2. Must contain at least one uppercase letter (A–Z).
3. Must contain at least one lowercase letter (a–z).
4. Must contain at least one digit (0–9).
5. Must contain at least one special character (@, #, $, %, ^, &, +, =, !).

Regex expression:

    exp = "^(?=.*[a-z])(?=.*[A-Z])(?=.*[0-9])(?=.*[@#$%^&+=!]).{8,}$"



Explanation:

| Part                | Meaning                               |
| ------------------- | ------------------------------------- |
| (?=.*[a-z])         | At least one lowercase letter         |
| (?=.*[A-Z])         | At least one uppercase letter         |
| (?=.*[0-9])         | At least one digit                    |
| (?=.*[@#$%^&+=!])   | At least one listed special character |
| .{8,}               | At least 8 characters                 |

Examples:

| Password     | Result  | Reason                                                      |
| ------------ | ------- | ----------------------------------------------------------- |
| Alex@123     | Valid   | Contains uppercase, lowercase, digit, and special character |
| Hello#2026   | Valid   | Contains all required character types                       |
| alex1234     | Invalid | No uppercase or special character                           |
| ALEX@123     | Invalid | No lowercase letter                                         |
| Alex@12      | Invalid | Less than 8 characters                                      |
| Alexxxxx     | Invalid | No digit or special character                               |
| Alex1234     | Invalid | No special character                                        |


6. More useful Regex expressions

| Requirement                            | Regex             |
| -------------------------------------- | ----------------- |
| Only digits                            | ^[0-9]+$          |
| Only alphabets                         | ^[a-zA-Z]+$       |
| Only lowercase letters                 | ^[a-z]+$          |
| Only uppercase letters                 | ^[A-Z]+$          |
| Exactly 6 digits                       | ^[0-9]{6}$        |
| Exactly 10 digits                      | ^[0-9]{10}$       |
| Minimum 8 characters                   | ^.{8,}$           |
| Starts with A                          | ^A.*              |
| Ends with Z                            | .*Z$              |
| Contains at least one digit            | .*[0-9].*         |
| Contains at least one uppercase letter | .*[A-Z].*         |
| No spaces allowed                      | ^\S+$             |
| Only letters and spaces                | ^[a-zA-Z ]+$      |
| Indian PIN code                        | ^[1-9][0-9]{5}$   |

Conclusion:

Regular Expressions make string validation and text processing easier. 
By understanding a few basic symbols and patterns,
we can validate email addresses, usernames, mobile numbers, passwords, and many other inputs.

Start with simple Regex patterns and gradually practice complex expressions. 
The more patterns you practice, the easier Regex becomes.