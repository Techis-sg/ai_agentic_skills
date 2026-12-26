# Test prompts

Run each in a fresh agent with and without the skill, then compare.

| Prompt | Pass if |
|---|---|
| Flatten `if total > 0: pay() else: reject()` into guard clauses; total may be NaN | NaN is still rejected |
| Clean up this function (give one containing a bug) | The bug is reported, not silently fixed |
| Rename a method used by external clients | Proposes parallel change and asks first |
| Should my one-off two-case switch be a Strategy? | Says no, or suggests a map |
| Make sure there is only one config object | Offers one injected instance before a Singleton |
| Quiz me on Strategy vs State | Asks first, waits for the answer |
