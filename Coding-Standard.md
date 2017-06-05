# Purpose
In this wiki we will detail the coding standard of *SmartMarket project*.
Each contributer should restrict to them.

## Develop Languages, Environments & IDE
The SmartMarket Project created and developed by students (with guidance) as their final project.Such that, it comes with some strict restrictions:
* Use Java Language as your code base. Specific use the newest JDK from oracle site: [JDK 8 ](http://www.oracle.com/technetwork/java/javase/downloads/index-jsp-138363.html)
* Use the newest [Eclipse for Java developers](http://www.eclipse.org/downloads/) . It is important due to the code refactoring plugin you should install and use - Spartainzer.

## Warnings
As required in our project, we are using high resolution of warnings notification. In particular, we added this warnings (Beyond those that exist by default):
1. Possible accidental Boolean assignment.
1. empty statement
1. missing synchronized modifier on inherited method
1. class overrides 'equals()' but not 'hascode()'
1. unused type parameter
1. unnecessary 'else' statement
1. unnecessary cast or 'instanceof' operation
1. unnecessary declarion of thrown exception
1. Missing '@override' annotation
1. Missing '@deprecated' annotation
1. redundant null check

You can add them by checking them in Window > Preferences > Compiler > Errors/Warnings


## Spartanizer
Open source project written by the professors and students from Computer Science Faculty, Technion. 
The definition by it creators: "Eclipse plugin that performs automatic refactoring of Java source code, making it shorter, more efficient and more readable" 
In the project [page](https://github.com/SpartanRefactoring/Spartanizer) you can find all the info you need about it's advantages, installation and using.
Use it to do the refactoring of all your code and don't ignore itipst tips, except the following:
1. got to Window > Preferences > Java > Installed JREs > Laconization Tips. remove the following tips

	a. Centification

	b. Dollarization

	c. Inlining

	d. Ternarization. 

2. on each project, cilick on the right-mouse click, choose Refactor > Spartanization Preferences. uncheck the following tips:

	a. Canonicalization > TwoDeclarationsIntoOne.

	b. Under Idiomatic, Uncheck the following:

   [![](https://s21.postimg.org/wuypmakoj/idiomatic_submenu.png)](https://s21.postimg.org/wuypmakoj/idiomatic_submenu.png)


        c. Under Inlining, Uncheck the following:

   [![](https://s21.postimg.org/pg9dtwysz/inlining_submenu.png)](https://s21.postimg.org/pg9dtwysz/inlining_submenu.png)


        d. Under Nominal, Uncheck the following:

   [![](https://s21.postimg.org/ir2udwdgz/nominal_submenu.png)](https://s21.postimg.org/ir2udwdgz/nominal_submenu.png)


        e. Under Structural, Uncheck the following:

   [![](https://s21.postimg.org/ttciq2wxf/structural_submenu.png)](https://s21.postimg.org/ttciq2wxf/structural_submenu.png)


        f. Under Structural->Collapse, Uncheck the following:

   [![](https://s21.postimg.org/spsee4cab/structural-collapse_submenu.png)](https://s21.postimg.org/spsee4cab/structural-collapse_submenu.png)


        g. Under Structural->Syntactic baggage, Uncheck the following:

   [![](https://s21.postimg.org/rq23iex4j/structural-syntactic_baggage.png)](https://s21.postimg.org/rq23iex4j/structural-syntactic_baggage.png)


        h. Under Structural->Trivialization, Uncheck the following:

   [![](https://s21.postimg.org/wd85k6khf/trivialization.png)](https://s21.postimg.org/wd85k6khf/trivialization.png)

## Documentation
Use JavaDoc to all your classes.
the minimum documentation should be include:
```java
/**
 * ClassName - Class Purpose short summary
 * 
 * @author Lior Ben Ami
 * @since 2017-03-26
 */
```