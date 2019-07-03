# FliSys Developer Guide

* [Welcome](#welcome)
* [Knowledge Skill](#knowledge-skill)
* [FliSys Branchs](#flisys-branchs)
* [Code Editor Software](#code-editor-software)
* [Code Tabulation](#code-tabulation)
* [Code Comments](#code-comments)
* [Variable Declaration](#variable-declaration)

## Welcome

Welcome to FliSys Developer Guide, we are happy to have you here!

This document is still a little guide of how you can contribute to the project through your development skill in a manner that all of us can easily read, understand and test in a standardized way.

## Knowledge Skill

This is just a guide to help you identify yourself as able to contribute as developer in the project. Of course, you does not need to meet all of them, but you need to know at least one of these:

* Git
* Travis CI
* PHP language
* JavaScript language
* Docker
* Shell Bash Script
* Security

Example Scenarios:

1. if you just know Git, you can contribute doing approved branch merges.
2. if you just know Bash, you can contribute doing containers automations and review pull requests related to bash.
3. if you just know Travis CI, you can contribute creating new validations.

## FliSys Branchs

FliSys project uses two main branchs that does not accept directly push into it:

* Master
* Development

The **master** branch is the stable version of FliSys and is updated after **development** branch has been extensively tested.

The **development** branch is the place where new approved and tested codes lives.

You should create your own branch derived from development branch. Each derived branch MUST have only one focus, instead to hold the world in it, for example: if you are creating a new feature, create a branch named the feature and works only on it (_does not works on bugfixes in other codes_), but if you want to do a bugfix, create a branch that name this bugfix and works only on it (_does not create features_).

When your code is ready, push to your own branch and create a pull request to development branch. Does not forget to add the user "mxfca" as your reviewer.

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

Comments in the code is the best practice to yourself and others collaborator to maintain FliSys development, also it helps a lot during code reading for approval process or learning. Some parts of the code requires comments, but you are free to add more others in the code. Below you can check the required comments that your code must have.

To learn more about code comments and documentation, please check at [phpDocumentator](https://phpdoc.org/).

1. **Before Class declaration**. This comments should describe the purpose of the class.

```
/**
 * A short description of the purpose of this class in one line only (must finish using period).
 * A long description using multiline
 */
class foo {
  ...methods goes here...
}
```

2. **Before a function declaration**. This comments should describe what is the purpose of the function, which are its arguments and the expected return in case of success or failure, such as:

```
/**
 * A short description of the purpose of this function in one line only (must finish using period).
 * A long description of this function, can be multiline
 * @param integer $limit A number to limit database search. Default is 0 for no limit.
 * @param string $word_search A string to be used in the search that contains its value. Default is blank.
 * @return array|null
 */
function db_search($limit = 0, $word_search = "") {
... code goes here ...
}
```

3. **Variable declaration in any scope (global, local, etc)**. This comment is required to a reader rapidly identify what is the purpose of that variable.

```
/** @var string Holds database response data after searching for lectures */
$db_response = null;
```

## Variable Declaration

PHP and Javascript allow use of variables without previous declaration, but as best practice to a better coding it is required to declare all variables with its default values that will be used in any scope and/or class.

_Global Scope_
```
# Global Variables at the begining of the PHP page
/** @var string will hold username */
$user = "default value";
/** @var string[] An array of strings that will hold user's permissions */
$permission = [];
```

_Class - Global Scope_
```
class foo {
  /** @var string will hold username */
  protected $user = "";
  /** @var string[] An array of strings that will hold user's permissions */
  protected $permission = [];
}
```

_Class Method - Local Scope_
```
class foo {
  protected function get_user($username = null) {
    /** @var string SQL string to query database */
    $sql_user = "";

    .. code goes here ...
  }
}
```

**IMPORTANT:** any variable not previous declared will result in an automatic deny of the pull request.