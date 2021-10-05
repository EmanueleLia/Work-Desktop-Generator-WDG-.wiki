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

On the other hand, if the user refuses the first question, then the application shall request to insert the path of the configuration file, for instance:

**_Please enter the configuration file path:_**

Once the path is inserted the application generates the list of persons as well.

### Manual Input

As seen in the previous paragraphs/chapter, during the initialization of the tool, the user shall be able to see the first question from the tool. The manual input requires a positive answer to the machine. After this step the tool can request one by one all the other info:
* **_How many people does your team make up? (type an integer number)_**
This first question is essential in order to define an array size that contains all the first/last names of each member, but mostly, it'll be fundamental in oder to allow the Work Desktop Generator to calculate the output according to the last question, the max percentage of presence;
* **_What's the first name and last name of the 1st team member?_**
Once the user answered the previous question, then the system will require the first/last name of each team member, starting from the 1st to the last. The Last member is defined according to the size of the array previously defined.