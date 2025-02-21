This document is intended to be a reference for participants before engaging in the Training at Build@Mercari. It outlines essential content you are expected to understand prior to participating. Please review the list of topics, conduct your own research, and aim to comprehend as much as possible.

The approximate time to read through this document is about 3 hours.

# Goal of This Document

This document aims to enable you to achieve proficiency in the following areas:

1. **Basic Linux Command Operations**  
   Able to execute basic Linux commands using Terminal or WSL (Windows Subsystem for Linux).

2. **Go Language Environment Setup**  
   Able to install and run the Go programming language on your own computer.
     
3. **Use of a Text Editor**  
   Able to use some sort of programming text editor (e.g., VSCode).

4. **Understanding of Basic Programming Syntax**  
   Able to write simple programs using conditional statements (ex: if-statements) and loops (ex: for-loops)

5. **GitHub Account Creation**  
   Possession of your own GitHub account.

If you feel confident in all these areas, you may skip the remainder of this document.
If you encounter terms that are unfamiliar or areas where you face difficulties, please read through this document entirely.

> [!NOTE]
> If you find any topics unclear, feel free to ask questions during a follow-up session. 
> You’re welcome to skip sections covering information you're already familiar with.

> [!TIP]
> In actual development, referencing official documentation is common practice. For clarity, we introduce a lot of unofficial sites here, such as personal blog posts.  
> While these resources might be more accessible for beginners, they may contain inaccuracies, so please be cautious.  
> After understanding the basics from these sources, verify the information using official documentation.  
> *Official documentation refers to documents published by the organization that develops that technology (e.g., [Python Official Documentation](https://docs.python.org/3/)).*


# For Those Completely New to Programming

### Try Programming in Your Browser!

Normally, to start programming, you need to set up a development environment on your computer. However, these days various websites allow you to experience programming directly in your web browser; which is sufficient for just trying it out.

As a common practice among software engineers, when learning a new programming language for the first time, you start by writing a program that prints the string "Hello, World!" on the screen. This simple program is frequently used as the first step to get used to the basic syntax.

Using the sites below, write a program to output "Hello, World!" and run it.

* Go: [A Tour of Go](https://go-tour-jp.appspot.com/welcome/1)
* Python: [Python Playground \- Online Python IDE](https://programiz.pro/ide/python)

> [!NOTE]
> A Tour of Go is an excellent resource for learning the basics of programming with Go.  
> If you have time, please proceed as far as you can!

### Learn Basic Programming Terminology!

When you first start programming, you’ll come across many terms you don’t understand.

You don’t need to memorize these terms blindly. Whenever you encounter an unfamiliar term while reading documentation, look it up and understand it then and there.

If you’re curious about the minimum set of terms you should know, you can refer to pages such as the one below:

[Coding Terminology: 68 Terms and Definitions To Know](https://www.indeed.com/career-advice/career-development/coding-terminology)


# For Mac Users

> [!NOTE]
> If you are on Windows, please jump to [here](#for-windows-users)

## 1. Try Using Linux Commands

Linux commands are instructions for operating your PC tasks, etc., through a CUI (Character User Interface); also known as a CLI (Command Line Interface). This interface is where commands are inputted to interact with programs.

For example, the `ls` command displays files in a folder, `cd` command moves directories, and so on. Linux commands allow for simple and efficient operations and are an essential skill for programming and system administration.

You can launch the **Terminal** app by going to  
`Applications` > `Utilities` > `Terminal`  
Once you start the Terminal, try typing various **commands**.

In the sample below, the following commands are executed:

* pwd  
* ls  
* cd  
* open  
* python3

```sh
# Display the current location
$ pwd 
/tmp/build-tutorial # Each person will see their own path here

# Show files and folders in the current location
$ ls
directory1 file1

# Move to another directory (folder)
$ cd directory1/

# Check the current location again
$ pwd
/tmp/build-tutorial/directory1

# Open the current location in Finder
$ open .

# Start Python
$ python3
Python 3.13.1 (main, Dec  3 2024, 17:59:52) [Clang 16.0.0 (clang-1600.0.26.4)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello, world!")
Hello, world!
# Press Ctrl + D to exit the Python console
```

## 2. Install Go

Go is a programming language frequently used in development at Mercari.  
Since we will use Go in the Training program, let’s make it available on your computer.

Download Go from the link below:  
[https://go.dev/doc/install](https://go.dev/doc/install)

```sh
# Check if you can run the following command in terminal
$ go version
go version go1.23.4 darwin/arm64
```

*If you normally use brew, you can also install by running `$ brew install go`.*

## 3. Download an Editor

Programs are written using an app called an editor.  
In Build@Mercari Training, we will introduce an editor called VSCode.

<img src="https://github.com/user-attachments/assets/d5ae4d8a-39b3-445e-bd32-301a312e023b">
↑ When using VSCode or other editors, the program text is automatically colored; making it easier to write.

[https://code.visualstudio.com/](https://code.visualstudio.com/)  
Please download it from this site.

If you already have an editor you typically use, you don’t need to download VSCode.


# For Windows Users

Mac users can skip this section and go to the [next chapter](#macwindows-common).

## 1. Try Using Linux Commands

Linux commands are instructions for operating your PC tasks, etc., through a CUI (text-based interface).

For example, the `ls` command displays files in a folder, `cd` command moves directories, and so on. Linux commands allow for simple and efficient operations and are an essential skill for programming and system administration.

For Windows users, we will prepare a programming environment using an application called WSL.  
It will be difficult for the Training mentors to answer questions in any environment other than WSL, so even if you typically use PowerShell or cmd.exe, please install WSL.

### Installing WSL

Let’s install WSL.

1. **Run PowerShell as Administrator**  
2. Execute the following command:

```sh
wsl --install
```

3. Once the installation completes, **restart your computer**.  
4. An app called Ubuntu will open; set your username and password.  
   You will use the password you enter here many times in the future, such as when installing something.

```sh
Ubuntu is already installed.
Launching Ubuntu...
Installing, this may take a few minutes...
Please create a default UNIX user account. The username does not need to match your Windows username.
For more information visit: https://aka.ms/wslusers
Enter new UNIX username: <your name>   <--- Enter here
New password:<your password>           <--- Enter here (It will not be displayed as you type)
```

When the installation finishes, open WSL (the app named Ubuntu) and try various commands.  
In the sample below, the following commands are executed:

* pwd  
* ls  
* cd  
* explorer.exe .  
* python3

```sh
# Display current location
your-username@XXX:~$ pwd
/home/your-username 

# Show files/folders in the current location
your-username@XXX:~$ ls
go  mercari-build-training

# Move directories
your-username@XXX:~$ cd mercari-build-training/

# Display the path of the current location 
your-username@XXX:~/mercari-build-training$ pwd
/home/your-username/mercari-build-training

# Show files/folders in the current location
your-username@XXX:~/mercari-build-training$ ls
CONTRIBUTING.md  README.md  data  db  document  extra  go  python  typescript

# Open the current location in Explorer
your-username@XXX: explorer.exe .

# Start Python
your-username@XXX:~/mercari-build-training$ python3
Python 3.12.3 (main, Nov  6 2024, 18:32:19) [GCC 13.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> print("Hello, world!")
Hello, world!
# Use exit() or Ctrl-D (EOF) to exit
```

## 2. Install Go

Go is a programming language frequently used in development at Mercari.  
Since we will use Go in the Training program, let’s make it available on your computer.

```sh
# If you type go, you'll see a message telling you to install it
your-username@XXX:~$ go
Command 'go' not found, but can be installed with:
sudo snap install go         # version 1.23.4, or
sudo apt  install golang-go  # version 2:1.21~2
See 'snap info go' for additional versions.

# Run the command to install
your-username@XXX:~$ sudo snap install go
[sudo] password for <your name>: (Enter the password here)
# Installation will begin

# Type go version to check if Go is installed and see the version
your-username@XXX:~$ go version
go version go1.23.4 linux/amd64
# ↑ The version will be displayed. 1.22 or higher is fine
```

## 3. Download an Editor

Programs are written using an app called an editor.  
In Build@Mercari Training, we will introduce an editor called VSCode.

<img src="https://github.com/user-attachments/assets/d5ae4d8a-39b3-445e-bd32-301a312e023b">
↑ When using VSCode or other editors, the program text is automatically colored; making it easier to write.

[https://code.visualstudio.com/](https://code.visualstudio.com/)  
Please download it from this site.

If you already have an editor you typically use, you don’t need to download VSCode.

When installing on Windows, selecting all checkboxes makes it more convenient.  

After installation, let’s launch VSCode through WSL (i.e., via the Ubuntu app). This allows you to easily open your working folder in the text editor.

```shell
# Open the current location in VS Code. Note that '.' refers to the current path
your-username@XXX:~$ code .
# install vs code for wsl ....
# VS Code will launch
```

# Mac・Windows Common
## 4. Basic Programming Knowledge

When talking about programming fundamentals, there are concepts known as algorithms and data structures.  
Refer to the following site to understand what they are:

* [DSA for Beginners](https://www.geeksforgeeks.org/complete-guide-to-dsa-for-beginners/)  
  * For starters, It's fine you can first understand up to the chapter on Queues.

Once you understand the general idea of what algorithms and data structures are, sign up for a site called LeetCode and try solving the following problems:

* [https://leetcode.com/problems/two-sum/](https://leetcode.com/problems/two-sum/)  
* [https://leetcode.com/problems/length-of-last-word/description/](https://leetcode.com/problems/length-of-last-word/description/)  
* [https://leetcode.com/problems/reshape-the-matrix/description/](https://leetcode.com/problems/reshape-the-matrix/description/)

These algorithm and data structure skills form the basis for any kind of programming.

As was the case in Build@Mercari’s hiring process, many companies (for both new graduates and mid-career hires) give these kinds of assignments as an initial skill test to confirm at least a minimum level of programming ability.

> [!NOTE]
> For those who are even more interested...
> The ones listed above are among the easier “Easy” problems on LeetCode.  
> Try some Easy problems with lower success rates or Mid-level problems to challenge yourself further.  
> 
> Also, AtCoder holds algorithm contests that anyone can join. If you’re interested, try the following problems or, if you have time, participate in a contest:
> 
> * Even/Odd determination of a x b: [https://atcoder.jp/contests/abc086/tasks/abc086\_a](https://atcoder.jp/contests/abc086/tasks/abc086_a)  
> * string and for statements: [https://atcoder.jp/contests/abc081/tasks/abc081\_a](https://atcoder.jp/contests/abc081/tasks/abc081_a)  
> * Nested for loops: [https://atcoder.jp/contests/abc087/tasks/abc087\_b](https://atcoder.jp/contests/abc087/tasks/abc087_b)  

## 5. Web Service and API

Whether it’s Mercari or any other apps or websites you use daily, they all operate by exchanging content over the internet. The basic knowledge behind implementing these is what we call Web Service and API.

In the Build@Mercari Training, you will actually implement APIs and experience Web Service development. Before the Training, please refer to the following site to understand what those terms mean:

* [What is a Web Service & API? - Part 1 Web Services](https://www.youtube.com/watch?v=9HazqiH4Gag)

You will learn the specific implementation through the Training, so for now, it’s enough to have a general idea of what “Web Service” and “API” mean and be able to explain them in broad terms.
