## Modes of usage

1. Direct operation mode :
   - Usage :

     `$ ./compute OPTIONS INPUT`

   - `OPTIONS`
     * `-a`    Perform addition.
     * `-m`    Perform multiplication.

   - `INPUT`
     * Real numbers separated by space.
     
   - Examples:
     * `$ ./compute -a 1 -2.3 3.45 -4.567 # equivalent to 1.1-2.3+3.45-4.567`
     * `$ ./compute -m 1 -2.3 4.5 # equivalent to 1*(-2.3)*4.5`

2. Expression mode :
   - Usage :
     
     `$./compute MODE EXPRESSION`

   - `MODE`
     * `-d` enable degree mode
     * This option will force the program to change the unit of the input given to the trigonometric functions to 'degrees'. Otherwise the default unit is 'radians' for the input of trigonometric functions.

   - `EXPRESSION`
     * Any mathematical expression that can be created by using the supported operators.
     * The supported operators are : `+ - \* / ^`

   - Examples :
     * `$ ./compute 1+2`
     * `$ ./compute 1+2*3`
     * `$ ./compute -d 'cos(45)' #equivalent to cos(45 degrees)`
     * `$ ./compute 'cos(45)' #equivalent to cos(45 radians)`

3. Information mode :
   - Usage :
     
     `$./compute ABOUT`
     
   - `ABOUT`
     * `-h`	Obtain the usage section and other helpful examples
     * `-v`	Obtain version of this program