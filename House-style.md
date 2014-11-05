### The house style guide

Prefer combining `if` and a `bool`-castable declaration used within the body. e.g.
```
weak_ptr<int> wi;

// Good
if (auto i = wei.lock())
    ++*i;

// Less good:
{
  auto i = wei.lock();
  if (i)
      ++*i;
}
```

By and large, expression length (in characters or lines of source code) should be proportional to expression side-effects or importance of meaning. Expressions that are language syntax and have little state-progression content should be reduced as much as the language sensibly allows.

Variable declarations are mostly language syntax and thus should be compacted as much as possible.

**Guideline for exceptions/asserts** (source: email of Gav)
* Preconditions should be replaced as exceptions handled as low level as possible.
* Logical tautologies should, if sensibly recoverable locally, moved to the asserts/assertsEqual macros (this might be returning some zero/null value or turning the function into a NOP - I expect this to be the case for almost all).
* If sensibly recoverable up the stack, move to an exception (I don't expect this to be the case often).
* Otherwise keep it as a strict assert.