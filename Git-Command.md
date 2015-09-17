**Add remote Url of git repository:**

`git remote add origin https://github.com/rajivbhati12/SimpleContiniousIntegration.git` <br>

**Note:**  If you use Remote **HTTPS**, you'll need to either enter your password each time or (more reasonably) cache your credentials:

https://help.github.com/articles/caching-your-github-password-in-git

If you'd like to use **SSH** instead, you can change your remote to the SSH remote instead:

https://help.github.com/articles/changing-a-remote-s-url/#switching-remote-urls-from-https-to-ssh

As for whether or not you need it, it's really up to you. HTTPS is often easier for git/command line beginners, and it can be used everywhere (even behind a firewall or proxy), so that's what we recommend in our documentation. SSH is considered more secure, since you can have a unique key on each computer you use git from, and you can see when those keys are used form your GitHub security settings page. It's really up to you though.

Reference:: https://help.github.com/articles/which-remote-url-should-i-use/

**Add contents to empty git repository:**

`mkdir CI` <- create empty folder <br>
`git init`  <br>
`touch README` <br>
`git add README` <- a readme file to add  <br>
`git commit -m 'first commit'` <-  commit change <br>
`git push -u origin master` <br>

**Add contents to this repository:**

`cd CI` <- copy/check contents of this folder  <br>
`git add simpleMath.sh`  <- change at location <br>
`git commit -m 'next commit'` <-  commit change <br>
`git push -u origin master` <br>