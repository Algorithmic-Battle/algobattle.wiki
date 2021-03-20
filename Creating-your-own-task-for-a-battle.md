Problems(tasks) are created as packages and are automatically imported by supplying their
path to the `battle` executable.

The basic directory structure of a task is the following:
<pre>
newtask
├── generator
│   └── Dockerfile
├── solver
│   └── Dockerfile
├── parser.py
├── problem.py
├── verifier.py
└── __init__.py
</pre>

The `problem.py` file is the easiest to fill. It defines a new subclass of the
abstract `Problem` class, imports the verifier and parser and sets a few 
parameters such as the smallest instance size on which the problem can be run.

The `parser.py` implements methods that are used for cleaning up whatever
instance or solutions the solvers and generators produce, such that the verifier
is able to semantically check them for correctness. Lines of the input that do
not conform to the defined format are discarded, along with a warning.

The `verfier.py`, as already mentioned, checks the input semantically. At least
two functions need to be implemented: One that verifies that a solution is
correct for an instance and one that verifies that a solvers solution is of a
required quality (usually that its size is at least equal to that of the
generator). The verifier should be able to handle the cases that an empty
instance is given (the solution is automatically valid) or that an empty
solution is given (the solution is automatically invalid).

In order to integrate a problem file, an `__init__.py` is required that contains
an import of the class created in the `problem.py` file, renaming it to
`Problem`:
```
from .problem import MyNewProblemClass as Problem 
```
In order to test the functionality of your problem implementation, it is
recommended to create a dummy `solver` and `generator` in the problem directory.
These can return the same instance and solution for each instance size, assuming
the problem definition allows this. The `solver` and `generator` folders are
also the default paths for solvers and generators of both teams if no other path
is given.

If you want to execute a run on your newly created problem, execute
```
battle /path/to/newtask
```
There are a few example tasks in the `algobattle/problems` directory of this
repository with task descriptions, if you want a reference for creating your own
tasks.

# Necessary knowledge about the parser.py API
The parser enforces a few methods that need to be implemented. We give a short overview over the expected behaviour of an implementation.
```
decode(self, raw_input: bytes) -> any:
```
This is the first method that will be called of the parser. The raw_input is a byte-encoded string, which contains the output of the generator or solver. The job of the `parser.decode` method is to convert the string into a format which can be further processed by the `split_into_instance_and_solution` method. For most problems, a sensible functionality for the `parser.decode` method is splitting the input string into lines at its newlines and possibly already splitting up the elements of each line into a list or tuple.
The goal is to preprocess the input in a way such that the `parser.split_into_instance_and_solution` can do its job without having to further preprocess the strings.

An example could look like the following
```
b'e 1 2\ne 3 2\ns set1 1\ns set1 3\ns set2 2\na set 2\ns foo bar\ne foo bar'
```
is converted to
```
[('e', '1', '2'), ('e', '3', '2'), ('s', 'set1', '1'), ('s', 'set1', '3'), ('s', 'set2', '2'), ('a', 'set', '2'), ('s' 'foo', 'bar'), ('e', 'foo', 'bar')]
```
---
```
split_into_instance_and_solution(self, raw_input: any) -> Tuple[any, any]
```
The `parser.split_into_instance_and_solution` method accepts whatever format is output by the `parser.decode` method and outputs a tuple, with the first element containing the instance line(s) and the second element containing the solution line(s). All lines that are not instance or solution lines as defined in the problem are discarded.

An example could look like the following
```
[('e', '1', '2'), ('e', '3', '2'), ('s', 'set1', '1'), ('s', 'set1', '3'), ('s', 'set2', '2'), ('a', 'set', '2'), ('s' 'foo', 'bar'), ('e', 'foo', 'bar')]
```
is converted to
```
([('e', '1', '2'), ('e', '3', '2'), ('e', 'foo', 'bar')], [('s', 'set1', '1'), ('s', 'set1', '3'), ('s', 'set2', '2'), ('s' 'foo', 'bar')])
```
---
```
parse_instance(self, raw_instance: any, instance_size: int) -> any
```
The `parser.parse_instance` method is one of the two main functions of the parser. Its job is to discard any syntactically wrong lines from a given instance and returning a cleaned up instance. Removing lines may make the instance semantically invalid already, but this should not be checked at this point already, but by the verifier later. While each problem has its own syntax, common checks for an instance are the following:
* Are there lines with too many entries?
* Are there lines with too few entries?
* Are the lines compatible with the given instance_size?
* Are there duplicate lines?
* Are there lines not following the wanted format, e.g. replacing numbers by letters?

An example could look like the following
```
[('e', '1', '2'), ('e', '3', '2'), ('e', 'foo', 'bar')]
```
is converted to
```
[('e', '1', '2'), ('e', '3', '2')]
```
---
```
parse_solution(self, raw_solution: any, instance_size: int) -> any
```
Similarly to the `parser.parse_instance` method, the `parser.parse_solution` method is responsible for discarding syntactically wrong lines from a given solution. The common checks for the solution are similar to those of the `parser.parse_instance` method.

An example could look like the following
```
[('s', 'set1', '1'), ('s', 'set1', '3'), ('s', 'set2', '2'), ('s' 'foo', 'bar')]
```
is converted to
```
[('s', 'set1', '1'), ('s', 'set1', '3'), ('s', 'set2', '2')]
```
---
```
encode(self, input: any) -> bytes:
```
The `parser.encode` method converts an instance back to a bytes object that can be passed to a solver (and meets the problem specifications on the expected format). It is fed the output of the `parser.parse_instance` method, so make sure that these methods are compatible!

An example could look like the following
```
[('e', '1', '2'), ('e', '3', '2')]
```
is converted to
```
b'e 1 2\ne 3 2'
```