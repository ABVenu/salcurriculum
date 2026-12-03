#### **Scene 1.1**

1. **What best describes a function in Python?**  
   a) A loop that repeats a list until it becomes empty  
   b) A named block of code that performs one job and can be reused  
   c) A single variable that can hold mixed data types  
   d) A file that stores marks for every student in a class  

   **Answer:** b) A named block of code that performs one job and can be reused  

   **Explanation:** A function is a labelled recipe. You write the steps once under a name, then call that name whenever the same job is needed.

2. **What is printed by this code?**

   ```python
   def show_ready():
       print("Order ready")

   show_ready()
   show_ready()
   ```

   a) `Order ready` then `Order ready`  
   b) `show_ready` then `Order ready`  
   c) `Order ready` once only  
   d) nothing, because `def` already ran the body  

   **Answer:** a) `Order ready` then `Order ready`  

   **Explanation:** The body waits until a call. Each `show_ready()` runs the body once, so the message prints twice.

3. **In `def greet(person):` followed by `greet("Meera")`, which statement is correct?**  
   a) `"Meera"` is the parameter and `person` is the argument  
   b) `person` and `"Meera"` are both arguments  
   c) `person` and `"Meera"` are both parameters  
   d) `person` is the parameter and `"Meera"` is the argument  

   **Answer:** d) `person` is the parameter and `"Meera"` is the argument  

   **Explanation:** The parameter is the placeholder name in the `def` line. The argument is the real value passed in the call. Here `person` receives `"Meera"`.

4. **What is printed by this code?**

   ```python
   def double(n):
       result = n * 2
       return result

   answer = double(7)
   print(answer)
   ```

   a) `7`  
   b) `None`  
   c) `14`  
   d) `2`  

   **Answer:** c) `14`  

   **Explanation:** `double(7)` computes `7 * 2` and `return` sends `14` back. That value is stored in `answer` and then printed.

5. **What is printed by this code?**

   ```python
   def get_square(n):
       return n * n

   value = get_square(5)
   print(value + 1)
   ```

   a) `5`  
   b) `26`  
   c) `25`  
   d) `None`  

   **Answer:** b) `26`  

   **Explanation:** `return` hands `25` to the caller. `value + 1` is therefore `26`. Printing inside a function is not required for this reuse.
