1. Prints 3, since we declared the iterator variable with var, giving it global scope. 
2. Prints 150. Since discountedPrice is also declared with var, the last value of discountedPrice before the loop terminates is 150, so that is what is logged.
3. Prints 150. Since 150 is the final value of finalPrice before the loop terminates, and because finalPrice is declared with var, this is what is logged.
4. This function will return [50, 100, 150] since each price is reduced by half. 
5. Error. Since i is now in the scope of the for loop, we cannot access it anywhere else, thus the function errors.
6. Error. discountedPrice is local to inside the for loop, so we cannot access it outside.
7. 150 is logged. This is because finalPrice is declared outside of the for loop and therefore we can still access it when we exit the for loop. 
8. This function will return [50, 100, 150] since each price is reduced by half. 
9. Since line 11 prints i, which is not in the scope of outside the for loop, it will error. 
10. 3 is printed. Since length is in scope when we call print(length), we print the length of the array, which is 3.
11. This function will return [50, 100, 150] despite the array being declared const. We cannot reassign the array to something else, but we can modify it. 
12. A: student.name B: student['Grad Year'] C: student.greeting() D: student['Favorite Teacher'].name E: student.courses[0]
13. 
A. ('3' + 2); → '32' (String concatenation)
B. ('3' - 2); → 1 (Numeric subtraction; string '3' is coerced to number 3)
C. (3 + null); → 3 (null is coerced to 0)
D. ('3' + null); → '3null' (String concatenation)
E. (true + 3); → 4 (true is coerced to 1)
F. (false + null); → 0 (false is 0, null is 0)
G. ('3' + undefined); → '3undefined' (String concatenation)
H. ('3' - undefined); → NaN (undefined cannot be converted to a valid number)
14. 
('2' > 1); → true ('2' is coerced to number 2)
B. ('2' < '12'); → false (String comparison: '2' comes after '1' in lexicographical order)
C. (2 == '2'); → true (Loose equality: type coercion occurs)
D. (2 === '2'); → false (Strict equality: type and value must both match)
E. (true == 2); → false (true becomes 1; 1 != 2)
F. (true === Boolean(2)); → true (Boolean(2) is true; true === true)
15. == is type coercion where JS will try to convert two values into compatible types to compare. === has no type coercion and will return false if your two values are not of the same type.
17. The result will be [2, 4, 6]. Since callback refers to doSomething which multiplies a passed in value by 2, newArr will contain the values of array multiplied by 2 element-wise. 
19. 1 4 3 2 