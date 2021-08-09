# Practices

This article covers (best) practices followed by the ViEWS team. These
practices should be followed in almost all cases when contributing to ViEWS 3.

## Language and idioms 

The primary programming language used to write ViEWS 3 is Python, specifically
Python 3.8. A deep and intimate knowledge of Python is necessary, although the
ViEWS 3 codebase should be as simple and approachable as possible.

ViEWS 3 is written in a mostly functional style, with an emphasis on simple,
testable, composable granular functions. 

In the context of Python, one slightly exotic aspect of the ViEWS 3 code is the
use of monads for error handling. For a good introduction to how monads make
programming with error-prone functions safer, see 
[this excellent blogpost](https://fsharpforfunandprofit.com/rop/). 
The monad implementation used is [pymonad](https://pypi.org/project/PyMonad/).

In some parts of ViEWS, language and framework (numpy) "exploits" and tricks
are used whenever large performance gains can be achieved. These sections of
the code might be more difficult to read, but are rigorously tested, and should
not need much "maintenance" 
([example](https://github.com/prio-data/fast_views/blob/master/fast_views/inner_join.py)).
