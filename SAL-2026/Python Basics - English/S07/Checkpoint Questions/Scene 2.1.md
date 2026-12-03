#### **Scene 2.1**

1. **What does this code print?**

   ```python
   def payable(amount, member):
       if member:
           return amount * 0.9
       else:
           return amount

   print(payable(200, True))
   print(payable(200, False))
   ```

   a) `200` then `180.0`  
   b) `180` then `180`  
   c) `180.0` then `200`  
   d) `200` then `200`  

   **Answer:** c) `180.0` then `200`  

   **Explanation:** Members get 10 percent off, so `200 * 0.9` is `180.0`. A non-member pays the full `200`.

2. **What is printed by this code?**

   ```python
   def tea_bill(cups, price=15):
       return cups * price

   print(tea_bill(2))
   print(tea_bill(2, 20))
   ```

   a) `30` then `40`  
   b) `15` then `20`  
   c) `2` then `40`  
   d) `30` then `15`  

   **Answer:** a) `30` then `40`  

   **Explanation:** The first call uses default `price=15`, so `2 * 15` is `30`. The second call overrides price with `20`, so the total is `40`.

3. **What does this code print?**

   ```python
   def fee(amount, member=False):
       if member:
           return amount - 50
       return amount

   print(fee(500))
   print(fee(500, True))
   print(fee(amount=300, member=True))
   ```

   a) `450` then `500` then `250`  
   b) `500` then `500` then `300`  
   c) `500` then `450` then `300`  
   d) `500` then `450` then `250`  

   **Answer:** d) `500` then `450` then `250`  

   **Explanation:** Default `member=False` keeps `500`. `fee(500, True)` subtracts `50` → `450`. Named arguments `amount=300` and `member=True` return `250`.
