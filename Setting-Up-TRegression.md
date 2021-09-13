# Dependencies
The TRegression project relies on Microbat project to collect execution traces of Java program. When you are importing the TRegression project, you need to import the Microbat project as well. The latest version of Microbat can be found at [https://github.com/llmhyy/microbat](https://github.com/llmhyy/microbat). Note that all the projects are Eclipse plugin projects. The required projects are as follows:
1. microbat (microbat)
2. microbat_instrumentator (microbat)
3. microbat_junit_test (microbat)
4. mutation (microbat)
5. sav.commons (microbat)
6. tregression (tregression)

After downloading the relevant projects, we can now import it into Eclipse. For Eclipse, we are using the ```Eclipse IDE for Eclipse Committers```. This version contains the required tools for running both microbat and tregression properly.

# Setting up
To set up the project properly, we will go in order of the dependencies. We will first import in microbat as a Git Repository. This can be done under ```File > Import... > Git > Projects from Git > Existing local repository > microbat```. We can then import all the projects under microbat as they are all relevant to our project. 