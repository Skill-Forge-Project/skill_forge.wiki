### After we know the [basics](https://github.com/karastoyanov/skill_forge/wiki/Skill-Forge-Quests) about the functions, lets check how we can submit our Python solutions in Skill Forge


### The functions in Python have few important elements which we should remember:
1. The `def` keyword. When we need to create a new function we can use the default keyword `def`.
2. The name of the function. It can be anything by our choice, but keep in mind that is not a good practive to have too long function's name and of course keep the Python naming convention(snake case)

<img width="895" alt="image" src="https://github.com/user-attachments/assets/39361e24-2b8f-44c1-bb73-07ab89383591">

3. Function parameters, these are the values that the function expects when we are calling it. We can create a function which doesn't accept any parameters, or we can define the exact number of parameters. It is important to remember that every time we call the function we need to indicate the same number of arguments as the parameters.

<img width="820" alt="image" src="https://github.com/user-attachments/assets/a59bd3a7-4043-4a16-ada3-7c4e9b1b973a">


4. Function body, the block of code inside our function, the logic that is being executed when we call the function
5. `return` statement is what the function returns as a result. We return a value from the function using the `return` statement. 

`Note: The return statement also denotes that the function has ended. Any code after return is not executed.`

<img width="816" alt="image" src="https://github.com/user-attachments/assets/041b843f-8d98-4b04-89a1-5e241d1fa95c">

### Simple function for summing two integers
```py
def sum_numbers(first_number, second_number):
   return first_number + second_number

print(sum_numbers(2, 8)) # 10
```

More about functions: [https://www.programiz.com/python-programming/function](https://www.programiz.com/python-programming/function)
---

## So how we can submit our solution?

### Every Quest in Skill Forge comes with preloaded function template meaning that you already have the function name and the expected parameters. The arguments(the actual values) are being passed by the application's backend once you submit your solution, so you don't have to think about defining the actual function.

### In the below's example we have the Quest where we need to calculate the area of a rectangle. The template is already loaded in the text field

<img width="1519" alt="image" src="https://github.com/user-attachments/assets/a66c5b56-3250-41b0-9ee2-c80b84754287">
 
### We have to complete the function body in order to calculate the rectangle's area correctly with the given parameters `length` and `width`.

<img width="1519" alt="image" src="https://github.com/user-attachments/assets/79acb62c-db47-430f-bf95-1f4b889f0d28">

### After we submit our solution Skill Forge will execute our code in the backend exactly ten times, every time against different test-case and will verify if our function returns the correct expected output. 

### For example, in the first case, we are given the numbers `3, 5` representing the `length` and `width` of the rectangle. Our function multiples the both numbers returning the result after the function exection. Skill Forge expects output of `15` with the given values, which means that our solution is correct.


