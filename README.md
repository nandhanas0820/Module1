## Nandhana S (26011506)
# 1. Datatypes : Read and Print a String

## 🎯 Aim
To write a Python program to read a string from the user and then print it.

## 🧠 Algorithm
1. Assign a variable named `men_stepped_on_the_moon`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable.

## 🧾 Program
```py
men_stepped_on_the_moon=int(input())
print(men_stepped_on_the_moon)
```
## Output
<img width="942" height="207" alt="image" src="https://github.com/user-attachments/assets/1d072b28-49d8-4cb6-a634-28f3cfce4947" />

## Result
Successfully wrote a Python program to read a string from the user and then print it.

# 2. Datatypes : Print the Type of the Literal

## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Assign a variable named `user_input`.
2. Use `input()` to read a string from the user and store it in the variable.
3. Print the value stored in the variable by using the type function to find the type and then to get the input from the user insert eval.

## 🧾 Program
```py
user_input=input()
print(type(eval(user_input)))
```
## Output
<img width="517" height="235" alt="image" src="https://github.com/user-attachments/assets/364a9ee5-47a3-48ad-bcb9-f4849350616f" />

## Result
Successfully wrote a Python program that prints the character type for the given question or input.

# 3. Datatypes : convert and print them into a complex number
## 🎯 Aim
To write a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its imaginary parts.

## 🧠 Algorithm
1. Read an integer input from the user and assign it to the variable `a` (real part).
2. Read another integer input from the user and assign it to the variable `b` (imaginary part).
3. Create a complex number `x` using the `complex(a, b)` function.
4. Print the complex number `x`.
5. Print the imaginary part of `x` using `x.imag`.

## 💻 Program
```py
real_part = float(input())
imag_part = float(input())
complex_num = complex(real_part, imag_part)
print(complex_num)
print(imag_part)
```
## Output
<img width="371" height="230" alt="image" src="https://github.com/user-attachments/assets/cc178900-f596-4b1e-962b-d8ba19687b24" />

## Result
Successfully wrote a Python program that reads two integers, creates a complex number using them, and then prints the complex number along with its real and imaginary parts.

# 4. Conditional statements :  largest among three Integer Numbers
## 🎯 Aim
To write a Python program that prints the characters `'T'` and `'a'` using character literals.

## 🧠 Algorithm
1. Assign a variable named `a`,`b`,`c`.
2. Use `int(input())` to read the string from the user and store it in the variables.
3. assign the lar variable with max(a,b,c) to find the largest.
4. Print the value stored in the variable.

## 🧾 Program
```py
a=int(input())
b=int(input())
c=int(input())
lar=max(a,b,c)
print(f"The largest of the three a= {a} b= {b} c= {c} is {lar}")
```
## Output
<img width="1075" height="297" alt="image" src="https://github.com/user-attachments/assets/8cf45bd5-3748-4447-a325-061b5fca84dc" />

## Result
Successfully wrote a Python program that prints the character type for the given question or input.

# 5. Conditional Statements : Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
```py
a=int(input())
if a%2==0:
    print("EVEN")
else:
    print("ODD")
```
## Output
<img width="237" height="177" alt="image" src="https://github.com/user-attachments/assets/8b860266-ebdc-4b3f-84c2-b0b52b1333be" />
<img width="276" height="173" alt="image" src="https://github.com/user-attachments/assets/4303552e-c3e9-4cc2-8b00-ef8fb1a0fad6" />

## Result
Successfully wrote a Python program to check whether the given number is **even** or **odd** using `if...else` statements.
