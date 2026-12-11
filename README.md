# Assessment Submission for Applied Statistics

**Author**: David Scally  
**University**: Atlantic Technological University  
**Module**: Applied Statistics  
**Class**: Winter 2026  

## Module Objectives

The learning outcomes of the Applied Statistics module are:  

1. Describe the stochastic nature of real-world measurements.  
2. Source documentation to programmatically perform a statistical test.  
3. Select an appropriate statistical test to investigate a claim.  
4. Perform a statistical test on a data set. 

*Source: [Applied Statistics – Module Objectives](https://github.com/ianmcloughlin/applied-statistics#purpose)*

We will explore these learning outcomes by looking at the famous [Iris dataset](https://archive.ics.uci.edu/dataset/53/iris) & completing the four problems set by the lecturer.

The four problems cover [descriptive statistics](https://en.wikipedia.org/wiki/Descriptive_statistics), [histograms](https://en.wikipedia.org/wiki/Histogram) and [normal distributions](https://en.wikipedia.org/wiki/Normal_distribution), [Pearson correlation](https://en.wikipedia.org/wiki/Pearson_correlation_coefficient), [hypothesis testing](https://en.wikipedia.org/wiki/Statistical_hypothesis_testing), [t-tests](https://en.wikipedia.org/wiki/Student%27s_t-test), [analysis of variance (ANOVA)](https://en.wikipedia.org/wiki/Analysis_of_variance) and [Type I errors](https://en.wikipedia.org/wiki/Type_I_and_type_II_errors).


## Purpose

This is an analysis of the famous [Iris dataset](https://archive.ics.uci.edu/dataset/53/iris) by the British biologist Ronald Fisher. The Iris dataset contains 150 Iris flowers, split between three species: **Setosa, Versicolor and Virginica**.
The four measurements recorded are: **sepal length, sepal width, petal length and petal width**.

Module objectives will be accomplished by completing the four tasks outlined below.


### Problem 1: Exploring Petal Length  
Explore petal length distributions by plotting histograms, superimposing normal distribution curves, reporting key statistics & commenting on findings for the complete dataset and each species.  
### Problem 2: Correlation Between Petal Length and Petal Width  
Investigate the relationship between petal length and petal width using Pearson correlation for the complete dataset and each species.  
### Problem 3: Comparing Species Using t-Tests  
Investigate differences in mean petal length and petal width between each pair of Iris species using t-tests.  
### Problem 4: Comparing the Species Using ANOVA  
Investigate differences in mean petal length and petal width across the three species using one-way analysis of variance (ANOVA) & explore increased probability of Type I error when performing several separate hypothesis tests.  

## Iris Flowers
![Iris Flowers](https://editor.analyticsvidhya.com/uploads/51518iris%20img1.png)

## Repository Contents

- data/ - Contains the Iris dataset raw csv.  
- .gitignore - Lists files/folders to be ignored.  
- AGENTS.md -  Guidelines for responsible use of AI as a learning and programming aid during the assessment.  
- problems.ipynb - Jupyter notebook for analysis of Iris dataset.    
- README.md - This file, used to explain the project.   
- requirements.txt - List of packages used to run this project. 



## Running the notebook

In order to run `problems.ipynb` you can follow these steps:


1. Clone the repository
```bash
git clone https://github.com/Mr-Scarf/applied-statistics
```

2. Install dependencies - see file 'requirements.txt'
```bash
pip install -r requirements.txt
```

3. Open file `problems.ipynb` Jupyter notebook and run the tasks.
```bash
Jupyter notebook  `problems.ipynb` 


## Acknowledgement of AI Assistance

[ChatGPT](https://chatgpt.com/) was used to review this README file and provide feedback on its structure, grammar, wording and technical accuracy. ChatGPT was specifically asked to provide feedback and suggest improvements rather than rewrite the README, in order to retain my own wording and writing style. All suggested changes were reviewed by the author.
```
https://chatgpt.com/share/6b1c1873-079c-83ed-acfc-fad2d02cd957











