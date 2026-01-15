[![Open in Codespaces](https://classroom.github.com/assets/launch-codespace-2972f46106e565e64193e422d61a12cf1da4916b45550586e14ef0a7c637dd04.svg)](https://classroom.github.com/open-in-codespaces?assignment_repo_id=22247007)
# CSCI124-CH05-EXERCISES
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik   
## CH05PE02 Instructions  
The value of *π* can be approximated by using the following series:

![Series to approximate pi](assets/5-2.png)

The program in *CH05PE02.cpp* uses this series to find the approximate value of *π*. However, the statements are in the incorrect order, and there is also a bug in this program. 

Rearrange the statements and remove the bug so that this program can be used to approximate *π*.
### CH05PE02 Test 1  
**Input:**  
3  
**Output:**  
pi = 3.46667
### CH05PE02 Test 2  
**Input:**  
50    
**Output:**  
pi = 3.12159  
### CH05PE02 Test 3  
**Input:**  
9999999      
**Output:**  
pi = 3.14159  
## CH05PE06 Instructions  
Write a program that prompts the user to input a positive integer. 

It should then output a message indicating whether the number is a prime number or not. Program output must include 'prime' or 'not prime' in the output for each case.

(Note: An even number is prime if it is 2. An odd integer is prime if it is not divisible by any odd integer less than or equal to the square root of the number.)
### CH05PE06 Test 1  
**Input:**  
1        
**Output:**  
You must enter an integer greater than 1. Execute program again.
### CH05PE06 Test 2  
**Input:**  
2        
**Output:**  
The number you entered is: 2  
It is a prime number.  
### CH05PE06 Test 3  
**Input:**  
51          
**Output:**  
The number you entered is: 51  
It is not a prime number.
### CH05PE06 Test 4  
**Input:**  
97            
**Output:**  
The number you entered is: 97  
It is a prime number.  
## CH05PE08 Instructions  
Write a program that uses `while` loops to perform the following steps:
1. Prompt the user to input two integers: `firstNum` and `secondNum`
 * (`firstNum` must be less than `secondNum` and there should be a space between the two numbers entered.).
 * (You do NOT have to include a way to check if `firstNum` is less than `secondNum` and all of the tests in the autograder will use appropriate numbers).
2. Starting with `firstNum`, if it is odd, and ending with `secondNum`, if it is also odd, output all odd numbers between `firstNum` and `secondNum`.  
 * Separate each number with a space
3. Output the sum of all even numbers between `firstNum` and `secondNum`.  Include `firstNum` and `secondNum` in the sum if they are even.
4. Output the numbers and their squares between **1** and **10**.
5. Output the sum of the square of the odd numbers between `firstNum` and `secondNum`, including them if they are odd, as before.  
6. Output all uppercase letters.
 * Separate each letter with a space  
### Formatting Hint:
Make changes to the following code to make sure you match the formatting required for the output.
```
  cout << "Number    Square of Number" << endl;
	counter = 1;
	while (counter <= 10)
	{
		cout << setw(4) << "Number" << setw(18) 
             << "Square of Number" << endl;
		counter++;
	}
  ```
### CH05PE08 Test 1  
**Input:**  
6 12  
**Output:**  
![Output for test 1](assets/Output1.png)
### CH05PE08 Test 2  
**Input:**  
9 15   
**Output:**  
![Output for test 2](assets/Output2.png)
## CH05PE10 Instructions  
**note, the only difference between CH05PE08 and CH05PE10 is the choice of `do...while` loops here, and `while` loops in CH05PE08.  What changes do you need to make to your code from CH05PE08?  Keep the same formatting from the hint above.**
Write a program that uses `do`...`while` loops to perform the following steps:
1. Prompt the user to input two integers: `firstNum` and `secondNum`
 * (`firstNum` must be less than `secondNum`).
2. Output all odd numbers between `firstNum` and `secondNum`.
3. Output the sum of all even numbers between `firstNum` and `secondNum`.
4. Output the numbers and their squares between **1** and **10**.
 * Separate the numbers by any amount of spaces.
5. Output the sum of the square of the odd numbers between `firstNum` and `secondNum`.
6. Output all uppercase letters from A-Z.
### CH05PE10 Test 1  
**Input:**  
6 12  
**Output:**  
![Output for test 1](assets/Output1.png)
### CH05PE10 Test 2  
**Input:**  
9 15   
**Output:**  
![Output for test 2](assets/Output2.png)
**Output:**  
![Output for test 2](assets/Output2.png)
