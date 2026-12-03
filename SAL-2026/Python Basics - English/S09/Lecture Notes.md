# Problem Solving and Logic Building using Python

## What You Will Learn in This Lesson

You have already learnt **variables**, **operators**, **`if` / `elif` / `else`**, **`while`** and **`for`**, **`break`** and **`continue`**, **nested loops**, **lists**, **strings**, **sets**, **tuples**, **dictionaries**, **functions**, **`*args`**, **`**kwargs`**, and common **built-in tools**. Each of those skills was taught on its own.

A real coding question mixes them. You must read the question, choose a loop, store a running answer, and stop at the right time.

In this lesson, you will practise **problem solving** — turning a written task into Python — using typical logic problems. You will print **patterns**, walk **strings** and **lists**, then solve **medium scans** such as **first occurrence**.

By the end, you will be able to:

- Follow **input → process → output**, and **dry-run** a few steps on paper
- Print **star** and **number** patterns with **nested loops**
- Loop through a **string** to count letters and reverse text
- Loop through a **list** to print, total, and filter values
- Explain **linear search** and find the **first occurrence** of a value
- Scan for **last occurrence**, a **count**, or the **largest** value
- Wrap a scan in a **function** that **`return`s** a result

---

## Why Logic Building Comes Next

You already know the tools. The next skill is **choosing** which tool to use, and in which order.

- A canteen board that prints rows of stars is a **nested loop**, not a dictionary.
- Finding the first "tea" on a snack list is a **linear walk** with **`break`**, not a sort.
- Counting how many times "a" appears in a name is a **string loop**, not a set.

- **Official Definition:** **Problem solving** in programming is the process of reading a task, choosing data and steps, writing code, and checking the result against sample input.
- **In Simple Words:** You turn a question in English into a clear plan, then into Python.
- **Real-Life Example:** Finding your roll number on a printed attendance sheet — you start at the top and read name by name until the first match. That is a scan, not a guess.

```mermaid
flowchart LR
    Q[Read the question] --> I[Name the input]
    I --> P[Plan the process]
    P --> O[Write the output]
    O --> D[Dry-run with a small example]
    D --> C[Code and check]
```

---

## Part 1 — Patterns, Strings, and List Walks

This part builds speed with **nested loops** and with walking **text** and **lists**. Medium search problems come in the next part.

### A Repeatable Problem-Solving Flow

Before you type, write four short lines.

| Step | Question you answer | Tiny example |
|------|---------------------|--------------|
| **Input** | What values arrive? | `n = 3`, or `word = "tea"` |
| **Process** | What repeats? What do you store? | Outer loop for rows, inner loop for stars |
| **Output** | What should appear? | Three lines of stars |
| **Dry run** | What happens on step 1, 2, 3? | Row 1: one star; row 2: two stars |

- **Official Definition:** A **dry run** is tracing the code on paper with a small input, updating variables after each step, and writing the printed lines.
- **In Simple Words:** You play computer with a pencil, using a tiny example.
- **Real-Life Example:** Before packing tiffins for 50 students, you pack **three** boxes first and check that rice, dal, and pickle are all present.

**Common doubt:** Is a dry run only for failed programs? No. A dry run **before** coding stops off-by-one mistakes such as printing four rows when `n` is 3.

### Pattern Printing with Nested Loops

A **pattern** is a shape made of characters, usually `*` or digits, printed row by row.

- **Official Definition:** **Pattern printing** uses nested loops: the **outer** loop chooses the row, and the **inner** loop prints the symbols in that row.
- **In Simple Words:** One loop walks down the page. Another loop walks across the line.
- **Real-Life Example:** A school notice board with 4 rows of stars for a festival decoration — row 1 has one star, row 2 has two, and so on.

You already used nested loops. Here the inner loop's **length depends on the row number**.

```python
# Right triangle of stars — n rows
n = 4  # Number of rows to print
row = 1  # Start from the first row
while row <= n:  # Repeat until all rows are done
    star = 1  # Count of stars printed on this row
    line = ""  # Collect stars for this row
    while star <= row:  # This row needs 'row' stars
        line = line + "*"  # Add one star
        star = star + 1  # Move to the next star
    print(line)  # Print the finished row
    row = row + 1  # Move to the next row
```

**How the code works:**

- When `row` is `1`, the inner loop runs **once** → `*`
- When `row` is `2`, the inner loop runs **twice** → `**`
- When `row` is `4`, the inner loop runs **four** times → `****`
- **`line`** is rebuilt every row so previous stars are not kept.

**Expected output:**

```text
*
**
***
****
```

The same triangle with a **`for`** loop and **`range`**:

```python
# Same right triangle using for and range
n = 4  # Number of rows
for row in range(1, n + 1):  # row is 1, 2, 3, 4
    line = ""  # Empty line for this row
    for star in range(row):  # Repeat 'row' times
        line = line + "*"  # Add one star
    print(line)  # Show the row
```

**How the code works:**

- `range(1, n + 1)` gives row numbers **1 to n**.
- `range(row)` gives `0, 1, …, row-1` — that is **row** repeats.
- **Common error:** Using `range(n)` for rows prints rows `0` to `n-1`. For a 4-row triangle, use `range(1, n + 1)` or print `row + 1` stars.

An **inverted** triangle prints fewer stars on each later row.

```python
# Inverted triangle — start with n stars, then fewer
n = 4  # Tallest row has 4 stars
for row in range(n, 0, -1):  # 4, 3, 2, 1
    line = ""  # Build this row
    for star in range(row):  # Print 'row' stars
        line = line + "*"  # Add one star
    print(line)  # Show the row
```

**How the code works:**

- `range(n, 0, -1)` counts **down**.
- First printed line has 4 stars. Last printed line has 1 star.
- The same idea works with numbers instead of stars.

```python
# Number triangle — print 1, then 1 2, then 1 2 3
n = 4  # Number of rows
for row in range(1, n + 1):  # Each row
    line = ""  # Text for this row
    for num in range(1, row + 1):  # Numbers from 1 to row
        line = line + str(num) + " "  # Add the digit and a space
    print(line)  # Show the row
```

**How the code works:**

- **`str(num)`** turns the integer into text so you can join it.
- Row 3 prints `1 2 3 `.
- **Why a nested loop:** The count of numbers **changes with the row**. One loop cannot both change rows and change how many digits sit on that row.

| Pattern | Outer loop | Inner loop |
|---------|------------|------------|
| Right `*` triangle | row `1` to `n` | print `row` stars |
| Inverted `*` triangle | row `n` down to `1` | print `row` stars |
| Number triangle | row `1` to `n` | print `1` to `row` |

### Activity: Predict the Pattern

On paper, dry-run this for `n = 3`. Do not run it yet.

```python
# What does this print when n is 3?
n = 3  # Rows
for row in range(1, n + 1):  # 1, 2, 3
    line = ""  # This row
    for star in range(n - row + 1):  # Shrinking count
        line = line + "*"  # One star
    print(line)  # Print
```

**Expected output:**

```text
***
**
*
```

### Looping on a String

A string is a row of characters. A loop visits **each letter**, just as a nested loop visits each star.

- **Official Definition:** **Iterating a string** means visiting each character in order, usually with `for ch in text:` or with an index from `0` to `len(text) - 1`.
- **In Simple Words:** You read the name badge letter by letter.
- **Real-Life Example:** Checking whether the spelling `MASAI` contains the letter **A** — you look at M, then A (found), and you may stop or continue counting.

```python
# Visit every character in a word
word = "tea"  # Sample string
for ch in word:  # ch becomes t, then e, then a
    print(ch)  # Print one character per line
```

**How the code works:**

- First round: `ch` is `"t"`.
- Second round: `ch` is `"e"`.
- Third round: `ch` is `"a"`.
- You do **not** need an index if you only need the character.

Count **vowels** with a running total.

```python
# Count vowels in a word
word = "education"  # Sample word
vowels = "aeiou"  # Letters that count as vowels here
count = 0  # Running total
for ch in word:  # Visit each letter
    if ch in vowels:  # Is this letter a vowel?
        count = count + 1  # Add one
print(count)  # 5 — e, u, a, i, o
```

**How the code works:**

- **`ch in vowels`** is `True` when the letter sits inside `"aeiou"`.
- `education` has **five** vowels.
- **Common doubt:** Does this count uppercase `A`? Not in this version. Convert with `ch = ch.lower()` first if the word may mix case.

Build a **reversed** string by walking from the last index.

```python
# Reverse a string using a loop
word = "masai"  # Original text
reversed_text = ""  # New string we will grow
i = len(word) - 1  # Start at the last index
while i >= 0:  # Walk left until index 0
    reversed_text = reversed_text + word[i]  # Add this character
    i = i - 1  # Move one step left
print(reversed_text)  # iasam
```

**How the code works:**

- `len("masai")` is `5`, so the last index is `4`.
- You add `i`, then `s`, then `a`, then `a`, then `m`.
- **Why a new string:** A string cannot be changed in place. You **build** a new one.

You can also reverse by adding each character at the **front**:

```python
# Reverse by putting each letter in front
word = "masai"  # Original
reversed_text = ""  # Start empty
for ch in word:  # m, then a, then s, then a, then i
    reversed_text = ch + reversed_text  # New letter goes first
print(reversed_text)  # iasam
```

**How the code works:**

- After `"m"`, the result is `"m"`.
- After `"a"`, the result is `"am"`.
- After `"i"`, the result is `"iasam"`.

### Looping on a List

A list walk is the same idea as a string walk. Each round gives you **one item**.

```python
# Print every snack
snacks = ["biscuit", "samosa", "tea", "cake"]  # Ordered list
for item in snacks:  # Visit each value
    print(item)  # Show it
```

**How the code works:**

- Four rounds, four printed lines.
- Order is kept: biscuit first, cake last.

Use an **index** when you need the **position**.

```python
# Print index and value together
snacks = ["biscuit", "samosa", "tea", "cake"]  # List
for i in range(len(snacks)):  # i is 0, 1, 2, 3
    print(i, snacks[i])  # Position and name
```

**How the code works:**

- `len(snacks)` is `4`, so `range` gives `0` to `3`.
- `snacks[i]` reads the box at that number.

**Sum** numbers with a running total — the same pattern as counting vowels.

```python
# Total of marks
marks = [70, 80, 90, 60]  # Four scores
total = 0  # Start from zero
for score in marks:  # Visit each mark
    total = total + score  # Add it
print(total)  # 300
```

**How the code works:**

- After 70 the total is 70. After 80 it is 150. After 90 it is 240. After 60 it is 300.
- **`total = 0`** must sit **before** the loop. If you reset inside the loop, you only keep the last mark.

Keep **even** numbers in a new list.

```python
# Collect even numbers
numbers = [3, 8, 5, 12, 7, 4]  # Mixed values
evens = []  # Empty result list
for n in numbers:  # Visit each number
    if n % 2 == 0:  # Remainder 0 means even
        evens.append(n)  # Keep it
print(evens)  # [8, 12, 4]
```

**How the code works:**

- **`% 2 == 0`** is the even test you already used with operators.
- Odd values are skipped. The original list is not edited.
- **Why a new list:** You still need `numbers` unchanged for later checks.

### Activity: Desk Practice — Mix String and List

1. From `"hostel"`, print each character on its own line.
2. From `[2, 5, 8, 9]`, print only values **greater than 6**.
3. Dry-run a 3-row right triangle of stars on paper, then write the nested loops.

```python
# Mix string walk and list filter
word = "hostel"  # Text
for ch in word:  # Each letter
    print(ch)  # One per line

numbers = [2, 5, 8, 9]  # Sample list
for n in numbers:  # Each value
    if n > 6:  # Keep large values
        print(n)  # 8 then 9
```

---

## Part 2 — Linear Scans and First Occurrence

Part 1 taught you to visit **every** item. Many medium problems still visit items one by one, but they **stop early**, **remember an index**, or **track a best value**.

### Linear Search

- **Official Definition:** **Linear search** (also called a sequential scan) checks each element in order until the target is found or the collection ends.
- **In Simple Words:** Start at the left. Compare. If it matches, stop. If not, try the next box.
- **Real-Life Example:** Looking for **Meera** on a handwritten class list that is **not** alphabetical — you cannot jump to the middle. You read from the top.

```mermaid
flowchart TB
    Start[Start at index 0] --> Check{Is this the target?}
    Check -->|Yes| Found[Save the index and stop]
    Check -->|No| Next{Any item left?}
    Next -->|Yes| Start
    Next -->|No| Missing[Report not found]
```

You already know **`break`**. First occurrence is **`break` used for a purpose**.

### First Occurrence in a List

**First occurrence** means the **smallest index** where the value appears.

```python
# Find the first index of a target in a list
snacks = ["biscuit", "tea", "samosa", "tea"]  # tea appears twice
target = "tea"  # What we are looking for
found_at = -1  # -1 means not found yet
i = 0  # Start at the first box
while i < len(snacks):  # Walk until the end
    if snacks[i] == target:  # Match?
        found_at = i  # Save this index
        break  # Stop at the FIRST match
    i = i + 1  # Otherwise move right
print(found_at)  # 1 — not 3
```

**How the code works:**

- Index `0` is biscuit — not a match.
- Index `1` is tea — save `1` and **`break`**.
- Index `3` is also tea, but the loop already stopped.
- If the target is missing, `found_at` stays **`-1`**.

Wrap it in a **function** so you can reuse the scan.

```python
# Function: first index of target, or -1
def first_occurrence(items, target):  # items is a list
    i = 0  # Start index
    while i < len(items):  # Visit each position
        if items[i] == target:  # Found it
            return i  # Send the index back at once
        i = i + 1  # Next position
    return -1  # Loop finished with no match

marks = [70, 80, 90, 80]  # Sample list
print(first_occurrence(marks, 80))  # 1
print(first_occurrence(marks, 50))  # -1
```

**How the code works:**

- **`return i`** exits the function at the first match. You do not need a separate `break`.
- **`return -1`** runs only if the loop never returned.
- **Common error:** Using `items.index(target)` is a built-in shortcut. This lesson practises the **loop**, so you understand what that shortcut does.

The same scan on a **string** finds the first character.

```python
# First occurrence of a character in a string
def first_char_index(text, ch):  # text is a string
    i = 0  # Leftmost position
    while i < len(text):  # Each character
        if text[i] == ch:  # Match
            return i  # First index
        i = i + 1  # Move right
    return -1  # Not present

print(first_char_index("masai", "a"))  # 1
print(first_char_index("masai", "z"))  # -1
```

**How the code works:**

- `"masai"` has **`a`** at index `1` and index `3`. The function returns **`1`**.
- **`z`** never matches, so the result is **`-1`**.

### Last Occurrence and Count

If you **do not `break`**, you can keep updating the index. The last update is the **last occurrence**.

```python
# Last index of a target
def last_occurrence(items, target):  # Scan the whole list
    found_at = -1  # Default: missing
    i = 0  # Start
    while i < len(items):  # Do not stop at the first match
        if items[i] == target:  # Match
            found_at = i  # Overwrite with a later index
        i = i + 1  # Always continue
    return found_at  # Last saved index, or -1

marks = [70, 80, 90, 80]  # 80 at 1 and 3
print(last_occurrence(marks, 80))  # 3
```

**How the code works:**

- At index `1`, `found_at` becomes `1`.
- At index `3`, `found_at` becomes `3`.
- There is **no `break`**, so later matches replace earlier ones.

Count matches with a running total — the vowel-count idea on a list.

```python
# How many times does the target appear?
def count_matches(items, target):  # Full scan
    count = 0  # Running total
    for item in items:  # Every value
        if item == target:  # Match
            count = count + 1  # Add one
    return count  # Final tally

snacks = ["tea", "biscuit", "tea", "tea"]  # Three teas
print(count_matches(snacks, "tea"))  # 3
print(count_matches(snacks, "cake"))  # 0
```

**How the code works:**

- Every match adds one. Missing targets leave `count` at `0`.
- **First occurrence** stops early. **Count** and **last occurrence** must visit **all** items.

| Job | Stop early? | What you store |
|-----|-------------|----------------|
| First occurrence | Yes, after the first match | One index |
| Last occurrence | No | Index that keeps updating |
| Count matches | No | A running total |
| Largest value | No | A running "best so far" |

### Largest Value and Second Largest

A **running best** is another medium scan. You still walk left to right.

```python
# Largest number in a list
def largest(numbers):  # Assume the list is not empty
    best = numbers[0]  # Start with the first value
    i = 1  # Compare from the second item
    while i < len(numbers):  # Rest of the list
        if numbers[i] > best:  # New winner?
            best = numbers[i]  # Update
        i = i + 1  # Next
    return best  # Biggest value seen

print(largest([40, 90, 70, 85]))  # 90
```

**How the code works:**

- Start with `40`. `90` is bigger → `best` becomes `90`. `70` and `85` lose.
- **Common error:** Starting `best` at `0` fails if every number is negative. Start from **`numbers[0]`**.

**Second largest** needs two remembered values.

```python
# Second largest number
def second_largest(numbers):  # Need at least two values
    first = numbers[0]  # Largest so far
    second = numbers[1]  # Second so far
    if second > first:  # Put them in order
        first, second = second, first  # Swap
    i = 2  # Remaining items
    while i < len(numbers):  # Scan the rest
        n = numbers[i]  # Current value
        if n > first:  # New largest
            second = first  # Old largest becomes second
            first = n  # Current becomes largest
        elif n > second and n != first:  # Between first and second
            second = n  # New second
        i = i + 1  # Next
    return second  # Second-best value

print(second_largest([40, 90, 70, 85]))  # 85
```

**How the code works:**

- After sorting the first two, `first` is `90` and `second` is `40`.
- `70` beats `40` → second becomes `70`.
- `85` beats `70` → second becomes `85`.
- **`n != first`** avoids treating a duplicate largest as the second largest.

### Palindrome Check as a Function

A **palindrome** reads the same forwards and backwards. You reverse with a loop, then compare.

```python
# Is the word a palindrome?
def is_palindrome(word):  # word is a string
    reversed_text = ""  # Build the reverse
    i = len(word) - 1  # Last index
    while i >= 0:  # Walk left
        reversed_text = reversed_text + word[i]  # Add character
        i = i - 1  # Next left
    return reversed_text == word  # True when both match

print(is_palindrome("level"))  # True
print(is_palindrome("masai"))  # False
```

**How the code works:**

- `"level"` reversed is `"level"` → `True`.
- `"masai"` reversed is `"iasam"` → `False`.
- The reverse skill from Part 1 is now a **yes/no function**.

You can also compare from **both ends** without building a new string.

```python
# Palindrome by comparing left and right indexes
def is_palindrome_two_ends(word):  # Same job
    left = 0  # First character
    right = len(word) - 1  # Last character
    while left < right:  # Until the pointers meet
        if word[left] != word[right]:  # Mismatch
            return False  # Not a palindrome
        left = left + 1  # Move in
        right = right - 1  # Move in
    return True  # All pairs matched

print(is_palindrome_two_ends("naman"))  # True
print(is_palindrome_two_ends("python"))  # False
```

**How the code works:**

- For `"naman"`, you compare `n` with `n`, then `a` with `a`. The middle `m` needs no pair.
- A single mismatch returns **`False` immediately**.

### Frequency with a Dictionary

Counting **each** distinct character uses a dictionary as a tally card.

```python
# How many times does each letter appear?
def letter_count(word):  # word is a string
    freq = {}  # Empty dictionary
    for ch in word:  # Each character
        if ch in freq:  # Already seen
            freq[ch] = freq[ch] + 1  # Add one
        else:
            freq[ch] = 1  # First time
    return freq  # Complete tally

print(letter_count("masai"))  # {'m': 1, 'a': 2, 's': 1, 'i': 1}
```

**How the code works:**

- First `'a'` stores `1`. Second `'a'` updates to `2`.
- **`ch in freq`** asks whether that key already exists.
- This is the same "running total" idea, with **one total per letter**.

### Activity: First Occurrence on Paper, Then in Code

Given `names = ["Rahul", "Meera", "Kabir", "Meera"]`:

1. Dry-run **first** index of `"Meera"` — you should get `1`.
2. Dry-run **last** index of `"Meera"` — you should get `3`.
3. Write a function `first_occurrence(items, target)` and test `"Asha"` → `-1`.

```python
# Practice calls
names = ["Rahul", "Meera", "Kabir", "Meera"]  # Sample
print(first_occurrence(names, "Meera"))  # 1
print(last_occurrence(names, "Meera"))  # 3
print(first_occurrence(names, "Asha"))  # -1
```

### Activity: Predict Before You Run

```python
# What index is printed?
values = [5, 7, 5, 9, 5]  # Three fives
target = 5  # Search value
answer = -1  # Default
for i in range(len(values)):  # 0 to 4
    if values[i] == target:  # Match
        answer = i  # Save
        break  # Stop
print(answer)
```

**Expected output:**

- `0` — the first `5` is at the leftmost index.

If you remove `break`, the printed index becomes `4`.

---

## Debugging Logic Problems

| Problem | Likely Cause | Fix |
|---------|--------------|-----|
| Pattern has one extra row | `range(n + 1)` used twice, or row started at `0` with `row` stars | Dry-run for `n = 3` and match the drawing |
| Reverse string is empty | Concatenation used `word[i] + reversed_text` in the wrong order **and** `i` moved the wrong way | Pick one method and dry-run two characters |
| First occurrence is the last index | You forgot `break` / `return` | Stop at the first match |
| `largest` is always `0` | You initialised `best` to `0` | Start from `numbers[0]` |
| `IndexError` | Loop ran to `len(items)` inclusive | Valid indexes are `0` to `len - 1` |
| Count is always `1` | You `return` inside the loop after the first match | For a full count, do not return early |

---

## Key Takeaways

- Problem solving is **input → process → output**, checked with a **dry run** on a small example.
- **Nested loops** print patterns: the outer loop is the row, the inner loop is the symbols on that row.
- **String** and **list** walks use the same idea: visit each item, update a running result.
- **First occurrence** is a linear search that **stops at the first match** and returns an index or `-1`.
- Last occurrence, counts, largest, palindrome, and frequency are the same scan with a different stored answer.
- In upcoming lessons you will leave these hand-written scans and look at how generative AI writes new text from a prompt.

---

## Important Commands, Libraries & Terminologies

| Term / Command | What It Does |
|----------------|--------------|
| **Dry run** | Trace variables and output on paper with a small input |
| **Pattern printing** | Nested loops that print stars or digits row by row |
| **Outer / inner loop** | Row versus symbols on that row |
| **`range(start, stop, step)`** | Produces indexes or counters for `for` loops |
| **String iteration** | Visit each character with `for ch in text` or an index |
| **List iteration** | Visit each item with `for item in items` or `items[i]` |
| **Running total** | A variable such as `count` or `total` updated inside the loop |
| **Linear search** | Check items in order until a match or the end |
| **First occurrence** | Smallest index of a value; stop early |
| **Last occurrence** | Largest index of a value; scan fully |
| **`-1` as not found** | A clear number meaning "missing" when `0` is a valid index |
| **`break` / `return`** | Leave the loop or function at the first match |
| **Palindrome** | Text that matches its reverse |
| **Frequency dictionary** | Keys are items; values are how many times they appeared |
