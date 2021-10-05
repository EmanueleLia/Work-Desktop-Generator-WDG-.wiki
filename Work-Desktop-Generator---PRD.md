# Scope

Work Desktop Generator is a tool that helps teams with office restrictions to easy calculate:
* How many people can be involved per daily basis (according to the max percentage established by the company);
* Generate a random mix per each day based on the defined team.

The application shall be user-fiendly, the user enters few information as input and the application provide the expected result.

# Application type

As a first release the application will be developed in Java pl, in command line execution, so without any graphical user interface. Once the Work Desktop Generator correctly works a GUI version will be developed.

# Input parameters

The idea is to provide the tool with the following input information:
1. The number of team members;
2. The first name/last name of each team member;
3. The maximum percentage of presence in the office.

## Input ways

The application may ask the user if the Input parameters needs to be inserted from the tool or from a configuration file, e.g. the compiler shall shows:

**_Do you want to define your team? (press y/n)_**

If the user presses "y", then the application shall request the previous questions, one by one (the entry details will be discussed in the next chapters), at the end of this procedure, the Work Desktop Generator shall generate the list of persons defined in a whole working week. 

On the other hand, if the user refuses the first question, then the application shall proceed to read the default configuration file, the system then shows the parameters and ask to confirm them or not, for instance:

![](https://i.ibb.co/09X1nJ6/Immagine-2021-10-05-190216.jpg)

If the user presses yes, then the system shall present the overall week desktop assignment, otherwise the user is automatically redirected to the Manual input questions (see the following chapter).

### Manual Input

As seen in the previous paragraphs/chapter, during the initialization of the tool, the user shall be able to see the first question from the tool. The manual input requires a positive answer to the machine. After this step the tool can request one by one all the other info:
* **_How many people does your team make up? (type an integer number)_**
This first question is essential in order to define an array size that contains all the first/last names of each member, but mostly, it'll be fundamental in oder to allow the Work Desktop Generator to calculate the output according to the last question, the max percentage of presence.
Let's call _n_ the integer number that is entered as input from the user;
* **_What's the first name and last name of the 1st team member?_**
Once the user answered the previous question, then the system will require the first/last name of each team member, starting from the 1st to the last. The Last member is defined according to the size of the array previously defined. So, the question will be repeated _n_ times by changing the string "1st" to "n-th" (there should be defined the english rules for st, nd, rd and th);
* **_What's the maximum perccentage of presence in office? (type an integer number from 0 to 100)_** 
At the end of the last _n_-th first/last name insertion into the system the application shall request the last question to the user. The number shall be integer and between 0 and 100 since it represents the percentage of presence in the office.

If no errors are present during the input typing, at the end of the last insertion the Work Desktop Generator shall shows the list of random person per each day of an entire week.

### External source Input (Config file)

If the user answers no at the first question, the system automatically read a _WorkDesktop.conf_ file that shall be stored in the same folder of the exe file of the application itself. This configuration file shall contains 3 parameters:
1. Team Members;
2. Teammate names;
3. Presence Percentage.

An example of the file content is shown below:

![](https://i.ibb.co/wgjk63F/Immagine-2021-10-05-191428.jpg)

The first parameter define the dimention of the array that'll contains all the teammate names. If we look at the previous configuration file, the paramenters from _team_mate5_ to _team_mate10_ will be avoided even if they were not empty. As per default value the configuration file shall contains the following parameters:

![](https://i.ibb.co/cxN4pXh/Immagine-2021-10-05-192204.jpg)

# Output - Expected Result

Once the input entries are correctly stored, the WDG is able to calculate the random assignee of each team mate, set it in a week template by respecting the presence percentage. Let's get a simple example by using the following configuration file:

![](https://i.ibb.co/1zMFpBh/Immagine-2021-10-05-193425.jpg)

Once the data is correctly set, the expected output for this entry could be the following one:

![](https://i.ibb.co/rQ2qnrs/Immagine-2021-10-05-194025.jpg)

The simple rules to be followed are:
* The same person shall not be repeated more than 1 time per week;
* In case the team members is small, a team member can be repeated but his related coworker/coworkers shall different per each repetition;
* If the team members is huge and not all the team mate can be present in the week list, their name shall be highlighted at the end of the WDG calculator:

![](https://i.ibb.co/sHjX3Zn/Immagine-2021-10-05-194959.jpg)

