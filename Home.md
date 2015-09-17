### Welcome to the _SimpleContiniousIntegration_ wiki!



MyBoxes => <br>
MacBook Pro - OS X Yosemite <br> 
Dell Inspiron 1750 - Ubuntu 14.04.3 LTS
<br>
<br>
<br>
Continuous Integration (CI) is a development practice that requires developers to integrate code into a shared repository several times a day. Each check-in is then verified by an automated build, allowing teams to detect problems early.<br>
By integrating regularly, you can detect errors quickly, and locate them more easily.

Reference & more detail @ https://www.thoughtworks.com/continuous-integration

This a simple project describing continious integration implementation via minimal usage of Tools & Technology. 
<br>
<br>
<br>
**Ingredients for CI:**

A] Jenkins - To start automatically build process and running test every time someone pushes new code or change to source repository<br>
B] Github - Source Code repository<br>
C] Bash - To write our simple math function as Project<br>

Since I had both Mac & Ubuntu I am using Mac as Jenkin server and Dell as dev box :) , but you can do the same on one box
<br>
<br>
<br>
**Installation & Configurations:**
 
A] [Jenkins](https://github.com/rajivbhati12/SimpleContiniousIntegration/wiki/Jenkins) <br>
B] [Xcode](https://github.com/rajivbhati12/SimpleContiniousIntegration/wiki/Jenkins) [because of Mac] <br>
C] [Github](https://github.com/rajivbhati12/SampleContiniousIntegration/wiki/Git)
<br>
<br>
<br>
**Project design and development**

We need a project for which we are planning to implement CI. <br>
Therefore, create a simple match function in bash and push it to git, this will be our project - To implement simple math function
<br>
<br>
<br>
**Build Automation**

Create a freestyle Project and make sure to have **'Build when a change is pushed to GitHub'** set as Build Trigger


 