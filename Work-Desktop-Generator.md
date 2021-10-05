# Scope

Work Desktop Generator is a tool that helps teams with office restrictions to easy calculate:
* How many people can be involved per daily basis (according to the max percentage established by the company);
* Generate a random mix per each day based on the defined team.

The application shall be user-fiendly, the user enters few information as input and the application provide the expected result.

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

