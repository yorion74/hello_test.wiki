Welcome to the hello_test wiki!
It's a page for beginners who is trying to use github.com with linux os.
also it is the first step and I left commands history. 

  #912  sudo apt install git

  #922  git config --global user.name yorion74
  #904  git config --global user.email yorion74@gmail.com
  #923  git config --list

  #914  pwd
  #915  mkdir workspace
  #917  cd workspace/

       #I made new repositories "hello_test" on github.com 
       #clone hello_test (github -> linux) 

  #924  git clone https://github.com/yorion74/hello_test.git
  #928  cd hello_test #clone cmd made it.
  #934  cat README.md #clone cmd brought this file

       #add/push new file(hello.py) into hello_test (linux -> github) 

  #935  touch hello.py

       #I don't need gedit 
  937  gedit hello.py
  938  sudo apt  install gedit  # version 46.1-3

  #939  git status
On branch main
Your branch is up to date with 'origin/main'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hello.py
nothing added to commit but untracked files present (use "git add" to track)

  #941  git add hello.py
  #942  git status

On branch main
Your branch is up to date with 'origin/main'.
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   hello.py

  #943  git commit -m "first python code"
  #945  git status

On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean

  #946  git push origin main
        Username for 'https://github.com': yorion74
        Password for 'https://yorion74@github.com': #github.com계정 패스워드

       #git remote set-url origin https://Personal access tokens (classic)@github.com/yorion74/hello_test
  #948  git remote set-url origin https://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@github.com/yorion74/hello_test

  #950  git push origin main

Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 4 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 274 bytes | 274.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/yorion74/hello_test
   9628310..ae3e72e  main -> main
