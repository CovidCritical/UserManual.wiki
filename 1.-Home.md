# CCCC Container System
This is the user manual for using the CCCC Container System for research conducted on CCCC data.

This system has been based on the UK's OpenSafely process which has been used to successfully conduct over 150 research projects on > 10 million patient records. Both systems leverage the concepts of research containerization and the use of dummy data to ensure allow for reproducible research (specifically analytic code that can be seamleslly executed across different machines) and maintain patient privacy by never releasing any actual patient data. Research containers are explained in further detail **here**.

We have developed a researcher adaptable code package to allow researchers to:
* develop their analytic code on dummy data. By never allowing researchers access to real patient data, patient privacy is maintained.
* develop code using Jupiter Data Science Notebooks in Python or R programming language. This enables the use of reproducible and transparent research methods as well as development of readable codebooks.
* easily add additional packages to their container as needed. This provides researchers with the autonomy to conduct their analysis using packages they are comfortable and familiar with, thereby strengthening the quality of their work.

This Wiki provides a step by step guide to researchers on:
* the CCCC data, and
* how to use the CCCC Container System