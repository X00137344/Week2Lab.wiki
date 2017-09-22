# Welcome to the Week2Lab wiki!
## Table of Contents
1. [Chapter 1: Articulate the concept of quality in software](#chapter-1)
1. [Chapter 2: Manage the software defect process](#chapter-2)
1. [Chapter 3: Devise and implement unit tests](#chapter-3)
1. [Chapter 4: Develop appropriate functional tests](#chapter-4)
1. [Chapter 5: Utilize tools to automate the source code management process](#chapter-5)
1. [Chapter 6: Develop software scalability testing model](#chapter-6)
1. [Chapter 7: Implement project management methods](#chapter-7)
___

## Chapter 1: Articulate the concept of quality in software <a id="chapter-1"></a>
#### What is quality and what does it mean to you?

<img src="http://www.itexchangeweb.com/blog/wp-content/uploads/2015/08/QC-vs-QA-01_1254x559_acf_cropped.jpg" width="350px" align="right">
The meaning on quality differs from person to person. The exact definition is a very hard one to say. Although it is hard to put an exact definition on what quality means, there is an official meaning:

>_"Quality is the totality of features and characteristics of
a product or service that bear on its ability to satisfy
stated or implied needs"(The official definition of quality as given by ISO 8402/ISO 9000)_

For software to be considered quality, it needs to be:
* Functionality Suitability
* Performance Efficiency
* Compatibility
* Usability
* Reliability
* Security
* Maintainability
* Portability

References: 

[Image](www.itexchangeweb.com)
<br>
<br>
<br>
<br>

## Chapter 2: Manage the software defect process <a id="chapter-2"></a>
When creating any software, bugs and problems will be found no matter how good of a programmer you are. The process of fixing them is one that is important. It is important because it need to be fixed efficiently and quickly. 
![](https://maheshm23.files.wordpress.com/2013/04/defect-management-process.jpg)
## Chapter 3: Devise and implement unit tests <a id="chapter-3"></a>
<img src="http://www.vitoshacademy.com/wp-content/uploads/2016/05/UnitTests.jpg" height="200px" align="left">
<p style="align:right">Unit Testing is a level of software testing where individual units/ components of a software are tested. The purpose is to validate that each unit of the software performs as designed.
A unit is the smallest testable part of software. It usually has one or a few inputs and usually a single output. In procedural programming a unit may be an individual program, function, procedure, etc. In object-oriented programming, the smallest unit is a method, which may belong to a base/ super class, abstract class or derived/ child class. (Some treat a module of an application as a unit. This is to be discouraged as there will probably be many individual units within that module.</p>


**METHOD**

Unit Testing is performed by using the White Box Testing method.

**When is it performed?**

Unit Testing is the first level of testing and is performed prior to Integration Testing.

**Who performs it?**

Unit Testing is normally performed by software developers themselves or their peers. In rare cases it may also be performed by independent software testers.

**TASKS**

* Unit Test Plan
  - Prepare
  - Review
  - Rework
  - Baseline
* Unit Test Cases/Scripts
  - Prepare
  - Review
  - Rework
  - Baseline
* Unit Test
  - Perform

**BENEFITS**

* Unit testing increases confidence in changing/ maintaining code. If good unit tests are written and if they are run every time any code is changed, we will be able to promptly catch any defects introduced due to the change. Also, if codes are already made less interdependent to make unit testing possible, the unintended impact of changes to any code is less.
Codes are more reusable. In order to make unit testing possible, codes need to be modular. This means that codes are easier to reuse.

* Development is faster. How? If you do not have unit testing in place, you write your code and perform that fuzzy ‘developer test’ (You set some breakpoints, fire up the GUI, provide a few inputs that hopefully hit your code and hope that you are all set.) If you have unit testing in place, you write the test, write the code and run the test. Writing tests takes time but the time is compensated by the less amount of time it takes to run the tests; You need not fire up the GUI and provide all those inputs. And, of course, unit tests are more reliable than ‘developer tests’. Development is faster in the long run too. How? The effort required to find and fix defects found during unit testing is very less in comparison to the effort required to fix defects found during system testing or acceptance testing.

* The cost of fixing a defect detected during unit testing is lesser in comparison to that of defects detected at higher levels. Compare the cost (time, effort, destruction, humiliation) of a defect detected during acceptance testing or when the software is live.

* Debugging is easy. When a test fails, only the latest changes need to be debugged. With testing at higher levels, changes made over the span of several days/ weeks/ months need to be scanned.
Codes are more reliable. Why? I think there is no need to explain this to a sane person.





References:

[http://softwaretestingfundamentals.com](http://softwaretestingfundamentals.com/unit-testing/)
<br>
<br>
<br>
<br>

## Chapter 4: Develop appropriate functional tests <a id="chapter-4"></a><br>

***DEFINITION***

Functional Testing is a type of software testing whereby the system is tested against the functional requirements/specifications.

***ELABORATION***

Functions (or features) are tested by feeding them input and examining the output. Functional testing ensures that the requirements are properly satisfied by the application. This type of testing is not concerned with how processing occurs, but rather, with the results of processing.

During functional testing, Black Box Testing technique is used in which the internal logic of the system being tested is not known to the tester.

Functional testing is normally performed during the levels of System Testing and Acceptance Testing.

Typically, functional testing involves the following steps:

<img src="https://www.testree.com/portals/0/functinal-test.jpg" align="right" height="300" width="auto">

* Identify functions that the software is expected to perform.
* Create input data based on the function’s specifications.
* Determine the output based on the function’s specifications.
* Execute the test case.
* Compare the actual and expected outputs.

***ADVANTAGES***

It simulates actual system usage.
It does not make any system structure assumptions.

***DISADVANTAGES***

It has a potential of missing logical errors in software.
It has a high possibility of redundant testing.

***NOTE***

Functional testing is more effective when the test conditions are created directly from user/business requirements. When test conditions are created from the system documentation (system requirements/ design documents), the defects in that documentation will not be detected through testing and this may be the cause of end-users’ wrath when they finally use the software.

References:

[http://softwaretestingfundamentals.com/functional-testing/](http://softwaretestingfundamentals.com/functional-testing/)

[Image](www.testree.com)
<br>
<br>
<br>

## Chapter 5: Utilize tools to automate the source code management process <a id="chapter-5"></a>

<img src="https://www.aha.io/assets/github.7433692cabbfa132f34adb034e7909fa.png" height="200px" width="auto" align="right">
Managing source code is so important. One of the ways to do this is to use GitHub. Github allows for multiple people to upload their version of the code to one place. All the code is then reviewed and can be combined into one large file. This allows people to work at the same time and also to work from anywhere with an internet connection.
<br>
<br>
<br>
<br>

## Chapter 6: Develop software scalability testing model <a id="chapter-6"></a>
<br>
<br>
<br>
<br>

## Chapter 7: Implement project management methods <a id="chapter-7"></a>
<img src="http://www.bestitdeal.com/images/project-management.jpg" height="300px" width="auto" align="right">

Project management methods... What can I say about them? Well they are very important. There is many different ways to manage a project. One of them is to shout at the other people who are doing the work, the other is to **buy them pizza**

<br>
<br>
<br>
<br>
