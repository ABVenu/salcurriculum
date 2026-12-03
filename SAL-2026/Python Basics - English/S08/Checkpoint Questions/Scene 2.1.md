#### **Scene 2.1**

1. **What is a built-in function or method in this lesson?**  
   a) A recipe you must write with `def` before every list sort  
   b) A ready-made tool Python already provides for a type such as a list or a string  
   c) A parameter that collects extra named arguments  
   d) A loop that can run only on dictionaries  

   **Answer:** b) A ready-made tool Python already provides for a type such as a list or a string  

   **Explanation:** You call a name Python already ships, such as `sort()` or `strip()`, instead of inventing the same loop again.

2. **What is printed by this code?**

   ```python
   items = ["tea", "samosa"]
   items.insert(1, "coffee")
   print(items)
   ```

   a) `['tea', 'samosa', 'coffee']`  
   b) `['coffee', 'tea', 'samosa']`  
   c) `['tea', 'coffee', 'samosa']`  
   d) `['tea', 'samosa']`  

   **Answer:** c) `['tea', 'coffee', 'samosa']`  

   **Explanation:** `insert(1, "coffee")` places coffee at index `1` and shifts `samosa` to the right.

3. **What does this code print?**

   ```python
   numbers = [3, 1, 4, 2]
   numbers.sort()
   print(numbers)
   numbers.reverse()
   print(numbers)
   ```

   a) `[1, 2, 3, 4]` then `[4, 3, 2, 1]`  
   b) `[3, 1, 4, 2]` then `[2, 4, 1, 3]`  
   c) `None` then `[1, 2, 3, 4]`  
   d) `[1, 2, 3, 4]` then `[1, 2, 3, 4]`  

   **Answer:** a) `[1, 2, 3, 4]` then `[4, 3, 2, 1]`  

   **Explanation:** `sort()` changes the list in place to ascending order. `reverse()` then flips that same list.

4. **What is printed by this code?**

   ```python
   line = "good morning mumbai"
   parts = line.split(" ")
   print(parts)
   print("-".join(parts))
   ```

   a) `good-morning-mumbai` then `['good', 'morning', 'mumbai']`  
   b) `['good morning mumbai']` then `good morning mumbai`  
   c) `['good', 'morning']` then `good-morning`  
   d) `['good', 'morning', 'mumbai']` then `good-morning-mumbai`  

   **Answer:** d) `['good', 'morning', 'mumbai']` then `good-morning-mumbai`  

   **Explanation:** `split(" ")` turns the sentence into a list of words. `join` builds one new string with `-` between the pieces.

5. **What does this code print?**

   ```python
   days = ("Mon", "Tue", "Wed", "Tue")
   print(days.count("Tue"))
   print(days.index("Wed"))
   ```

   a) `1` then `2`  
   b) `2` then `2`  
   c) `2` then `3`  
   d) `4` then `Wed`  

   **Answer:** b) `2` then `2`  

   **Explanation:** `"Tue"` appears twice, so `count` is `2`. `index("Wed")` returns the first position of `"Wed"`, which is `2`.
