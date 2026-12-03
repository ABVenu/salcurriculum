#### **Scene 1.2**

1. **What is printed by this code?**

   ```python
   def add_pair(a, b):
       return a + b

   first = add_pair(4, 6)
   print(first)
   print(add_pair(1, 2) * 3)
   ```

   a) `10` then `9`  
   b) `10` then `3`  
   c) `46` then `6`  
   d) `4` then `9`  

   **Answer:** a) `10` then `9`  

   **Explanation:** `add_pair(4, 6)` returns `10`. `add_pair(1, 2)` returns `3`, and `3 * 3` is `9`. The returned number can be stored or used in more maths at once.

2. **Why use `return` instead of only `print` inside a function?**  
   a) `print` cannot show a number on the screen  
   b) `return` is required before every `def` line  
   c) `return` sends a value back so the caller can store it or use it  
   d) `print` always returns `14` to the caller  

   **Answer:** c) `return` sends a value back so the caller can store it or use it  

   **Explanation:** `print` only displays a message. `return` hands the answer to the caller. If a function has no `return`, the caller receives `None`.

3. **What does this code print?**

   ```python
   def add_ten(n):
       return n + 10

   total = add_ten(15)
   print(total)
   ```

   a) `15`  
   b) `10`  
   c) `None`  
   d) `25`  

   **Answer:** d) `25`  

   **Explanation:** The function returns `15 + 10`. The caller stores that result in `total` and prints `25`.
