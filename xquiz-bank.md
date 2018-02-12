# Description
xquiz-bank processes and entire question bank and generates a LaTeX exam answer file with all of the questions. For each question, the question ID and any keys are listed. The answer ID is shown for each answer, and the correct answer is highlighted.

# Usage

    xquiz-bank [file].xml

* [file] is the bank to process.

# Ouput
* (console): a list of all keys specified for questions in the bank
* [file].tex: the LaTeX exam answer file. Use pdflatex to compile.