Sample Quiz:

    <?xml version="1.0"?>
    <!DOCTYPE quiz PUBLIC "-//B.W.Mulligan//DTD Quiz v1.0//EN" "http://www.as.utexas.edu/~bwmulligan/quiz.dtd">
    <quiz>
        <title> Astronomy 101 (Mulligan), Spring 2018, Quiz 1\\\vspace{2cm} Form &#37;c </title>
        <date>9~February~2018</date>
        <instructions> Before starting the exam make sure that your scantron form is filled out with your \textbf{First and Last Name, Student ID, and Test Form} both written and bubbled in. For each question pick the single best answer. Be sure to fill in the appropriate bubble on the scantron form. </instructions>
         <bankref file="qbank.xml"/>
         <questions>
             <qref id="q1"/>
             <qref id="q2"/>
         </questions>
    </quiz>

This quiz consists of a two questions, "q1" and "q2" that are in the question bank "qbank.xml". The questions will appear in random order, and the answers will be scrambled for each question.
# Special note regarding the form code
For now, there is no clear way to incorporate the form code in the XML file. In order to make sure that the form code gets printed on the form, include something like "Form &#37c" in the title.