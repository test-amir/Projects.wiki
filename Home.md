Welcome to the Projects wiki!

Git Essential Commands
####01-install (Git)
MAC / Windows / Linux

git-scm.com or using homebrew(mac packagemanager)

It is easiest to install Git on Linux using the preferred package manager of your Linux distribution. If you prefer to build from source, you can find the tarballs on kernel.org.
Debian/Ubuntu

For the latest stable version for your release of Debian/Ubuntu
# apt-get install git

For Ubuntu, this PPA provides the latest stable upstream Git version
# add-apt-repository ppa:git-core/ppa # apt update; apt install git







#Check Git version with
> git --version

#Check Git path
> whereis git
> echo $PATH

#Append path with
> nano .bash_profile
export PATH="/usr/local/bin:$PATH"
> source .bash_profile
> which git

--------------------------------------------------------------
####02-configuration

Most Git Command Starts with the word Git and then there sub-commands then comes options or flags
git > sub-command > options or flags


## Command1
git configuration


#configuration options
> System (Set @system level)
> Global (set @user level)
> Local ( set @per repository)

(Configure something at system level means that this configuration setting is going to be used for every user)
(Global option set something for specific user
(Local means per repository)


#System (File Path)
System: /etc/gitconfig

#Global (File path)
Global: ~/.gitconfig

#Local (File Path)
local: projectfolder/.git/config

## Now lets tell Git what is my name and email address is:
because when we make a commit git should know who we are

> git config --global user.name "Muhammad Hamza"
> git config --global user.email "abc@abc.com"


## lets check git Config file
nano .gitconfig

[user]
    user = Andrew Burges
	email = abc@abc.com


## check change in email with command
> git config user.email

## Turn color on for git text
> git config --global color.ui true

--------------------------------------------------------------
####03-initializing

## initializing git in project directory
> git init

Create a file README.txt in /var/www/html

Next we will learn how to commit a file and which we mean by commiting.

================================================================
####04-status-add

> git add command
> git status command

So far we have created a project and initialize it as git repository
Now lets start tracking the content of file with git
1) First Staging a file

## Which files git is tracing or which are not

> git status
Git doesn't record files it actually record changes into files content

> git add filename
here we added a file to staging area


## Now we have a different output 

> git status

## Remember git tracks content not files


So far we did two things;
1) its added to the list of files for git to tracking (file isn't created by git)

2) Next we want to commit current changes of the README file.
again its comming the changes in README file


##Create a new file file2
 > git status
 
> git add README (git has began tracking this file)

============= add files to staging area ==================
### git add specific files within directory
> git add src/*.js

### git add folder
> git add foldername

### git add any file that begings with word * (password*)
> git add password*

### git add every thing within a current folder 
> git add .


### Remove all deleted files from my current directory, I use.

$> git add -u .
$> git commit -m "removing deleted files from tracking"


--------------------------------------------------------------------
#### 05-commit

#Time to commit our changes;

> git commit
type in your message in editor and save commit is made.

##Begining of a hash
 5cd87bb] Eveycommit has sha1 hash
 
> git status
nothing to commit, working tree clean


###Flag that can be used with git commit, making commit quicker ###

###Scenario1
1) Stage already stagged files (like modified) use "git commit -a"
2) dont add untracking file 

> git commit -a 'commit already tracked file content'

> git commit -m 'commit message for file without going into editor'

> git commit -am 'commit files with both flags'

------------------------------------------------------------
####06-ignore
#How to exclude binaries/unwanted files from your git repository

#lets make some files and folders that we want git to ignore
a) 
#how to ignore mac os often create file
> .DS_store

#create a directory to ignore
> mkdir tmp
> touch /tmp/temp1


b)
#Tell git to ignore files and folder so dont have to remember it by yourself

b) This is done via .gitignore file

> nono .gitignore
.DS_store (dont track .DS_store)
tmp (Dont track tmp folder)
*.swap~ (dont track .swap files)
test/*.txt (don't track .txt files)
!test/master.txt (do track this file)

#how to remove a file/folder in git
> touch test/master.txt

> git reset HEAD test/master.txt
> rm -r test/

------------------------------------------------------
7) #### Theory
Git Alternatives are.,
a) Subversion (SVN)
b) Mercurial
c) Bazaar


#Git is better than other because
Git>Branching and Merging > Small and fast > Distributed > Data Assurance > Staging Area > Free and opensource



#Why Mercurial is Better than Git
#Why Git?
There isn't any perfect tool for developers task

#Git is a Distributed Version control system
#When you clone a git repository you just get the full history of it and not latest code


#### Staging Area vs Working Directory vs Repository##
No other version control System has 'Staging area'


Stagin Area > store everything in .git folder staged files are saved in'index' file
Git Repository > .git (folder is git repository)



----------------------------------------------------
8) 
####08-internals

#How git stores the contents
#How git tracks the different versions of the code that you write


1-1
#How Git Stores File Content
a) Git uses a 'Blob' to store content of a file
'Blob' is actually a type of Git object
Git uses 7 differnt types of objects to store its content within the git repository.

These objects are referenced by 'Sha1 hash' its a 40 character string

Git uses 'zlib' zlib is a software library used for data compression.

#Insdie a Blob
a) Header Information
b) File Content

1-2
#What is Tree
Git Stores Directory Listings (your project working directory)

#Inside a Tree
a) Header Inforation
b) For each file and directory in the directory:
	- File Permissions
	- Object type (Blog or tree)
	- SHA-1
	- File / Directory Name

> git cat-file -p hash

1-3
#What is Commit
Git Stores "Snapshots"

#Inside a Commit
- Author Information
- Committer Information
- Commit Message
- Sha-1 of any parent commits
- Sha-1 of the tree that the commit points to

	

### How Git Tracks Changes ###
Check screenshot images.8-1-0 (CD /GE-images)


##Git References
- SHA-1 Hash (use first 6 or 7 characters)
- Branches
- HEAD (points to latest commit)
	-HEAD^ (Head carrot, reference commit1)
	-HEAD^2 (refernce commit2)
- Ancestry Refs

-----------------------------------------------------
9) ####Git-diff
Git does have tool when you want to look at the state of your repository, not actually changing anything

#Git Diff tool
a) windows tool
b) unix/linux tool

#command for git-diff
> diff file1 file2


#In case of modified manay files check
#what has been modified in last file
> git diff filename


#git diff by default compares working area content to staging area content
> git diff filename (won't give any output) because we have staged the file now.

#Git diff flags
#to view changes to file after staged

> git diff --staged filename
> git diff --cached filename


# case, you want to compare based on working directory and what is actually committed 
#HEAD is actually reference to the last commit on current branch

> git diff HEAD filename



##get all files diff
> git diff
> git diff Head

--------------------------------------------------
10)10-log
#Git log and its flags.
git log is an excellent tool to check history you have already made.

#Check all history from today onwards use command
> git log


#git log flags and options
a)
#To put some statistics with git log
> git log --stat
> git log --stat #hash filename

b)
#get little bit less information (hash & commit message"
#this is helpful if you want to make a comparison
> git log --oneline

> git diff hash filename


c)
#in case, you have lot of branches and merges, 
#as we are working on master branch here, there is single line at the left (which means we are branching out)
> git log --graph



#### Combine git log flags ####

a)
#git get one line graph
> git log --oneline --graph
* means graph 



#### git log other commands and flags ####

a)get comma separated values and make report
link: git-scm.com/docs/git-log
> git log --pretty="%h, %cn, %cr"

%h, > get hash
%cn, > get committer name
%cr, > get committer Date, relative


#### git graphical tool 'gitk' ####
> apt install gitk
> sudo apt-get install Tk8.6
> export DISPLAY=:0

-----------------------------------------------------
11)
#11-branch

#you want to experiment with your project or you want to fix a bug but you don't want to accidently break your existing code. so we will create a new branch to fix that bug. it doesn't touch our existing code at all and when you are ready, you can pull off your one branch to the main branch.


#git branch status
> git branch


#Create branch
> git branch experimental-1


#switch branch
> git checkout branchname

#Shortcut for creating branches, say we wanted to fix a bug
> git checkout -b newbranchname


#check git log between branches
#give us list of all commits that have been made to this branch
> git log --oneline


#check branh which commit actually points too
#HEAD move with branch switched

> git log --oneline --graph --all

> git log --oneline --graph --all --decorate

-----------------------------------------------------

12)
#-merge-rebase
#pull content from other branches

#pull back content from other branches to the master branch. 


#There are two way to pull content from other branches to master branch

a) Merging two branches together
b) Rebasing two branches together


#Creat alias to git log command 
> alias gl='git log --oneline --graph --decorate --all'

########## Method 'a' Merging #############

#Merge other branch to master branch
> git checkout master
> git merge bug-fix-1
> git log --oneline --graph --decorate --all

* 723f3a5 (HEAD -> master, bug-fix-1) commit new file


#check diff between hashes
> git diff hash1 hash2


### Delete branch
#When we deleted that branch, we didn't deleted any content in that branch. we just deleted reference pointed to a commit.
> git branch -d branchname


########## Method 'b' Rebase ################
#it a little bit more complicated 

#Lets rebase one branch to bring its content onto master branch


#Rebase keep your history much more clean, much more linear, it is lot more easy to track off


# Here its going to undo all of the changes that has been made on the master branch since we branch with the other branch.
> git rebase experimental-1


----------------------------------------------------13)-github

…or create a new repository on the command line

echo "# Projects" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/test-amir/Projects.git
git push -u origin master

…or push an existing repository from the command line

git remote add origin https://github.com/test-amir/Projects.git
git push -u origin master


##get existing user email address with git
> git config user.email
> cat projectfolder/.git/config

###set github email address to your local repository
> git config user.email learningmodes5@gmail.com



### Create ssh keys for github account authentication
> ssh-keygen -t rsa -C 'learningmodes5@gmail.com'


###ssh github
> ssh -T git@github.com:test-amir/Projects.git

###push repo to github
> git push -u origin master



	############ Method2 ##############


##Change your remote's URL from SSH to HTTPS with the git remote set-url command.

> git remote set-url origin https://github.com/USERNAME/REPOSITORY.git





------------------------------------------------


