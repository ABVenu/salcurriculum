<style>
/* Fenced code: light panel, dark text */
pre[class*="language-"],
.markdown-body pre,
pre {
  background: #f1f5f9 !important;
  border: 1px solid #e2e8f0 !important;
  border-radius: 8px !important;
  color: #0f172a !important;
}

pre code,
.markdown-body pre code {
  background: transparent !important;
  color: #1e293b !important;
  opacity: 1 !important;
}

/* Syntax highlighting on light background (hljs / Prism / pygments) */

pre code .hljs-keyword,
pre code .hljs-selector-tag,
pre code .hljs-selector-class,
pre code .hljs-section { color: #5b21b6 !important; }

pre code .hljs-string,
pre code .hljs-regexp,
pre code .hljs-addition { color: #0f766e !important; }

pre code .hljs-number,
pre code .hljs-literal { color: #b45309 !important; }

pre code .hljs-built_in,
pre code .hljs-title.function_,
pre code .hljs-title.class_,
pre code .hljs-function,
pre code .hljs-title { color: #1d4ed8 !important; }

pre code .hljs-variable,
pre code .hljs-template-variable,
pre code .hljs-attr,
pre code .hljs-name,
pre code .hljs-params { color: #0f172a !important; }

pre code .hljs-type { color: #0369a1 !important; }

pre code .hljs-meta,
pre code .hljs-doctag { color: #475569 !important; }

pre code .token.keyword { color: #5b21b6 !important; }
pre code .token.string { color: #0f766e !important; }
pre code .token.number { color: #b45309 !important; }
pre code .token.function { color: #1d4ed8 !important; }
pre code .token.operator,
pre code .token.punctuation { color: #334155 !important; }
pre code .token.parameter,
pre code .token.property { color: #0f172a !important; }

/* F-strings / template literals: `{var}` must stay dark (fixes white/lost contrast on light bg) */
pre code .hljs-subst,
pre code .hljs-template-variable,
.markdown-body pre code .hljs-subst,
.markdown-body pre code .hljs-template-variable {
  color: #0f172a !important;
}

pre code .hljs-string .hljs-subst,
pre code .hljs-string .hljs-subst *,
pre code .hljs-string .hljs-variable,
pre code .hljs-string .hljs-built_in,
pre code .hljs-string .hljs-keyword,
.markdown-body pre code .hljs-string .hljs-subst,
.markdown-body pre code .hljs-string .hljs-subst * {
  color: #0f172a !important;
}

/* Prism-style interpolation */
pre code .token.interpolation,
pre code .token.interpolation-punctuation,
pre code .token.string .token.punctuation,
pre code .language-python .token.string .token,
pre code .token.string .token.builtin {
  color: #0f172a !important;
}

/* VS Code TextMate-style meta.embedded / source inside string */
pre code span[class*="embedded"],
pre code span[class*="interp"] {
  color: #0f172a !important;
}

/* Pygments: String.Interpol (f-string `{…}` regions) */
pre code .si {
  color: #0f172a !important;
}

/* Comments (all common highlighters) */
.hljs-comment,
.hljs-quote,
span[class*="hljs-comment"],
.token.comment,
pre code .token.prolog,
pre code .token.doctype,
pre code .token.cdata,
.highlight .c,
.highlight .c1,
.highlight .cm,
.highlight .cp,
.highlight .cs,
.markdown-body pre code span.line > span[class*="block-comment"],
.markdown-body pre code span.line > span[class*="line-comment"] {
  color: #334155 !important;
  opacity: 1 !important;
}

/* Inline backticks in body text */
:not(pre) > code,
.markdown-body :not(pre) > code {
  color: #0f172a !important;
  background: rgba(30, 41, 59, 0.08) !important;
  opacity: 1 !important;
}

/* Mermaid edge labels (True / False): stop the text being clipped */
.edgeLabel,
span.edgeLabel,
.edgeLabel p,
foreignObject,
svg .label {
  overflow: visible !important;
}

span.edgeLabel,
.edgeLabel p {
  display: inline-block !important;
  box-sizing: content-box !important;
  padding: 6px 12px !important;
  line-height: 1.45 !important;
  background: #ffffff !important;
  border-radius: 4px;
}
</style>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #1e40af; background: linear-gradient(135deg, #f4f7fb 0%, #eef2f8 100%); padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

# **Problem Solving and Logic Building using Python**

Instructor notes. Brief points to teach from. About two code snippets per concept. Mix tools from earlier lessons — no new syntax families.

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #475569; background: #f8fafc; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Quick Recap — Why This Lesson**

- Already: variables, operators, conditionals, loops, break/continue, nested loops, lists, strings, sets, tuples, dicts, functions, args/kwargs, built-ins
- Gap: students know tools separately; typical questions mix them
- **Part 1 — patterns, string/list walks** · **Part 2 — linear scan, first occurrence, related medium problems**

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #2563eb; background: #eff6ff; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **What You Will Learn**

- Input → process → output + dry run
- Star and number patterns with nested loops
- Loop strings (count, reverse) and lists (sum, filter)
- Linear search: first occurrence, last, count, largest, palindrome, frequency

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #be123c; background: linear-gradient(135deg, #fff1f2 0%, #ffe4e6 100%); padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Part 1 — Patterns, Strings, and List Walks**

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #0d9488; background: #f0fdfa; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Problem-Solving Flow**

- **Official:** read the task, choose data and steps, code, check against sample input
- **Simple:** English question → plan → Python
- **Example:** attendance sheet — start at the top until the first matching name
- Four lines before typing: **Input · Process · Output · Dry run** (`n = 3` on paper)
- Common doubt: dry run is not only for bugs — it catches extra rows before you code

```mermaid
flowchart LR
    Q[Read the question] --> I[Name the input]
    I --> P[Plan the process]
    P --> O[Write the output]
    O --> D[Dry-run]
    D --> C[Code and check]
```

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #b45309; background: #fffbeb; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Pattern Printing**

- **Official:** nested loops — outer = row, inner = symbols on that row
- Inner loop **length depends on row number**
- Right triangle · inverted triangle · number triangle
- Trap: `range(n)` for rows when they expect 4 rows starting at 1 → use `range(1, n + 1)`

```python
n = 4
for row in range(1, n + 1):
    line = ""
    for star in range(row):
        line = line + "*"
    print(line)
```

```python
n = 4
for row in range(1, n + 1):
    line = ""
    for num in range(1, row + 1):
        line = line + str(num) + " "
    print(line)
```

**Predict:** `range(n - row + 1)` stars with `n = 3` → `***` / `**` / `*`

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #7c3aed; background: #f5f3ff; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Looping on Strings**

- Visit each character: `for ch in word`
- Vowel count = running total + `ch in "aeiou"`
- Reverse = walk from last index, or put each letter in front
- Strings are not edited in place — **build** a new one
- Uppercase vowels: `ch.lower()` first if needed

```python
word = "education"
vowels = "aeiou"
count = 0
for ch in word:
    if ch in vowels:
        count = count + 1
print(count)  # 5
```

```python
word = "masai"
reversed_text = ""
i = len(word) - 1
while i >= 0:
    reversed_text = reversed_text + word[i]
    i = i - 1
print(reversed_text)  # iasam
```

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #0369a1; background: #f0f9ff; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Looping on Lists**

- `for item in snacks` when you only need the value
- `for i in range(len(snacks))` when you need the **index**
- Sum = running total; start `total = 0` **before** the loop
- Filter evens into a **new** list with `% 2 == 0`

```python
marks = [70, 80, 90, 60]
total = 0
for score in marks:
    total = total + score
print(total)  # 300
```

```python
numbers = [3, 8, 5, 12, 7, 4]
evens = []
for n in numbers:
    if n % 2 == 0:
        evens.append(n)
print(evens)  # [8, 12, 4]
```

**Desk mix:** print `"hostel"` letter by letter; from `[2, 5, 8, 9]` print values `> 6`

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #be123c; background: linear-gradient(135deg, #fff1f2 0%, #ffe4e6 100%); padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Part 2 — Linear Scans and First Occurrence**

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #0d9488; background: #f0fdfa; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Linear Search and First Occurrence**

- **Official:** check each element in order until the target is found or the list ends
- **Simple:** start left, compare, stop on first match
- **Example:** find Meera on an unsorted class list
- First occurrence = **smallest index**; store `-1` for missing (`0` is a valid index)
- Teach the **loop**, not only `list.index()`

```mermaid
flowchart TB
    Start[Start at index 0] --> Check{Is this the target?}
    Check -->|Yes| Found[Save the index and stop]
    Check -->|No| Next{Any item left?}
    Next -->|Yes| Start
    Next -->|No| Missing[Report not found]
```

```python
def first_occurrence(items, target):
    i = 0
    while i < len(items):
        if items[i] == target:
            return i
        i = i + 1
    return -1

marks = [70, 80, 90, 80]
print(first_occurrence(marks, 80))  # 1
print(first_occurrence(marks, 50))  # -1
```

```python
def first_char_index(text, ch):
    i = 0
    while i < len(text):
        if text[i] == ch:
            return i
        i = i + 1
    return -1

print(first_char_index("masai", "a"))  # 1
```

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #b45309; background: #fffbeb; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Last Occurrence, Count, Largest**

- Last occurrence: **no break** — keep overwriting the index
- Count: running total over the **full** list
- Largest: `best = numbers[0]` — not `0` (negatives)
- Second largest: remember **two** values

| Job | Stop early? | Store |
|-----|-------------|-------|
| First occurrence | Yes | One index |
| Last occurrence | No | Updating index |
| Count | No | Total |
| Largest | No | Best so far |

```python
def last_occurrence(items, target):
    found_at = -1
    i = 0
    while i < len(items):
        if items[i] == target:
            found_at = i
        i = i + 1
    return found_at

print(last_occurrence([70, 80, 90, 80], 80))  # 3
```

```python
def largest(numbers):
    best = numbers[0]
    i = 1
    while i < len(numbers):
        if numbers[i] > best:
            best = numbers[i]
        i = i + 1
    return best

print(largest([40, 90, 70, 85]))  # 90
```

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #7c3aed; background: #f5f3ff; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Palindrome and Frequency**

- Palindrome: reverse with a loop, then compare · or two indexes moving in
- Frequency: dictionary as a tally card — one running total **per letter**

```python
def is_palindrome(word):
    reversed_text = ""
    i = len(word) - 1
    while i >= 0:
        reversed_text = reversed_text + word[i]
        i = i - 1
    return reversed_text == word

print(is_palindrome("level"))  # True
print(is_palindrome("masai"))  # False
```

```python
def letter_count(word):
    freq = {}
    for ch in word:
        if ch in freq:
            freq[ch] = freq[ch] + 1
        else:
            freq[ch] = 1
    return freq

print(letter_count("masai"))  # a appears twice
```

**Predict:** `[5, 7, 5, 9, 5]` first `5` with `break` → `0`. Without `break` → `4`.

</div>

<div markdown="1" style="color: #0f172a; border-left: 5px solid #0f766e; background: #f0fdfa; padding: 14px 18px; margin: 18px 0; border-radius: 0 10px 10px 0; box-shadow: 0 1px 2px rgba(0,0,0,0.04);">

## **Key Takeaways**

- Plan: input → process → output, then dry-run a tiny example
- Nested loops print patterns; string/list walks share the same visit-and-update idea
- First occurrence = linear search + stop at first match (`-1` if missing)
- Last / count / largest / palindrome / frequency = same scan, different stored answer
- Upcoming: generative AI and prompts (theory)

</div>
