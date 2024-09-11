Welcome to the Windows Presentation Foundation (WPF) Wiki!

Windows Presentation Foundation (WPF) is an open-source framework to build graphical user interfaces. 

Originally developed as an internal Microsoft project, Microsoft released  WPF alongside .Net Framework 3.0 in 2006. 

In 2018, Microsoft released WPF as open-source under the MIT License.[^1]

WPF represents an evolution in design of graphical user interfaces by introducing Extensible Application Markup Language (XAML), a declarative markup language, which allows developers to create a graphical user interface separated from the underlying application logic. [^2]

### Introduction

The objective of this wiki is to convey the current state of the WPF project and how you can participate. 

The WPF project repository is located on Github at https://github.com/dotnet/wpf.

The below table of contents provides a high-level breakdown of concepts that appear in repository, the organizational structure of the source code, and the references to external concepts that you will need to know that are not part of this repository. 

The term *Application Programming Interface* (API) is used extensively in the wiki. The abbreviation *API* refers to the publicly-accessible namespaces, methods, functions, and properties of an application library that comprise what the user sees and expects to interact with from within their own business application.

The wiki is organized into three main sections: 

### [1. *Definitions* and *Overhead*](0-Definitions-And-Overhead.md)

- This section introduces two subsections, *Definitions* and *Overhead*.

  - *Definitions* is defined as "a narrative explanation of every abstraction / abstract terminology introduced in the WPF repository."

    - The purpose of the definitions section is to provide developers with a standard explanation of abstract concepts that are introduced *within* the source code.
  - *Overhead* is defined as "everything that this documentation refers to that is otherwise not documented herein."
    - The purpose of *Overhead* is to provide developers with the range of concepts, repositories, and other external things referred-to within the source code but defined *externally*, outside the repository.

### [2. Critical Path]()

 - *Critical path* is defined as "the steps for a single developer to turn the repository source code in to a  dynamic linked library (.dll) or Nuget package that can be used in a business application".

   - This section attempts to define the bare minimal steps necessary, the "critical path",  that a developer has to take to turn the WPF repository source code into compiled output.
   - The goal of this section is to enable developers to compile the respository source code and produce their own .dll builds of the WPF library files. 
   
     - Like other software projects, WPF operates on a version-based rolling system, and multiple stable versions of WPF exist. See the [Releases](https://github.com/dotnet/wpf/releases) section of Github. Unlike other software projects, *compiled* releases are not distributed through Github releases; instead, they can be found at [dotnet.microsoft.com](https://dotnet.microsoft.com/en-us/download/dotnet). The intent of this section is to describe how to turn *Release* source code into an equivalent *compiled library*.

     - As you will see later, A *Release* typically consists of the source code that is to be compiled into .dll files that underly the particular version of WPF. The "compiled" release is typically distributed as Nuget packages or as part of the particular Dotnet runtime. 

 - The WPF respository contains multiple different codebases that serve different purposes; not all of the code contributes to the WPF API. 
	- The *critical path*  focuses strictly on delivering the API code that a user expects to interact with from their own project.
	- While subjects like "generating API documentation" contribute to the API, the *critical path* only focuses on establishing the ability for the developer to compile functional executable code that mirrors the stable releases.

### [3. The WPF Ecosystem]()

 - The *WPF Ecosystem* is defined as "the wider system of tools, workflows, and practices employed in production of WPF".

   - As mentioned above, there are many components of the WPF repository that contribute in the development WPF but are not necessarily part of the public WPF API. 

      Some examples include: 

	   - generation of API documentation
	   - typical tools employed by the maintainers used during testing
	   - test projects
	   - build scripts
     - automation

- As an actively-developed project, there are established best-practices to participate in the project. This section covers describes the current state of typical workflows of how core maintainers and open-source contributors participate in the project. 

### Summary

As you proceed to learn about Windows Presentation Foundation, we hope that you will participate and contribute to making WPF the gold standard for GUI development.



***


[^1]: What is Windows Presentation Foundation - WPF .NET. learn.microsoft.com. 2023-06-02. Retrieved 2024-05-15.

[^2]: [What is XAML](http://aspalliance.com/1019_Introduction_to_XAML.1). 2006-10-05. Retrieved 2024-08-31