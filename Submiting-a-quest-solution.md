# Having troubles with submiting your quest solution? 
## Don't worry, we got you covered, check the guideline on how to solve the quests for each programming language. It's not so complicated as is looks and we promise, you will learn something new during the process.

### Currently Skill Forge supports solving programming exercises(also called Quests) on Python, Java, JavaScript and C#. Each one of these languages has its own specifics, but the functions are pretty similar. The function is a block of code with its own name, which accepts parameters and can be called and executed(which is called **function invoking**) at any time. When we invoke the function, we need to pass its paramets, in other words, the parameters that the function expects. 

### In the same way, all the Skill Forge Quests are working. You have the quest description, the actual problem that you need to solve, and a function template. That's a blueprint provided by Skill Forge where you need to write your code to solve the quest.

### Then the function return the results of its exection in the computer memory and we can use that value further in our program. The biggest advantage of the function is that it can be called at any time passing a different argument and receiving a different results. Basically, the function is a indivual block of code, doing a specific repetitive task every time when we need.

### Let's assume we need to sum two integers. 

```py
num_a = 10
num_b = 20
result = a + b
print(result)
# 30
```

### But what happens if in our code we have multiple sum operations? Do we have to write the same code every time? Pretty much **YES**. This is when the functions take place. Instead of repeating the same code, we simply write a function which takes two parameters -- **the first** and **the second** number, and **calculates** their sum, **returning** the result.

```py
function sum_numbers(num_a, num_b):
   result = num_a + num_b
   return result

sum_numbers(10, 20)
# 30
```

### In the above example we have four basic steps:
1. Create the function and give it a name **sum_numbers**. **Keep in mind**, every program language has its own syntax and specifics how the functions are created.
2. We define the function parameters, what the function expects to receive as inputs. The number of the parameters depends mostly on our specific case, in can be 0 or 1000, there is no limit, but in most of the cases you will not pass more than 3 or 4 parameters. Each function does something very specific and it would be bad practive to pass multiple different inputs for totally different scenarios and operations. **Remember**, usually the functions are designed to execute a specific operation or logic. In that example, the parameters are **num_a** and **num_b**, but for now these parameters doesn't have any values.
3. The we have the function body, the actual block of code which is executed when the function is invoked. In our case, we calculate the sum of the both parameters are **num_a** and **num_b**
4. Then, we need to return the result. This is done by using the **return** keyword which _kind-of_ saves the result into the memory from where we can take it and print it, use it for some other operation, etc.
5. Finally, we have to invoke the function by typing its name and **passing its arguments**. The arguments are the actual values passed to the function and they _replace_ the function parameters **num_a** and **num_b**. In other words, the numbers 10 and 20 are passed to the function, which calculates their sum and returns the result -- 30. The value of 30 is the result of the function execution. If we need to calculate the sum of different numbers, we simply invoke the function, but passing new arguments.

```py
sum_numbers(1, 9)
# 10
sum_numbers(5, -2)
# 3
sum_numbers(100, 150)
# 250
```

### And we don't need to repeat the same block of code to perform the sum of the two numbers. We are using the function with different values to execute the same logic, just with different inputs(arguments) to achieve different results.
