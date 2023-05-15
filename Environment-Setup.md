_Follow the instructions here to start an environment for this repository. At any point, if there are issues or you just simply have suggestions, please do not hesitate to reach out and/or contribute to this repository._

| Section No.  | Section Title  | Link  |
|---|---|---|
| 1.0  | Introduction  | [Intro](#Introduction)  |
| 1.1  | Prerequesites  | [Prereq](#Prerequesites)  |
| 1.2  | Installation  | [Install](#Installation)  |
| 1.3  | Creating a Virtual Environment  | [Create](#Creating-a-Virtual-Environment)  |
| 1.4  | Activating the Virtual Environment  | [Activate](#Activating-the-Virtual-Environment)  |
| 1.5  | Deactivating the Virtual Environment  | [Deactivate](#Deactivating-the-Virtual-Environment)  |
| 1.6  | Conclusion  | [Conclusion](#Conclusion)  |


## Introduction
A Python virtual environment is a self-contained directory that houses a specific Python installation along with its packages and dependencies. It allows you to create an isolated environment for each project, preventing conflicts between different project requirements. Virtualenv is a widely used tool for creating and managing Python virtual environments. This guide will walk you through the process of setting up and running a Python virtual environment using virtualenv.

<br/><br/>

## Prerequisites
Before you start, ensure that you have the following prerequisites installed:

* `Python`: Make sure you have Python installed on your system. You can download and install Python from the [Python official website](https://www.python.org/downloads/) if it's not already installed.
* `Pip`: Pip is a package management system used to install and manage Python packages. Check if Pip is installed by running pip --version in your terminal or command prompt. If not installed, refer to the [Pip installation guide](https://pip.pypa.io/en/stable/installing/) to install Pip.

<br/><br/>

## Installation
To install Virtualenv, follow these steps:

1. Open your terminal or command prompt.
2. Run the following command to install virtualenv using Pip:
   > `pip install virtualenv`

<br/><br/>

## Creating a Virtual Environment
To create a Python virtual environment using Virtualenv, perform the following steps:

1. Open your terminal or command prompt.

2. Navigate to the directory where you want to create the virtual environment. For example, to create it in your project folder, use the cd command: <br/>
    > `cd /path/to/project/folder`
3. Run the following command to create a virtual environment:
    > `virtualenv mainframe_env`
4. Virtualenv will create a new directory with the specified name (e.g., `mainframe_env`) in your current directory. This directory will contain the isolated Python environment.

<br/><br/>

## Activating the Virtual Environment
To activate the virtual environment, follow these steps:

### Linux / macOS
1. Open your terminal.
2. Navigate to the directory where your virtual environment is located.
3. Run the following command to activate the virtual environment:
    > `source mainframe_env/bin/activate`

### Windows
1. Open the command prompt.
2. Navigate to the directory where your virtual environment is located.
3. Run the following command to activate the virtual environment
    > `mainframe_env\Scripts\activate`

Once activated, you will notice the virtual environment's name appearing in your terminal or command prompt prompt, indicating that you are now working within the virtual environment.

<br /><br />

## Deactivating the Virtual Environment
To deactivate the virtual environment and return to your system's global Python environment, use the following command: <br />
  > `deactivate` 

<br /><br />

## Conclusion
Using Virtualenv, you can easily set up and manage Python virtual environments for your projects. This helps maintain project-specific dependencies and prevents conflicts between different