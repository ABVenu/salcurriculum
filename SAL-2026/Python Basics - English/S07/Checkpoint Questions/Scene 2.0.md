#### **Scene 2.0**

1. **What is printed by this code?**

   ```python
   def area(length, breadth):
       return length * breadth

   print(area(5, 3))
   ```

   a) `8`  
   b) `15`  
   c) `53`  
   d) `2`  

   **Answer:** b) `15`  

   **Explanation:** The first argument binds to `length` and the second to `breadth`. `5 * 3` is `15`.

2. **What is printed by this code?**

   ```python
   def welcome(name, city="Mumbai"):
       print("Hello,", name, "from", city)

   welcome("Meera")
   ```

   a) `Hello, Meera from Pune`  
   b) `Hello, Mumbai from Meera`  
   c) `Hello, Meera from Mumbai`  
   d) `Hello, Meera from city`  

   **Answer:** c) `Hello, Meera from Mumbai`  

   **Explanation:** `name` is `"Meera"`. The second argument is omitted, so the default `city="Mumbai"` is used.

3. **What does this code print?**

   ```python
   def result_status(marks):
       if marks >= 40:
           return "Pass"
       else:
           return "Fail"

   print(result_status(72))
   print(result_status(33))
   ```

   a) `Pass` then `Fail`  
   b) `Fail` then `Pass`  
   c) `Pass` then `Pass`  
   d) `72` then `33`  

   **Answer:** a) `Pass` then `Fail`  

   **Explanation:** `if` and `else` inside the function choose the returned label. `72 >= 40` returns `"Pass"`. `33` returns `"Fail"`.

4. **What is printed by this code?**

   ```python
   def grade(marks):
       if marks >= 75:
           return "A"
       elif marks >= 60:
           return "B"
       elif marks >= 40:
           return "C"
       else:
           return "F"

   print(grade(81))
   print(grade(55))
   ```

   a) `B` then `C`  
   b) `C` then `F`  
   c) `A` then `B`  
   d) `A` then `C`  

   **Answer:** d) `A` then `C`  

   **Explanation:** The highest band is checked first. `81` matches `>= 75` and returns `"A"`. `55` misses A and B, then matches `>= 40` and returns `"C"`.

5. **What is printed by this code?**

   ```python
   def bill_total(plates, price, packing=0):
       food = plates * price
       total = food + packing
       return total

   print(bill_total(3, 40))
   print(bill_total(3, 40, 10))
   ```

   a) `120` then `40`  
   b) `120` then `130`  
   c) `43` then `53`  
   d) `3` then `10`  

   **Answer:** b) `120` then `130`  

   **Explanation:** The first call uses default `packing=0`, so `3 * 40` is `120`. The second call overrides packing with `10`, so the total is `130`.
