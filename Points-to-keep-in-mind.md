1. Parenthesis is allowed, but only in the [expression mode](https://github.com/argongs/terminal_calculator/wiki/Modes-of-usage#2-expression-mode-). Use it as much as you want in that mode. However enclose the expression in quotes i.e. `''`, whenever you wish to make use of the parenthesis.
     * Correct usage - 
       - `$ compute '(1+2)'` 
       - `$ compute '(1+2)*3'`
     * Incorrect usage -
       - `$ compute (1+2)`
       - `$ compute (1+2)*3`

2. The operators are evaluated according to the following precedence rule (high to low):
   > Parenthesis \> Exponential \> Division \> Multiplication \> Addition \> Subtraction

3. Euler's constant and Pi are available in ready to use format. Euler's constant can be used by making use of `e` and Pi can be used by making use of `pi` in the expression as well as [direct operation mode](https://github.com/argongs/terminal_calculator/wiki/Modes-of-usage#1-direct-operation-mode-).
   - In expression mode :
     * `$ compute pi+e`
     * `$ compute '(e+pi)*90'`
  
   - In direct operation mode :
     * `$ compute -a pi ~e 1 2`
     * `$ compute -a ~pi e`
     * `$ compute -m ~pi 4 4`
     * `$ compute -m ~e 3 4`

     Notice the presence of `~` character in the direct operation mode. What does it indicate?    
     It indicates negative sign. It's meant to be used only with the constants and that too in the direct operation mode. It helps the program to capture negative constants. Note that this character is illegal in the expression mode. There's no need to use this sign in expression mode since regular representation of minus sign i.e. `-` character works perfectly over there for both numbers as well as constants.

4. If you wish to use negative nos. in the expression, then make sure to enclose each and every negative no. in parentheses to ensure correct evaluation. Otherwise, the program might consider your input as invalid.
   - Correct usage -
     * `$ compute '1*(-2)'`
     * `$ compute 'e^(-1)'`
   - Incorrect usage -
     * `$ compute 1*-3`
     * `$ compute e^-1`

5. The following functions can be directly made use of in the expression mode :

   i. Trigonometric functions -
      * `sin()` `cos()` `tan()`
      * Examples :   
        -  `$ compute 'sin(pi)+cos(pi)'`
        -  `$ compute 'tan(sin((cos(pi))))'`

   ii. Logarithmic functions -
       
      * `log2()` `loge()` `log10()` (representing log at base 2, e and 10 respectively) 
      * Examples :
        - `$ compute 'log10(100)'`
        - `$ compute 'log2(1024)/loge(e^2)'`
   
   Note that the trigonometric functions treat the unit of the input angles as 'radians' by default. If you wish to change the unit to 'degrees', then add a `-d` option prior to your expression.
   
6. White spaces are allowed in the expression mode. However you need to enclose the expression inside the quotes i.e. `''`, if you wish to use white spaces in your expression. Otherwise in the absence of these characters, error will occur. Keep that in mind and then you are free to use as much spaces as you wish in your expressions. See the examples below :
   - Correct usage :
     * `$ compute '4 + 6'`
     * `$ compute '1 + 2 * 3'`
   - Incorrect usage :
	 * `$ compute 4 + 6`
     * `$ compute 1 + 2 * 3`