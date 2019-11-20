# Guideline for Group Project 
>Due Date: 3 January 2020

## INSTRUCTION:

You are required to develop a real-time system using the Java programming language (Maven). The system should be able to:

1. Get a list of repositories from Github Issues. Refer to the link below for the testing purpose.  
   https://github.com/STIW3054-A191/Assignments/issues/1

2. Download all the repositories from the list to your computer/laptop using Java threads.

3. Compile the Java program for each repository. If the Java program cannot be compiled, send the error messages to a log file. The name of the log file MUST follow the following format. 
>MatricNo.log (Example: 123456.log)

4. Run the program and store the output in a text file. The name of the output file MUST follow the following format. 
>MatricNo.out (Example: 123456.out)

5. Generate software metrics using CKJM (https://www.spinellis.gr/sw/ckjm/) for each Java program and store the result in a text file. The name of the text file MUST follow the following format. 
>MatricNo.txt (Example: 123456.txt)

6. Store the accumulative metrics for all the Java programs in MS Excel. The example of the reporting format is shown below:

| No. | Matric | Name                             | WMC  | DIT | NOC | CBO | RFC | LCOM |
|-----|--------|----------------------------------|------|-----|-----|-----|-----|------|
| 1   | 243147 | Yao Yangjian                     | 67   | 103 | xx  | xx  | xx  | xx   |
| 2   | 245607 | Siti Nur Fatihah Binti Fauzi     | 203  | 59  | xx  | xx  | xx  | xx   |

7. Generate a bar graph for each metric from the excel file and store all the graphs in a pdf file.

8. Calculate the execution time.

## Keywords:
Your program MUST apply at least __FIVE (5)__ keywords from the list below.
* Runnable
* RecursiveTask
* RecursiveAction
* Synchronized
* Lock
* ReentrantLock
* Executors
* ExecutorService
* Callable
* Future

## How to Run the program?

To run the program, you must run java with the -jar flag, providing as its argument the location of the file `ProjectName.jar`. Next, you can specify as arguments the repositories you want to analyze.

### Example:
```
java -jar /YourDirectory/ProjectName.jar repo1 
java -jar /YourDirectory/ProjectName.jar repo1 repo2 repo3
```

## SUBMISSION:

The project must be submitted to the group’s repository based on the guideline below:
1. Every group’s repository must have at least 6 branches namely `master` and `'MatricNumber'` for every group member.
2. All source codes must be uploaded to the mentioned repositories and the final version MUST be available at the `master` branch. 
3. Upload the user manual to your group’s wiki.
4. Upload the example of the output to the group’s wiki.
5. Generate JavaDoc and then upload it to your group’s wiki.
6. Generate UML Class Diagram using ObjectAid UML Explorer (http://www.objectaid.com/) and then add the diagram to your group’s wiki.
7. Record the implementation of the system and upload to YouTube. The video presentation MUST be in English (without the music) and not more than 10 minutes.  Then add the link to your group’s wiki.
8. Write all the references to your group’s wiki.
9. To confirm the submission, every group leader must paste the Group-Project REPOSITORY link at the issue below:    
   https://github.com/STIW3054-A191/Assignments/issues/3
   

## `Readme.md` STRUCTURE

1. Group Info
2. Introduction
3. Table of Content


## Wiki STRUCTURE

1. User manual
2. Result/Output
3. JavaDoc 
4. UML Class Diagram
5. YouTube Presentation
6. References


## CONTENT OF THE PRESENTATION:

1. Structure of your project.
2. A quick review of the files.
3. Step by step how to install, configure and run the program.
4. Example of the output.


## EVALUATION:

The marks will be given based on the:
1. The quality of the system.
2. The correctness of the results.
3. User manual
4. JavaDoc
5. UML Class Diagram.
6. Video Presentation.
7. List of the references.


## PLAGIARISM CHECK:

No mark will be given for plagiarism activities.


## LATE SUBMISSION:

Penalties will be given for each late submission.


## Guide for References Using APA Style:

https://sites.umuc.edu/library/libhow/apa_examples.cfm
