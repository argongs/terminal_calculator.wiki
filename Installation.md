Note that terminal_calculator is designed for *nix systems only. So with that in mind, let's move on to the installation of this application.

## Prerequisites

In order to perform installation of terminal_calculator, the gcc and make are 2 necessary tools you should have on your system. 
Most of the *nix systems will have them by default. But to be sure, hit the following commands on your terminal to make sure that they surely exist on your system.
- `$ gcc -v`
- `$ make -v`

If they are installed on your system, then the above commands should display the respective versions of the software. But what if they fail to run? Then, simply head towards the official sites for [gcc](https://gcc.gnu.org/) and [make](https://www.gnu.org/software/make/) to obtain them. Note that, terminal_calculator has been created with the help of gcc version 7.5.0 and GNU make 4.1, so it would be for the best if you can get the same or the higher versions of both the tools installed on your system. Once you have both the tools installed on your system, then you are basically done with the prerequisites.


## Installation methods

Installation of terminal_calculator can be performed in the default location i.e. `/usr/local/bin` OR a directory of your choice (for which you have write access). Let's see both of the methods individually :

### 1. Using default installation directory
This method is suitable for those of you, who have write access to the `/usr/local/bin` directory of your system. If you are sure about having the write access, then move on with the following steps :

1. Redirect your terminal to the folder where terminal_calculator has been downloaded by using the `cd` command.
   
   * `$ cd address/of/terminal_calculator`

2. Hit the following commands on your terminal :

   * `$ make`

     This command will compile all the source code into a single executable file.

   * `$ make install`
      
     This command will install the executable file obtained from the above command into the default directory.

### 2. Using directory of your choice
If you cannot perform installation due to lack of write access or other access restrictions, then don't worry because we've got you covered. 

1. First of all select a directory where you would wish to perform installation. Make sure that you have write access for that directory. Let the address to that directory be `address/to/that/directory`

2. Now add `address/to/that/directory` to the `PATH` environment variable, if it isn't already present over there. If you don't know how to add a variable to the `PATH` environment variable, then head towards [this](https://unix.stackexchange.com/questions/26047/how-to-correctly-add-a-path-to-path) page to understand how to do it.

3. Once you've added the `address/to/that/directory` to your `PATH` environment variable, then redirect your terminal towards terminal_calculator. To do so, let's assume that the address to terminal_calculator directory is 'address/to/terminal_calculator'. Now simply make use of the `cd` command to point your terminal to that directory in the following manner:
   * `$ cd address/of/terminal_calculator`

4. Now hit the following commands :
   
   * `$ make`

     This command will compile all the source code into a single executable file.

   * `$ make install DESTDIR=address/of/your/choice`
   
      This command will install the executable file obtained from the above command into the `address/of/your/choice`.

## Verifying installation 
Run the following command on your terminal to check if the application has been installed correctly.

`$ compute -v`

If the resultant output displays the name and version of terminal_calculator, then it indicates that the installation has been done successfully. Otherwise, if the terminal fails to recognize the `compute` command, then it implies that the installation procedure has been failed. In such a scenario, simply start once again and carefully and re-install the program by following any one of the above mentioned methods.


