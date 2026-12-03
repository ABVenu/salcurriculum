#### **Scene 1.0**

1. **What does `*args` collect inside a function?**  
   a) Extra named values into a dictionary  
   b) Extra positional values into a tuple  
   c) Only the first argument, as a string  
   d) Keys of a dictionary created outside the function  

   **Answer:** b) Extra positional values into a tuple  

   **Explanation:** The `*` packs leftover values that arrived by position, without names, into a tuple. You can loop over that tuple like any other tuple.

2. **What is printed by this code?**

   ```python
   def total_marks(*args):
       total = 0
       for mark in args:
           total = total + mark
       return total

   print(total_marks(70, 80))
   print(total_marks(70, 80, 90, 60))
   ```

   a) `150` then `300`  
   b) `(70, 80)` then `(70, 80, 90, 60)`  
   c) `70` then `60`  
   d) `150` then `70`  

   **Answer:** a) `150` then `300`  

   **Explanation:** First call packs `(70, 80)` and totals `150`. Second call packs four marks and totals `300`.

3. **What is printed by this code?**

   ```python
   def report(title, *scores):
       print(title)
       print(len(scores))

   report("Unit Test", 88, 76, 91)
   ```

   a) `Unit Test` then `88`  
   b) `88` then `3`  
   c) `Unit Test` then `3`  
   d) `title` then `3`  

   **Answer:** c) `Unit Test` then `3`  

   **Explanation:** `"Unit Test"` binds to `title`. The three scores land in `scores` as a tuple of length `3`.

4. **What does `**kwargs` collect inside a function?**  
   a) Extra positional numbers into a list  
   b) Only values that were passed without names  
   c) A locked tuple that cannot be read by key  
   d) Extra named values into a dictionary  

   **Answer:** d) Extra named values into a dictionary  

   **Explanation:** Double-star kwargs is a labelled bag. Each name in the call becomes a key, and each value sits under that key.

5. **What is printed by this code?**

   ```python
   def show_student(**kwargs):
       print(kwargs.get("city"))
       print(len(kwargs))

   show_student(name="Meera", city="Mumbai", marks=88)
   ```

   a) `Meera` then `3`  
   b) `Mumbai` then `3`  
   c) `city` then `88`  
   d) `Mumbai` then `1`  

   **Answer:** b) `Mumbai` then `3`  

   **Explanation:** `kwargs` is `{"name": "Meera", "city": "Mumbai", "marks": 88}`. `get("city")` is `Mumbai`, and there are three keys.
