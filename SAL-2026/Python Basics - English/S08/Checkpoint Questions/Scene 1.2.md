#### **Scene 1.2**

1. **What is printed by this code?**

   ```python
   def describe(tag, *args, **kwargs):
       print(tag)
       print(args)
       print(kwargs.get("item"))

   describe("order", 2, 3, item="tea", price=30)
   ```

   a) `order` then `(2, 3)` then `tea`  
   b) `order` then `(2, 3)` then `30`  
   c) `2` then `order` then `tea`  
   d) `order` then `{2, 3}` then `tea`  

   **Answer:** a) `order` then `(2, 3)` then `tea`  

   **Explanation:** `tag` is `"order"`. Positional extras `2` and `3` land in `args` as a tuple. Named extras go to `kwargs`, so `item` is `"tea"`.

2. **What does this code print?**

   ```python
   def pack_summary(*args, **kwargs):
       total = 0
       for value in args:
           total = total + value
       print(total)
       print(kwargs.get("city"))

   pack_summary(10, 20, 5, city="Pune", note="paid")
   ```

   a) `35` then `paid`  
   b) `10` then `Pune`  
   c) `3` then `Pune`  
   d) `35` then `Pune`  

   **Answer:** d) `35` then `Pune`  

   **Explanation:** Positional values `10`, `20`, and `5` add to `35`. Named `city="Pune"` is read with `get("city")`.

3. **Which `def` line uses the correct order for a required name, extra positional values, and extra named values?**  
   a) `def describe(**kwargs, *args, tag):`  
   b) `def describe(*args, tag, **kwargs):`  
   c) `def describe(tag, *args, **kwargs):`  
   d) `def describe(tag, **kwargs, *args):`  

   **Answer:** c) `def describe(tag, *args, **kwargs):`  

   **Explanation:** Put the required parameter first, then `*args`, then `**kwargs`. That matches the lesson order: normal parameters, positional extras, named extras.
