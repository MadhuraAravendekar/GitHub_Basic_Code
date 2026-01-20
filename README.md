# GitHub_Basic_withCode
This repo demonstrates my understanding of the Git, why it is important, how to use and why it is necessary to maintain the Git Repository. 

GitHub has provided Document where they have beautifully mention all the process step by step which are easy to follow and implement. 
[GitHub page](https://docs.github.com/en/get-started)

## Here are the step-by-step process to open your git hub repository for Windows. 

**Step 1** - Create a GitHub account follow this link [GitHub Account](https://docs.github.com/en/get-started/start-your-journey/creating-an-account-on-github)

**Step 2** - Creating Repository from remote git account follow this link  [GitHub Remote Repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories)

**Step 3** - Clone your remote repo to your local machine for that follow this link [GitHub Local Directory](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

**Step 4** - To write and formatting syntax for Readme file [GitHub Formatting Style](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)


# *My Git Notes*:- 

### Q. What is Version Control?

A. Version Control helps maintain all the various updates made to software by a person or group of people in a collaborative development environment. Each change can be maintained as a separate version in the same software iteration.

### Q. Why do we need a version Control System?

A. The main feature of the DevOps ideology is the integration of the development and operations task of a system for easier coordination between the two sets of tasks. It allows for quick delivery of code and automatic job triggering. This allows for easy automation of the whole software pipeline.

Benefits of VCS - Control, Security, Fast Delivery and Availability

### Q. How remote repo is different with the local repo?

A. Remote repo is a remote storage space hosted on cloud services, allowing users to save, manage and share their code or data online. It facilitates collaboration and access from anywhere, streamlining project management and development workflows. On the other hand, the local repo are stored in once own machine and nobody as has access to that repo.


### Q. What is Source Code Management?

A. It is a tool that tracks and manages changes to software code, enabling teamwork in code development by supporting version control, branching and merging. Git, subversion and Mercurial are notable examples of source code Management systems.

### Q. What is Git?

A. Git is referred to as Global Information Tracker. It is an open-source distributed version control system or source code management system. It was developed by a group of Linux kernel developers who were not satisfied with any free source code managements software available to them in 2005.


### Q. What are the different Features of Git?

A. 
1. System Compatibility – Git is a platform-independent tool and works on different operating systems such as Windows, Linux, and macOS.

2. Collaboration – Git allows multiple developers to work on the same project at the same time. Each developer can work on their own branch and later merge changes without affecting others’ work.

3. Speed – Git is very fast because most operations like commits, branching, and merging are performed locally, without needing a network connection.

4. Distributed System and Reliability – Git is a distributed version control system where every user has a complete copy of the repository. This makes it reliable, as data is not lost even if the central server fails.

5. Security – Git uses cryptographic hash functions (SHA-1/SHA-256) to ensure data integrity. This prevents unauthorized changes and keeps the history secure and tamper-proof.

### Q. What is Branches in Git?

A. Branches are a fundamental concept in software development, allowing for the management of different parts of a software project. They enable teams to work on various features independently without affecting the main codebase, known as the master branch. This is crucial in a team setting where multiple features are being developed simultaneously. For instance, in a project to deliver a website, each feature, such as a payment option, can be developed in its own branch. This ensures that the main code remains stable while new features are being tested and developed. Once a feature is complete, it can be merged back into the master branch, integrating the new code with the existing codebase. This process helps maintain code hygiene and prevents conflicts that can arise when multiple developers work on the same code simultaneously.


# Lifecycle of Git 

The lifecycle of code in Git involves several key steps that ensure efficient version control.

![GitHub Lifecycle](image.png)

 **1. Working Directory** - It begins with the working directory, where developers create and modify files. This directory acts as the local workspace for the project. This directory contains all the files and folders related to the project. It is crucial because it serves as the foundation for all subsequent Git operations. By organizing files in a dedicated working directory, developers can manage their code more effectively and ensure that all changes are tracked accurately.

**2. Initializing the Git Repository** - The next step is initialization, where Git is informed about the working directory, turning it into a local repository. This step is crucial as it sets up the environment for version control. This step involves executing a command that informs Git about the directory, allowing it to track changes and manage version control. Initialization is vital because it transforms the working directory into a local repository, enabling developers to utilize Git's features for tracking and managing code changes. It establishes the groundwork for all future Git operations.

**3. Creating and Modifying code** - Following initialization, developers create code within the working directory. In this phase, developers actively work on their code within the working directory. This step involves writing new code, modifying existing code, and organizing files as needed. The creation and modification of code are central to the development process, as they represent the actual work being done on the project. This phase is iterative, with developers continuously refining and improving their code to meet project requirements.

**4. Staging Changes** - Once the code is ready, it moves to the staging phase, where changes are marked for inclusion in the next commit. Staging allows developers to specify which changes should be tracked by Git. During this phase, specific files or changes are marked to be included in the next commit. Staging allows developers to selectively choose which modifications should be tracked by Git, providing control over the version history. This step is important because it ensures that only relevant changes are recorded, maintaining a clean and organized commit history.

**5. Committing Changes** - After staging, the commit step records the changes in the local repository, creating a snapshot of the current state of the project. This commit history is essential for tracking progress and reverting changes if necessary. Commits are the building blocks of a project's history, providing a detailed log of all modifications and their context. 

**6. Pushing the Git Cycle** - Finally, the code is pushed to a remote repository, such as GitHub, making it accessible to other collaborators and ensuring a backup of the project.It also provides a centralized location for the project's code, ensuring that it is safe and can be accessed from anywhere.

**7. Repeating the Git Cycle** - The Git lifecycle is iterative, allowing developers to continuously make changes and improvements to their code. After the initial setup, developers can repeat the cycle by staging, committing, and pushing new changes. This iterative process is essential for ongoing development, enabling teams to adapt to new requirements and refine their projects over time. The ability to repeat the cycle efficiently is a key advantage of using Git for version control.

**8. Pulling code from GitHub** - Pulling code from GitHub involves downloading the latest changes from a remote repository to the local working directory. This step is crucial for keeping the local repository up-to-date with the latest modifications made by other collaborators. Pulling ensures that all team members are working with the most current version of the project, reducing conflicts and enhancing collaboration. It is an integral part of the Git workflow, allowing for seamless integration of changes from multiple sources.