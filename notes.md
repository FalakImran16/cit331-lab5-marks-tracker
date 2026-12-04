## Predictions (Task 1)
 
| Line | My prediction | Actual |
|------|---------------|--------|
| C1 | ... | ... |
| C2 | ... | ... |
| C3 | ... | ... |
| C4 | ... | ... |
| C5 | ... | ... |
| Order of D1 to D5 | ... | ... |

## Hoisting

## 

## Objects and JSON (Task 2)
 
1. G2 and G3 look similar. Why did only G3 change the original object?
G2 used the spread operator (`...record`) to create a separate copy of the object, whereas G3 (`const same = record`) only created a second reference pointing to the exact same object in memory.
2. Why is F2 undefined, and how would you fix it?
Arrow functions do not have their own `this` binding, so `this.label` looked outside the object; rewriting `read` as a shorthand method (`read() { return this.label; }`) fixes it.
3. When is ?? better than || ?
`??` (nullish coalescing) is better when `0` or `""` are valid values (such as a mark of `0`), because `||` treats all falsy values as missing while `??` only falls back on `null` or `undefined`.
4. Which error name did JSON.parse produce for single-quoted text?
`SyntaxError`.
5. localStorage can only keep text. How do JSON.stringify and JSON.parse solve this?
`JSON.stringify()` converts JavaScript objects or arrays into a JSON text string before saving to `localStorage`, and `JSON.parse()` converts that string back into usable JavaScript objects when loading.

## Sorting

`Array.prototype.sort()` mutates the array in place, so copying with `[...records]` first ensures changing the view's sort order does not alter the underlying `records` data array.

## Validation

Anchors (`^` and `$`) ensure the entire string matches the pattern from start to finish rather than accepting invalid prefixes or suffixes around a valid substring.

## Storage and security

1. **Why did the hostile record not appear?**
   `loadRecords()` validates every item using `isValidRecord()`, which rejected the malicious `<img ...>` course code because it failed the course regex (`^[A-Z]{3}\d{3}$`) and filtered it out before rendering.

2. **Which two defences protected you: validating on load, and textContent?**
   Validating on load stripped out the malformed/hostile object from `localStorage` before it reached the DOM, and using `textContent` instead of `innerHTML` escapes any special HTML characters as plain text so they cannot execute as scripts (preventing XSS).

3. **Why is validating on the client alone never enough?**
   A user can easily bypass client-side JavaScript by editing `localStorage`, modifying the DOM in DevTools, or sending raw requests directly to a server, so a real backend server must always validate data independently.

   ## Bug log (Task 7)

| # | Symptom (what I saw) | Cause | Fix |
|---|----------------------|-------|-----|
| 1 | `double(4)` returned `undefined` | Curly braces without `return` in arrow function | Removed braces: `(n) => n * 2` |
| 2 | Sorted as `[1,10,100,9]` | `sort()` without comparator sorts alphabetically as strings | Added `(a, b) => a - b` |
| 3 | `isPass(50)` returned `false` | Used `>` instead of `>=` | Changed to `percentage >= 50` |
| 4 | `total([1,2,3])` returned `null` (`NaN`) | Loop condition `i <= numbers.length` read `undefined` past end | Changed to `i < numbers.length` |
| 5 | `average([])` threw TypeError | `reduce` on empty array without initial value crashes | Added `if (numbers.length === 0) return 0` and initial `0` |
| 6 | `removeId` kept all items and mutated ids | Used assignment `=` instead of inequality `!==` | Changed to `item.id !== id` |
| 7 | `cheapNames` returned `undefined` | `forEach` returns `undefined` instead of a new array | Replaced `forEach` with `map` |
| 8 | Original object `r.obtained` mutated to 9 | Assigned object reference instead of cloning | Returned shallow copy `{ ...record, obtained: marks }` |
| 9 | `parseOrEmpty` crashed with SyntaxError | Unhandled `JSON.parse` exception on invalid JSON | Wrapped `JSON.parse` in `try/catch` returning `[]` |
| 10 | `isCourseCode("CIT3315")` returned `true` | Missing regex start/end anchors allowed extra digits | Added `^` and `$`: `/^[A-Z]{3}\d{3}$/` |
