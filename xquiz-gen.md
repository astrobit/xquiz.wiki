# Description
xquiz-gen is the binary that generates quiz forms from a xquiz XML file. If not specified in the command line, you will be prompted to enter the number of forms to generate.
xquiz-gen will generate a makefile for compiling the latex exams into .pdf files, and will automatically run the makefile if not disabled by a command line option.

# Command Line Options
* -n <#> : make <#> forms of the quiz
* -f : force overwrite of existing makefile if one exists
* --overwrite-makefile : same as -f
* --dont-overwrite-makefile: inhibit overwrite of existing makefile
* -nsq : don't scramble questions; include them in the exact order specified in the quiz file.
* --no-scramble-questions : same as -nsq
* -nsa : don't scramble the answers to each question; include them in the exact order specified in the bank or quiz file.
* --no-scramble-answers : same as -nsa
* --shownotes : When generating the solutions, include any notes that are specified in the bank.
* -g : don't automatically run the makefile when the form generation is complete.
* --no-gen : same as -g
* --dont-run-makefile : same as -g

# Output
* <name>_<form>.tex: the LaTeX exam file generated from the XML file. <name> is the name of the XML file (including full path) that is passed to xquiz-gen; <form> is the form code (A,B,etc.).
* <name>_<form>_Solutions.tex: the LaTex exam answer file generated from the XML file. If --shownotes was specified on the command line, then the notes will be listed after each question.
* <name>_<form>_Key.tex: A simple key for each form that lists only the letter answer for each question.
* <name>_Question_Correlation.csv: a list of what question number each question (referenced by question ID from the bank) and each answer appear for each form.
* If the makefile is run, there will be a .pdf of each form, key, and solution, as well as all the intermediate files created by LaTeX (.aux and .log).
