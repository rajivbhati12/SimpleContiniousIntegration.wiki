**How to add contents to empty git repository:**


`mkdir CI` <- create empty folder <br>
`git init`  <br>
`touch README` <br>
`git add README` <- a readme file to add  <br>
`git commit -m 'first commit'` <-  commit change <br>
`git remote add origin https://github.com/rajivbhati12/SampleContiniousIntegration.git` <br>
`git push -u origin master` <br>

**How to add contents to this repository:**

`cd CI` <- copy/check contents of this folder  <br>
`git add simpleMath.sh`  <- change in location <br>
`git commit -m 'next commit'` <-  commit change <br>
`git push -u origin master` <br>