# Introduction to Bash and PowerShell


***

## Part-1 Review of Operating Systems

### Operating Systems

<img width="694" height="210" alt="image" src="https://github.com/user-attachments/assets/f2202c28-1d02-40d3-99a4-9187e7f0b404" />

### [Linux](https://upload.wikimedia.org/wikipedia/commons/8/8c/Linux_Distribution_Timeline_Dec._2020.svg)

Linux is a generic term that refers to different open-source operating systems that are based on the Linux kernel. 

The Linux kernel was originally created by Linus Torvalds in 1991 (as a Grad Project!), and open sourced in 1996. 

A kernel is a piece of software that is designed to act as an intermediate layer between low-level hardware and high-level software, such as an operating system.

One of the more well-known Linux distributions
* Ubuntu is based on the Debian distribution family.
* Kali is also based on the Debian distribution family.

Another prominent Linux distribution
* Fedora, is based on the Red Hat family. 

Other notable distribution families include 
* SUSE, Gentoo, Slackware, Arch, and so many more.

<img width="78" height="276" alt="image" src="https://github.com/user-attachments/assets/4b02303f-505d-4b1d-910c-c3a182572d7c" />

### [Bash](https://www.gnu.org/software/bash/manual/bash.html)

The most commonly used shell in Linux systems is the Bourne-again shell, or Bash. The Bash shell is based on the Bourne shell, known as sh

A shell is, in essence, a user interface. Most often, it is used to refer to a text-based interface, also called a command-line interface (CLI).

Geek Humor: Created by Brian Fox for the [GNU Project](https://www.gnu.org/), Bash is a pun on Stephen Bourne’s Bourne Shell. #Burn

### Shell Script

A shell script is nothing more than multiple Bash commands in sequence. 

Scripts are often used to automate repetitive tasks. They can be run interactively or non-interactively (meaning with or without user input) and can be shared with others. 


### Windowa

Windows is a group of user-friendly mostly graphical operating system families developed by Microsoft. 

Microsoft developed the [NT kernel](https://en.wikipedia.org/wiki/Architecture_of_Windows_NT) and based its OS on [MS-DOS](https://en.wikipedia.org/wiki/MS-DOS). That is why writing commands for Windows differs from Unix-based systems.

### [Windows Powershell](https://en.wikipedia.org/wiki/PowerShell)

PowerShell is a cross-platform task automation and configuration solution that is made up of a command-line shell, a scripting language, and a configuration management framework.

Windows PowerShell is the new Microsoft shell that combines the old CMD functionality with a new scripting/cmdlet instruction set.

Let’s rename the rename the rename of the product name… 
Microsoft Shell -> Windows PowerShell -> PowerShell Core -> PowerShell

*** 

## Part-2 PowerShell Basics

### IDE vs. ISE

### `IDE`

> Software application for writing, editing, debugging, and managing code. Bundles tools like:
> * Text editor
> * Compiler or interpreter
> * Debugger
> * Project management features
> * Used for full-scale software/application development
>
> Examples: Visual Studio, PyCharm


### `ISE`

> Specialized environment for writing and testing scripts. Designed for automation and system administration tasks. Provides:
> * Script editor
> * Console
> * Debugging tools
>
> Example: Windows PowerShell ISE

### Integrated Scripting Environment (ISE)

<img width="1657" height="721" alt="image" src="https://github.com/user-attachments/assets/de471354-e0a9-4649-a9af-5a98e1bbc642" />

<img width="1365" height="747" alt="image" src="https://github.com/user-attachments/assets/a0e7ee01-5ece-4821-a2b5-caeab3f8c718" />

### PowerShell Variables

<img width="1415" height="598" alt="image" src="https://github.com/user-attachments/assets/e67337df-dfe0-4925-a31e-11f786a19de8" />

<img width="1230" height="633" alt="image" src="https://github.com/user-attachments/assets/37e601d1-bf77-47fe-98cc-e1590d4a2fe6" />


### PowerShell Basic Commands

<img width="1634" height="726" alt="image" src="https://github.com/user-attachments/assets/5939e15c-3ae0-4074-b137-902c1198b96e" />

### PowerShell & CMD Commands

<img width="1373" height="822" alt="image" src="https://github.com/user-attachments/assets/52f14a81-697e-4d0f-a1ad-8a9ac0d08fcc" />

### Execution Policies

PowerShell's execution policy is a safety feature that controls the conditions under which PowerShell loads configuration files and runs scripts. It helps prevent the execution of malicious scripts. 
https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7.4 

<img width="1461" height="453" alt="image" src="https://github.com/user-attachments/assets/e08188a5-45fb-49e4-acac-7455a371354c" />

AllSigned
* Requires that all scripts and configuration files be signed by a trusted publisher,
* Prompts you before running scripts from publishers that you haven't yet classified as trusted or untrusted.
* Risks running signed, but malicious, scripts.

Bypass
* Nothing is blocked and there are no warnings or prompts.

RemoteSigned
* Requires a digital signature from a trusted publisher on scripts and configuration.
* Doesn't require digital signatures on scripts that are written on the local computer

### RemoteSigned Execution Policy

Doesn't require digital signatures on scripts that are written on the local computer

<img width="1676" height="526" alt="image" src="https://github.com/user-attachments/assets/4f47c23b-9d16-4d7c-801d-e333f40373cf" />

### Executing Scripts

Both\ or / as a path separator works. However, one way to be cross-platform is to always use /

<img width="1079" height="285" alt="image" src="https://github.com/user-attachments/assets/775d7f67-387f-4c15-a44d-e2bf09f9c851" />











