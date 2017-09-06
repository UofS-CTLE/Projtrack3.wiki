This guide is intended to optimize readability throughout the project. If we're all using the same coding style (or at least similar coding style), it will minimize the number of comments we need to make in the project. Additionally, a clear convention for naming and source code layout will reduce the amount of time necessary to read through team members' code.

## Python Version
The production server environment is running an installation of Python 2. *HOWEVER*, this repository should make an effort to use fully backward-compatible Python 3 for compatibility and relevance purposes.

## Naming

It is *imperative* that variable/class/method/function names be adequately descriptively named.

| Public Class Method   | method_name      |
|-----------------------|------------------|
| Private Class Method  | `_method_name`   |
| Internal Class Method | `__methodname__` |
| Class Variable        | `variable_name`  |
| Class Name            | `ClassName`      |
| File Name             | `file_name`      |

## Tabbing
**All** files should be submitted with 4-space tabs. At no time should **tab** ('\t') characters be used in source code. The whitespace-delimited syntax of the Python language introduces serious problems if all contributors to the project are not using uniform spacing.

## Style
Refer to [the Python style guide](https://www.python.org/dev/peps/pep-0008/) for hints on writing Pythonic code. Optionally, use a syntax-checking IDE like [PyCharm Community Edition](https://www.jetbrains.com/pycharm/download/)
