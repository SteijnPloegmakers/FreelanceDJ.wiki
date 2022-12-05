# Main Question
### Why would i use gitflow in my projects?

## Sub Questions
* What is GitFlow?
* How do you use GitFlow?
* What are the pros of GitFlow?
* What are the cons of GitFlow?

### What is GitFlow?
Gitflow is a framework for Git, which is useful for streamlining collaboration and scaling teams in a organization. GitFlow gives you a set of rules for how to work with individual git branches and defining how they interact. It also works really well in the agile area of code reviews. With the help of a pull request, team members will automatically get notified that there is a branch ready for some quality checks. Have in mind, that when you wait to long with the merging of feature branches, it could affect the ability of teams to quickly iterate. It is worth a lot to take time to decompose the user stories and make sure that the feature branches are made up from smaller project tasks

### How do you use GitFlow?
The Gitflow strategy is made up from a couple of parts:
* Make a develop from of the master branch.
* Make a release branch of the develop branch.
* Make multiple feature branches in the develop branch.
* When a feature branch is done, merge it in the develop branch.
* Release branches which are done will be merged in the develop branch, and the develop branch will then be merged in to the master branch.
* When issues are found in the master branch, a hotfix branch will be made from the master branch.

When you would you this, and you would like to start a feature branch in the console, while you are in the develop branch, you need to type this:
![image](https://user-images.githubusercontent.com/90244103/205629320-64773750-6c29-44b6-b2ac-2523f8eefbdb.png)

When the feature then will be done, you use the command below and after that you will make a pull request for this feature.
![image](https://user-images.githubusercontent.com/90244103/205635112-1d240d39-f119-445a-b3a2-973311b824ec.png)


### What are the pros of GitFlow?
The pros of GitFlow are:
* Gitflow was made to manage the branching mechanism in a standardised way when you develop features, take care of releases, and while managing hotfixes.
* Using a lot of different branches in Git is flexible, but long-term it will become very complex. With GitFlow this is much easier.
* One single command in Gitflow will do multiple things at the time
* Gitflow makes sure that when you are working with developers, it will speed up their process in comparison with the normal branch structure.
* GitFlow keeps the repository a lot cleaner and tidier.

### What are the cons of GitFlow?
The only real con of GitFlow are pull requests. These will delay the development pace considerable, because the developers which need to carry out the quality checks almost everytime have a own dedication to work on. This means it could take a long time before the quality checks of your code will be rated.


## Conclusion
When i look at the question, why would i use GitFlow in my projects, i would use it because it is a really easy way and standardised way to manage developing features, to handle releases and to manage hotfixes. If you use a lot of branches it will be a lot easier than when you do use a lot of branches in Git, and the repositories will look a lot cleaner and tidier than when you work with a lot of branches in Git. Altough, when you are working in a big team, it will delay the development pace considerable.

## Bronnen
* S Blackwood, D. (2022, September 2nd). What Is Gitflow and Why Should You Use It? Software Planet Group. https://softwareplanetgroup.co.uk/what-is-gitflow/ 
* git-flow cheatsheet. (z.d.). https://danielkummer.github.io/git-flow-cheatsheet/ 
* AddWeb Solution. (z.d.). Git Flow Commands & Advantages. https://www.addwebsolution.com/blog/git-flow-commands-advantages
* Ferrohardian. (2020, February 26). Git flow: Pros and cons. Medium. Retrieved December 5, 2022, from https://medium.com/@ferrohardian/git-flow-pros-and-cons-85b398a64848  
  
