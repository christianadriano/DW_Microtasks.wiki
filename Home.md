# Data wrangling (DW) of experiment data on fault localization microtasks

##The experiment (how the data was generated)
This Python project does data cleaning, formatting, and consolidating of the data from two large scale experiments. The experiments comprised locating the root-cause of software failures in 18 popular open source software projects. The experiment participants were programmers recruited on Mechanical Turk. Programmers performed microtasks that consisted each of a question about the relationship between a program statement and a software failure. 

##The data
Each line in the data set corresponds to the outcome of a small task (microtasks) performed by a crowd of programmers. 
The data files will be available on a public repository (soon!). Meanwhile you can look at the paper draft available [here](https://arxiv.org/abs/1612.03015)

##The data wrangling (what this project is about)
There are two file formatting (different separators) and the two experiments produced files with different content, i.e., fields. Therefore, I needed to capture both this diversity while at the same time reusing a general workflow of consolidating data from the microtasks and anonymized data about the participants.

My choice was to use two abstractions, one to deal with the different formats (parsing) and other to deal with different content. These two concerns are implemented respectively in the classes MergeFile and Parser (Figure-1). I desiged their dependencies in a way that allows to vary both merge and parsing strategies. This was possible by adopting the [Strategy Design Pattern](https://en.wikipedia.org/wiki/Strategy_pattern)


![Class diagram for the data parsing and merging solution](https://github.com/christianadriano/DW_Microtasks/blob/master/ClassDiagram_with_BridgePattern.png)
