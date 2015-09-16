**Install Jenkins:** 

Before you start installing Jenkins make sure you have JRE 1.7 or latest
I like JDK ;)

If

you have a servlet container that supports Servlet 2.4/JSP 2.0 or later, such as Glassfish, Tomcat 5, JBoss, Jetty 6, etc., then you can deploy jenkins.war as you would any WAR file. Refer https://wiki.jenkins-ci.org/display/JENKINS/Containers for more about container-specific installation instruction.

Else

a. Download / Run latest & greatest pkg file from https://jenkins-ci.org/  <br>
b. install using :: sudo installer -pkg ~/Documents/AllFiles/01Downloads/jenkins-1.628.pkg  -target /


With Default settings:-<br>
	•	To manually start the daemon: `sudo launchctl load /Library/LaunchDaemons/org.jenkins-ci.plist` <br>
	•	To manually stop the daemon: `sudo launchctl unload /Library/LaunchDaemons/org.jenkins-ci.plist`

Reference:: https://wiki.jenkins-ci.org/display/JENKINS/Thanks+for+using+OSX+Installer

_**Setup Security Permission to avoid hacks :)**_

Immediately after installation, Jenkins will allow anyone to run anything as user jenkins, which is bad.  This page shows you how to set up basic security using the Configure Global Security page.
The Configure Global Security page has two sections in which you:-

	•	Set the security realm to determine who is allowed access
	•	Set the authorization to determine what each user is allowed to do

With Basic user level access:-

1. Go to the Jenkins dashboard, usually http://_server_:8080 or http://_server_/jenkins:8080, where server is the host on which Jenkins is running
2. Select Manage Jenkins, then Configure Global Security
3. Click Enable Security.  The page will expand to offer a choice of access control.
4. Select Jenkins’ own user database
5. Place a check mark next to Allow users to sign up — Uncheck once admin signup 
6. Select Matrix-based security as the Authorization
7. Give the Anonymous user only Overall Read access
8. In the text box below the matrix, type your user name (or the user name you plan to use when you register as a new Jenkins user) and click Add
9. Give yourself full access by checking the entire row for your user name
10. Click Apply > Save
11. Restart Jenkins 
12. Click the Login link at the top right portion of the page
13. Choose Create an account
14. Specify the user name you used in the above step, and fill in the rest
If everything works smoothly, you are now logged on as yourself with full permissions. If something goes wrong, follow reset the security setting.


Reference:: https://wiki.jenkins-ci.org/display/JENKINS/Standard+Security+Setup

More security setup can be found @ https://wiki.jenkins-ci.org/display/JENKINS/Securing+Jenkins

**Install Xcode:**

You need Xcode to work on any build/development project on mac <br>
Jenkins will throw below message if you don't have Xcode while creating Freestyle Project <br>

`Failed to connect to repository : Command "git ls-remote -h git@github.com:rajivbhati12/SampleContiniousIntegration.git HEAD" returned status code 1:`
`stdout: `
`stderr: xcode-select: error: no developer tools were found at '/Applications/Xcode.app', and no install could be requested (perhaps no UI is present), please install manually from 'developer.apple.com'.`

You can download and install Xcode from App Store.

Reference::https://developer.apple.com/xcode/