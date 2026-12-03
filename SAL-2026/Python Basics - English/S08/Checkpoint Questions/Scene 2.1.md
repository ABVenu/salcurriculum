#### **Scene 2.1**

1. **After this code runs, which values are in `a.intersection(b)`?**

   ```python
   a = {1, 2, 3, 4}
   b = {3, 4, 5}
   a.remove(1)
   ```

   a) `3` and `4` only  
   b) `1`, `2`, `3`, `4`, and `5`  
   c) `2` only  
   d) `1` and `5` only  

   **Answer:** a) `3` and `4` only  

   **Explanation:** After `remove(1)`, set `a` is `{2, 3, 4}`. Intersection keeps values that sit in both `a` and `b`: `3` and `4`.

2. **What does this code print?**

   ```python
   student = {"name": "Meera", "city": "Mumbai", "marks": 88}
   print(student.get("city"))
   print(student.get("email", "not shared"))
   ```

   a) `Mumbai` then `email`  
   b) `city` then `not shared`  
   c) `Mumbai` then `not shared`  
   d) `KeyError` then `not shared`  

   **Answer:** c) `Mumbai` then `not shared`  

   **Explanation:** `get("city")` reads the stored city. `get("email", "not shared")` returns the default because `email` is missing. That is safer than `student["email"]`.

3. **What is printed by this code?**

   ```python
   bag = ["idli", "dosa"]
   bag.extend(["tea"])
   bag.sort()
   text = "  paid  ".strip().upper()
   card = {"item": bag[0], "status": text}
   card.update({"count": len(bag)})
   print(card.get("item"))
   print(card.get("status"))
   print(card.get("count"))
   ```

   a) `idli` then `paid` then `2`  
   b) `dosa` then `PAID` then `2`  
   c) `tea` then `PAID` then `3`  
   d) `dosa` then `PAID` then `3`  

   **Answer:** d) `dosa` then `PAID` then `3`  

   **Explanation:** After `extend` and `sort()`, the list is `['dosa', 'idli', 'tea']`. `bag[0]` is `dosa`. Strip and upper make `PAID`. `len(bag)` is `3`.
