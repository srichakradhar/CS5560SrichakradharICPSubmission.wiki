1) Take Two or more Abstracts

## First Abstract:
Linda is  PhD student . she is studying at the University of Missouri Kansas City . she is doing her PhD in the area of natural language processing . she has a friend called Brenda who is an MSc student in the same College. Linda also works a grader  in the University. There are a few other academic staff who work along with Linda.

## Second Abstract:
A Gene, which is a short form of genetic material  acts as a gourd creating proteins human body. a mutation in gene is the real cause of a disease. a mutation in the gene affect proteins in the body which cause disease.  there is a lot of research going on about identifying diseases and the corresponding proteins affected. the diseases and their corresponding proteins are cited in a lot of papers and these are called citations.  a great deal of details about genes proteins and diseases are discussed in the citations. Citations are an essential part of the academic research.

2) Perform OpenIE(triplet extraction) on the Abstracts by using python and have Triplets ready for ontology <S,P,O>
## First Abstract:
* Linda -> InstanceOf -> PhD-Student
* Brenda -> InstanceOf -> MSc-Student
* PhDStudent -> SubClassOf -> AcademicStaff
* Brenda -> SubClassOf -> Student
* Student -> SubClassOf -> Person
* AcademicStaff -> SubClassOf -> Person
* Brenda -> FriendOf -> Linda
* PhDStudent -> Publishes -> Paper
* Paper -> Cites -> Paper
* PhDStudent -> Cites -> Paper

## Second Abstract:
* Citation -> Discusses -> Protein
* Citation -> Discusses -> Gene
* Gene -> Codes_For -> Protein
* Gene -> Involved_In -> Disease

3) Create the ontologies from the triplet using Protégé tool and:
## First Abstract:
### List the unique Predicates <P>
* CitedBy
* FriendOf
* SubClassOf
* InstanceOf

### List the unique Subjects <S>
* Linda
* Brenda
* PhDStudent

### List the unique Objects <O>
* Student
* Person
* AcademicStaff
* Paper

## Second Abstract:
### List the unique Predicates <P>
* Discusses
* Discussed_In
* Codes_For
* Is_Coded_By
* Involved_In

### List the unique Subjects <S>
* Citation

### List the unique Objects <O>
* Protein
* Disease
* Gene

4)Display your ontologies using VOWL (http://www.visualdataweb.de/webvowl/)
![ICP8-Ontology](https://user-images.githubusercontent.com/1732922/77118609-fb816580-6a0a-11ea-8fea-09af2956ba8c.png)
