# Python Theoritical Questions

## **Q1. Explain and Differentiate between Lists, Tuples, and Arrays. Give examples and use cases for each.**

A1. In Python, lists, tuples, and arrays are data structures used to store collections of data. Each has unique characteristics, which makes them suitable for different use cases. 

![image](https://github.com/user-attachments/assets/b5f00ff1-2329-4a01-8cc6-e313ae1cec1f)

* **Lists** are versatile and suitable for most general-purpose tasks where you need a dynamic, mutable sequence of elements, such as when implementing a stack or queue.
* **Tuples** are ideal when you want to ensure the data remains constant, such as coordinates, database records, or function arguments that should remain constant. It can also be used as keys in dictionaries.
* **Arrays** are efficient for numerical operations and large datasets where all elements are of the same type, especially when using libraries like NumPy.


## **Q2. Explain Decorators. Give examples and use cases for each.**
A2. Decorators in Python are a powerful tool that allows you to modify the behavior of a function or class method. They are a form of metaprogramming and can be used to add functionality to an existing codebase in a clean and maintainable way.

### What Are Decorators?

- **Definition:** A decorator is a function that takes another function as an argument, extends its behavior without explicitly modifying it, and returns a new function.
- **Syntax:** The `@decorator_name` syntax is used to apply a decorator to a function.

### How Decorators Work

When you apply a decorator to a function, it effectively "wraps" the original function, allowing you to execute code before and after the original function runs, without modifying the function's code.

### Example of a Simple Decorator

Here's a simple example to demonstrate how decorators work:

```python
def my_decorator(func):
    def wrapper():
        print("Something is happening before the function is called.")
        func()
        print("Something is happening after the function is called.")
    return wrapper

@my_decorator
def say_hello():
    print("Hello!")

say_hello()
```

**Output:**
```
Something is happening before the function is called.
Hello!
Something is happening after the function is called.
```

In this example, `my_decorator` is a function that takes `say_hello` as its argument, wraps it with additional functionality, and returns the `wrapper` function.

### Use Cases for Decorators

1. **Logging:**
   Decorators can be used to log the execution of functions, helping track the flow of a program.

   ```python
   def log_decorator(func):
       def wrapper(*args, **kwargs):
           print(f"Calling function {func.__name__} with arguments {args} {kwargs}")
           result = func(*args, **kwargs)
           print(f"Function {func.__name__} returned {result}")
           return result
       return wrapper

   @log_decorator
   def add(a, b):
       return a + b

   add(3, 5)
   ```

   **Output:**
   ```
   Calling function add with arguments (3, 5) {}
   Function add returned 8
   ```

2. **Authentication:**
   Decorators can be used to check if a user is authenticated before allowing access to certain parts of an application.

   ```python
   def requires_authentication(func):
       def wrapper(user):
           if not user.get("is_authenticated"):
               print("User is not authenticated!")
               return None
           return func(user)
       return wrapper

   @requires_authentication
   def get_user_profile(user):
       return f"Profile: {user['name']}"

   user = {"name": "Alice", "is_authenticated": True}
   print(get_user_profile(user))

   unauthenticated_user = {"name": "Bob", "is_authenticated": False}
   print(get_user_profile(unauthenticated_user))
   ```

   **Output:**
   ```
   Profile: Alice
   User is not authenticated!
   ```

3. **Timing:**
   Decorators can be used to measure the time taken by a function to execute.

   ```python
   import time

   def timing_decorator(func):
       def wrapper(*args, **kwargs):
           start_time = time.time()
           result = func(*args, **kwargs)
           end_time = time.time()
           print(f"Function {func.__name__} took {end_time - start_time:.4f} seconds")
           return result
       return wrapper

   @timing_decorator
   def slow_function():
       time.sleep(2)
       return "Finished"

   slow_function()
   ```

   **Output:**
   ```
   Function slow_function took 2.0001 seconds
   ```

4. **Access Control:**
   Decorators can be used to restrict access to certain functions based on user roles.

   ```python
   def requires_admin(func):
       def wrapper(user):
           if user.get("role") != "admin":
               print("Access denied!")
               return None
           return func(user)
       return wrapper

   @requires_admin
   def delete_user(user):
       return "User deleted"

   admin_user = {"name": "Alice", "role": "admin"}
   print(delete_user(admin_user))

   regular_user = {"name": "Bob", "role": "user"}
   print(delete_user(regular_user))
   ```

   **Output:**
   ```
   User deleted
   Access denied!
   ```

5. **Caching:**
   Decorators can be used to cache the results of expensive function calls to improve performance.

   ```python
   def cache_decorator(func):
       cache = {}
       def wrapper(n):
           if n in cache:
               return cache[n]
           result = func(n)
           cache[n] = result
           return result
       return wrapper

   @cache_decorator
   def fibonacci(n):
       if n <= 1:
           return n
       return fibonacci(n - 1) + fibonacci(n - 2)

   print(fibonacci(10))  # Output: 55
   ```

### Summary

Decorators in Python are a versatile and powerful feature for enhancing and extending the behavior of functions without altering their actual code. They can be used in various scenarios, such as logging, authentication, performance measurement, access control, and caching, making them a valuable tool for writing clean, maintainable, and efficient code.