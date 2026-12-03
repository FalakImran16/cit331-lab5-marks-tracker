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