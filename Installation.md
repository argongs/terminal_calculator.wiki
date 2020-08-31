## Installation
================
Note that terminal_calculator is designed for *nix systems only. So with that in mind, let's move on to the installation of this application.
Installation of terminal_calculator can be performed in the default location i.e. `/usr/local/bin` OR a directory of your choice (for which you have write access). Let's see both of the methods individually :
- Method 1 : Using default installation directory
1. In order to perform installation of terminal_calculator, the following software are necessary:
* gcc
* make
Most of the *nix systems will have them by default. But to be sure, hit the following commands on your terminal to make sure that they surely exist on your system.
`$ gcc -v`
`$ make -v`
If they are installed on your system, then the above commands should display the respective versions of the software.
But what if they fail to run? Then, simply head towards the official sites for [gcc](https://gcc.gnu.org/) and [make](https://www.gnu.org/software/make/) to obtain them. Once your system is capable enough of understanding the above commands then move on to the next step

2. Redirect your terminal to the folder where terminal_calculator has been downloaded by using the `cd` command.
`$ cd address/of/terminal_calculator`

3. Hit the following commands on your terminal :
`$ make`
`$ make install`

- Method 2 : Using directory of your choice
1. If you cannot perform installation due to lack of write access or other access restrictions, then don't worry because we've got you covered. First of all select a directory where you would wish to perform installation. Make sure that you have write access for that directory.

2. Now add the directory to the `PATH` environment variable, if it ain't present over there.

3. Now simply hit the following commands :
`$ make`
`$ make install DESTDIR=address/of/your/choice`

4. Run the following command on your terminal to check if the application has been installed correctly.
'$ compute -v'


