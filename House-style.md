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