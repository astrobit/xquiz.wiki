Generate the quiz forms using [[xquiz-gen]]:

    xquiz-gen quiz.xml
    How many test forms? 2
    Generating form A
    Generating form B
    pdflatex Quiz2_A.tex
    This is pdfTeX, Version 3.14159265-2.6-1.40.16 (TeX Live 2016/dev) (preloaded format=pdflatex)
    ... (LaTeX output)

If you don't specify on the command line, xquiz-gen will prompt you to ask how many exam forms you would like generated. If a makefile already exists, you may be prompted as to whether you would like the existing makefile overwritten. In general, the only times you may not want the makefile overwritten are if you have a makefile of a different sort in the same directory as the quiz XML file. 
xquiz-gen then runs the makefile to generate the quiz forms, solutions, and keys.