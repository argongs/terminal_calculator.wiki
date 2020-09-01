### 1. Direct operation mode :
   - Usage :

     `$ compute OPTIONS INPUT`

   - `OPTIONS`
     * `-a`    Perform addition.
     * `-m`    Perform multiplication.

   - `INPUT`
     * Real numbers separated by space.
     
   - Examples:
     * `$ compute -a 1 -2.3 3.45 -4.567 # equivalent to 1.1-2.3+3.45-4.567`
     * `$ compute -m 1 -2.3 4.5 # equivalent to 1*(-2.3)*4.5`

### 2. Expression mode :
   - Usage :
     
     `$compute ANGLE_UNIT EXPRESSION`

   - `ANGLE_UNIT`
     * `-d` set 'degree' as the unit of the input given to the trigonometric functions
     * `-r` set 'radian' as the unit of the input given to the trigonometric functions
     * This option will allow toggling of the unit of the input given to the trigonometric functions. Note that the default unit is 'radians' for the input of trigonometric functions. Hence, using `-r` option or keeping `ANGLE_UNIT` blank will set the unit to 'radians'. However, to change the unit to 'degrees', `-d` option is necessary.

   - `EXPRESSION`
     * Any mathematical expression that can be created by using the supported operators.
     * The supported operators are : `+ - \* / ^`

   - Examples :
     * `$ compute 1+2`
     * `$ compute 1+2*3`
     * `$ compute -d 'cos(45)' #equivalent to cos(45 degrees)`
     * `$ compute 'cos(45)' #equivalent to cos(45 radians)`

### 3. Information mode :
   - Usage :
     
     `$compute ABOUT`
     
   - `ABOUT`
     * `-h TOPIC` Obtain help according to the input `TOPIC`
       - `TOPIC`
         * This is a necessary argument for the help option of terminal_calculator. If you do not provide a value for `TOPIC`, then terminal_calculator will throw an error and show all the valid values for `TOPIC` ( or the valid topic names if you may).
         * To know which all topics are recognized by the help option, simply hit the `compute -h` on the terminal. Although this throws an error message, but still it gets the job done. Now this is what you call using a bug as a feature (or something closer to it)!
         * To see the entirety of the help document, simply use `all` as the topic name.

     * `-v`	  Obtain version of this program
     
   - Examples :
     * `$ compute -h all`
     * `$ compute -h modes`
     * `$ compute -v`