## Linux
We have collated a few resources for getting started with Linux.

  - [_Linux resources for Harvard-ACMG users_](https://docs.google.com/document/d/1-533KBWb-ojG2SDoWXXi1RjiaU3Ks3TRlpm-DFHkCcM/edit?usp=sharing)
  - [_Basic Linux commands_](https://drive.google.com/file/d/10FeZ1z3rdLqgRUMaV_3UjfpyE-irOu3z/view?usp=sharing)
  - [_Linux commnand cheat sheet_](https://drive.google.com/file/d/1QAcDb3av9RyogqSyPIkQ4Bl8oqtiGMUo/view?usp=sharing)
  - [_Summary of Unix commands_ (PDF doc)](http://www.csd.uoc.gr/~hy255/refcards/unix-command-summary.pdf)
  - [_A Brief Introduction to Unix_ (by Corey Satten)](http://staff.washington.edu/corey/unix-intro%2Bman.html)
  - [_The 15 Essential Unix commands_ (by Pete Freitag)](http://www.petefreitag.com/item/426.cfm)
  - [_Installing the Windows Subystem for Linux_](https://github.com/Harvard-ACMG/knowledge-base/wiki/Installing-the-Windows-Subsystem-for-Linux-(WSL))

You can also find a lot of third-party information online with information about Linux (including Youtube videos).

### What's in a name?

Q. Some of the links above refer to **Linux** and others to **Unix**.  What's going on?

A. **Unix** was originally one of the first time-sharing operating systems, originally developed for the Digital PDP-11 computer.  For many years, the Unix license was held by AT&T.  Over time, a number of licensed Unix flavors (e.g. *IRIX* for Silicon Graphics machines, *Solaris* for Sun machines, *AIX* for IBM machines, *UNICOS* for Cray machines, etc.) have come and gone. So you can think of Unix as more of a family of operating systems than as a single operating system.

In the early 1990's, Linus Torvalds reverse-engineered the Unix kernel (i.e. the "heart" of the operating system) and made it freely available.  This new kernel was named the **Linux kernel** after its inventor.  At about the same time, the GNU project at MIT had created several "Unix-like" utilities (i.e. `ls`', 'cp`, 'mv`', `grep`, `emacs`, etc).  The combination of the Linux kernel and the GNU utilities resulted in what is commonly called **GNU/Linux**.  There are several GNU/Linux distributions available today.

In common usage Linux and Unix are bandied about interchangeably, even though they refer to different operating systems.  Unix (except for some derivatives like FreeBSD) has largely been superseded by Linux.

## The bash shell and bash scripting

One of the nice features of Linux is that you can highly customize your environment by selecting a different user interface, or **shell**.  While there are several Unix shells that you can pick from, we recommend using **bash**, which is the de-facto standard on most HPC computing systems.

You can also write **shell scripts** to perform several commands (such as copying files or running programs) sequentially.  This will save you the trouble of having to type the same commands over and over at the command-line prompt. 

Here are some resources that you can use to learn more about the bash shell:

  - [_What is the .bashrc file_ on SuperUser](http://superuser.com/questions/49289/what-is-the-bashrc-file)
  - [_The Bash Shell Startup Files_ (by _Beyond Linux from Scratch_)](http://www.linuxfromscratch.org/blfs/view/svn/postlfs/profile.html)
  - [_LinuxCommand.org_ interactive tutorial](http://linuxcommand.org/)
  - [How to use the Unix alias command](http://www.linfo.org/alias.html)
  - [_Bash Guide for Beginners_ (by tldp.org)](http://www.tldp.org/LDP/Bash-Beginners-Guide/html/)
  - [_Bash programming for beginners_ (by tldp.org)](https://tldp.org/LDP/Bash-Beginners-Guide/html/index.html/)
  - [_Advanced Bash scripting_ (by tldp.org)](http://www.tldp.org/LDP/abs/html/)
  - [_Using bash functions in scripts_ (by Bob Yantosca)](https://drive.google.com/file/d/1RMe-wwHt4XCn2fiOZVG34YVSeDe9dbNT/view?usp=sharing)

## Git

Many scientific software applications (including GEOS-Chem, and GCPy) use [Git](https://git-scm.com) for version control and for source code distribution.  If you have never used Git before, we invite you to view the following resources:

### Basic Git usage

  - Our [Guide to using Git with GEOS-Chem](http://wiki.geos-chem.org/Guide_to_using_Git_with_GEOS-Chem) on the GEOS-Chem wiki is a good basic introduction to Git and version control.
  - Our video tutorial [Managing Git branches between the superproject and submodules](https://www.youtube.com/watch?v=1fhI-HObyV4). This will be especially useful to you if you are using GEOS-Chem 13.0.0 and later.

### Github
We use Github to store the GEOS-Chem source code, as well as source code for related software packages such as GCPy.  You may also report a bug or request support by opening an issue on the issue tracker attached to the relevant Github repository. You may also search for past issues (to see if a given bug has already been fixed).  Please see:

  - [Creating issues on Github](https://www.youtube.com/watch?v=dFBhdotYVf8)
  - [Searching for Github issues and pull requests](https://www.youtube.com/watch?v=EiZC2vaXNnU)
  - [Subscribing to Github notifications](https://www.youtube.com/watch?v=RuH6zeYuzuY)