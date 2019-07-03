# FliSys Developer Guide

This document is still a little guide of how you can contribuite to the project through development codes.

## Code Editor Software

There is not a default code editor software. You can use your favorite software to develop code to FliSys, in case you does not have one, you can search on the web and below you can take a look in some suggestions:

* [VSCodium](https://github.com/VSCodium/vscodium)
* [Atom](https://atom.io)
* [Notepad++](https://notepad-plus-plus.org/)
* [Eclipse](https://projects.eclipse.org/projects/tools.pdt)

## Code Tabulation

1. **A right tabulation in your code is the first step to get approved in a new version of FliSys.** Instead use tab characters, configure your code editor software to replace to two spaces.

```
Tab replace: 02 spaces
```

**IMPORTANT:** a pull resquest will be automatic denied if have any tab character instead two spaces 

2. An "if" with many validator can be splited into lines instead use one line. Pay attention that each new line must have a new tab space, as follows:

```
if ( option_01 == "some_value"
      && option_n == "some_value"
       && option_10 == "some_value" )
{
  code goes here...
}
```

## Code Comments

Comments in the code is the best practice to yourself and others collaborator to maintain FliSys development, also it helps a lot during code reading during approval process. Some parts of code require comments, but you are free to add more others in the code.

1. **Before a function declaration**. This comments should describe what is the purpose of the function, which are its arguments and the expected return in case of success or failure, such as:

```
# @brief Describe the purpose of this function
# @param limit Integer. A number to limit database search. Default is 0 for no limit.
# @param word_search String. A string to be used in the search that contains its value. Default is blank.
# @return JSON
function db_search($limit = 0, $word_search = "") {
... code goes here ...
}
```

2. **Variable declaration in any scope (global, local, etc)**. This comment is required to a reader rapidly identify what is the purpose of that variable.

```
# will hold database response data after searching for lectures
$db_response = null;
```
or
```
$db_response = null;  # will hold database response data after searching for lectures
```

